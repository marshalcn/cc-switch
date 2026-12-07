# 冲突报告：feat/deveco-code-harness <- upstream/main

- 当前分支 HEAD: `c1465174`
- upstream/main: `6e02dfff0` (v4.0.49)
- 上游新增提交: 420 (from a8ca5e83 base: 420)
- 冲突文件: 35

## 文件清单

| 文件 | 冲突块 | 分类 |
|---|---:|---|
| `README.md` | 2 | README 功能表/列表：双方各新增应用行（含 DevEco 侧 / 含上游新应用侧） |
| `README_DE.md` | 1 | README 功能表/列表：双方各新增应用行（含 DevEco 侧 / 含上游新应用侧） |
| `README_JA.md` | 2 | README 功能表/列表：双方各新增应用行（含 DevEco 侧 / 含上游新应用侧） |
| `README_ZH.md` | 2 | README 功能表/列表：双方各新增应用行（含 DevEco 侧 / 含上游新应用侧） |
| `src-tauri/src/app_config.rs` | 5 | 应用注册表/UI：双方各新增应用入口（含 DevEco 侧 / 含上游新应用侧） |
| `src-tauri/src/commands/config.rs` | 1 | 测试/其它：双方各新增断言或测试夹具（含 DevEco 侧 / 含上游新应用侧） |
| `src-tauri/src/commands/misc.rs` | 1 | 测试/其它：双方各新增断言或测试夹具（含 DevEco 侧 / 含上游新应用侧） |
| `src-tauri/src/database/dao/mcp.rs` | 3 | 数据库列/迁移：双方各新增 enabled_* 列（含 DevEco 侧 / 含上游新应用侧） |
| `src-tauri/src/database/dao/skills.rs` | 4 | 数据库列/迁移：双方各新增 enabled_* 列（含 DevEco 侧 / 含上游新应用侧） |
| `src-tauri/src/services/provider/live.rs` | 8 | 服务/PROVIDER 分发：双方各新增 provider 分支（含 DevEco 侧 / 含上游新应用侧） |
| `src-tauri/src/services/provider/mod.rs` | 4 | 服务/PROVIDER 分发：双方各新增 provider 分支（含 DevEco 侧 / 含上游新应用侧） |
| `src-tauri/src/services/session_usage.rs` | 1 | 服务/PROVIDER 分发：双方各新增 provider 分支（含 DevEco 侧 / 含上游新应用侧） |
| `src-tauri/src/session_manager/mod.rs` | 3 | 服务/PROVIDER 分发：双方各新增 provider 分支（含 DevEco 侧 / 含上游新应用侧） |
| `src-tauri/src/settings.rs` | 3 | 应用注册表/UI：双方各新增应用入口（含 DevEco 侧 / 含上游新应用侧） |
| `src-tauri/src/tray.rs` | 1 | 应用注册表/UI：双方各新增应用入口（含 DevEco 侧 / 含上游新应用侧） |
| `src-tauri/tests/integration/mcp_commands.rs` | 1 | 服务/PROVIDER 分发：双方各新增 provider 分支（含 DevEco 侧 / 含上游新应用侧） |
| `src-tauri/tests/integration/provider_service.rs` | 1 | 测试/其它：双方各新增断言或测试夹具（含 DevEco 侧 / 含上游新应用侧） |
| `src/App.tsx` | 2 | 应用注册表/UI：双方各新增应用入口（含 DevEco 侧 / 含上游新应用侧） |
| `src/components/providers/ProviderList.tsx` | 7 | 应用注册表/UI：双方各新增应用入口（含 DevEco 侧 / 含上游新应用侧） |
| `src/components/sessions/reader/SessionReaderHeader.tsx` | 1 | 测试/其它：双方各新增断言或测试夹具（含 DevEco 侧） |
| `src/components/sessions/utils.ts` | 1 | 测试/其它：双方各新增断言或测试夹具（含 DevEco 侧 / 含上游新应用侧） |
| `src/config/directoryApps.ts` | 1 | 应用注册表/UI：双方各新增应用入口（含 DevEco 侧 / 含上游新应用侧） |
| `src/hooks/useProviderActions.ts` | 1 | 应用注册表/UI：双方各新增应用入口（含 DevEco 侧 / 含上游新应用侧） |
| `src/i18n/locales/de.json` | 2 | i18n 字典冲突：双方各新增应用翻译键（含 DevEco 侧 / 含上游新应用侧） |
| `src/i18n/locales/en.json` | 2 | i18n 字典冲突：双方各新增应用翻译键（含 DevEco 侧 / 含上游新应用侧） |
| `src/i18n/locales/ja.json` | 2 | i18n 字典冲突：双方各新增应用翻译键（含 DevEco 侧 / 含上游新应用侧） |
| `src/i18n/locales/ko.json` | 2 | i18n 字典冲突：双方各新增应用翻译键（含 DevEco 侧 / 含上游新应用侧） |
| `src/i18n/locales/ru.json` | 2 | i18n 字典冲突：双方各新增应用翻译键（含 DevEco 侧 / 含上游新应用侧） |
| `src/i18n/locales/tr.json` | 2 | i18n 字典冲突：双方各新增应用翻译键（含 DevEco 侧 / 含上游新应用侧） |
| `src/i18n/locales/zh-TW.json` | 1 | i18n 字典冲突：双方各新增应用翻译键（含 DevEco 侧 / 含上游新应用侧） |
| `src/i18n/locales/zh.json` | 2 | i18n 字典冲突：双方各新增应用翻译键（含 DevEco 侧 / 含上游新应用侧） |
| `src/lib/query/mutations.ts` | 5 | 应用注册表/UI：双方各新增应用入口（含 DevEco 侧 / 含上游新应用侧） |
| `src/types.ts` | 1 | 测试/其它：双方各新增断言或测试夹具（含 DevEco 侧 / 含上游新应用侧） |
| `tests/components/SessionManagerPage.test.tsx` | 1 | 测试/其它：双方各新增断言或测试夹具（含 DevEco 侧 / 含上游新应用侧） |
| `tests/hooks/useDirectorySettings.test.tsx` | 2 | 测试/其它：双方各新增断言或测试夹具（含 DevEco 侧 / 含上游新应用侧） |

## 分类说明

### A. 双方各新增应用（机械合并，保留双方即可）
- README 4 语言：DevEco 行 + CodeBuddy/Qoder 行，MCP 列表同理
- i18n 8 语言：DevEco 翻译键 + CodeBuddy/ZCode/Qoder 翻译键
- app_config/settings/tray：应用枚举、ORDER/ALL 长度、默认顺序
- database dao/mcp, dao/skills：enabled_deveco + enabled_codebuddy/zcode/qoder 列和 rowid 映射
- provider/live, services/provider, session_manager：各自新增 provider 分支
- UI App.tsx / ProviderList / useProviderActions / mutations：deveco live ids、duplicate/add 逻辑、zcode 等新应用

### B. 需要结构性判断
- `src-tauri/src/services/provider/mod.rs`: 上游拆 readable/unreadable + 我们 DevEco 引用保护；之前二进制合并曾把 match arm 插错位置
- `src-tauri/src/services/provider/live.rs`: 上游 CodeBuddy/ZCode 分支 + 我们 DevEco typed/raw 写入；保持 match arm 完整
- `src-tauri/src/database/dao/skills.rs`: 上游已把 INSTALLED_SKILL_SELECT 抽成常量；需在常量和 params 中同时插入 enabled_deveco，注意 rowid 重编号
- `src-tauri/src/database/dao/mcp.rs`: 上游 mcp_flag_column + 事务；补 DevEco arm，SQL 占位符数量要匹配

### C. 验证顺序（建议）
1. 先 Rust：`cargo check --all-targets` → `clippy -D warnings` → nextest
2. 再前端：`pnpm typecheck` → `format:check` → vitest（含 appSpecs/locale parity）
3. 跑 `app_specs_match_shared_fixture` 和 `pnpm build:app`，确认无白屏

## 风险提示

- 上游 420 提交包含大量深重构；自动 keep-both 会破坏 match arm、SQL 语句和重复常量声明。
- 推荐逐文件 :2 (ours) / :3 (theirs) 对照三个版本，避免整块保留。
- PR #7496 已被上游关闭；即使合并成功也需新建 PR 或由维护者重开。
