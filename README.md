# session-recycle

DeepSeek Harness（DSH）插件：Cao 的会话回收站。让「删除会话」变成可核对的
两阶段操作——先移入回收站并列出将删除的文件清单，7 天后自动清除；
期间可随时还原或立即永久删除（均需确认）。

## 功能

- 工作区会话右键 →「移入回收站…」，确认框列出待删除文件清单（会话日志
  目录、日志文件、每会话投影缓存）供人工核对
- 侧栏「回收站」面板：所有待删除记录、剩余天数、文件清单
- 面板标题显示当前用户（「X 的会话回收站」）：优先读取已登录的 DSH
  账号资料名，其次本机系统用户名，都没有时回退为「我的会话回收站」
- 记录可还原（文件不动）或立即永久删除（需确认，展示清单）
- 超过 7 天的记录每小时自动物理清除
- 还原/删除后左侧工作区列表自动刷新，无需重启
- 回收站内「立即删除」后面板列表即时刷新（1.0.5 修复）

要求 DSH ^0.3.0-rc.1（1.0.4 起；1.0.3 及更早要求 ≥ 0.2.2-rc.5）。
详细说明见 [docs/DETAIL.md](docs/DETAIL.md)，
开发笔记见 [DEVELOPMENT.md](DEVELOPMENT.md)。

## 安装（开发/手动方式）

```sh
# 在 DSH profile 目录（默认 ~/.dsh/profiles/desktop）下
pnpm add github:caorui1005/session-recycle#<commit>

# 本地开发也可以链接工作副本
mkdir -p node_modules/@cao
ln -s /path/to/session-recycle node_modules/@cao/session-recycle
```

并在 profile 的 `package.json` 的 `dsh.profile.bundles` 中加入
`@cao/session-recycle`，重启 DSH 生效。

## License

MIT
