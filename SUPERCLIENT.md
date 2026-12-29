# Super Client (Fabric 1.21.11)

## Build
Mod:            gradlew build                    -> build/libs/su-1.0.0.jar
Server plugin:  gradlew -p server-plugin build   -> server-plugin/build/libs/SuGiver.jar
(Windows: gradlew.bat. macOS/Linux: ./gradlew. Needs Java 21.)

## Install
- Mod jar + Fabric API into your client `mods` folder.
- SuGiver.jar into the server `plugins` folder (Paper), then restart. Only needed for survival/hardcore.
- `op` yourself once in the server console, or grant the `su.give` permission.

## Use
Right Alt opens the menu.

Triggerbot: with a sword in hand, clicks attack when your crosshair is on a player entity in range
and the swing is charged. Charge (90-100%), range and sword-only are in its settings. You can bind
a toggle key in Options > Controls.
