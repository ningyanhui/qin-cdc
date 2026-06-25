# AGENTS.md

## Cursor Cloud specific instructions

qin-cdc 是一个 Go 实现的 CDC 同步服务（source: MySQL；target: MySQL/StarRocks/Doris/Kafka）。环境为 Go 1.22。

### 构建
- `build.sh` 使用 musl 静态交叉编译（`x86_64-linux-musl-gcc`，本机未安装），不要直接用它。
- 开发构建用标准命令即可（依赖 CGO 的 confluent-kafka-go，本机 gcc 可用）：`go build -o /tmp/qin-cdc ./cmd/`。
- 依赖拉取：`go mod download`（已包含在 Cloud 启动更新脚本中）。

### Lint / 测试
- `go vet ./...`（当前无告警）。仓库内没有 `*_test.go` 单元测试。

### 运行（hello-world）
- `./qin-cdc -h` 查看参数；监控端口默认 7716（`curl http://localhost:7716/metrics`）。
- 端到端运行需要外部的 MySQL 源端与 StarRocks/Doris/Kafka 目标端（本环境未部署），并提供 `-config xxx.toml`，配置示例见 `README.md`。
