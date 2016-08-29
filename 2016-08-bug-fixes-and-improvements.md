### WorldInfo
+ Add WorldModel rollback feature
  - e.g. getEntity(int time, EntityID id)
+ Add methods
  - getFireBuildings()
  - getFireBuildingIDs()
  - getNumberOfBuried()
  - getBuriedHumans()
  - getBlockades()

### AgentInfo
+ Add method
  - getExecutedAction()

### ScenarioInfo
+ Fix method
  - isDebugMode()
+ Add method
  - isDevelopMode()  // refer DevelopData section

### PrecomputeData
+ Add feature of avoidance the violation reference

### Standard Communication
+ Common
  - Allow null value
  - Optimize message size
  - Add duplicate check feature
+ Ambulance
  - Add UNLOAD message
+ TopDown command message
  - Add broadcast feature

### DevelopData
This feature is used to provide a data set that can be changed at Agent run.
Turn ON the DevelopMode to enable this feature.