# 从“北京”两个字看懂 vLLM 异步调度

[打开交互教程](https://zhenwenqi2024.github.io/vllm-async-scheduling/) · [播放 CPU / NPU 对照](https://zhenwenqi2024.github.io/vllm-async-scheduling/#after) · [查看 Ascend 实测](https://zhenwenqi2024.github.io/vllm-async-scheduling/#measured)

假设模型每轮写一个字，要写出“北京”。第一轮刚算出“北”，为什么 NPU 还要等一会儿才能算“京”？

1. **原来怎么做**　CPU 收到“北”后，检查请求是否结束，再安排第二轮。
2. **问题在哪**　NPU 已经有了“北”，下一轮任务却还没排好。只有这一条请求时，NPU 就得等 CPU。
3. **怎么解决**　NPU 算第一个字期间，CPU 先排好下一轮。等“北”出来，NPU 直接读它的真实编号，再去算“京”。CPU 仍会回收结果、判断是否结束。

![同一条请求中，CPU 的任务安排和 NPU 的计算如何重叠](CPU-NPU.svg)

## 对照代码

- [拆开一次同步循环](https://zhenwenqi2024.github.io/vllm-async-scheduling/#flow)，从选择请求走到回传结果。
- [看异步路径](https://zhenwenqi2024.github.io/vllm-async-scheduling/#reason)，理解批次队列、输出占位和设备端传递编号。
- [按问题读三个 PR](https://zhenwenqi2024.github.io/vllm-async-scheduling/#revisions)，再查[完整合入记录](https://zhenwenqi2024.github.io/vllm-async-scheduling/#history)。上游 [#13064](https://github.com/vllm-project/vllm/pull/13064) 为流水线引入批次队列，[#19970](https://github.com/vllm-project/vllm/pull/19970) 让调度器能先排位置，[#23569](https://github.com/vllm-project/vllm/pull/23569) 减少 Worker 对回传的等待。选读的 [#32951](https://github.com/vllm-project/vllm/pull/32951) 处理投机解码中的接受数量。

## 开启投机解码，CPU 怎么知道该排几个位置？

[切换普通解码与投机解码](https://zhenwenqi2024.github.io/vllm-async-scheduling/#decode)，看同一句“我喜欢看书”怎样生成。假设每个词是一个 token，按最高分选词，固定猜三个词，输出预算充足。

| 解码方式 | 同步调度 | 异步调度 |
| --- | --- | --- |
| 普通解码 | 每轮输出一个词，CPU 收到结果后排下一轮 | CPU 可先排一个位置，设备从上一个真实编号继续算 |
| 投机解码 | CPU 收到验证结果和新草稿后排下一轮 | CPU 可先排四个输入位置，设备按验证结果确定起点，填入最后一个有效编号和三个新草稿 |

普通解码分两轮写出“喜欢”“看书”。投机解码先猜“喜欢、吃、苹果”。目标模型接受“喜欢”，把“吃”纠正成“看书”。“苹果”基于错误的前文，也要丢掉。这轮从位置 100 向前走两步，下一轮从位置 102 的“看书”继续。起草和验证都有成本，调用次数不能直接换算成加速倍数。

上游 [#24799](https://github.com/vllm-project/vllm/pull/24799) 引入异步调度与投机解码的兼容支持。[交互时间线](https://zhenwenqi2024.github.io/vllm-async-scheduling/#speculative-decoding)可以试着将接受数量从 0 个调到 3 个。

## 真机上发生了什么

Ascend A3 单个逻辑设备，Llama 3.1 8B Instruct，vLLM v0.34.0，普通生成。对同一条 7 token 的英文输入生成 64 个 token，交换两种模式的测试顺序。每种模式 18 次，关闭性能采集时的请求耗时中位数从 1116.1 毫秒降至 1005.8 毫秒，降低约 9.9%。所有输出的 token 序列一致。

![真机上第 10 轮到第 11 轮的 CPU 和 NPU 时序](Ascend-Trace.svg)

另行采集的轨迹里，每种模式各有 36 对相邻解码。异步组的下一轮调度都在本轮前向期间完成。两组都能从设备上取到上次的编号。看第 10 → 11 轮，同步组在 15.628 毫秒开始更新本轮结果，15.714 毫秒才开始调度。异步组在 0.144 毫秒开始调度，下轮前向在 15.301 毫秒启动，CPU 在 15.338 毫秒才开始更新本轮结果。两边各自从本轮前向开始计时。

图中橙色为交接间隔，包括准备工作，不能等同于设备空闲时间。这个单请求结果不能直接推算到其他模型或并发负载。实验配置和采集限制见[真机实测](https://zhenwenqi2024.github.io/vllm-async-scheduling/#measured)下方的展开项。

[按五步读代码和设备事件](https://zhenwenqi2024.github.io/vllm-async-scheduling/#device)。在 A 组异步第 10 → 11 轮，设备在 15.275 毫秒写完编号，15.294 毫秒开始读。推定的输出回传在 15.280 毫秒已完成，CPU 等待函数到 15.322 毫秒才返回。这次测量未启用投机解码。

## 本地打开

在交互教程的“讲解目录”底部选择“下载单文件离线版”，或者直接下载仓库里的 `index.html`，用浏览器打开。动画、两张矢量图、数据与代码节选都内嵌在文件里。访问 GitHub 上的 PR 和完整源码时需要联网。

