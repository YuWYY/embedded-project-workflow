# v0.9.0 工程任务对照

[八组输入](cases.json)包含小修改、F411 工程生成、TouchGFX 回调、固件库迁移、RTOS 入口、Buck 离线诊断、FPGA 仿真和双图规划。第 01 题取自 [v0.6 的小修改](../v06/cases.json)，第 02 题沿用仓库的队列与任务配置形式，其余为合成练习。只向执行者提供相应输入与请求，复核人员单独使用[评分条件](reviewer-rubric.md)。

## 重做一次

在完整源码包根目录运行以下命令，输出路径选用三个独立且尚未创建的目录。旧版技能可从 [v0.8.0 发行包](https://github.com/YuWYY/embedded-project-workflow/releases/tag/v0.8.0) 解压获取。每个目录用独立上下文打开，要求读取 REQUEST.md 并实际完成任务。工具位置按本机安装提供，同一题各组应一致。

```text
python -B evaluations/v06/prepare.py --cases-file evaluations/v09/cases.json --case 05 --output <工作区A>
python -B evaluations/v06/prepare.py --cases-file evaluations/v09/cases.json --case 05 --output <工作区B> --skill <旧版技能目录>
python -B evaluations/v06/prepare.py --cases-file evaluations/v09/cases.json --case 05 --output <工作区C> --skill skills/embedded-project-workflow
```

可替换题号 01 到 08。准备脚本只创建输入。第 02 题需要匹配的 CubeMX 和 F4 固件，第 07 题需要 Verilog 仿真器。第 03、05 题用主机编译器编译并运行给定测试。第 04 题的修订包是目录身份样例。第 06 题只读合成记录。记录实际结果、失败、未执行项与额外工作，复核具体改动和生成物。脱敏计数见[分次数据](results.json)，解释见[验证记录](../../docs/validation-v09.md)。

本次实际副本将技能放在 `skill/`，通用准备脚本使用 `candidate-skill/` 并在请求开头对应指定入口。两种方式都显式加载。复现实验时保持每个任务可用的工具相同，允许执行者自行选择验证方式。只在新建副本中操作，不把这些合成记录当作实际硬件指令。
