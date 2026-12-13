# UntitledChaseGame

UntitledChaseGame is a multiplayer chase minigame plugin. Players begin as Chasers or Runners in a configured play area. Chasers tag Runners by hitting them; a tagged Runner becomes a Chaser. Chasers win when no Runners remain, while Runners win if at least one survives until the match timer expires.

## Contents

- [Requirements and installation](#requirements-and-installation)
- [Initial setup](#initial-setup)
- [Game flow](#game-flow)
- [Maps and map voting](#maps-and-map-voting)
- [Roles and gameplay rules](#roles-and-gameplay-rules)
- [Commands and permissions](#commands-and-permissions)
- [Configuration](#configuration)
- [Statistics](#statistics)
- [Disconnects, late joins, and safety](#disconnects-late-joins-and-safety)
- [Resetting setup data](#resetting-setup-data)
- [Operational notes](#operational-notes)

## Requirements and installation

- Minecraft server plugin for Bukkit-compatible servers; the project compiles against Spigot API 1.20.1.
- Java 11 source/target compatibility.
- Plugin metadata identifies the plugin as `UntitledChaseGame`, version `1.0.0`.

Install the compiled `UntitledChaseGame.jar` into the server's `plugins` directory and restart the server. The plugin creates its default `config.yml` on first enable. Persistent player statistics are stored separately in `plugins/UntitledChaseGame/stats.yml`.

## Initial setup

Run the location commands in-game as an administrator. Each command saves your current position, including world, orientation, and coordinates.

1. Set the lobby: `/ucg set lobby`
2. Set the waiting area: `/ucg set waitingarea`
3. Stand at the first arena's general location and run `/ucg set playarea 1`.
4. Optionally set separate starting positions for each role:
   - `/ucg set runnerspawn 1`
   - `/ucg set chaserspawn 1`
5. Repeat the play-area and optional spawn commands with different positive numbers to add more maps.

The lobby, waiting area, and at least one loadable play-area location must be configured before `/ucg start` can begin. Role-specific spawn locations are optional: if a map has no configured spawn for a role, that role uses the map's general play-area location.

The server number can be stored with `/ucg set server <number>`. It is configuration metadata only; it does not connect or route players between servers.

## Game flow

### IDLE

The game is not running. Online players are sent to the configured lobby during the normal idle transition when that location exists. An administrator can start a round with `/ucg start`.

### STARTING

The default countdown is 60 seconds. Online players are enrolled when the countdown begins and sent to the waiting area. Players may use `/ucg leave` to opt out or `/ucg join` to opt in again, subject to the configured maximum player count. Players joining after the countdown began should use `/ucg join` to participate.

Participants are shown the map-selection inventory during this phase. The countdown is displayed on the BossBar rather than sent as a repeated chat message. An administrator may use `/ucg force-start` to skip the remaining countdown; minimum-player and setup checks still apply when the round actually starts.

### PLAYING

Participants receive their roles and are teleported to the selected map. The default match duration is five minutes. The BossBar displays the remaining match time. The sidebar scoreboard displays the number of Runners remaining and the viewer's role.

Player damage is cancelled. A Chaser hitting a Runner still performs a tag: the Runner becomes a Chaser, and the game checks whether any Runners remain. The match ends immediately when the last Runner is caught. Otherwise, when the timer expires, the remaining Runners win.

The game announces the result in chat and waits three seconds before opening replay voting. At the configured reveal time (60 seconds remaining by default), all current Runners receive a persistent Glowing effect and a reveal announcement is broadcast. Players do not receive this reveal glow at the beginning of the match.

### VOTING

All online players are sent to the waiting area and shown a `Play Again?` inventory for 30 seconds by default. Green is YES and red is NO. A YES voter stays in the waiting area. A NO voter is immediately teleported to the lobby if one is configured.

The replay starts a new STARTING phase only when YES votes meet `restart-yes-threshold` and outnumber NO votes. A tie is a NO result. If the vote fails or expires without meeting the requirement, the game returns to IDLE and sends online players to the lobby when configured.

## Maps and map voting

Map locations are stored in `config.yml` using numbered slots:

```yaml
locations:
  play-area:
    '1':
      world: world
      x: 0.0
      y: 80.0
      z: 0.0
      yaw: 0.0
      pitch: 0.0
      runner: # optional runner starting location
        world: world
        x: -5.0
        y: 80.0
        z: 0.0
        yaw: 0.0
        pitch: 0.0
      chaser: # optional chaser starting location
        world: world
        x: 5.0
        y: 80.0
        z: 0.0
        yaw: 180.0
        pitch: 0.0
```

Use `/ucg set playarea <number>` to create or replace a map slot. Use `/ucg set runnerspawn <number>` and `/ucg set chaserspawn <number>` to set its optional role spawns. The selected map's configured role spawn is used when available; otherwise the base play-area location is used.

Participants vote for a map using the map-selection inventory during STARTING. Each participant's latest selection replaces their previous selection. The current implementation selects the configured map with the most votes. If maps tie, the first map in the sorted numbered list wins; if nobody votes, the first configured map is selected. Thus map ties and no-vote rounds are **not random**.

## Roles and gameplay rules

- All participants start as either Chasers or Runners. The Chaser count is calculated from `chaser-ratio`, with at least one Chaser and no more Chasers than participants.
- A tag converts the hit Runner into a Chaser; caught players are not eliminated.
- The converted player receives the configured tag cooldown before they can tag another Runner. The default is one second.
- The initial match does not apply a Glowing effect. At the reveal threshold, the remaining Runners glow. Chasers do not receive the reveal effect.
- Chaser and Runner team colors are configured for scoreboard-team visuals; the outline is only visible while a player has a Glowing effect.
- Administrators can use `/ucg setrole` during PLAYING to test or change a participant's role.

## Commands and permissions

Commands are case-insensitive in normal server command handling. `UCG` is also registered as an alias for `ucg`.

| Command | Access | Description |
|---|---|---|
| `/ucg` | Everyone | Shows command help. Admin options are shown to administrators. |
| `/ucg start` | Everyone in-game; console requires `ucg.admin` | Validates setup and begins STARTING. |
| `/ucg join` | Player | Joins or re-joins the upcoming round during STARTING, if capacity allows. |
| `/ucg leave` | Player | Opts out during STARTING or immediately leaves the active round during PLAYING. |
| `/ucg vote <yes\|no>` | Player | Casts a replay vote during VOTING. The inventory GUI is the usual voting method. |
| `/ucg stats [player]` | `ucg.stats` | Displays persistent statistics for yourself or a named player. Console must specify a player. |
| `/ucg force-start` | `ucg.admin` | Skips the remaining STARTING countdown. |
| `/ucg stop` | `ucg.admin` | Stops the current game and returns it to IDLE. |
| `/ucg set lobby` | `ucg.admin`, player | Saves the current location as the lobby. |
| `/ucg set waitingarea` | `ucg.admin`, player | Saves the current location as the waiting area. |
| `/ucg set playarea <number>` | `ucg.admin`, player | Saves or replaces a numbered play area. |
| `/ucg set runnerspawn <number>` | `ucg.admin`, player | Saves a Runner spawn for a play-area number. |
| `/ucg set chaserspawn <number>` | `ucg.admin`, player | Saves a Chaser spawn for a play-area number. |
| `/ucg set server <number>` | `ucg.admin`, player | Saves the server identifier number. |
| `/ucg reset <all\|lobby\|playarea\|waiting_area\|server>` | `ucg.admin` | Clears the selected setup data. Only allowed while IDLE. |
| `/ucg testphase <IDLE\|STARTING\|PLAYING\|VOTING\|stop>` | `ucg.admin` | Forces a phase or stops the test phase for debugging. Use cautiously on a live server. |
| `/ucg setmax <number>` | `ucg.admin` | Sets the runtime player cap; `0` means unlimited. |
| `/ucg settimer <seconds>` | `ucg.admin` | Changes the current STARTING or PLAYING timer. |
| `/ucg setrole <player> <chaser\|runner>` | `ucg.admin` | Changes an online participant's role during PLAYING. |

`ucg.admin` defaults to operators. `ucg.stats` defaults to all players. Grant or revoke these permissions through your permissions plugin as desired. Location-setting commands require an in-game player because they save the sender's current position.

## Configuration

The default `src/main/resources/config.yml` values are:

| Key | Default | Meaning |
|---|---:|---|
| `max-players` | `0` | Maximum participants; zero means unlimited. `/ucg setmax` changes the runtime value and is not a persistent config edit. |
| `min-players` | `2` | Minimum participant count required when the match is about to start. |
| `server-number` | `0` | Stored server identifier; informational only. |
| `starting-duration` | `60` | STARTING countdown in seconds. |
| `playing-duration` | `300` | PLAYING countdown in seconds. |
| `voting-duration` | `30` | Replay voting duration in seconds. |
| `chaser-ratio` | `0.20` | Fraction used to calculate the starting Chaser count, with at least one Chaser. |
| `runner-reveal-seconds` | `60` | Remaining match time when Runners receive Glowing. |
| `restart-yes-threshold` | `1` | Minimum YES votes required, in addition to YES being greater than NO. |
| `tag-cooldown-seconds` | `1` | Delay before a newly converted Chaser can tag. |
| `reconnect-grace-seconds` | `30` | Time a disconnected PLAYING participant has to return before removal. |
| `locations.lobby` | `null` | Lobby location. |
| `locations.waiting-area` | `null` | Waiting-area location. |
| `locations.play-area.<number>` | unset | Numbered play-area location, with optional `.runner` and `.chaser` locations. |

Configuration values are read by the plugin during startup. Restart the server after manually editing `config.yml`. Use the in-game setup commands for saved locations rather than hand-editing serialized location data.

## Statistics

Statistics are stored by player UUID in `plugins/UntitledChaseGame/stats.yml` and survive plugin/server restarts. `/ucg stats [player]` reports:

- Games played
- Runner escapes
- Chaser wins
- Successful tags

Games played are counted when PLAYING begins. Tags are counted for the Chaser who performed the tag. The winning team statistic is recorded when a game ends.

## Disconnects, late joins, and safety

- A participant disconnecting during PLAYING remains reserved for the configured reconnect grace period (30 seconds by default). Returning in time restores their role and match UI.
- If grace expires, the player is removed from the round. If the last Chaser leaves while Runners remain, a Runner is selected and converted to a Chaser. If no Runners remain, the Chasers win. If fewer than two participants remain, the round is stopped.
- `/ucg leave` is an immediate voluntary exit and does not use the reconnect grace period.
- A non-participant who joins during PLAYING is made a spectator. A player joining during STARTING or VOTING is not automatically enrolled; during STARTING they can use `/ucg join`.
- During PLAYING, participant damage is cancelled while Chaser-to-Runner hits still tag. Participants are protected from block breaking/placing, item drops/pickups, and environmental damage. Common inventory-altering command roots (`give`, `item`, `clear`, `replaceitem`) are blocked during play.
- Spectators are protected from interaction and player damage.

These protections are game protections, not a general-purpose region claim: they do not promise to protect unrelated nonparticipants or every possible server/plugin command.

## Resetting setup data

All reset commands require `ucg.admin` and are rejected unless the game is IDLE:

- `/ucg reset lobby` clears the lobby.
- `/ucg reset waiting_area` clears the waiting area (`waitingarea` is also accepted).
- `/ucg reset playarea` removes all play areas and their role spawns.
- `/ucg reset server` clears the server identifier.
- `/ucg reset all` clears all saved locations and the server identifier.

Resetting setup does not erase player statistics. To reset statistics, back up and remove `plugins/UntitledChaseGame/stats.yml` while the plugin is stopped.

## Operational notes

- The setup validation requires a lobby even though the lobby is mainly used when returning to IDLE; it also requires a waiting area and at least one loaded play-area world.
- `/ucg setmax` is a runtime override. To persist the capacity, change `max-players` in `config.yml` and restart.
- The `/ucg vote yes|no` command is for replay voting only. Map voting is performed through the STARTING map-selection inventory.
- The server identifier is saved but has no routing or cross-server integration by itself.
- `testphase` deliberately bypasses normal game flow and should only be used for testing; it can place the plugin into a state without the normal participant/setup assumptions.