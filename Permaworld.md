# Permaworld

## Reglas
- Vanilla 100% (no hay mods que modifiquen comportamiento de las mecánicas y el mundo de minecraft)
- No se permite el grifeo
- Podemos elegir semilla
- Cuando se produzca un evento relevante se debe poner un cartel con la fecha

## Objetivos
- [] Llegar a las farlands
- [] Tener todos los achievements
- [] Tener una sala con todos los bloques/items expuestos
- [] Megaconstrucción de almacenamiento con autosorter
- [] Crear granjas/automatizaciones bonitas
- [] Mob switch
- [] Metro/Renfe para moverse
- [] Overworld hub
- [] Nether hub
- [] End hub
- [] Cuaderno de bitácora
- [] Sala de cartografía
- [] Sala de estatuas gigantes de quienes jugaron
- [] Museo / Zoo
- [] Jardin Botanico
- [] Granja de farmeo de la dragona

## Mods
| Mod | Side | In pack | Link |
| -- | -- | -- | -- |
| Advanced Backups         | server         | no  | https://modrinth.com/mod/advanced-back                    |
| AppleSkin                | client         | yes | https://modrinth.com/mod/appleskin                        |
| BetterF3                 | client         | no  | https://modrinth.com/mod/zoomify                          |
| Cloth Config             | client/server  | yes | https://modrinth.com/mod/Better-F3                        |
| Controlling              | client         | yes | https://modrinth.com/mod/controlling                      |
| Continuinty              | client         | no  | https://modrinth.com/mod/continuity                       |
| Distant Horizons         | client/server  | yes | https://modrinth.com/mod/distanthorizons                  |
| Entity Culling           | client         | no  | https://modrinth.com/mod/emi                              |
| EMT                      | client         | yes | https://modrinth.com/mod/entity-model-features            |
| ETF                      | client         | yes | https://modrinth.com/mod/entitytexturefeatures            |
| EMS                      | client         | yes | https://modrinth.com/mod/entitysoundFeatures              |
| Fabric API               | client/server  | yes | https://modrinth.com/mod/fabric-api                       |
| Ferrite Core             | client/server  | yes | https://modrinth.com/mod/ferrite-core                     |
| Immediately Fast         | client         | yes | https://modrinth.com/mod/immediatelyfast                  |
| Iris                     | client         | yes | https://modrinth.com/mod/iris                             |
| Jade                     | client/server  | yes | https://modrinth.com/mod/jade                             |
| Litematica               | client         | yes | https://modrinth.com/mod/litematica                       |
| Lithium                  | client         | yes | https://modrinth.com/mod/lithium                          |
| Modern fix               | client         | no  | https://modrinth.com/mod/modernfix                        |
| modmenu                  | client         | yes | https://modrinth.com/mod/modmenu                          |
| No Telemetry             | client         | yes | https://www.curseforge.com/minecraft/mc-mods/no-telemetry |
| Punchy                   | client         | no  | |
| Remove Reloading Screen  | client         | yes | https://modrinth.com/mod/rrls                             |
| Replay                   | client         | yes | https://modrinth.com/mod/replaymod                        |
| Resourcify               | client         | yes | https://modrinth.com/mod/resourcify                       |
| SeeU                     | client/server  | yes | https://modrinth.com/mod/seeU                             |
| Sodium                   | client         | yes | https://modrinth.com/mod/sodium                           |
| Sound Physics Remastered | client/server  | yes | https://modrinth.com/mod/sound-physics-remastered         |
| Spark                    | client/server  | yes | https://modrinth.com/mod/spark                            |
| Visuality                | client         | yes | https://modrinth.com/mod/visuality                        |
| Xaero's minimap          | client         | yes | https://modrinth.com/mod/xaeros-minimap                   |
| Xaero's world map        | client         | yes | https://modrinth.com/mod/xaeros-world-map                 |
| Zoomify                  | client         | yes | https://modrinth.com/mod/zoomify                          |


### For debbuging
- Debugify
- Tag tooltips
- Debug Utils
- Chunk Debug



### Condicionales
- Si no quieres jugar con shaders [LambDynamicLights](https://modrinth.com/mod/lambdynamiclights)

### A revisar
| Side | Mod | Link |
| -- | -- | -- |
| client/server | Motion Capture | https://modrinth.com/mod/motion-capture |
| client/server | ServerReplay | https://modrinth.com/mod/server-replay |
| client/server | Chunk Activity Tracker | https://modrinth.com/mod/chunk-activity-tracker | 
| client/server | Voxy | https://modrinth.com/mod/voxy | 
| client/server | Neurina | https://modrinth.com/mod/neruina | 
| client/server | Concurrent Chunk Management Engine| https://modrinth.com/mod/c2me-fabric | 
| Client |  Cosy Critters | https://modrinth.com/mod/noisiumforked
Shulkerbox tooltip

### Outdated
| what-are-they-up-to      | client         | no | https://modrinth.com/mod/what-are-they-up-to               |
| EMI                      | client         | no  | https://modrinth.com/mod/emi                              |
| Emi Enchanting           | client         | no  | https://modrinth.com/mod/emi-enchanting                   |
| Emi Loot                 | client         | no  | https://modrinth.com/mod/emi-loot                         |
| Emi Ores                 | client         | no  | https://modrinth.com/mod/emi-ores                         |
| Emi Professions          | client         | no  | https://modrinth.com/mod/emi-professions-(emip)           |
| Emi Trades               | client         | no  | https://modrinth.com/mod/emitrades                        |
| Polytone                 | client         | no  | https://modrinth.com/mod/polytone                         |

## Servidor
- ✅Usar GraalVM
- ✅Usar Crafty
- ✅Usar Flags Aikar (O alguna optimizada para Java 25) / `java -Xms4G -Xmx8G -XX:+UseZGC -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+PerfDisableSharedMem -Xlog:gc*:logs/gc.log:time,uptime:filecount=5,filesize=1M -jar fabric.jar nogui`
- Utilizar Dual Channel 3200MT/s
- ✅Mover todo a /srv
  - Montar RAID0 (optional)
- Nuevo SSD para el servidor

## ResourcePacks
- clear glass by nikinok
