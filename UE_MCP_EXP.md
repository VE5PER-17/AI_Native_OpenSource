# Unreal Engine MCP 集成指南

## 环境要求

UE 编辑器中必须同时启用以下两个插件：
- **Unreal MCP** — 提供通信协议层
- **AllToolsets** — 提供实际功能工具集

## 启动顺序（重要）

```
UE Editor → (确认 MCP 端口就绪) → opencode
```

MCP 工具在 opencode 启动时静态注册，**不会热加载**。UE 编辑器 Live Coding 或插件启停后不会自动同步，需重启 opencode。

## 常见问题速查

| 症状 | 可能原因 | 解决 |
|---|---|---|
| `Error: 无法连接` | UE 编辑器未运行 | 启动 UE 编辑器 |
| 端口 8000 监听但 `400 Bad Request` | 之前 opencode 进程未完全退出 | 杀掉残留进程 |
| 只有 3 个元工具（`list_toolsets` 等） | `AllToolsets` 插件未启用 | Edit → Plugins 中启用 |
| `unreal-mcp_*` 工具不可用 | opencode 启动时 MCP 不可达 | 重启 opencode |

## 端口验证

```powershell
netstat -ano | Select-String "8000.*LISTEN"
```

### 配置

opencode 使用 `type: "remote"`（非 `type: "http"`）。也可通过 UE 端 `GenerateClientConfig` 工具自动生成配置。

## 实用工具速览

### DSL 反编译（BlueprintTools）

`read_graph_dsl` 可将蓝图逻辑编译为 S 表达式（类 Lisp）。Graph 引用路径格式：

```
BP_<AssetName>.BP_<AssetName>:EventGraph
```

### 属性查询（ObjectTools）

`list_properties` / `get_properties` 可对任意 UObject 实例进行反射式属性浏览，无需 UE 编辑器 GUI。

### Niagara 系统分析（NiagaraToolsets）

- **系统级**: `GetSystemSummary`、`GetUserVariables`
- **发射器级**: `GetEmitterTopology`（输出详细但体积大，复杂系统建议批量处理）

## 已知局限

- BlueprintTools 缺少 `list_graphs` 接口，需通过已知 Graph 名称直接访问
- 组件子属性链式查询（如 `niagara.asset`）需指向实际关卡实例而非 CDO
- MCP 工具会话内静态注册，不响应 UE 端热重载
