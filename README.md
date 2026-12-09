# SpeedSMP (Paper 1.21.11)

Kill a player: +1 speed level. Die: -1 speed level. Levels run +1 to +5.
You spawn at +1 (no bonus). All values live in `plugins/SpeedSMP/config.yml`.

## Build
Requires Java 21 and Maven.

    mvn clean package

Your plugin will be at `target/SpeedSMP.jar`. Drop it in your server's `plugins/` folder and restart.

No Maven? Push this folder to a GitHub repo and use a free Maven build action, or open it in IntelliJ and run "package".

## Commands
- `/speedlevel get [player]`
- `/speedlevel set <player> <level>` (needs `speedsmp.admin`, ops by default)
- `/speedlevel reset <player>`
- `/speedlevel reload`
