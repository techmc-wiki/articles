---
slug: chunk
index: 0
chapter-title: 区块
intro-title: 引言
---

此章内容基于Minecraft 26.3 

众所周知，Minecraft以16×16大小的区域作为管理游戏地图的区块。本章将展开讲解服务端区块生命周期，不同 Minecraft 版本的状态名、票据类型和阈值可能有所变化。

区块的加载过程大致如下：
- 服务端先根据玩家、强制加载、传送门、生成任务等原因维护 ticket——加载票。
- 距离管理器`DistanceManager`把这些加载票转换成每个坐标的加载等级；
- 达到所需等级时创建或复用 `ChunkHolder`，再读取旧数据或运行生成状态；达到可访问和模拟等级后才进入相应游戏逻辑。
- 失去加载票后，区块经过异步保存和卸载，`ChunkHolder`最终移除。

```mermaid
flowchart TD
    A[玩家 / 命令 / 传送门 / 生成任务] --> B[TicketStorage: 按坐标维护 tickets]
    B --> C[DistanceManager: loading 与 simulation 距离图]
    C --> D[ChunkMap: 创建或更新 ChunkHolder]
    D --> E[ChunkGenerationTask: 读盘或按 ChunkStatus 推进]
    E --> F[ProtoChunk / LevelChunk futures]
    F --> G[发送给玩家、区块 tick、实体 tick]
    G --> H[标记 unsaved]
    H --> I[ChunkMap.save: 快照、编码、写 region]
    C --> J[失去 ticket / 等级退化]
    J --> K[等待 saveSync，保存并卸载]
    K --> L[释放 holder、光照状态等运行时资源]
```
每个 `ServerLevel`（也就是一个维度）持有一个 `ServerChunkCache`；每个 `ServerChunkCache` 构造自己的 `ChunkMap`、`DistanceManager`、`TicketStorage` 和光照引擎。即，主世界、下界、末地分别持有一个 `ChunkMap`。


| 对象                    | 主要职责                                                                                          |
| ------------------------- | --------------------------------------------------------------------------------------------------- |
| `ServerChunkCache`      | 服务端取块入口、短期查询缓存、每 tick 驱动距离更新、区块 tick 与保存。                            |
| `ChunkMap`              | 按区块坐标管理 holder；调度读盘、生成、状态晋升、发送、保存和卸载；使用维度自己的 `region` 存储。 |
| `DistanceManager`       | 汇总玩家与其他 ticket 的距离影响，维护加载、模拟、玩家视距和自然刷怪范围。                        |
| `TicketStorage`         | 按区块坐标保存 ticket；按 ticket 类型筛选加载/模拟等级；持久化可保存的 ticket。                   |
| `ChunkHolder`           | 从磁盘加载后的区块的实例化本身，持有各类区块状态 future、等级、广播变化和保存依赖。                 |
| `GenerationChunkHolder` | `ChunkHolder` 的基类；维护每个 `ChunkStatus` 的 future、生成任务和生成引用计数。                  |
| `ChunkAccess`           | `ProtoChunk`、`LevelChunk` 等区块数据的共同抽象。                                                 |
| `ProtoChunk`            | 尚未完成世界生成的区块数据，可按中间状态保存。                                                    |
| `LevelChunk`            | 达到 `ChunkStatus.FULL` 后的运行时区块对象，包含活动区块的 block/fluid tick 容器等。              |
`ChunkMap` 具有成员 `updatingChunkMap`与 `visibleChunkMap`，两者都存放隶属当前`ChunkMap`的各个`ChunkHolder`的映射结构。顾名思义前者是当前各个更新中的`ChunkHolder`的映射。即其值都是同一批 holder。