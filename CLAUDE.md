# CLAUDE.md

Claude Code 进入本仓库时读这份；Codex 读 AGENTS.md。两份的共享段逐字相同，其余为各宿主专属内容。

<!-- shared:begin -->
## 项目规矩（Claude 与 Codex 共用）

- 本仓库已进入**低频冻结备用状态**（仅修缺陷与必要维护），遵循 haigeerlab 现行插件开发规范与 `WORKFLOW-LITE`。
- 统一检查入口：全量是 `scripts/validate.sh`（按测试文件并行，`--jobs N` 指定）；快检查是 `scripts/validate.sh --quick`。Python 3.9+ 标准库零依赖，shell 脚本兼容 Bash 3.2。
- 提交信息用中文带类型前缀（见 [CONTRIBUTING.md](CONTRIBUTING.md)）；`skills/` 与 `codex-skills/` 保持对应；`CLAUDE.md` 与 `AGENTS.md` 共享段逐字一致。
- 合并口径：已通过全量测试与槽位 3 独立只读红线终检（0 阻断）、不改 `.github/` / 权限 / 密钥 / 发版版本号的低风险 PR，开完 PR 直接执行 `gh pr merge <PR#> --auto --squash --delete-branch`（CI 已绿则直接 `--squash --delete-branch`）；T4 与完整边界见 [docs/boundaries-and-auth.md](docs/boundaries-and-auth.md)。
<!-- shared:end -->

## Claude 专属

- 规格与任务：`spec/CAPABILITY-MAP.md`、模块 `spec/<模块>.md`、隔离 `tasks/<模块>/`。
