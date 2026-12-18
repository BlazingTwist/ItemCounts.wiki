# Checklist - updating to a new Minecraft version

- verify that the new version introduces breaking changes
- create a new branch from master, named after the Minecraft version
- follow this [changelog](https://github.com/BlazingTwist/ItemCounts/commit/7b51b70ab701cccb6915fe02d14681ed6040a868)
> - update the README.md version
> - mirror changes made to the [example mod](https://github.com/FabricMC/fabric-example-mod) versions in `build.gradle`, `gradle.properties`, `gradle-wrapper.properties`, `fabric.mod.json` and `.github/workflows/build.yml`
> - update mod dependency versions in `build.gradle` (check for respective curse-forge releases)
- make a commit
- test in editor, fix anything that's broken
- build jar, test in a Minecraft
- add used versions to [the wiki](https://github.com/BlazingTwist/ItemCounts/wiki/Tested-Versions)