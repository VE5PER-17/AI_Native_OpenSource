# OpenCode × UE MCP 快速接入

## 前置条件

UE 编辑器需要同时启用两个插件：
- **Unreal MCP** — 通信协议层
- **AllToolsets** — 实际功能工具集

## 启动

```
UE Editor → (确认 MCP 端口就绪) → opencode
```

MCP 工具在 opencode **启动时静态注册**，不会热加载。UE Live Coding 或插件启停后需重启 opencode 才能同步。

## 验证

```powershell
# 确认 UE MCP 端口已监听
netstat -ano | Select-String "8000.*LISTEN"

# 在 opencode 中查看工具集
list_toolsets   # 应看到 SceneTools、BlueprintTools、ObjectTools 等
```

## 配置

opencode 的 `.mcp.json` 使用 `type: "remote"`（不是 `"http"`）。也可在 UE 中运行 `GenerateClientConfig` 工具自动生成配置。

## 故障排查

| 现象 | 原因 | 解决 |
|---|---|---|
| `无法连接` | UE 编辑器未运行 | 启动 UE |
| 8000 监听但 400 Bad Request | 残留 opencode 进程 | 杀掉残留进程 |
| 只有 3 个元工具 | `AllToolsets` 未启用 | Edit → Plugins 启用 |
| `unreal-mcp_*` 不可用 | opencode 启动时 MCP 未就绪 | 重启 opencode |

## 常用工具速览

| 工具集 | 常用工具 | 用途 |
|---|---|---|
| **BlueprintTools** | `read_graph_dsl` | 蓝图反编译为 S 表达式，路径格式 `BP_X.BP_X:EventGraph` |
| **ObjectTools** | `list_properties` / `get_properties` | 反射式属性浏览，无需 GUI |
| **SceneTools** | `find_actors` / `find_actors_type` | 场景 Actor 查询 |
| **NiagaraToolsets** | `GetSystemSummary` / `GetEmitterTopology` | Niagara 系统分析 |

## Python 沙箱注意

- `find_actors` 传 `actor_type` 会报错，省略之，外层用 `find_actors_type`
- 返回值是 `_StrictDict`，不支持 `.get(key, default)`，用 `try/except` 或 `key in dict` + `dict[key]`
- Mesh 资产路径需要完整对象路径：`/Game/Path/SM_Mesh.SM_Mesh`（`find_assets` 返回的只是包路径）
- 场景超 10k actor 时 JSON 响应可能被截断，按类型分批查询

## 性能分析（PIE 环境）

> 编辑器视口不运行完整渲染管线，性能数据不准，**始终在 PIE 中测**。

1. 用 Python 脚本批量分类 actor、统计 tri
2. `FrameTiming` 判定瓶颈（GPU / RenderThread / GameThread）
3. `StartTrace` → 跑场景 30-60s → `StopTrace` → `Analyse`
4. 需要 GPU pass 级耗时则在 Insights GUI 中打开 `.utrace`

## 已知局限

- 无直接执行控制台命令的 tool，需通过 `SetConsoleVariable` 间接实现
- `get_properties` 遇到不存在的属性直接抛异常（不是返回 null）
- MaterialInstance 的继承属性（如 `BlendMode`）不可读
- `get_referencers` 返回的是包级引用，不是场景实例引用
