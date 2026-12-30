# 11 Python绑定与外部接口设计

设计稿 v1.1 · [02_总体软件架构详细设计](./02_总体软件架构详细设计.md) · [13_分阶段开发实施计划](./13_分阶段开发实施计划.md)

## 1. 分层与权限

wargame_py 负责 C++ 值对象和 Python 基础类型转换。Python 包 wargame 提供 LocalMatch、PlayerSession、ReplayReader 和可选环境适配器。服务器与本地程序使用同一扩展构建。

LocalMatch 供可信的本地宿主管理资源、快照与席位。PlayerSession 绑定单一视角，公开 observe、preview、submit。普通外部智能体通过 [07_指令协议与状态视图设计](./07_指令协议与状态视图设计.md) 网络协议接入。进程内 Python 对象不能作为不可信程序的强隔离边界，首期不开放上传任意代码到服务进程。

## 2. 接口草案

|接口|返回|语义|
|---|---|---|
|LocalMatch.load(path, seed)|LocalMatch|创建并推进到版本 0|
|match.player(side)|PlayerSession|由本地宿主创建指定席位|
|session.observe()|dict|该席位的完整视图副本|
|session.preview(query)|dict|只读预览，含基准版本|
|session.submit(action, expected_revision)|dict|同步执行，返回 outcome、revision、可见事件|
|match.checkpoint()|bytes|可信宿主专用，独立副本|
|LocalMatch.restore(path, data)|LocalMatch|校验资源后恢复|
|match.close()|None|释放资源，重复调用安全|

本地调用无需房间、连接、网络重试或数据库。版本校验和席位规则仍生效。绑定参数类型错误抛 TypeError，配置错误抛 ConfigError，指令拒绝抛 ActionRejected 并携带 [07_指令协议与状态视图设计](./07_指令协议与状态视图设计.md) 错误码，内部异常转换为 EngineError。关闭后的会话访问抛 ClosedError。

## 3. S0 契约示例

以下展示预期调用方式。模块和样例文件由 M1A、M1B 落地后才能运行。

```python
from wargame import LocalMatch

with LocalMatch.load("fixtures/S0.json", seed=7) as match:
    red = match.player("RED")
    blue = match.player("BLUE")
    assert red.observe()["revision"] == 0
    move = {"type": "MOVE", "unit_id": "R1",
            "path": [{"q": 1, "r": 0}]}
    reply = red.submit(move, expected_revision=0)
    assert reply["revision"] == 1
    red.submit({"type": "END_TURN"}, expected_revision=1)
    saved = match.checkpoint()
    blue.submit({"type": "END_TURN"}, expected_revision=2)
    assert blue.observe()["result"] == "RED"

with LocalMatch.restore("fixtures/S0.json", saved) as resumed:
    blue = resumed.player("BLUE")
    assert blue.observe()["revision"] == 2
    blue.submit({"type": "END_TURN"}, expected_revision=2)
    assert blue.observe()["result"] == "RED"
```

## 4. 生命周期与性能边界

- Python 上下文退出时关闭实例。会话持有宿主生命周期令牌，不能访问已释放的内存。
- 首版字典、列表和快照均使用独立值拷贝。修改返回的列表不能影响下一次观测。大数组只读视图需要另行设计所有权和有效期。
- 参数解析及 Python 对象构造时持有 GIL。纯 C++ 运算可在无回调且实例独占时释放 GIL。并发访问同一实例应串行化或明确拒绝。
- 多进程独立创建实例，不继承运行中房间或数据库连接。批量任务按样例编号和种子保存结果，任务完成顺序不得影响同一样例的输入。
- 分别测量内核执行、绑定转换和观测构造成本，见 [12_测试规范与性能验收标准](./12_测试规范与性能验收标准.md)。不得把进程内调用直接标成零拷贝。

## 5. 可选环境适配

核心接口以当前行动方的一条指令为单位。若后续提供 Gymnasium 风格单方环境，reset 返回观测和元信息，step 返回观测、奖励、自然终止、外部截断和元信息。固定对手由宿主推进至下一己方决策点，记录实际消耗的内核指令数。双人交替接口应显式返回当前行动方。

终局由规则决定，外部预算耗尽属于截断。奖励、编码尺寸、非法输入处理及对手版本必须独立版本化，未冻结前不将此适配器列为稳定 API。首期保留结构化动作类型与参数，不将任意长度路径穷举成固定编号。

## 6. 兼容检查

构建记录包含 Python 次版本、操作系统、CPU 架构、编译器、运行库及扩展版本。安装后以干净环境完成导入、S0、错误映射、快照恢复和对象释放检查。对同一输入比较 C++ CLI、本地 Python 和在线房间的提交后摘要，摘要仅由测试宿主读取。

## 7. 本地运行模式与观测一致性

第 3 节示例使用默认 AUDIT。LocalMatch 建局或恢复时可由可信宿主显式选择 BATCH，历史核验由 ReplayReader 使用 REPLAY。普通 PlayerSession 不得修改模式或访问真实接触映射。单独的本地快照只能恢复该时点，不会补齐未记录的历史。

| 项目 | 约束 |
|---|---|
| 输入 | 同版本资源、种子、初始状态、观察方及结构化指令。对敌引用只接受 target_contact_id |
| 观测 | observe 只生成当前席位的值副本，多次调用不分配接触号、不推进随机状态 |
| BATCH | 可跳过逐步摘要、详细文字和自动归档，不能跳过状态变化、内部事件、公开结果与授权投影 |
| 对照 | 测试宿主在独立正确性运行中逐步读取两种模式的状态、事件和观测并比较。正式计时时关闭额外核验探针 |

性能报告分别列出指令参数转换、apply、视图生成、Python 对象构造及审计耗时。C1 必须包含下一行动方观测，终局时读取最后行动方的终局视图。只调用 submit 的耗时不能代替 C1。
