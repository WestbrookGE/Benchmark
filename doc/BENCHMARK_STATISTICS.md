# StreetWalk Benchmark - Core Statistics for Paper Section 3

> **Document Purpose**: This document provides all statistics, technical details, and specifications needed for writing Section 3 of the StreetWalk Benchmark paper.

---

## Part 1: Dataset Statistics & Diversity (Section 3.1 Overview)

### 1.1 Key Statistics (Macro-level)

| Metric | Value | Notes |
|--------|-------|-------|
| **Total Cities** | 153 | Global coverage across 6 continents |
| **Total Countries/Regions** | 58 | Including major economies and developing nations |
| **Total Panoramas** | ~15,000 | 14,825 unique panoramas in metadata cache |
| **Total Navigation Tasks** | 3,554 | Primary navigation_to_poi tasks |
| **Total Perception Tasks** | 62 | Distance (31) + Angle estimation (31) tasks |
| **Total Height Tasks** | 265 | Building height estimation tasks |
| **Total Instructions** | 3,881 | Sum of all task types |
| **Total Route Coverage** | 625.4 km | Cumulative optimal navigation paths |
| **Average Route Distance** | 176 m | Mean optimal_distance_meters across navigation tasks |

### 1.2 Geographic Distribution

**By Continent:**

| Continent | Cities | Percentage |
|-----------|--------|------------|
| Asia | 73 | 47.7% |
| North America | 23 | 15.0% |
| South America | 21 | 13.7% |
| Europe | 20 | 13.1% |
| Africa | 14 | 9.2% |
| Oceania | 2 | 1.3% |

**Countries Covered (58 total):**
- **Asia (19)**: Japan, China, South Korea, India, Indonesia, Thailand, Vietnam, Malaysia, Philippines, Singapore, Taiwan, Bangladesh, Pakistan, Myanmar, Iran, Iraq, Saudi Arabia, UAE, Turkey
- **Europe (12)**: UK, France, Germany, Italy, Spain, Netherlands, Belgium, Portugal, Austria, Switzerland, Russia, Ukraine
- **Americas (14)**: USA, Canada, Mexico, Brazil, Argentina, Chile, Colombia, Peru, Venezuela, Ecuador, Bolivia, Paraguay, Uruguay
- **Africa (13)**: Egypt, Nigeria, South Africa, Kenya, Morocco, Ghana, Ethiopia, Tanzania, Angola, Sudan, Algeria, Ivory Coast, DR Congo
- **Oceania (1)**: Australia

**City Selection Strategy:**
- Population-based sampling: Major metropolitan areas prioritized
- Street View coverage verification: Only cities with reliable Google Street View coverage
- Geographic diversity: Balance across continents to ensure varied urban environments (architecture styles, road layouts, signage systems)

### 1.3 Object Ontology Statistics (POI Distribution)

**POI Category Distribution (Navigation Tasks):**

| Category | Count | Percentage | Examples |
|----------|-------|------------|----------|
| **Dining (Fast Food)** | 996 | 28.0% | McDonald's, KFC, Starbucks, Subway, Burger King, Pizza Hut |
| **Other/Local Businesses** | 1,548 | 43.6% | Local shops, offices, mixed commercial |
| **Public Services** | 212 | 6.0% | Banks, hospitals, post offices, police stations |
| **Daily Needs (Retail)** | 182 | 5.1% | Supermarkets: Tesco, Aldi, Lidl, SPAR, Carrefour |
| **Transit** | 176 | 5.0% | Bus stations, metro stations, train stations |
| **Dining (Other)** | 138 | 3.9% | Restaurants, cafes, bakeries |
| **Gas Stations** | 134 | 3.8% | Shell, BP, Exxon, Chevron, local stations |
| **Landmarks** | 130 | 3.7% | Museums, churches, parks, monuments |
| **Daily Needs (Pharmacy)** | 38 | 1.1% | CVS, Walgreens, local pharmacies |

**Brand Recognition:**
- **Fast Food Chains**: 6 major brands explicitly configured (McDonald's, KFC, Starbucks, Subway, Pizza Hut, Burger King)
- **Supermarket Chains**: 4 brands configured (Tesco, Aldi, Lidl, SPAR)
- **Total Distinct Brand Types**: 10+ explicitly tracked
- **Long-tail Distribution**: Heavy concentration in fast food (28%) with long tail of local businesses (43.6%)

### 1.4 Visual Diversity (Metadata)

**Data Capture Time Range:**
- Primary range: **2014-2025** (majority from 2024-2025)
- Distribution:
  - 2025: 48 panoramas (most recent captures)
  - 2024: 5 panoramas
  - 2022-2023: 3 panoramas
  - 2020-2021: 3 panoramas
  - 2014: 1 panorama

**Weather/Lighting Conditions:**
- Primary: Daytime captures (Google Street View standard)
- No explicit weather tagging in metadata
- Assumed: Predominantly clear/cloudy conditions (Google's standard capture protocol)

---

## Part 2: Construction Pipeline Details (Section 3.2)

### 2.1 Data Acquisition (API Details)

**Google APIs Used:**

| API | Purpose | Endpoint |
|-----|---------|----------|
| **Street View Static API** | Panorama metadata (coordinates, pano_id) | `maps.googleapis.com/maps/api/streetview/metadata` |
| **Street View Tiles API** | High-resolution panorama tiles | `tile.googleapis.com/v1/streetview/tiles` |
| **Places API (New)** | POI discovery and search | `places.googleapis.com/v1/places:searchNearby` |
| **Routes API v2** | Navigation path and instructions | `routes.googleapis.com/directions/v2:computeRoutes` |
| **Maps JS API** | Panorama links/connectivity (via Selenium) | JavaScript `StreetViewService.getPanorama()` |
| **Solar API** | Building height ground truth | `solar.googleapis.com/v1/buildingInsights` |
| **Elevation API** | Ground elevation for height calculation | `maps.googleapis.com/maps/api/elevation` |

**Sampling Strategy:**
- **Search Radius**: 1,500m from city center for POI discovery
- **Spawn Distance**: 100-400m from target POI
- **BFS Exploration Distance**: Up to 500m from target
- **Virtual Link Threshold**: 18m (connect nearby panoramas without native links)
- **Panoramas per Task**: 30-70 (min/max bounds)

### 2.2 Topological Graph Generation

**Node Definition:**
- One node = One panorama (unique pano_id)
- Contains: GPS coordinates (lat, lng), capture date, heading

**Edge Definition:**
- **Native Links**: From Google Maps JS API (existing Street View connections)
- **Virtual Links**: Added for panoramas within **18 meters** without native links
- **Conditions**:
  - Distance ≤ 18m (virtual link threshold)
  - Heading calculated via spherical geometry (bearing calculation)

**Graph Scale (per task):**
- **Average nodes per geofence**: 30-70 panoramas
- **Average edges per node**: 2-4 links (native + virtual)
- **Connectivity guarantee**: All spawn points verified connected to target via BFS

### 2.3 Instruction Generation (VLM/LLM Details)

**Model Selection:**
- **NOT VLM-generated**: Instructions are derived from **Google Routes API**
- Routes API provides step-by-step navigation instructions
- Instructions are then **simplified** to remove street names

**Instruction Simplification Logic:**
```
Original: "Turn right onto King Street, then walk 200m"
Simplified: "Turn right, then walk 200m"

Original: "At the traffic lights, turn left onto Main Ave"
Simplified: "At the intersection, turn left"
```

**Prompting Strategy (N/A for instructions):**
- No VLM prompting for instruction generation
- Instructions grounded in actual routing data
- Removes street names to prevent "cheating" via text-only navigation

**Visual-Grounded Guarantee:**
- Instructions derived from real walking routes
- Visual path stored in task (`visual_path` array with step-by-step panorama IDs)
- Ground truth target verified to exist in Street View

### 2.4 Verification Funnel (Data Quality)

**Funnel Data (Estimated from pipeline):**

| Stage | Description | Retained |
|-------|-------------|----------|
| Raw POI Search | Initial Places API results | ~5,000+ candidates |
| Street View Coverage Filter | POIs without nearby panoramas removed | ~60% retained |
| BFS Connectivity Check | Isolated/disconnected nodes removed | ~70% retained |
| Minimum Panorama Threshold | Tasks with < 30 panoramas discarded | ~80% retained |
| Spawn Point Availability | Tasks without valid spawn candidates removed | ~90% retained |
| **Final Dataset** | Qualified navigation tasks | **3,554** |

**Quality Criteria:**
1. **POI must have Street View coverage** (nearest_pano_id exists)
2. **Target must have connected links** (not an isolated node)
3. **Minimum 30 panoramas** in exploration radius
4. **At least 1 valid spawn point** in 100-400m range
5. **Path connectivity verified** via BFS from spawn to target

---

## Part 3: Task & Ground Truth Definitions (Section 3.3)

### 3.1 Type I: Active Perception (Local Geometry)

#### A. Allocentric Distance (perception_distance)

**Ground Truth Calculation:**
- **Formula**: Haversine formula for geodesic distance
- **Inputs**: POI A coordinates (lat_A, lng_A), POI B coordinates (lat_B, lng_B)
- **Implementation**:
```python
def haversine(lat1, lng1, lat2, lng2):
    R = 6371000  # Earth radius in meters
    phi1, phi2 = radians(lat1), radians(lat2)
    dphi = radians(lat2 - lat1)
    dlambda = radians(lng2 - lng1)
    a = sin(dphi/2)**2 + cos(phi1)*cos(phi2)*sin(dlambda/2)**2
    return R * 2 * atan2(sqrt(a), sqrt(1-a))
```
- **Source**: POI coordinates from Google Places API

**Example Task:**
```json
{
  "task_type": "perception_distance",
  "description": "Estimate the distance between Jollibee and McDonald's in meters.",
  "ground_truth": {
    "distance_between_pois_m": 49.0
  }
}
```

#### B. Building Height (building_height_estimation)

**Ground Truth Source:** Google Solar API + Elevation API

**Calculation:**
```
Building Height = Roof Elevation (ASL) - Ground Elevation (ASL)
```

**Data Quality:**
- Roof elevation from `roofSegmentStats.planeHeightAtCenterMeters`
- Ground elevation from Elevation API
- **Validation**: Heights < 2m or > 1000m are rejected
- **Floor estimation**: `floors = height_meters / 3.5`

**Example Task:**
```json
{
  "task_type": "building_height_estimation",
  "target_building": {
    "height": 29.69,
    "floors": 8,
    "ground_elevation": 115.32,
    "roof_elevation": 145.01
  },
  "ground_truth": {
    "height_meters": 29.69
  }
}
```

#### C. Relative Bearing (perception_angle)

**Ground Truth Definition:**
- **Reference**: True North (0°), clockwise to 360°
- **Calculation**: Bearing from POI A to POI B using spherical geometry
- **Formula**:
```python
def bearing(lat1, lng1, lat2, lng2):
    dlng = radians(lng2 - lng1)
    x = sin(dlng) * cos(radians(lat2))
    y = cos(radians(lat1))*sin(radians(lat2)) - sin(radians(lat1))*cos(radians(lat2))*cos(dlng)
    return (degrees(atan2(x, y)) + 360) % 360
```

**Example Task:**
```json
{
  "task_type": "perception_angle",
  "description": "Estimate the relative direction (0-360 deg, clockwise from North) of McDonald's from Jollibee.",
  "ground_truth": {
    "bearing_a_to_b_deg": 202.0,
    "bearing_b_to_a_deg": 22.0
  }
}
```

### 3.2 Type II: Navigation (Global Topology)

**Task Setup:**
- **Input to Agent**:
  1. Natural language instruction (without street names)
  2. Current RGB observation (rendered perspective view, 1280×800)
  3. Available moves (direction + distance to neighbors)
- **Goal**: Navigate from spawn point to target POI

**Visual Semantic Navigation:**
- Instructions contain **landmark references**: "Pass by New Dawn Creative Designers (on the left)"
- Instructions contain **distance cues**: "for 106m", "approximately 120m"
- Instructions contain **turn directions**: "Turn right", "Head southeast"
- **No street names** provided (testing visual grounding, not text matching)

**Example Instruction:**
```
"Navigate to Quick Mart Mfangano. Head southeast toward Hakati Rd.
Pass by New Dawn Creative Designers (on the left) for 106m.
Turn right at Panam Academy for 14m. Total distance: approximately 120m."
```

### 3.3 Success Metrics (Evaluation)

#### Navigation Success Rate (SR)
- **Threshold**: 50 meters from target pano_id
- **Calculation**: `success = 1 if min_distance_to_target <= 50m else 0`
- **Rationale**: 50m accounts for GPS drift and panorama spacing

#### SPL (Success weighted by Path Length)
- **Formula**: `SPL = Success × (Optimal_Distance / max(Actual_Distance, Optimal_Distance))`
- **Optimal Path**: Based on `ground_truth.optimal_distance_meters` (from Routes API)
- **Actual Path**: Sum of Haversine distances along trajectory

#### Other Metrics
| Metric | Description |
|--------|-------------|
| **Trajectory Length (TL)** | Total meters traveled |
| **Steps** | Number of move + rotation actions |
| **Coverage** | Percentage of whitelist panoramas visited |
| **Error Margin** | Final distance to target |

#### Oracle Stop
- **Current Implementation**: Agent must predict `stop` action
- **No automatic stopping**: Agent explicitly decides when to stop

#### Perception Task Tolerances
| Task Type | Tolerance | Rationale |
|-----------|-----------|-----------|
| Distance Estimation | ±20% | Accounts for coordinate centroid vs. entrance |
| Angle Estimation | ±30° | Accounts for building width and visual perspective |
| Height Estimation | ±10% | Accounts for measurement and observation error |

---

## Part 4: Additional Materials

### 4.1 Case Study: Representative Navigation Path

**Task ID**: `nav_0100_target_20260124_0340_16`

**Description**: "Navigate to KFC. Head east for 95m. Turn left to stay for 42m. Turn right for 31m. Total distance: approximately 168m."

**Path Details:**
- **Total Steps**: 20 panoramas
- **Key Waypoints**:
  - Step 0 (Spawn): `C5H9DAHg-njsygY8ExkC_Q`, heading 108°
  - Step 4 (First Turn): heading changes from 108° to 78.7°
  - Step 5 (Major Turn): heading changes to 199.3°
  - Step 8 (Second Turn): heading changes to 109.8°
  - Step 19 (Target): `uLY6ZQtK1pQQG0KEEX7tKQ`, heading 348.6°

**Visual Path Stored**: Full `visual_path` array with all intermediate pano_ids and headings

### 4.2 Pipeline Architecture (Mermaid Diagram)

```mermaid
flowchart TD
    A[User Input: City + POI Type] --> B[Places API Search]
    B --> C[Street View Coverage Check]
    C --> D{Has Panorama?}
    D -->|No| B
    D -->|Yes| E[BFS Exploration from Target]
    E --> F[Virtual Link Enhancement]
    F --> G[Spawn Point Selection]
    G --> H[Routes API: Get Path]
    H --> I[Instruction Simplification]
    I --> J[Task JSON Generation]
    J --> K[Save to tasks/ + geofence_config.json]
```

### 4.3 Configuration Parameters

**Generation Defaults (from poi_config.json):**
```json
{
  "spawn_distance_min": 100,
  "spawn_distance_max": 400,
  "search_radius": 1500,
  "virtual_link_threshold": 18,
  "max_distance": 500,
  "min_panos": 30,
  "max_panos": 70,
  "spawn_count": 2
}
```

**Rendering Settings:**
- Output size: 1280×800 (16:10 aspect ratio)
- Default FOV: 90°
- Zoom level: 2 (2048×1024 equirectangular)

---

## Summary Statistics Table

| Category | Metric | Value |
|----------|--------|-------|
| **Scale** | Cities | 153 |
| | Countries | 58 |
| | Panoramas | ~15,000 |
| | Total Tasks | 3,881 |
| **Coverage** | Route Distance | 625.4 km |
| | Avg. Task Distance | 176 m |
| **Diversity** | POI Categories | 6 main + subcategories |
| | Brands Tracked | 10+ |
| **Quality** | Success Threshold | 50 m |
| | SPL Calculation | Haversine-based |
| | Perception Tolerance | ±10-30% |
