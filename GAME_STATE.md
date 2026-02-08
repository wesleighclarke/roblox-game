## SYSTEM: Rubbish Spawner (RubbishDriftManager)
**Status:** Active
**Location:** ServerScriptService

### Variables & Constants
* `CONFIG.SpawnRadius`: 150 studs (Distance from center)
* `CONFIG.DriftSpeed`: 8 studs/sec
* `Target Folder`: workspace.ActiveRubbish

### Loot Table (Current)
1.  **Driftwood** (50% Chance)
2.  **ScrapMetal** (30% Chance)
3.  **Cloth** (15% Chance)
4.  **OldCrate** (5% Chance)

### Integration Notes
* **Interaction:** Uses `ProximityPrompt` directly inside the part.
* **Physics:** Uses `LinearVelocity`. Do not anchor parts.
* **Required Folder:** `ServerStorage.RubbishItems` must contain the Part models.
