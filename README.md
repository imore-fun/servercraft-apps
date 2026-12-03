# ServerCraft 应用市场索引

这个仓库只做一件事：告诉 ServerCraft「市场里有哪些应用」。
清单是**仓库列表**，每个应用在自己的仓库里放 `app.json` 自描述。

## 添加一个应用

1. 应用仓库根目录放 `app.json`（格式见 ServerCraft `docs/MARKETPLACE.md`）
2. 在本仓库 `marketplace.json` 的 `apps` 里加一行：

```json
{ "repo": "owner/your-app" }
```

可选字段：`branch`（默认 `main`）、`path`（默认 `app.json`）。
也可以用**不可变直链**（推荐，避免 CDN 缓存旧清单）：

```json
{ "manifest": "https://cdn.jsdelivr.net/gh/owner/your-app@v1.2.3/app.json" }
```

3. 提交后，在 ServerCraft → 应用市场 → 添加来源，填：

```
https://cdn.jsdelivr.net/gh/imore-fun/servercraft-apps@v1/marketplace.json
```

## 当前应用

| 应用 | 仓库 | 说明 |
|---|---|---|
| 出口网络（relay） | `imore-fun/servercraft-app-relay` | RelayCraft 控制台：部署控制面/节点、用户/用量/审计 |
