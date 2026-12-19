# ArmourHud+

Standalone Fabric client mod that draws remaining armor durability as numbers.

## Supported targets
- Minecraft 1.21.1
- Minecraft 1.21.11

Java 21 is required. The GitHub Actions workflow builds one JAR for each target version.

## Build
Push this project to GitHub and open **Actions → Build ArmourHud+**. Download the artifacts named:
- `ArmourHudPlus-1.21.1`
- `ArmourHudPlus-1.21.11`

Install the matching JAR together with Fabric Loader and Fabric API.

## Notes
This source is an independent implementation and does not depend on uku's Armor HUD or another armor HUD mod. The workflow and source have not been run through GitHub Actions in this environment; if a Fabric API callback changed in either target version, the Actions compiler output will identify the required adjustment.
