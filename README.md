这是一个专为企业级落地设计的 **AgentScope 混合架构（System 1 + System 2）** 模板。你可以直接在这个基础上，通过修改 `Ledger` 结构和 `Service` 工具来填充你的 ITSM 或合同业务逻辑。

### 1. 项目目录结构 (推荐)
```text
enterprise_agent/
├── configs/
│   └── model_config.json      # 阿里云百炼配置
├── services/
│   └── aliyun_knowledge.py    # 知识库 (RAG) 与 工具调用
├── agents/
│   ├── alice_orchestrator.py  # 指挥官 (System 2 / AgentBase)
│   ├── sop_fast_agent.py      # 快反射 (System 1 / AgentBase)
│   └── specialist_agent.py    # 执行专家 (ReActAgent)
├── core/
│   └── ledger.py              # 记事本/账本状态定义
└── main.py                    # 业务总控入口
```

---

### 2. 核心代码实现

#### A. 配置文件 (`configs/model_config.json`)
```json
[
    {
        "config_name": "qwen_cfg",
        "model_type": "dashscope_chat", 
        "model_name": "qwen-max",
        "api_key": "YOUR_DASHSCOPE_API_KEY"
    }
]
```

#### B. 账本状态与知识库 (`core/ledger.py` & `services/aliyun_knowledge.py`)
```python
# core/ledger.py
class ContractLedger:
    def __init__(self):
        self.goal = ""          # 最终目标
        self.facts = []         # 已确认的事实 (避免重复排查)
        self.slots = {}         # 关键要素抽样 (ID, 用户名, 金额)
        self.current_plan = []  # 当前动态计划
        self.status = "START"   # START, PROCESSING, FINISH

# services/aliyun_knowledge.py
from agentscope.service import ServiceResponse, ServiceExecStatus

def query_aliyun_rag(query: str) -> str:
    """模拟调用阿里云百炼 RAG 知识库"""
    # 实际开发中调用 dashscope.KnowledgeSearch
    knowledge_map = {
        "违约金": "根据公司合规要求，违约金不得超过总合同额的 20%。",
        "VPN": "1.5线排障首要检查网关证书是否过期。"
    }
    return knowledge_map.get(query, "未找到标准，请人工研判。")
```

#### C. 混合 Agent 定义 (`agents/`)
```python
from agentscope.agents import AgentBase, ReActAgent, UserAgent
from agentscope.message import Msg

# 1. 快反射 (System 1) - 意图识别 & SOP
class SOPFastAgent(AgentBase):
    def reply(self, x: Msg = None) -> Msg:
        # 短思考：识别是否为简单 SOP 任务
        if "改密码" in x.content or "查地址" in x.content:
            return Msg(self.name, content="[SOP_MATCH] 直接引导至自助服务。", role="assistant")
        return Msg(self.name, content="[GO_DEEP] 需要专家介入推演。", role="assistant")

# 2. 深度推演指挥官 (System 2 / Alice)
class AliceOrchestrator(AgentBase):
    def __init__(self, name, model_config_name, ledger):
        super().__init__(name=name, model_config_name=model_config_name)
        self.ledger = ledger # 持有共享账本

    def reply(self, x: Msg = None) -> Msg:
        # 1. 事实更新 (Observe)
        if x.name != "User":
            self.ledger.facts.append(x.content)
        
        # 2. 深度逻辑推演 (Reasoning)
        prompt = f"""
        你是指挥官 Alice。当前账本状态：
        目标：{self.ledger.goal} | 事实：{self.ledger.facts} | 计划：{self.ledger.current_plan}
        
        请对比现状与目标，执行 System 2 推理：
        1. 如果发现事实反转（如：不是网络问题而是数据库），请立即输出 [REPLAN] 并更新计划。
        2. 如果需要调用专家，输出 [CALL_EXPERT: 专家名]。
        3. 如果目标达成，输出 [FINISH]。
        """
        response = self.model(prompt)
        self.ledger.current_plan = response.text
        return Msg(self.name, content=response.text, role="assistant")

# 3. 专家 Agent (ReAct / 执行者)
class Specialist(ReActAgent):
    """继承 ReActAgent，自带 思考-行动-观察 循环"""
    pass
```

---

### 3. 企业级总控流程 (`main.py`)

这是最关键的 **`while` 循环**，它实现了你想要的：**动态推演、逻辑掉头、手动刹车。**

```python
import agentscope
from agentscope.message import Msg
from agentscope.agents import UserAgent
from agents/alice_orchestrator import AliceOrchestrator
from agents/sop_fast_agent import SOPFastAgent
from agents/specialist_agent import Specialist
from core/ledger import ContractLedger
from services/aliyun_knowledge import query_aliyun_rag

def run_enterprise_app():
    # 1. 初始化
    agentscope.init(model_configs="./configs/model_config.json")
    ledger = ContractLedger()
    
    # 2. 角色实例化
    fast_agent = SOPFastAgent(name="FastAgent", model_config_name="qwen_cfg")
    alice = AliceOrchestrator(name="Alice", model_config_name="qwen_cfg", ledger=ledger)
    legal_expert = Specialist(name="LegalExpert", model_config_name="qwen_cfg", tools=[query_aliyun_rag])
    admin = UserAgent(name="Admin") # 手动刹车点

    # 3. 接收输入
    user_input = "审查这份合同，如果违约金过高请提示，并检查归属权。"
    ledger.goal = user_input
    curr_msg = Msg("User", content=user_input, role="user")

    # --- 阶段一：快反射 (System 1) ---
    fast_res = fast_agent(curr_msg)
    if "[SOP_MATCH]" in fast_res.content:
        print(">>> 触发快反射 SOP 流程，任务直接结束。")
        return

    # --- 阶段二：深度推演循环 (System 2 / Alice 模式) ---
    print(">>> 进入深度推演模式 (M1 架构)...")
    step = 0
    while ledger.status != "FINISH" and step < 10:
        step += 1
        
        # A. 指挥官决策 (Alice 结合账本思考)
        alice_decision = alice(curr_msg)
        print(f"\n[Alice 计划 V{step}]:\n{alice_decision.content}")

        # B. 逻辑掉头/任务终结判断
        if "[FINISH]" in alice_decision.content:
            ledger.status = "FINISH"
            break

        # C. 手动刹车 (针对 1.5 线高危或重要节点)
        if "[CONFIRM]" in alice_decision.content:
            confirm = admin(alice_decision)
            if "n" in confirm.content.lower(): 
                print("人工干预：逻辑强制中止。")
                break
            curr_msg = Msg("Admin", "已确认，继续执行。")
            continue

        # D. 专家协作 (调用 ReAct 专家)
        if "LegalExpert" in alice_decision.content:
            # 专家会自动执行 RAG 知识库检索并返回事实
            curr_msg = legal_expert(alice_decision)
            print(f"\n[专家报告]:\n{curr_msg.content}")

    print("\n>>> 最终账本汇总记录:")
    print(ledger.facts)

if __name__ == "__main__":
    run_enterprise_app()
```

---

### 4. 架构优势说明 (为什么这是企业级的？)

1.  **分层思考**：`SOPFastAgent` 过滤简单任务，节省 Token 和时间；`Alice` 处理复杂业务，保证深度。
2.  **状态持久化 (The Ledger)**：所有的推演事实存在 `ledger.facts` 中，而不是飘在对话上下文里。这解决了模型“复读机”和“忘记初衷”的问题。
3.  **专家闭环 (ReAct)**：法务专家继承 `ReActAgent`，它会自己去查知识库（RAG），查完后只回一句话给 Alice。Alice 不需要关注 RAG 的细节，只关注结论。
4.  **手动刹车 (Human-in-the-loop)**：通过 `UserAgent`，你可以把 AI 的“计划”推给前端界面，让人点一下“同意”，AI 才会执行下一步。
5.  **逻辑掉头 (Dynamic Replanning)**：由于是 `while` 循环，Alice 每一轮都会对比“目标”与“事实”。如果事实变了，她产生的下一个 `Msg` 内容会自动改变，从而驱动整个系统原地掉头。

**你可以直接把这个代码框架 Copy 走。** 只需要在 `services/` 里实现真实的阿里云 API 调用，在 `Alice` 的 Prompt 里定义你的业务规约，就是一个非常硬核的企业 Agent 系统。
