# AGENTS.md（dsh-sdk-python）

全仓通用硬约束见 [dsh-design 的 AGENTS 规则母本](https://github.com/BuleFACE/dsh-design)（私有仓）。本仓只写猜不到的规则。

- 本仓装：Python SDK（`dsh-sdk/`）与 CLI（`dsh-cli/`），自 `dsh-platform@795c0dd` 的 `clients/python` 迁出（历史保留）。
- 安装方式 `pip install -e .`；测试 `pytest -q`；CI（`.github/workflows/ci.yml`）只安装并跑测试，不构建镜像。
- 已知预存失败用例：`dsh-cli/tests/test_plugin.py::test_set_new_plugin_appends_with_package`（迁出前即失败，argparse 不识别 `level=info`），修它归平台侧 issue，不要为了让 CI 变绿而跳过。
- SDK 走 HTTP + SSE/NDJSON 调 platform-core，不在客户端内起子进程。
- 未核实的事项写"未核实"，不推断补齐。
