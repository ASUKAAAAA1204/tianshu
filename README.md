# 天枢 · 梁平县域数字空域与低空运行

从地图上的一条航线，到可逐步回放的任务报告。天枢在起飞前识别时间窗口重叠和航线冲突，运行中接收只读遥测，把告警、重规划建议和人工确认串成一条任务时间线。

[地图适配](backend/map_adapter.py) · [几何计算](backend/geometry.py) · [遥测接入](backend/telemetry.py) · [回放测试](tests/e2e/telemetry-replay.spec.cjs)

![地图上的航线参考点选择，Sprint M3 存档](artifacts/sprint-m3/maplibre-route-reference-selected-1366x768.png)

*图为 Sprint M3 的航线参考点选择界面。底图与参考点来自演示场景。*

## 在本机体验

在仓库根目录的 PowerShell 中运行：

```powershell
python --version
.\scripts\start.ps1
```

使用 Python 3.10 或更高版本。启动后访问 [本地控制台](http://127.0.0.1:8765)，先检查地图图层，再选择一条航线并查看任务时间线。默认地图样式使用在线服务；底图空白时，先分开检查服务的 `/api/health` 和地图网络连接。

| 场景 | 入口 | 配置差异 |
| --- | --- | --- |
| 本机演示 | [start.ps1](scripts/start.ps1) | 设置 `LP_ENV=demo`、回环地址和本地 SQLite 数据库 |
| 生产启动 | [start-production.ps1](scripts/start-production.ps1) | 使用新的终端，确认 `LP_ENV=production`，从安全配置注入至少 12 位的 `LP_BOOTSTRAP_PASSWORD` |

不要沿用演示终端的环境变量部署生产服务。演示、参考数据和实测数据需分开标注。

## 从输入到回放

```mermaid
flowchart LR
 A[图层与任务] --> B[规则和航线预检]
 B --> C[遥测与事件]
 C --> D[人工确认]
 D --> E[时间线与报告]
```

[只读适配器](integrations/mavlink_adapter.py)把入站消息转换为平台遥测格式。以下检查使用模拟消息，不需要连接飞行器：

```bash
python -m unittest discover -s tests -p test_mavlink_adapter.py
```

任务回放使用 `GET /api/missions/{id}/replay`，报告使用 `GET /api/missions/{id}/report?format=json`。运维脚本见 [备份](scripts/db_backup.py) 和 [恢复](scripts/db_restore.py)。
