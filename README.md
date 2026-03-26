Minecraft Terrain Generator - Complete Game Documentation
---
## Overview

This is a procedural Minecraft-style terrain generator built in Roblox. 
The system generates infinite, explorable terrain with biomes, 
ore deposits, and dynamic chunk loading/unloading based on player positions.

---

## Architecture Overview

The game follows a **Service-Based Architecture** with the following hierarchy:

    game/
    ├── ServerScriptService/
    │   ├── TerrainGeneratorMain (Script) - Main entry point
    │   └── Services/
    │       ├── TerrainGenerationService (ModuleScript) - Core terrain logic
    │       ├── ChunkStreamingService (ModuleScript) - Dynamic chunk loading
    │       └── TerrainGenerationService/
    │           └── TerrainWorker (Script) - Parallel chunk generation
    │
    ├── ReplicatedStorage/
    │   └── Shared/
    │       ├── Types (ModuleScript) - Type definitions
    │       └── Constants (ModuleScript) - Configuration values
    │
    ├── ServerStorage/
    │   └── Parts/ - Block templates (Grass, Stone, Diamond, etc.)
    │
    └── Workspace/
        └── Components/
            └── TerrainComponent (ModuleScript) - Block interaction logic

---

## Core Systems

### 1. TerrainGeneratorMain (Main Entry Point)

**Location:** game.ServerScriptService.TerrainGeneratorMain

**Purpose:** Bootstrap script that initializes the entire terrain system.

**Responsibilities:**
- Creates RemoteEvent objects for client-server communication
- Initializes the TerrainGenerationService
- Sets up player join/leave handlers
- Spawns players at the correct position

**Key Functions:**
- setupRemotes() - Creates Remotes folder with TerrainConfig and TerrainInteract
- initializeServices() - Initializes TerrainGenerationService and starts generation
- setupPlayerHandlers() - Sets up PlayerAdded and PlayerRemoving handlers

---

### 2. TerrainGenerationService (Core Generation Logic)

**Location:** game.ServerScriptService.Services.TerrainGenerationService

**Purpose:** Manages overall terrain generation, worker initialization, and chunk requests.

**Public API:**
- Init() -> boolean - Initializes service, creates workers, sets up map folder
- StartGeneration() -> void - Starts the chunk streaming process
- GetConfig() -> TerrainConfig - Returns current terrain configuration
- GenerateChunkOnDemand(chunkX, chunkY, chunkZ) -> void - Requests chunk generation

**Configuration:**
- ChunkSize = 4 (blocks per chunk dimension)
- BlockSize = 3 (studs per block)
- RenderDistance = 8 (chunks loaded around player)
- Seed = Random (world seed)
- MaxLoadedChunks = 1000 (memory limit)
- ChunkPoolSize = 100 (pre-allocated chunks)

---

### 3. ChunkStreamingService (Dynamic Loading)

**Location:** game.ServerScriptService.Services.ChunkStreamingService

**Purpose:** Manages dynamic chunk loading/unloading based on player positions.

**Public API:**
- Init(terrainConfig, parts, map) -> boolean - Initializes with config and folders
- StartStreaming() -> void - Starts heartbeat-based streaming loop
- GetChunk(chunkPos) -> ChunkData? - Returns chunk data if loaded
- UnloadChunk(chunkPos) -> void - Unloads chunk and returns to pool

**Streaming Logic:**
1. Player spawned at SPAWN_POSITION (0, 10, 0)
2. Initial chunks within range 2 loaded immediately
3. Position updates every 0.5 seconds
4. Chunks unload after 30 seconds of no access

---

### 4. TerrainWorker (Parallel Generation)

**Location:** game.ServerScriptService.Services.TerrainGenerationService.TerrainWorker

**Purpose:** Runs inside Actor instances for parallel chunk generation.

**Generation Algorithm:**
For each block position in chunk:
    1. Calculate surface height using multi-octave noise
    2. Determine biome (Grassland vs Desert)
    3. For each Y level:
       - Surface: Grass or Sand (based on biome)
       - Near surface: Dirt or Sand
       - Deep: Stone with ore generation
       - Very deep: Bedrock

**Ore Generation Depths:**
- Diamond: 12+ blocks deep, 0.38 noise threshold
- Lava: 11+ blocks deep, 0.40 noise threshold
- Obsidian: 10+ blocks deep, 0.28-0.38 noise threshold
- Iron: 6+ blocks deep, 0.32 noise threshold
- Coal: 4+ blocks deep, 0.28 noise threshold

---

### 5. Types Module (Type Definitions)

**Location:** game.ReplicatedStorage.Shared.Types

**Type Definitions:**
- BlockType - Union of block names (GrassBlock, Dirt, Sand, Stone, etc.)
- BlockData - {Position, BlockType, SpawnGrassCross}
- ChunkData - {X, Y, Z, Blocks, LastAccessed, IsLoaded}
- TerrainConfig - Configuration table for generation
- BiomeType - "Grassland" | "Desert"
- ChunkPosition - {X, Y, Z}
- PlayerChunkData - {Player, LastChunkPosition, LoadedChunks}

---

### 6. Constants Module (Configuration)

**Location:** game.ReplicatedStorage.Shared.Constants

**Block Types:**
- GRASS = "GrassBlock"
- DIRT = "Dirt"
- SAND = "Sand"
- STONE = "Stone"
- COAL = "Coalore"
- IRON = "Ironore"
- DIAMOND = "Diamond"
- OBSIDIAN = "Obsidian"
- LAVA = "Lava"
- BEDROCK = "Bedrock"

**Terrain Parameters:**
- CHUNK_SIZE = 4
- BLOCK_SIZE = 3
- RENDER_DISTANCE = 8
- MAX_LOADED_CHUNKS = 1000
- CHUNK_POOL_SIZE = 100

**Noise Scales:**
- HEIGHT_NOISE_SCALE = 0.012
- HEIGHT_NOISE_OCTAVE2_SCALE = 0.030
- BIOME_NOISE_SCALE = 0.008
- GRASS_DECAL_NOISE_SCALE = 0.35

**Performance:**
- WORKER_COUNT = 8
- CHUNK_UNLOAD_DELAY = 30
- PLAYER_UPDATE_INTERVAL = 0.5

---

### 7. TerrainComponent (Block Interaction)

**Location:** game.Workspace.Components.TerrainComponent

**Purpose:** Provides interaction functionality for individual terrain blocks.

**Public Methods:**
- new(instance) -> TerrainComponent - Constructor
- Start() -> void - Initializes the component
- Destroy() -> void - Cleans up resources
- GetBlockType() -> BlockType? - Returns the block type
- SetBlockType(blockType) -> void - Changes block appearance
- IsInteractable() -> boolean - Checks if block can be interacted with

---

## Block Templates

**Location:** game.ServerStorage.Parts

| Block | Description | Special Features |
|-------|-------------|------------------|
| GrassBlock | Surface grass block | Has grass cross decoration |
| Grass | Grass cross model | Decorative plant |
| Dirt | Sub-surface block | Common underground |
| Sand | Desert biome surface | Found in desert biomes |
| Stone | Deep underground | Base underground block |
| Coalore | Coal ore deposit | Found at depth 4+ |
| Ironore | Iron ore deposit | Found at depth 6+ |
| Diamond | Diamond ore deposit | Found at depth 12+ |
| Obsidian | Rare volcanic rock | Found near lava |
| Lava | Dangerous liquid | Emits light (PointLight) |
| Bedrock | Unbreakable bottom | World floor |
| Cobblestone | Construction material | Alternative stone |

---

## Communication Flow

Server -> Client:
- TerrainConfig RemoteEvent (sends config on join)

Client -> Server:
- TerrainInteract RemoteEvent (player clicks block)

---

## Performance Optimizations

1. Actor-Based Parallelism: 8 workers generate chunks simultaneously
2. Chunk Pooling: Pre-allocated folders reduce garbage collection
3. Distance-Based Loading: Only chunks near players are loaded
4. Lazy Unloading: Chunks stay loaded for 30 seconds after leaving
5. Limited Y-Range: Only 5 Y levels checked per player update
6. Update Throttling: Position checks every 0.5 seconds

---

## Biome System

**Grassland Biome:**
- Noise value <= 0.32
- Surface: GrassBlock with grass crosses
- Sub-surface: Dirt (3 layers)

**Desert Biome:**
- Noise value > 0.32
- Surface: Sand
- Sub-surface: Sand (3 layers)

---

## Terrain Height Formula

    surfaceY = floor((noise1 + noise2 * 0.4) * 28)
    
    Where:
    - noise1 = Perlin noise at scale 0.012
    - noise2 = Perlin noise at scale 0.030 (octave 2)

---

## File Summary

| File | Lines | Purpose |
|------|-------|---------|
| TerrainGeneratorMain | 89 | Entry point and initialization |
| TerrainGenerationService | 157 | Core generation coordination |
| ChunkStreamingService | 371 | Dynamic chunk management |
| TerrainWorker | 162 | Parallel chunk generation |
| Types | 45 | Type definitions |
| Constants | 67 | Configuration values |
| TerrainComponent | 117 | Block interaction |

Total: ~1008 lines of code

---

## Quick Reference

- Spawn Position: (0, 10, 0)
- Default Seed: Random per server start
- World Origin: Chunk (0, 0, 0)
- Max Render Distance: 8 chunks (24 blocks)
- Max World Height: ~56 blocks from lowest point

---

*Documentation for Minecraft Terrain Generator v1.0*

