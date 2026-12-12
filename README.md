# Airdb® -  Robotics

**Airdb 具身智能与机器人**研究如何让机器人理解现场、完成任务，并把可核验的结果交给人。项目以八种机器人形态为例，覆盖地面、空中、水下和航天舱内任务。

一箱番茄从温室送到包装站，需要谁看清标签，谁负责搬运，谁确认收货？沿着这条任务线，可以看懂感知、规划、执行和反馈怎样配合，也能判断什么时候交给人处理。

[第一次阅读](docs/start/overview.md) · [机器人图鉴与硬件选型](docs/start/selection.md) · [温室到包装站的协作演练](docs/practice/greenhouse.md) · [试点验收表](docs/practice/review.md)

## 从硬件出发

| 硬件形态 | 适合先研究的问题 | 示例 |
| --- | --- | --- |
| [机械臂](docs/hardware/arm.md) | 怎样确认拿对了物体、放对了位置 | 果蔬分拣、工位上下料 |
| [无人车](docs/hardware/vehicle.md) | 怎样在站点之间运送物料、完成交接 | 温室转运、园区配送 |
| [人形机器人](docs/hardware/humanoid.md) | 怎样在按人体尺度设计的工位完成多步操作 | 双手整理、工位协作 |
| [机器狗](docs/hardware/quadruped.md) | 怎样在不平整的通道采集可比较的观察记录 | 农场巡查、厂区巡检 |
| [农业巡田无人机](docs/hardware/drone.md) | 怎样从大范围影像中挑出需要近看的一小片田 | 作物长势对比、地块复查 |
| [水下巡检机器人](docs/hardware/rov.md) | 水下画面能否对应到具体设施位置 | 养殖网箱、码头水下观察 |
| [履带式巡检车](docs/hardware/crawler.md) | 低矮空间能否拍到所需的细节 | 设备底部、低矮通道巡查 |
| [舱内自由飞行机器人](docs/hardware/freeflyer.md) | 如何区分物品移动与重复观察 | 舱内盘点、实验影像记录 |

## 从行业出发

- [农业 · 温室巡查与果蔬分拣](docs/domains/agriculture.md)
- [工业 · 产线上下料与设备巡检](docs/domains/industry.md)
- [运输 · 园区配送与站点交接](docs/domains/transport.md)
- [航天 · 地面验证与舱内盘点模拟](docs/domains/space.md)

## 从想法到验证

1. [系统分层与职责](docs/engineering/architecture.md)说明人、Agent、任务服务和设备各自能决定什么。
2. [感知、坐标与时间](docs/engineering/perception.md)解释为什么看见了目标仍可能需要重新观察。
3. [任务契约与状态](docs/engineering/tasks.md)用同一套记录连接不同设备。
4. [仿真与回放](docs/engineering/simulation.md)复现重复消息、延迟与缺失回执。
5. [现场边界与人工接管](docs/engineering/oversight.md)明确哪些问题需要现场负责人判断。

本仓库提供参考设计、场景推演和评审模板。案例使用虚构设备与演练数据，尚未代表 Airdb 已交付相应硬件或完成现场验证。
