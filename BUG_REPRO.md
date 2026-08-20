# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

发布 Worker 已进入一秒退避，服务随即收到停机取消，但调用直到计时结束才返回，延迟期间队列无法完成交接。请记录取消到返回的耗时并追踪等待实现，说明为何 context 没有终止计时；排查结论形成前，仓库代码保持零改动，取证使用的测试与配置也维持当前状态。

## 含 Bug 版本

- 仓库：vance1028/firmwareguard-19
- 仓库地址：https://github.com/vance1028/firmwareguard-19.git
- parent SHA：47dd874f1c45a284b92b75cf5e182856ee29e050

## 复现步骤

```bash
git clone -- https://github.com/vance1028/firmwareguard-19.git bug-repro
cd bug-repro
git checkout --detach 47dd874f1c45a284b92b75cf5e182856ee29e050
go test ./internal/service -run ^TestRetryWaitStopsOnCancellation$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestRetryWaitStopsOnCancellation$ -count=1
--- FAIL: TestRetryWaitStopsOnCancellation (1.00s)
    firmware_control_contract_test.go:261: wait err=<nil> elapsed=1.000130023s
FAIL
FAIL	firmware-rollout-control/internal/service	1.003s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestRetryWaitStopsOnCancellation$ -count=1
--- FAIL: TestRetryWaitStopsOnCancellation (1.01s)
    firmware_control_contract_test.go:261: wait err=<nil> elapsed=1.002759031s
FAIL
FAIL	firmware-rollout-control/internal/service	1.161s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

验收这条诊断时，需要回答清楚：结论必须说明触发条件、具体符号中的错误行为，以及它如何造成可观察异常。证据应覆盖具体文件、具体符号、错误行为及其传导过程，并让源码中的生命周期关系、运行时序和定向复现与 TestRetryWaitStopsOnCancellation 的现象一致；全程保证目标仓库代码、测试和配置零改动。
