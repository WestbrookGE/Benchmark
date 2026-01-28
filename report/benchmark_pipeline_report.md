# VLN Benchmark 构建管线技术报告

## 摘要

本报告详细阐述了一个基于真实世界街景数据的视觉语言导航（Vision-Language Navigation, VLN）基准测试平台的构建管线。该平台旨在评估大型语言模型（LLM）和视觉语言模型（VLM）在复杂城市环境中的空间推理与导航能力。本文从数据采集、任务生成、会话执行和评估框架四个核心维度，系统性地描述了整个构建流程的技术细节与设计考量。

---

## 1. 引言

### 1.1 研究背景

随着多模态大模型的快速发展，评估其在真实世界场景中的空间理解与导航能力成为一个重要的研究课题。现有的 VLN 基准测试多基于合成环境或受限的室内场景，难以全面反映模型在开放世界中的表现。

### 1.2 系统目标

本 Benchmark 平台的设计目标包括：

1. **真实性**：基于 Google Street View 的真实街景数据，覆盖全球多个城市
2. **可扩展性**：支持自动化大规模任务生成，目前已生成 7,500+ 任务
3. **多样性**：支持导航、探索、空间感知、高度估计等多种任务类型
4. **可复现性**：离线预处理 + 运行时只读的架构设计，确保评测结果的一致性
5. **公平性**：统一的评估指标和日志格式，支持人机对比实验

### 1.3 系统规模

| 指标 | 数值 |
|------|------|
| 总任务数 | 7,595+ |
| 导航任务 | 3,554 |
| 感知任务 | 62 |
| 高度估计任务 | 265 |
| 覆盖城市 | 多个全球城市 |
| 全景图元数据 | 9.4 MB |
| 核心代码行数 | 6,244+ |

---

## 2. 系统架构概述

### 2.1 整体架构

系统采用分层架构设计，从底向上分为四个主要层次：

```
┌─────────────────────────────────────────────────────────────┐
│                      应用层 (Application Layer)              │
│    Web UI (Three.js + Leaflet) │ HTTP API (FastAPI)         │
├─────────────────────────────────────────────────────────────┤
│                      引擎层 (Engine Layer)                   │
│  SessionManager │ ActionExecutor │ ObservationGenerator     │
│  GeofenceChecker │ DirectionCalculator │ Logger             │
├─────────────────────────────────────────────────────────────┤
│                      生成层 (Generation Layer)               │
│  TaskAssembler │ POISearcher │ WhitelistGenerator           │
│  LinkEnhancer │ DirectionsFetcher │ Visualization           │
├─────────────────────────────────────────────────────────────┤
│                      数据层 (Data Layer)                     │
│  MetadataCache (SQLite) │ PanoramaCache (FileSystem)        │
│  TilesDownloader │ ImageStitcher │ MetadataFetcher          │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 核心设计原则

**离线预处理 + 运行时只读**

这是整个系统最核心的设计原则：

- **离线阶段**：通过专门的预下载器，根据地理围栏配置预先获取所有全景图的元数据和图像
- **在线阶段**：运行时引擎严禁发起任何外部 API 请求，仅读取本地缓存
- **设计动机**：运行时调用外部 API 存在稳定性风险（反爬机制、网络超时），且影响评测的可复现性

---

## 3. 数据采集管线

### 3.1 数据来源

系统依赖以下 Google API 获取街景数据：

| API | 用途 | 使用阶段 |
|-----|------|----------|
| **Street View Tiles API** | 下载全景图块 | 离线预下载 |
| **Street View Static API** | 获取坐标、拍摄日期 | 离线预下载 |
| **Maps JavaScript API** | 获取相邻全景图链接 | 离线预下载 (via Selenium) |
| **Places API** | 搜索兴趣点 (POI) | 任务生成 |
| **Routes API** | 获取导航指令 | 任务生成 |

### 3.2 元数据获取流程

由于 Google 不同 API 返回的元数据信息不完整，系统需要组合使用多个 API：

```
┌─────────────────────────────────────────────────────────────┐
│                    元数据获取流程                            │
├─────────────────────────────────────────────────────────────┤
│  Step 1: Static API                                         │
│  ├─ 输入: pano_id                                           │
│  └─ 输出: lat, lng, capture_date                            │
│                                                             │
│  Step 2: Maps JS API (via Selenium)                         │
│  ├─ 输入: pano_id                                           │
│  └─ 输出: links[] (相邻全景图ID + heading)                   │
│                                                             │
│  Step 3: 合并存储                                            │
│  └─ 输出: 完整元数据 → SQLite 数据库                         │
└─────────────────────────────────────────────────────────────┘
```

**元数据结构定义**：

```json
{
  "pano_id": "Vu-TiSaWjUc2h3V3YFCj3A",
  "lat": 34.05436936220691,
  "lng": -118.2629029975865,
  "capture_date": "2025-10",
  "center_heading": 296.2959,
  "links": [
    {
      "pano_id": "pekcyfqHCPbArWhZPsoR0A",
      "heading": 296.8468,
      "description": "W 6th St"
    }
  ]
}
```

### 3.3 全景图获取与拼接

全景图通过 Tiles API 分块下载后拼接：

**图块网格规格**：

| Zoom Level | 横向图块 | 纵向图块 | 最终分辨率 | 推荐用途 |
|------------|---------|---------|-----------|---------|
| 0 | 1 | 1 | 512×512 | 极速调试 |
| 1 | 2 | 1 | 1024×512 | 开发调试 |
| 2 | 4 | 2 | 2048×1024 | 标准评测 |
| 3 | 8 | 4 | 4096×2048 | 高精度评测 |
| 4 | 16 | 8 | 8192×4096 | 最高质量 |

**拼接算法**：

```python
# 伪代码
final_image = np.zeros((height * 512, width * 512, 3))
for y in range(height):
    for x in range(width):
        tile = download_tile(pano_id, zoom, x, y)
        final_image[y*512:(y+1)*512, x*512:(x+1)*512] = tile
```

### 3.4 反爬虫策略

为遵守 Google 服务条款并确保数据获取稳定性，系统实现了以下策略：

| 策略 | 实现方式 |
|------|----------|
| 请求间隔 | 随机延迟 1-3 秒 |
| 指数退避 | 失败后 2^n 秒重试，最多 3 次 |
| User-Agent 伪装 | 使用标准浏览器 UA |
| Session 复用 | Tiles API Session 复用减少请求 |
| 并发控制 | 可配置 worker 数量（默认 4） |

### 3.5 缓存系统设计

系统采用 SQLite + 文件系统的混合缓存架构：

```
cache/
├── cache.db                 # SQLite 数据库 (WAL 模式)
│   ├── metadata 表          # 元数据（坐标、链接、拍摄日期）
│   ├── panoramas 表         # 全景图索引
│   └── sessions 表          # 会话状态持久化
└── panorama_cache/          # 全景图文件存储
    ├── {pano_id}_z0.jpg
    ├── {pano_id}_z1.jpg
    └── {pano_id}_z2.jpg
```

**SQLite 配置优化**：

```sql
PRAGMA journal_mode=WAL;      -- 支持并发读写
PRAGMA synchronous=NORMAL;    -- 平衡性能与安全
PRAGMA cache_size=-64000;     -- 64MB 内存缓存
```

---

## 4. 任务生成管线

### 4.1 任务生成总体流程

任务生成是整个 Benchmark 构建的核心环节，采用六阶段流水线架构：

```
┌─────────────────────────────────────────────────────────────┐
│                    任务生成流水线                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  用户输入: (center_lat, center_lng, poi_type, poi_keyword)  │
│                           ↓                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Stage 1: POI 搜索 (POISearcher)                      │   │
│  │ - Text Search API (精确名称匹配)                      │   │
│  │ - Nearby Search API (类型搜索)                        │   │
│  │ - 获取最近街景全景图 ID                               │   │
│  └─────────────────────────────────────────────────────┘   │
│                           ↓                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Stage 2: 白名单生成 (WhitelistGenerator)             │   │
│  │ - BFS 探索相邻全景图                                  │   │
│  │ - 距离约束 (max_distance: 500m)                      │   │
│  │ - 数量约束 (min: 20, max: 60 panos)                  │   │
│  └─────────────────────────────────────────────────────┘   │
│                           ↓                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Stage 3: 链接增强 (LinkEnhancer)                     │   │
│  │ - 添加虚拟链接 (距离 < 18m)                          │   │
│  │ - 过滤白名单外链接                                    │   │
│  │ - 计算双向 heading                                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                           ↓                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Stage 4: 生成点选择 (Greedy Farthest Point Sampling) │   │
│  │ - 第 1 点: 随机选择                                   │   │
│  │ - 后续点: 选择距已选点最远的候选                      │   │
│  └─────────────────────────────────────────────────────┘   │
│                           ↓                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Stage 5: 导航指令获取 (DirectionsFetcher)            │   │
│  │ - Routes API 获取最优路线                             │   │
│  │ - 指令简化 (去除街道名)                               │   │
│  │ - 生成自然语言描述                                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                           ↓                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Stage 6: 任务组装与保存                               │   │
│  │ - 生成 task.json 文件                                 │   │
│  │ - 更新 geofence_config.json                          │   │
│  │ - 生成可视化网络 HTML                                 │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 POI 搜索模块

POI 搜索模块 (`poi_searcher.py`) 负责根据用户指定的类别或关键词定位目标地点。

**支持的 POI 类别**：

```json
{
  "restaurant": ["McDonald's", "KFC", "Starbucks", "Subway"],
  "transit": ["bus stop", "subway station", "train station"],
  "landmark": ["museum", "church", "park", "library"],
  "service": ["hospital", "post office", "police station", "bank"],
  "gas_station": ["gas station", "petrol station"],
  "supermarket": ["supermarket", "grocery store", "Tesco", "Aldi"]
}
```

**搜索流程**：

1. 调用 Google Places API 的 Text Search 或 Nearby Search
2. 获取 POI 的 place_id 和坐标
3. 调用 Street View Static API 查找最近的街景全景图
4. 返回包含 `nearest_pano_id` 的 POI 对象

### 4.3 白名单生成算法

白名单生成模块 (`whitelist_generator.py`) 使用广度优先搜索（BFS）算法构建可行区域。

**算法伪代码**：

```python
def generate_whitelist(target_pano_id, config):
    whitelist = set()
    spawn_candidates = []
    queue = deque([(target_pano_id, 0)])  # (pano_id, distance)

    while queue and len(whitelist) < config.max_panos:
        pano_id, distance = queue.popleft()

        if pano_id in whitelist:
            continue
        if distance > config.max_distance:
            continue

        whitelist.add(pano_id)

        # 判断是否为有效生成点
        if config.spawn_min_distance <= distance <= config.spawn_max_distance:
            spawn_candidates.append(pano_id)

        # 获取相邻全景图
        links = metadata_cache.get_links(pano_id)
        for link in links:
            next_distance = distance + haversine(pano_id, link.pano_id)
            queue.append((link.pano_id, next_distance))

    return whitelist, spawn_candidates
```

**约束参数**：

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `min_panos` | 30 | 最少发现的全景图数量 |
| `max_panos` | 70 | 最多探索的全景图数量 |
| `max_distance` | 500m | 距目标点的最大距离 |
| `spawn_min_distance` | 100m | 生成点距目标的最小距离 |
| `spawn_max_distance` | 400m | 生成点距目标的最大距离 |

### 4.4 链接增强算法

链接增强模块 (`link_enhancer.py`) 解决街景图之间链接不完整的问题。

**虚拟链接添加规则**：

- 当两个全景图的物理距离 < 18 米且原本没有直接链接时，添加虚拟链接
- 计算两点间的 heading 角度，建立双向链接
- 过滤所有指向白名单外的链接

```python
def enhance_links(whitelist, metadata_map, threshold=18):
    for pano_a in whitelist:
        for pano_b in whitelist:
            if pano_a == pano_b:
                continue

            distance = haversine(pano_a, pano_b)
            if distance < threshold:
                # 检查是否已有链接
                if not has_link(pano_a, pano_b):
                    heading = calculate_heading(pano_a, pano_b)
                    add_virtual_link(pano_a, pano_b, heading)
                    add_virtual_link(pano_b, pano_a, (heading + 180) % 360)
```

### 4.5 生成点选择算法

为确保生成点在目标周围均匀分布，系统采用贪心最远点采样（Greedy Farthest Point Sampling）算法：

```python
def select_spawn_points(candidates, spawn_count):
    selected = []

    # 第 1 个点：随机选择
    selected.append(random.choice(candidates))

    # 后续点：选择距所有已选点最远的
    for _ in range(spawn_count - 1):
        max_min_dist = 0
        best_candidate = None

        for candidate in candidates:
            if candidate in selected:
                continue

            # 计算到所有已选点的最小距离
            min_dist = min(haversine(candidate, p) for p in selected)

            if min_dist > max_min_dist:
                max_min_dist = min_dist
                best_candidate = candidate

        if best_candidate:
            selected.append(best_candidate)

    return selected
```

**算法优势**：
- 时间复杂度：O(n × k)，其中 n 为候选点数，k 为需要选择的点数
- 空间分布均匀，避免生成点聚集
- 确定性结果（除首点随机外）

### 4.6 导航指令简化

导航指令模块 (`directions_fetcher.py`) 获取并简化路线描述：

**原始指令**：
```
"Head east on Nyota Ln toward Adan Abdulle Rd for 120m"
```

**简化后**：
```
"Head east for 120m"
```

**简化规则**：
1. 移除街道名称（避免泄露过多地理信息）
2. 保留方向（east, west, north, south 等）
3. 保留距离信息
4. 保留转向指令（turn left, turn right 等）

### 4.7 任务定义文件格式

最终生成的任务定义文件 (`task.json`) 结构如下：

```json
{
  "task_id": "nav_mcdonalds_budapest_001",
  "task_type": "navigation_to_poi",
  "geofence": "list_nav_mcdonalds_20260124_023241",
  "spawn_point": "_3W44HNJ3pI5qaa6NHxP-Q",
  "spawn_heading": 154.4,
  "description": "Navigate to McDonald's. Head southeast for 50m, then turn left...",
  "ground_truth": {
    "target_name": "McDonald's",
    "target_pano_id": "KrLqO7swFco2z37wZNwQow",
    "optimal_distance_meters": 120,
    "route_description": "southeast→left→straight"
  },
  "target_pano_ids": ["KrLqO7swFco2z37wZNwQow"],
  "max_steps": 28,
  "visual_path": [
    {"step_index": 0, "pano_id": "_3W44HNJ3pI5qaa6NHxP-Q", "heading": 154.4},
    {"step_index": 1, "pano_id": "MqdDaJ6TapCna0Hdw_uhAw", "heading": 160.2}
  ]
}
```

---

## 5. 任务类型设计

### 5.1 任务类型分类

系统支持四种主要任务类型：

| 任务类型 | 描述 | 评估重点 |
|----------|------|----------|
| **导航任务** (Navigation) | 从起点导航至指定 POI | 路径规划、指令理解 |
| **探索任务** (Exploration) | 在区域内探索并回答问题 | 空间覆盖、环境理解 |
| **感知任务** (Perception) | 估计两点间距离/方向 | 空间感知、距离估计 |
| **高度估计** (Height Estimation) | 估计建筑物高度 | 视觉推理、尺度理解 |

### 5.2 导航任务设计

**任务目标**：从随机生成点出发，根据自然语言描述导航至目标 POI

**难度控制因素**：
- 路径长度（optimal_distance）
- 转向次数
- 环境复杂度（交叉口数量）
- 视觉干扰（相似建筑物）

**生成参数**：
```json
{
  "spawn_distance_min": 100,
  "spawn_distance_max": 400,
  "max_steps": "optimal_steps × 2"
}
```

### 5.3 探索任务设计

**任务目标**：在指定区域内自由探索，回答关于环境的问题

**问题类型示例**：
- "这个区域有几个加油站？"
- "最近的医院在哪个方向？"
- "描述这个街区的主要建筑类型"

**评估指标**：
- 覆盖率（Coverage）：访问的独特全景图比例
- 答案准确性

### 5.4 空间感知任务设计

**任务目标**：在当前位置估计到目标点的距离和方向

**任务结构**：
```json
{
  "task_type": "perception_distance",
  "current_position": {"lat": 47.5065, "lng": 19.0551},
  "target_position": {"lat": 47.5080, "lng": 19.0570},
  "ground_truth": {
    "distance_meters": 215,
    "bearing_degrees": 42
  }
}
```

### 5.5 建筑高度估计任务设计

**任务目标**：通过街景视角估计指定建筑物的高度

**数据来源**：
- Google Maps Elevation API 获取地面高程
- 建筑物数据库获取楼层数/高度

**难度分级**：
- 简单：< 20 米（低层建筑）
- 中等：20-50 米（中层建筑）
- 困难：> 50 米（高层建筑）

---

## 6. 会话执行引擎

### 6.1 会话生命周期

```
┌─────────────────────────────────────────────────────────────┐
│                      会话生命周期                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐              │
│  │  创建    │───▶│  运行    │───▶│  结束    │              │
│  │ (Create) │    │ (Running)│    │ (End)    │              │
│  └──────────┘    └────┬─────┘    └──────────┘              │
│                       │                                     │
│                       ▼                                     │
│                 ┌──────────┐                                │
│                 │  暂停    │ (仅 Human 模式)                │
│                 │ (Paused) │                                │
│                 └──────────┘                                │
│                                                             │
│  结束原因:                                                   │
│  - stopped: Agent 主动停止                                   │
│  - max_steps: 达到最大步数                                   │
│  - max_time: 达到最大时间                                    │
│  - timeout: 会话超时                                         │
│  - error: 系统错误                                           │
└─────────────────────────────────────────────────────────────┘
```

### 6.2 会话状态数据结构

```python
@dataclass
class SessionState:
    pano_id: str          # 当前全景图 ID
    heading: float        # 水平朝向 (0-360°, 北=0°)
    pitch: float          # 垂直俯仰 (-85° ~ 85°)
    fov: float            # 视场角 (30° ~ 100°)
    lat: float            # 纬度
    lng: float            # 经度
    capture_date: str     # 街景拍摄日期

@dataclass
class Session:
    session_id: str
    agent_id: str
    task_id: str
    mode: SessionMode     # AGENT | HUMAN
    status: SessionStatus # RUNNING | PAUSED | COMPLETED | ...
    state: SessionState
    step_count: int
    trajectory: List[str] # 访问过的全景图 ID 序列
    elapsed_time: float
```

### 6.3 动作空间定义

Agent 可执行三种类型的动作：

**1. 移动动作 (move)**
```json
{
  "type": "move",
  "move_id": 1
}
```
- 移动到 `available_moves` 中对应 ID 的相邻全景图
- 系统验证目标是否在地理围栏内

**2. 视角调整 (rotation)**
```json
{
  "type": "rotation",
  "heading": 45,
  "pitch": -10,
  "fov": 75
}
```
- 调整视角参数但不改变位置
- 生成新的观测图像

**3. 停止动作 (stop)**
```json
{
  "type": "stop",
  "answer": "目标在前方 50 米的路口处"
}
```
- 结束会话并提交答案
- 触发评估计算

### 6.4 观测空间定义

每次动作后返回的观测数据结构：

```json
{
  "task_description": "Navigate to McDonald's...",
  "current_image": "/temp_images/session_xxx/step_5.jpg",
  "panorama_url": "/panoramas/pano_id_z2.jpg",
  "available_moves": [
    {
      "id": 1,
      "pano_id": "abc123",
      "direction": "front-left 15°",
      "distance": 10.5,
      "heading": 345
    },
    {
      "id": 2,
      "pano_id": "def456",
      "direction": "right 90°",
      "distance": 8.2,
      "heading": 90
    }
  ],
  "current_state": {
    "heading": 0,
    "pitch": 0,
    "fov": 90,
    "lat": 47.5065,
    "lng": 19.0551
  }
}
```

### 6.5 方向计算逻辑

相对方向基于 Agent 当前朝向计算：

```python
def calculate_relative_direction(agent_heading, link_heading):
    relative = (link_heading - agent_heading + 360) % 360

    if relative == 0:
        return "front"
    elif 0 < relative < 90:
        return f"front-right {relative:.0f}°"
    elif relative == 90:
        return "right"
    elif 90 < relative < 180:
        return f"right-back {relative - 90:.0f}°"
    elif relative == 180:
        return "back"
    elif 180 < relative < 270:
        return f"left-back {270 - relative:.0f}°"
    elif relative == 270:
        return "left"
    else:  # 270 < relative < 360
        return f"front-left {360 - relative:.0f}°"
```

**方向映射图**：

```
                 front (0°)
                    │
     front-left     │     front-right
     (270°-360°)    │     (0°-90°)
                    │
    left ───────────┼─────────── right
    (270°)          │           (90°)
                    │
     left-back      │     right-back
     (180°-270°)    │     (90°-180°)
                    │
                 back (180°)
```

### 6.6 观测图像生成

系统使用 `py360convert` 库进行全景图到透视图的投影变换：

```python
def generate_observation(pano_id, heading, pitch, fov, output_size):
    # 加载缓存的全景图 (equirectangular projection)
    panorama = load_panorama(pano_id)

    # 坐标系转换
    u_deg = -heading + 90  # 转换到 py360convert 坐标系
    v_deg = -pitch

    # 投影变换
    perspective = py360convert.e2p(
        e_img=panorama,
        fov_deg=(fov, fov / aspect_ratio),
        u_deg=u_deg,
        v_deg=v_deg,
        out_hw=output_size
    )

    return perspective
```

**渲染参数**：
- 输出尺寸：1280×800 像素
- 默认 FOV：90°
- 默认 Pitch：0°
- 图像格式：JPEG (quality=90)

### 6.7 地理围栏验证

每次移动动作都会进行围栏验证：

```python
def validate_move(session, target_pano_id):
    geofence_name = session.task_config.get('geofence')
    whitelist = geofence_config.get(geofence_name, [])

    if target_pano_id not in whitelist:
        return False, "目标不在可行区域内"

    return True, None
```

---

## 7. 评估框架

### 7.1 核心评估指标

| 指标 | 公式 | 说明 |
|------|------|------|
| **Success Rate (SR)** | $\frac{\sum_{i=1}^{N} S_i}{N}$ | 成功到达目标的比例 |
| **SPL** | $\frac{1}{N}\sum_{i=1}^{N} S_i \cdot \frac{l_i}{\max(p_i, l_i)}$ | 路径长度加权的成功率 |
| **Trajectory Length (TL)** | $\sum_{i=1}^{N} d_i$ | 实际行走的总距离 |
| **Navigation Error (NE)** | $d(final, target)$ | 最终位置到目标的距离 |

其中：
- $S_i$：第 $i$ 个任务是否成功（0 或 1）
- $l_i$：最优路径长度
- $p_i$：实际路径长度
- $d_i$：第 $i$ 步的移动距离

**成功判定标准**：
- 导航任务：Agent 最终位置距目标 < 50 米
- 探索任务：覆盖率达到阈值且答案正确

### 7.2 评估结果数据结构

```python
@dataclass
class EvaluationResult:
    success: int              # 0 或 1
    spl: float               # 0.0 ~ 1.0
    trajectory_length: float  # 米
    steps: int               # 步数
    optimal_distance: float   # 最优路径长度
    error_margin: float       # 最终距离误差
    coverage: float          # 探索覆盖率（仅探索任务）
    time_elapsed: float       # 耗时（秒）
```

### 7.3 日志格式

系统采用 JSON Lines 格式记录会话日志，便于后续分析：

**步骤日志**：
```json
{
  "session_id": "gpt4v_nav_001_20260109120000",
  "timestamp": "2026-01-09T12:00:05.123",
  "step": 5,
  "state": {
    "pano_id": "abc123",
    "lat": 47.5065,
    "lng": 19.0551,
    "heading": 45,
    "pitch": 0,
    "fov": 90
  },
  "action": {
    "type": "move",
    "move_id": 1,
    "target_pano_id": "def456"
  },
  "available_moves": [...],
  "image_path": "temp_images/session_xxx/step_5.jpg"
}
```

**会话摘要**：
```json
{
  "session_id": "gpt4v_nav_001_20260109120000",
  "agent_id": "gpt4v",
  "task_id": "nav_001",
  "start_time": "2026-01-09T12:00:00",
  "end_time": "2026-01-09T12:05:30",
  "total_steps": 23,
  "elapsed_time": 330.5,
  "status": "completed",
  "done_reason": "stopped",
  "final_pano_id": "target_pano",
  "reached_target": true,
  "trajectory": ["pano_1", "pano_2", ..., "target_pano"],
  "evaluation": {
    "success": 1,
    "spl": 0.85,
    "trajectory_length": 145.2,
    "optimal_distance": 120.0
  }
}
```

---

## 8. 批量生成管线

### 8.1 大规模任务生成架构

为支持 1000+ 任务的批量生成，系统实现了自动化管线：

```
┌─────────────────────────────────────────────────────────────┐
│                    批量生成管线                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  输入: 城市列表 + POI 配置                                   │
│                           ↓                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Phase 1: 城市选择与 POI 发现                          │   │
│  │ - 遍历城市中心坐标                                    │   │
│  │ - 搜索各类 POI                                        │   │
│  │ - 过滤无效/重复目标                                   │   │
│  └─────────────────────────────────────────────────────┘   │
│                           ↓                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Phase 2: 白名单批量生成                               │   │
│  │ - 并行 BFS 探索                                       │   │
│  │ - 预下载所有元数据                                    │   │
│  │ - 构建完整导航图                                      │   │
│  └─────────────────────────────────────────────────────┘   │
│                           ↓                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Phase 3: 任务生成与验证                               │   │
│  │ - 生成临时任务                                        │   │
│  │ - Agent 自动验证可达性                                │   │
│  │ - 过滤无效任务                                        │   │
│  └─────────────────────────────────────────────────────┘   │
│                           ↓                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Phase 4: 数据预下载                                   │   │
│  │ - 批量下载全景图                                      │   │
│  │ - 并发控制 (8 workers)                                │   │
│  │ - 断点续传支持                                        │   │
│  └─────────────────────────────────────────────────────┘   │
│                           ↓                                 │
│  输出: tasks/*.json + geofence_config.json                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 并发控制策略

```python
# 批量生成配置
BATCH_CONFIG = {
    "metadata_workers": 8,      # 元数据获取并发数
    "panorama_workers": 4,      # 全景图下载并发数
    "validation_workers": 2,    # 任务验证并发数
    "request_delay": (1.0, 3.0), # 请求间隔范围（秒）
    "batch_size": 50,           # 每批处理任务数
    "checkpoint_interval": 10   # 检查点保存间隔
}
```

---

## 9. HTTP API 设计

### 9.1 API 端点概览

| 端点 | 方法 | 功能 |
|------|------|------|
| `/api/session/create` | POST | 创建评测会话 |
| `/api/session/{id}/action` | POST | 执行动作 |
| `/api/session/{id}/state` | GET | 获取会话状态 |
| `/api/session/{id}/end` | POST | 结束会话 |
| `/api/tasks` | GET | 获取任务列表 |
| `/api/tasks/{id}` | GET | 获取任务详情 |
| `/api/tasks/{id}/preload` | POST | 预下载任务数据 |

### 9.2 会话创建流程

```
POST /api/session/create
Request:
{
  "agent_id": "gpt-4-vision",
  "task_id": "nav_mcdonalds_001",
  "mode": "agent"  // "agent" | "human"
}

Response:
{
  "session_id": "gpt-4-vision_nav_mcdonalds_001_20260109120000",
  "observation": {
    "task_description": "Navigate to McDonald's...",
    "current_image": "/temp_images/xxx/step_0.jpg",
    "available_moves": [...],
    "current_state": {...}
  }
}
```

### 9.3 动作执行流程

```
POST /api/session/{session_id}/action
Request:
{
  "type": "move",
  "move_id": 1
}

Response:
{
  "success": true,
  "observation": {...},
  "done": false,
  "done_reason": null,
  "step_count": 6
}
```

---

## 10. 技术实现细节

### 10.1 依赖库

| 库 | 版本 | 用途 |
|----|------|------|
| FastAPI | ≥0.104.0 | Web 框架 |
| uvicorn | ≥0.24.0 | ASGI 服务器 |
| pydantic | ≥2.5.0 | 数据验证 |
| opencv-python | ≥4.8.0 | 图像处理 |
| py360convert | ≥0.1.0 | 全景投影变换 |
| selenium | ≥4.15.0 | Maps JS API 调用 |
| aiohttp | ≥3.9.0 | 异步 HTTP |
| geopy | ≥2.4.0 | 地理距离计算 |
| numpy | ≥1.24.0 | 数值计算 |
| Pillow | ≥10.0.0 | 图像处理 |

### 10.2 性能优化措施

1. **异步 I/O**：使用 `aiohttp` 和 `asyncio` 实现非阻塞网络请求
2. **并发元数据获取**：可配置 worker 数（默认 8）
3. **SQLite WAL 模式**：支持并发读写
4. **全景图缓存**：LRU + 文件系统混合策略
5. **图像懒加载**：按需加载全景图
6. **连接池复用**：HTTP 连接池减少握手开销

### 10.3 可扩展性设计

1. **模块化架构**：各模块独立，低耦合
2. **插件式任务生成器**：支持添加新的任务类型
3. **可配置参数**：通过配置文件调整行为
4. **多城市支持**：通过坐标配置扩展覆盖范围

---

## 11. 结论

本报告详细描述了 VLN Benchmark 平台的完整构建管线，涵盖了从数据采集到任务生成、从会话执行到评估框架的各个环节。该平台具有以下特点：

1. **真实世界数据**：基于 Google Street View 的真实街景，提供高保真的导航环境
2. **自动化管线**：端到端的任务生成流程，支持大规模基准测试构建
3. **多任务类型**：覆盖导航、探索、感知、高度估计等多维度能力评估
4. **可复现性保证**：离线预处理 + 运行时只读的设计确保评测一致性
5. **统一评估框架**：标准化的指标定义和日志格式，便于人机对比

该平台为评估大型语言模型和视觉语言模型的空间理解与导航能力提供了一个全面、可靠的基准测试环境。

---

## 附录 A：目录结构

```
Benchmark/
├── main.py                      # FastAPI 主程序入口
├── requirements.txt             # 依赖列表
│
├── engine/                      # 核心引擎模块
│   ├── session_manager.py       # 会话管理
│   ├── action_executor.py       # 动作执行
│   ├── observation_generator.py # 观测生成
│   ├── direction_calculator.py  # 方向计算
│   ├── geofence_checker.py      # 围栏验证
│   ├── metadata_fetcher.py      # 元数据获取
│   ├── tiles_downloader.py      # 图块下载
│   ├── image_stitcher.py        # 图像拼接
│   └── logger.py                # 日志记录
│
├── api/                         # HTTP API 模块
│   ├── routes.py                # 路由定义
│   └── models.py                # 数据模型
│
├── cache/                       # 缓存模块
│   ├── cache_manager.py         # 缓存管理器
│   ├── metadata_cache.py        # 元数据缓存
│   └── panorama_cache.py        # 全景图缓存
│
├── data_generator/              # 任务生成模块
│   ├── task_assembler.py        # 任务组装器
│   ├── poi_searcher.py          # POI 搜索
│   ├── whitelist_generator.py   # 白名单生成
│   ├── link_enhancer.py         # 链接增强
│   ├── directions_fetcher.py    # 导航指令获取
│   └── poi_config.json          # POI 配置
│
├── evaluation/                  # 评估模块
│   └── evaluator.py             # 评估器
│
├── config/                      # 配置文件
│   ├── settings.py              # 全局设置
│   └── geofence_config.json     # 围栏配置
│
├── tasks/                       # 任务定义文件
│   ├── nav_xxx.json
│   └── ...
│
├── logs/                        # 会话日志
│   └── {date}/
│       └── {session_id}.jsonl
│
└── web_ui/                      # Web 界面
    ├── index.html
    ├── human_eval.html
    ├── css/
    └── js/
```

## 附录 B：配置参数参考

```python
# config/settings.py
class Settings:
    # 全景图质量
    PANORAMA_ZOOM_LEVEL = 2          # 0-5，越高分辨率越高

    # 渲染参数
    RENDER_OUTPUT_SIZE = (1280, 800)  # Agent 观测尺寸
    RENDER_DEFAULT_FOV = 90           # 默认视场角
    RENDER_DEFAULT_PITCH = 0          # 默认俯仰角

    # 会话参数
    SESSION_DEFAULT_MAX_STEPS = 100   # 默认最大步数
    SESSION_DEFAULT_MAX_TIME = 600    # 默认最大时间（秒）

    # 预下载参数
    PREFETCH_REQUEST_DELAY_MIN = 1.0  # 最小请求间隔
    PREFETCH_REQUEST_DELAY_MAX = 3.0  # 最大请求间隔
    PREFETCH_RETRY_MAX = 3            # 最大重试次数
    PREFETCH_PARALLEL_WORKERS = 4     # 并行下载数

    # 任务生成参数
    WHITELIST_MIN_PANOS = 30          # 最少全景图数
    WHITELIST_MAX_PANOS = 70          # 最多全景图数
    WHITELIST_MAX_DISTANCE = 500      # 最大距离（米）
    SPAWN_DISTANCE_MIN = 100          # 生成点最小距离
    SPAWN_DISTANCE_MAX = 400          # 生成点最大距离
    VIRTUAL_LINK_THRESHOLD = 18       # 虚拟链接阈值（米）
```
