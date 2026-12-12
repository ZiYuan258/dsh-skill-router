# v1.18.3 — 适配 DSH 0.3.0-rc.1：引擎范围放进 0.3 这一栏

[English](#english) | 中文

**运行代码不变。** 这一版只做一件事：让 `dsh.engines.dsh` 的声明跟上 harness 的跨 minor 升级。

## 背景

DSH 从 0.2.2-rc.5 升到 **0.3.0-rc.1**——这是本插件经历的第一个**跨 minor** 升级，不是 rc 补丁。全套 33 个测试里仍然只有一条变色：`test/engine-range.mjs` 的「本机已装的 harness 0.3.0-rc.1 落在范围内」。

旧范围上界是 `<0.3.0-0`，把整个 0.3 线排除在外。这条边界当初是作为「下一个 minor 应被排除」写下的；现在 0.3 就是这个 minor，到期了。

## 先确认功能确实没坏，再动范围

跨 minor 不能只改版本号。0.3.0 的 upgrade-guide 里描述了一批表面变更，我逐条核对了插件**是否触及**：

| 0.3.0 的变更 | 本插件 |
|---|---|
| 客户端插件运行在 React 19（`ReactDOM.render` / `findDOMNode` / `unmountComponentAtNode` / 字符串 ref / `defaultProps` 被移除） | **不触及**——`client.js` 里这些一个都没有 |
| 每个 Slot 组件新增必需标准 prop `useTheme` / `useMediaQuery` / `useMobile` | **不触及**——插件不自建主题源，也不直接调 `window.matchMedia` / `isMobileDevice` |
| `ToolExecutionInput.parent` 从 token 变为 `{ token, environment }` | **不触及**——`host.js` 不读 `exec.parent` |
| `ctx.sessionQuery.inspectSession` 移除 | **不触及** |
| `@deepseek-ai/dsh-session` 不再是插件，改挂 `dsh-session-store` | profile 侧由 DSH 自行组装，插件不碰 |
| `ctx.emit()` 的监听器错误改为聚合抛出 | **不触及**——插件不调 `ctx.emit` |
| `dsh-tool-office` 改名 `dsh-tool-document` | 插件不依赖它 |

功能面另外单独实测（不是只看代码）：

- `dsh-skill-filesystem` 仍认 `bundledSkillDir` / `customSkillDirs` / `includeDefaultRoots`，`FileSystemSkillProvider.list()` 端到端跑通：`total=35`，`{custom:33, bundled:2}`（bundled = `dsh-doc`、`dsh-upgrade-plugin`）。
- `dsh-skill` / `dsh-tool-skill` / `dsh-skill-filesystem` / `dsh-fs-local` / `dsh-tools` 全部 `0.3.0-rc.1`，插件依赖的 `ctx.fs.{resolve,stat,readText,listDir}` 与 `ctx.tools.register` 都还在。
- 运行中的宿主里 `include:skill-router` 是 `enabled: true` / `fiberPhase: "active"`，`skill_search` / `skill_load` / `skill_ref` 实测可用。

## 改了什么

`dsh.engines.dsh` 末尾追加一栏，上界从 0.3 移到 0.4：

```
... || >=0.2.2-0 <0.3.0-0 || >=0.3.0-0 <0.4.0-0
```

用真实 semver（7.8.6，DSH 自带的那份）交叉验证：

| 版本 | 旧范围（默认语义） | 新范围（默认语义） |
|---|---|---|
| `0.2.2-rc.5` | true | true |
| `0.3.0-rc.1` | **false** | **true** |
| `0.3.0` | false | true |
| `0.4.0-0` / `0.4.0` | false | false（上界保住） |

`test/engine-range.mjs` 同步：`published` 加入 `0.3.0-rc.1`（18 个），tuple 覆盖断言由六个扩到七个，`rejected` 的越界样本从 `0.3.*` 改为 `0.4.*`，上界断言由 `0.3` 改为 `0.4`，已知边界注释从 0.2.3+ 改成 0.3.1+。

## 实测

| 检查 | 结果 |
| --- | --- |
| `npm test` | 通过（`引擎范围检查: OK` / `package contract: OK` / `docs parity: OK` / `发版一致性: OK`） |
| `test/engine-range.mjs` | 本机已装的 harness 0.3.0-rc.1 落在范围内 |
| 真实 semver 交叉验证 | 接纳 18 / 18，拒绝 3 / 3 |
| provider 端到端 | `total=35`，`{custom:33, bundled:2}` |

## 没有改什么

`host.js` 行为、`client.js` 行为（只动了版本号常量）、搜索算法、注入层开关——都没动。新增依赖：无。

（DSH 仍不强制这条声明：bundle 加载期读的是**顶层** `engines.dsh`，本插件把范围写在嵌套的 `dsh.engines.dsh` 里，所以它今天唯一的外部读者是插件市场。修的是「声明与事实一致」，不是「通不过门控」。）

---

## English

**No runtime behavior change.** One thing only: keep `dsh.engines.dsh` in step with the harness's first cross-minor upgrade.

## Background

DSH moved from 0.2.2-rc.5 to **0.3.0-rc.1** — the first cross-minor jump this plugin has seen, not an rc patch. Exactly one of the 33 tests turned red: `test/engine-range.mjs`'s "installed harness 0.3.0-rc.1 is inside the range". The old range capped at `<0.3.0-0`, excluding the whole 0.3 line; that boundary was written as "the next minor is excluded", and 0.3 is now that minor.

## Check the behavior first, then the range

A cross-minor upgrade cannot be handled by editing a version string. I went through the 0.3.0 upgrade guides and checked each changed surface against this plugin: React 19 removals, the new required Slot props (`useTheme`, `useMediaQuery`, `useMobile`), `ToolExecutionInput.parent` becoming `{ token, environment }`, the removed `ctx.sessionQuery.inspectSession`, `dsh-session` no longer being a plugin, the aggregated `ctx.emit()` errors, and the `dsh-tool-office` rename. **This plugin touches none of them** — it has no React 19 removed APIs, no private theme source, no `exec.parent`, no `ctx.emit`, and no office tool dependency.

Function was also measured directly rather than inferred from code: `dsh-skill-filesystem` still honors `bundledSkillDir` / `customSkillDirs` / `includeDefaultRoots`, and `FileSystemSkillProvider.list()` runs end to end with `total=35`, `{custom:33, bundled:2}`. In the running host `include:skill-router` is `enabled: true` / `fiberPhase: "active"`, and `skill_search` / `skill_load` / `skill_ref` all work.

## What changed

`dsh.engines.dsh` gains a 0.3 branch and the cap moves from 0.3 to 0.4: `... || >=0.2.2-0 <0.3.0-0 || >=0.3.0-0 <0.4.0-0`. Cross-checked with the real semver (7.8.6, the copy DSH ships): the old range says false for `0.3.0-rc.1`, the new one says true; `0.4.0-0` and `0.4.0` stay rejected. `test/engine-range.mjs` follows: `published` gains `0.3.0-rc.1` (18), the tuple-coverage assertion grows to seven tuples, the `rejected` samples move to `0.4.*`, the cap assertion moves to 0.4, and the known-boundary comment now reads 0.3.1+.

## What did not change

`host.js` behavior, `client.js` behavior (only the version constant), the search algorithm, the injection flag. New dependencies: none.

(DSH still does not enforce this declaration — the bundle-load gate reads a **top-level** `engines.dsh`, while this plugin nests the range under `dsh.engines.dsh`, so the plugin market remains its only external reader. This release fixes declaration accuracy, not a gate.)
