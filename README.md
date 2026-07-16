# Unitree G1 / G1 EDU 23-DoF Hand Connector

[中文](#中文) · [English](#english)

## 中文

面向宇树 G1 / G1 EDU 23 自由度机型手端接口的社区开源连接件，提供可编辑 STEP 与可打印 STL。

### 兼容性

- 已由项目作者在其 **G1-EDU-23DoF 手端**完成实物装配测试。
- “U1”不是目前能在宇树官方资料中确认的正式产品名；若你的设备使用该称呼，请以实测接口尺寸为准。
- G1 有假手、Dex3-1 及其他末端版本，接口可能随批次或配置变化。打印前务必测量并先做低成本试装。
- 本项目是社区作品，未经宇树科技认可、赞助或认证。Unitree/宇树及产品名称属于其各自权利人。

### 已验证参数（mm）

| 参数 | 数值 |
|---|---:|
| 外径 | 28 |
| 双平面距离 | 25 |
| 槽深 / 数量 / 间距 | 3 / 5 / 5 |
| 槽斜面长度 / 槽底宽度 | 0.9 / 1.2 |
| 总长 | 25 |
| 尖端 / 首槽前直段 / 颈环 / 法兰 | 不生成（长度 0） |

### 文件

- `G1_Connector_Custom.step`：可编辑 CAD 交换文件。
- `G1_Connector_Custom.stl`：可直接导入切片软件的打印网格。

### 安全提示

此连接件不是经认证的承重或安全部件。装配前关闭机器人动力，确认线缆、止退、间隙和材料强度；首次测试应低速、低负载并设置急停。

## English

Community open-source connector for the hand-side interface of Unitree G1 / G1 EDU 23-DoF configurations. Includes an editable STEP model and a printable STL mesh.

### Compatibility

- Physically test-fitted by the project author on their **G1-EDU-23DoF hand-side interface**.
- “U1” could not be verified as an official Unitree product name; treat it as a community/device-specific label and verify dimensions.
- G1 hand/end-effector variants and hardware revisions may use different interfaces. Measure before printing and perform a low-cost fit test first.
- Independent community project; not endorsed, sponsored, or certified by Unitree Robotics.

### Files

- `G1_Connector_Custom.step`: editable CAD exchange model.
- `G1_Connector_Custom.stl`: printable mesh for slicers.

## License

MIT License. See [LICENSE](LICENSE).
