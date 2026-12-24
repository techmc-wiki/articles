---
slug: chunk
index: 1
chapter-title: 区块
intro-title: 区块状态与加载票、区块加载器
---

所有区块会经历两大类状态：生成、加载，先是从创建出空白的数据到生成出可以访问的内容，之后再赋予加载等级。

## `ChunkStatus`区块状态
这个主要用于正在创建过程中的区块，表示新区块的数据生成到了哪一步。
该版本 `ChunkStatus` 有：


| 顺序 | 状态                   | 大意                                                    |
| ------ | ------------------------ | --------------------------------------------------------- |
| 1    | `EMPTY`                | 尚无区块生成数据；也是读盘/创建空 `ProtoChunk` 的入口。 |
| 2    | `STRUCTURE_STARTS`     | 计算结构起点。                                          |
| 3    | `STRUCTURE_REFERENCES` | 建立结构引用。                                          |
| 4    | `BIOMES`               | 生成生物群系。                                          |
| 5    | `TERRAIN`              | 生成地形与基础方块。                                    |
| 6    | `FEATURES`             | 生成地物、矿石等特征。                                  |
| 7    | `INITIALIZE_LIGHT`     | 初始化光照数据。                                        |
| 8    | `LIGHT`                | 传播/完成光照。                                         |
| 9    | `SPAWN`                | 完成与初始生物生成相关的阶段。                          |
| 10   | `FULL`                 | 运行时完整区块，类型从 `PROTOCHUNK` 转为 `LEVELCHUNK`。 |

拓展：生成依赖由 `ChunkPyramid.GENERATION_PYRAMID` 定义，不是每个阶段只依赖中心区块。例如结构引用和生物群系需要周围半径 8 的结构起点；地形、地物和光照也声明不同的邻区依赖。`ChunkStep` 汇总依赖后，`ChunkGenerationTask` 按层申请周边区块的 futures，等待整层完成后才继续。已有存档的区块使用 `LOADING_PYRAMID`。如果中心及依赖区域的持久状态足以满足目标状态，就复用存档并执行必要的加载步骤；若有任何依赖状态缺失，就转到生成补齐，而不是假定该区块已完整。

## `FullChunkStatus`加载状态

生成完毕的区块，此后便可以进入加载状态，`FullChunkStatus`则负责在完整区块进入加载状态后，区分其不同阶段。

`ChunkLevel.fullStatus(level)` 按 ticket 等级映射：


| ticket level | `FullChunkStatus` | 含义                                                   |
| -------------- | ------------------- | -------------------------------------------------------- |
| `<= 31`      | `ENTITY_TICKING`  | 达到实体 tick 阶段。                                   |
| `32`         | `BLOCK_TICKING`   | 达到方块 tick 阶段。                                   |
| `33`         | `FULL`            | 仅生成完整、可被访问加载 |
| `> 33`       | `INACCESSIBLE`    | 还在外围依赖/生成范围，或已不可访问。                  |

数值越小代表优先级越高、离强 ticket 源越近。没有有效加载 ticket 时使用大于 `ChunkLevel.MAX_LEVEL` 的等级。`MAX_LEVEL` 不是另一个 ticket 等级阈值，它由 `ChunkStatus.FULL` 的累计生成依赖半径计算，用来容纳生成所需的外围区块。