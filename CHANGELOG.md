## [v1.3.4] - 2026-08-24 — ⭐ 子项 4.2 version alignment kickoff

### Changed

- **新增 `internal/version/` package** (`internal/version/version.go` + `version_test.go`):
  - `const Version = "v1.3.4"` + `const ReleaseName = "Jade"`
  - 5 unit tests 全 PASS (NonEmpty / PrefixV / AlignedV134 / ReleaseName_NonEmpty / Jade)
- **Bump `Version` 对齐 14 server 仓 + 5 SDK**(per D92, v1.1.0 子项 4.2 alignment)
  - 跳过 v1.1.0 Granite / v1.2.0(SDK 已在 v1.3.4,避免 silent 失败 — per homerail Plan C v1.4-academic 教训)
- **Bump `ReleaseName` 沿用 Jade 命名**(接 Phoenix → Granite → Iris → Jade)

### Compatibility (D60 additive)

- ✅ 不改 main.go / cmd/ 任何现有代码(本仓 const 仅声明,4.1.x 后续 wire)
- ✅ 老 `--version` flag / `cfg.Version` 等若存在,继续按本仓历史走(不强制覆盖)
- ✅ 5 unit tests 全 PASS
- ✅ git tag v1.3.4 跟 const Version 完全一致(对齐 14 仓)

### Reference

- **代码**:`internal/version/version.go` (22 LoC) + `version_test.go` (50 LoC, 5 tests)
- **canonical**:`~/WAU-develop/develop-log/kernel/v1.1.0/2026-08-19-deployment-plan-as-main-goal.md` §四
- **plan**:`~/WAU-develop/develop-log/wau-cli/v1.1.0-wau-stack-yml/plan.md` §4.1.0

---

## [v0.9.0] - 2026-07-02 (v0.9.0 GA)

### Highlights

- v0.9.0 同步发版 + 与 wau-channel/wau-edge/wau-llm-router 整合
- 详见 GA 收口报告:~/WAU-develop/develop-log/kernel/v0.9.0/wrapup/2026-07-02-PROGRESS-v0.9.0-GA-CLOSURE.md

### Compatibility

- API 100% 保留
- 4 SDK 同步 v1.2.0

# Changelog

wau-trust 倒序版本变更记录。

## [Unreleased] — v0.9.0 Stage 2 (2026-07-04)

### Added

- §3.8 docs/DEPLOY 骨架:`README.md` 末段 `v0.9.0 "Acorn" 收口段` + 4 份新文件
- **证书自动轮换(per D17)**:7d TTL + Postgres 存证,本段对应 v0.9.0 spec

### Compatibility

- v0.8.0 已签发的 JWT token 在 TTL 内仍有效
- API Key 接口 100% 兼容

---

## [v0.8.0-sprout] — 2026-07-13

### Added

- v0.8.0 GA 发版
- JWT / API Key 完整功能

### Compatibility

- wire / proto 100% 兼容老调用方
