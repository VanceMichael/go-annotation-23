# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

出口配额被并发预留击穿了，额度 1000kg 硬生生预留出去 1380kg，剩余额度变成负数。

```
$ ./oilctl quota reserve --workers 64 --per-worker 5 --mass 10 --capacity 1000
{
  "capacity_kg": 1000,
  "contest_won": 138,
  "grants": 138,
  "max_grants": 100,
  "oversold": true,
  "rejects": 182,
  "remaining_kg": -380,
  "reserved_kg": 1380
}
错误: 出口配额超卖: 成功预留 138 次（上限 100）, 剩余 -380.000kg
$ echo $?
1
```

这条命令是 64 个 worker 各发 5 次、每次 10kg 的并发预留，额度上限 1000kg。按 README，任何时刻已预留总量都不得超过上限、剩余额度不得为负，成功预留次数最多就是 1000÷10 = 100 次，多出来的必须被拒绝并计入 `rejects`。实际成功了 138 次。

`POST /api/quota/reserve` 并发打过去也一样能预留出超过额度的量。

对照现象：

- `--workers 1`（完全串行）时是准的，`grants` 恰好 100、`oversold` 为 false。
- worker 数越多、超出得越厉害；同一条命令重复跑，`grants` 每次都不一样（130 上下浮动）。
- `go test -race ./...` 会直接报数据竞争。

帮我修好，让并发预留严格守住额度上限。已有测试跑一遍不要有回归，`-race` 也要干净。

## 含 Bug 版本

- 仓库：VanceMichael/go-annotation-23
- 仓库地址：https://github.com/VanceMichael/go-annotation-23.git
- parent SHA：8767acdee28572556e2a172f501b1f473b3e1b17

## 复现步骤

```bash
git clone -- https://github.com/VanceMichael/go-annotation-23.git bug-repro
cd bug-repro
git checkout --detach 8767acdee28572556e2a172f501b1f473b3e1b17
go test -race ./internal/quota/ -run "TestReserveNeverOversells|TestReserveConcurrentHalfCapacity|TestReserveConcurrentExactFit" -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test -race ./internal/quota/ -run "TestReserveNeverOversells|TestReserveConcurrentHalfCapacity|TestReserveConcurrentExactFit" -count=1
--- FAIL: TestReserveNeverOversells (0.11s)
    quota_test.go:78: 发生超卖: 额度 1000.0kg, 已预留 1470.0kg, 剩余 -470.0kg
--- FAIL: TestReserveConcurrentHalfCapacity (0.02s)
    quota_test.go:161: 发生超卖: 已预留 1225.000, 额度 1000.000, 剩余 -225.000
FAIL
FAIL	wasteoil/internal/quota	0.208s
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
$ go test -race ./internal/quota/ -run "TestReserveNeverOversells|TestReserveConcurrentHalfCapacity|TestReserveConcurrentExactFit" -count=1
--- FAIL: TestReserveNeverOversells (0.03s)
    quota_test.go:78: 发生超卖: 额度 1000.0kg, 已预留 1090.0kg, 剩余 -90.0kg
--- FAIL: TestReserveConcurrentHalfCapacity (0.02s)
    quota_test.go:161: 发生超卖: 已预留 1225.000, 额度 1000.000, 剩余 -225.000
FAIL
FAIL	wasteoil/internal/quota	0.072s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

定向测试（含 -race）与全量回归在 linux/amd64、linux/arm64 双架构下均通过。
任意并发度下已预留总量都不超过额度上限，剩余额度不为负。
成功预留次数恰好等于「额度上限 ÷ 单次预留量」，其余请求被拒绝并计入 rejects；成功次数与拒绝次数之和等于总请求数。
go test -race ./... 不报任何数据竞争。
串行预留、额度释放与凭证生成的既有行为保持不变，每次成功预留仍得到互不重复的凭证。
