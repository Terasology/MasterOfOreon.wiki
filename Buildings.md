Buildings in MOO are constructed by the Oreons when a `Build` task is assigned to them. Adding new buildings to the module is fairly straightforward, 
- **Make a `StructureTemplate` prefab for your building** : Refer the [Readme](https://github.com/Terasology/StructureTemplates#structure-templates) in the `StructureTemplates` module for the steps to get a structure template prefab file for a building constructed in-game.
- **Modify the prefab** : Move the prefab into MOO's `assets/prefabs` folder and modify the prefab file in the following manner - 
  - Add the `StructureTemplateComponent` with the correct `type` attribute and make the required prefab for the type. If it is an upgraded version of an existing building append the corresponding level number to the name or append a `0` for a new building type.
  - Move the region corresponding to the Chest block to the top of the `regionsToFill` list as the `BuildingResourceSystem` checks the zero'th index for the chest entity for resource addition and removal from a building.
  - Add the `FallingBlocksPlacementAlgorithmComponent` to the prefab if you wish to use the falling blocks animation for the building's construction.  
  Check the [`laboratory`](https://github.com/Terasology/MasterOfOreon/blob/master/assets/prefabs/structureTemplates/laboratory.prefab) prefab for an example.
- **Add the new building to MOO's systems** : This step is necessary when adding a new type of building. 
  - Add it to the `BuildingType` enum. This enum should be named in accordance with the `type` declared in the  previous step(without the level number), as this is used to fetch the building's prefab for construction.
  - Add the building name to the task selection screen.