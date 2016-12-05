### ModuleManager
+ Fix Bug
  - Failure to get modules

### AgentInfo
+ Fix Bug
  - getPosition()

### Clustering
+ Add cluster dump method
  - getClusterEntitiesTable()
  - getClusterEntityIDsTable()

### Action
+ Add ActionRefill class
  - Alias of ActionRest (for perspicuity)

### Centralized feature
+ Add CommandPicker (for Center)
  - Select command to platoon
+ Add CommandExecutor (for Platoon)
  - Like ExtAction

### Standard Communication
+ Rename "topdown" to "centralized"
  - (for perspicuity)

### Modules
+ Rename "*Selector" to "*Detector" (for perspicuity)
  - TargetDetector
    + BuildingDetector
    + HumanDetector
    + RoadDetector

### Tactics & Control
+ Integration Tactics and Control
  - Rename to "TacticsAmbulanceTeam"
  - Rename to "TacticsFireBrigade"
  - Rename to "TacticsPoliceForce"
  - Rename to "TacticsAmbulanceCentre"
  - Rename to "TacticsFireStation"
  - Rename to "TacticsPoliceOffice"
    + (for perspicuity)
