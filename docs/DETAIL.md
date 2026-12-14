# Cao 的会话回收站（Session Recycle Bin）

删除工作区会话的插件。删除不是立即清除，而是：

1. **移入回收站（待删除）**：在会话上右键 →「移入回收站…」，弹出确认框，
   明确列出该会话清除时将删除的文件清单（会话日志目录、日志文件、
   每会话投影缓存），供人工核对。
2. **7 天后自动清除**：进入回收站的会话每小时被检查一次，超过 7 天自动
   物理删除其文件。
3. **还原**：在「回收站」面板对任意记录点「还原」，会话恢复到工作区列表，
   文件不动。
4. **立即删除**：在回收站记录上点「立即删除」（或右键），弹出确认框并
   再次展示文件清单，确认后不等 7 天直接清除，不可撤销。

![功能预览](preview.svg)

## 界面入口

- 侧栏底部新增「回收站」图标，点击打开回收站面板（列表含剩余天数、
  标题、工作区路径、待删除文件清单）。
- 工作区会话右键菜单新增「移入回收站…」。
- 回收站面板支持列表行右键：还原 / 立即永久删除。
- 操作结果通过输入框上方的提示条反馈；还原、删除后左侧工作区列表
  自动刷新，无需重启。

## 所有者名称（谁的回收站）

面板标题会显示当前用户的名称：「`X 的会话回收站`」。名称由宿主插件通过
`GET /plugins/session-recycle/identity` 解析，优先级为：

1. 已登录的 DSH 账号资料名（`deepseekAccount.getProfile(...).value.name`）；
2. 本机系统用户名（`os.userInfo().username`，首字母大写）；
3. 都没有时回退为界面文案「我的会话回收站」。

身份解析只影响界面文案，任何失败都不会影响删除/还原功能；账号资料请求
最多等待 2.5 秒，避免拖慢面板。

> 注意：插件市场/插件列表里展示的插件*标题*来自包内静态的
> `locale/*.json`（宿主 `readPluginMeta` 直接读取文件），无法按登录用户
> 动态变化；动态名称只作用于插件自己的界面。

## 数据与文件

- 回收站记录：`~/.dsh/storages/session_recycle.json`（按 sessionId 存记录，
  含 markedAt / purgeAfter / manifest）。
- 清除对象（每条记录的 manifest）：
  - 会话日志目录 `~/.dsh/sessions/<工作区slug>/session-<id>/`（含
    `session.v4.jsonl.zstd` 与 `session.lock`）。
  - 每会话投影缓存 `~/.dsh/storages/session_projcache/sessions/<id>.json`。

## 已知边界

- 活跃会话（turn/job/schedule/subagent 进行中）移入回收站会被拒绝（409），
  与内置「归档」行为一致。
- 立即删除/到期清除只删除上面列出的会话文件，不动工作区本身；全文搜索
  索引会在下次会话列表刷新时自动校正。
- 若清除瞬间宿主进程正持有该会话的写锁，个别文件可能删除失败——失败项
  会收集在响应的 `removed.errors` 中并提示；回收站记录本身仍会被移除
  （文件已不存在时清理是幂等的）。
- 会话标题取自投影缓存，读不到时回退为 sessionId 前 8 位。

## 版本与 DSH 兼容

- **1.0.5**：修复回收站内「立即删除」后面板不即时刷新的问题
  （`doPurge` 此前只同步侧边栏列表；现在先记录 remove-mutation，
  再重新拉取回收站面板列表）。
- **1.0.4**：适配 DSH 0.3.x（`engines.dsh = ^0.3.0-rc.1`）。两项必改：
  - 客户端 bundle 的注册 id 必须是**完整包名** `@cao/session-recycle`
    （0.2.3-alpha.2 起宿主按包名给模块表发号；旧写法 `session-recycle`
    会让加载器报 `loaded without registering ... via __ModuleLoader__.load`）。
  - 0.3.x 的 dynamic-client 守卫（`dsh-cordis-client-runner`）只允许访问
    「返回插件 `inject` 里声明过的服务」，且不再暴露 `ctx.inject()` /
    `ctx.resolve()`。因此返回插件的 `inject` 为 `['slots', 'contextMenus']`，
    `sessions` 服务改用 `ctx.get('sessions')` 读取，右键菜单注册改为
    `ctx.effect(() => ctx.contextMenus.register(...))`。
- **1.0.3 及更早**：要求 DSH ≥ 0.2.2-rc.5。

## 安装

要求 DSH ^0.3.0-rc.1（1.0.4 起）。通过插件市场的「自定义插件索引」安装，或手动：

```sh
# 在 DSH profile 目录（默认 ~/.dsh/profiles/desktop）下
pnpm add github:caorui1005/session-recycle#<commit>

# 本地开发也可以链接工作副本
mkdir -p node_modules/@cao
ln -s /path/to/session-recycle node_modules/@cao/session-recycle
```

并在 profile 的 `package.json` 的 `dsh.profile.bundles` 中加入
`@cao/session-recycle`，重启 DSH 生效。
