# Opie Winston’s Save-Free Sandbox Prototype

Opie Winston’s prototype starts a local session directly in free roam from the account picker without loading a Story Mode save. **Verified locally on December 14, 2026:** The in-game map and the full pause-menu map both worked in a fresh, save-free session. Other game functions also returned during the run. Multiplayer compatibility still needs a separate test.

## Latest test results · December 14, 2026

- **Death respawn worked locally.** The safe-return build recovered the player in the same offline free-roam session without restarting or loading a Story Mode save. The successful run used the reduced 720p test configuration.
- **BUSTED still needs a retest.** The preceding build did not reliably return control after arrest. The new test revision repeats arrest cleanup at the destination after relocating the player. It clears wanted level, resets arrest state, and clears lingering tasks before returning control. The death path remains in place.
- **Graphics adjustment.** The 720p test started successfully, but the picture was too soft. The next test uses 1080p and the game's own upscaler at a 60 FPS cap, with frame generation off, the graphics proxy excluded, a separate pipeline cache, and GPU crash logging.
- **Build identification.** The new local test executable is `larp-freeroam-safe-arrest.exe`, SHA-256 `284C4C41969D2B4ECEDD94AFA16923358EDB033F5811BB66C408A13369AA3BC5`. This is an experimental offline build. The executable is not included in this fork.
- **Still open.** Verify death and BUSTED in separate runs with two safe points at least 35 metres apart, then confirm maps, movement, and camera control. ReVIvedMP Join/Host synchronization and a direct Account Picker skip remain unverified.

The standalone [SixM Sandbox repository](https://github.com/Opie-Winston/SixM-Sandbox) contains the portable offline launcher and setup instructions.

## Earlier development update · December 14, 2026

| Area | Status | What was observed |
| --- | --- | --- |
| Save-free startup | Verified locally | The sandbox reached free roam without loading a Story Mode slot. |
| Maps | Verified locally on the baseline build | The in-game map and the full pause-menu map both worked. |
| Repeat startup prompt | Verified locally on a repeat launch | Reusing the same offline sandbox player profile and calibration stopped the terms screen from repeating in the reported test. |
| Death recovery | Initial test | The first recovery build showed some recovery after death. See the latest test results above. |
| Arrest recovery | Initial test | The first recovery build got stuck on BUSTED. See the latest test results above. |
| Account Picker | Open | The picker still needs confirmation. A direct skip without simulated input is still open. |
| ReVIvedMP Join and Host | Pending | The results here are from local offline runs. Private multiplayer tests are still needed. |

### Keep the offline profile and exclude campaign saves

Each test starts with a new data directory. From a prior sandbox run under the same offline account, carry forward only the existing `Player~…` and `SettingsProfileSettings~…` containers plus `storage/settings/settings.xml`, if available. Leave `SARC*` save slots and all other game storage out. Only reuse the player's own profile. If the game asks for an initial confirmation or updated terms, it presents that choice to the player. The launcher's two-run check verified that it carries the player profile forward while excluding story slots. This is the same separation of profiles and autosaves used as a reference in [VI:MP's launcher](https://github.com/VI-MP/VI-MP/blob/main/cli/src/main.rs).

### Death and BUSTED recovery test build

The recovery build waits five seconds for the game's own recovery after observing an event. It can then attempt one local fallback for the event. The death path attempts to revive the local player. The arrest path uses both the player and ped arrest checks, remembers a detected arrest through the BUSTED fade, and attempts to reset the arrest state and return controls. A fade by itself is insufficient evidence of arrest. The new build has SHA-256 `F41D56FC53E4FBC91AB59D521D291D038B202930ADE7FEE6B9AF2BC76E6FEF42` and uses the opt-in `FATALITY_FREEROAM_RECOVERY=1` setting. The checksum identifies the local test executable. This fork contains the write-up and baseline launch recipe.

A prior test crashed during graphics initialization before the recovery code ran. The recovery setup now uses a separate executable folder without the OptiScaler proxy, FSR, 120 FPS cap, 1080p, and frame generation off. Keep this configuration separate from the known-good map baseline when comparing results.

### Private test checklist

1. Launch twice with the same offline sandbox profile. Check whether the repeat prompt stays gone and whether Story Mode remains inactive.
2. In separate runs, let the local player die and get BUSTED. Wait up to ten seconds after each. For a pass, the player must return to free roam with movement, camera, and the full map working. Record whether the transition screen stayed up and whether the recovery fallback appeared in the log.
3. After both checks pass offline, repeat through ReVIvedMP Join and Host with two clients and matching versions. The second player should see the recovered player return and move without reconnecting or duplicating the character.

## Setup and installation

### Requirements

- A separate Windows LarpCity installation with compatible runtime dependencies. The confirmed test used the v1.3.1 Windows AMD package. That is the test baseline. The setup steps apply across graphics vendors, while sandbox startup on NVIDIA and Intel GPUs still needs verification.
- Your own compatible Xbox game build. The local test used build 1.0.2.1. Keep your game assets in place.
- The experimental runtime at `bin\larp-freeroam-test.exe`. The tested executable has SHA-256 `177CBD36C696A27C36BA0200BAC8768408BCB9600CBFCFAF03276DCE795F526D`. This fork supplies the launch recipe. The exact runtime and matching source snapshot are pending, and a stock executable cannot run this recipe. Game files and saves are not included.

### Install alongside your game build

1. Create a test folder, such as `E:\Sandbox`. Keep your existing game installation and saves where they are.
2. Extract the full Larp package to `E:\Sandbox\Larp`. Keep the package's DLLs and subfolders together.
3. Put the experimental executable in `E:\Sandbox\Larp\bin\larp-freeroam-test.exe`. Keep the original `bin\larp.exe` for normal launches. The game and the runtime are separate folders. Use the full package intended for your hardware when one is available, and keep its dependencies together. The exact executable checksum below applies to the confirmed build only. A different runtime build needs its own matching sandbox executable and a fresh validation run. For example:

~~~text
E:\Sandbox\Larp\bin\larp.exe
E:\Sandbox\Larp\bin\larp-freeroam-test.exe
E:\Sandbox\Larp\mods\
E:\Game\game_scarlett_master.exe
E:\Game\(the rest of your existing build files)
~~~

4. Run `configure.cmd` in the test runtime folder and point it at the folder containing `game_scarlett_master.exe`. This records the game folder in `game-dir.txt` for the standard launcher. The commands below use `$game` directly, so set that path too.

### First run: offline validation

Open a fresh PowerShell 7 window. Update the example paths and run the commands below. The separate data folder keeps this test away from your campaign saves.

~~~powershell
$root = 'E:\Sandbox\Larp'
$game = 'E:\Game\game_scarlett_master.exe'
$bin = Join-Path $root 'bin'
$runtime = Join-Path $bin 'larp-freeroam-test.exe'
$expected = '177CBD36C696A27C36BA0200BAC8768408BCB9600CBFCFAF03276DCE795F526D'
if (!(Test-Path -LiteralPath $game -PathType Leaf)) { throw 'Set $game to your game executable.' }
if (!(Test-Path -LiteralPath $runtime -PathType Leaf)) { throw 'The experimental Larp runtime is required.' }
if ((Get-FileHash -LiteralPath $runtime -Algorithm SHA256).Hash -ne $expected) { throw 'Unexpected runtime build.' }
$test = Join-Path (Join-Path $root 'sandbox-test') ('MapControl-' + [guid]::NewGuid().ToString('N').Substring(0, 8))
New-Item -ItemType Directory -Force -Path $test | Out-Null
Get-ChildItem Env: | Where-Object Name -Match '^(LARP_|FATALITY_FREEROAM)' | Remove-Item
$env:LARP_CACHE_DIR = Join-Path $root 'cache'
$env:LARP_DATA_DIR = Join-Path $test 'data'
$env:LARP_DLSS_PATH = Join-Path $bin 'dlss'
$env:LARP_FSR_PATH = Join-Path $bin 'fsr'
$env:LARP_LOG = 'info'
$env:LARP_NO_MODS = '1' # Offline map comparison
$env:LARP_DS_TRIGGERS = '1'
$env:LARP_PROMPTS = 'auto'
$env:LARP_TRAINER = '1'
$env:LARP_FRAME_RATE = '1000'
$env:LARP_RESOLUTION = '1920x1080'
$env:LARP_UPSCALER = 'dlss'
$env:LARP_UPSCALER_SCALE = '0.77'
$env:LARP_SHARPENING = '1'
$env:LARP_FRAME_GENERATION = 'off'
$env:FATALITY_FREEROAM = '1'
$env:FATALITY_FREEROAM_START = 'direct'
$env:FATALITY_FREEROAM_HOLD = 'all'
Push-Location -LiteralPath $root
try {
    & $runtime run $game --execute --console series-s --sandbox -- -skipToIIS
} finally {
    Pop-Location
}
~~~

Wait for shader pipelines to finish, then select **Player** at **Account Picker** with your controller. Verify that you gain control outdoors and can move around without a story objective. Wait long enough to catch a delayed transition into the prison scene. Open the pause menu and test the full map separately. Close the test PowerShell window when done.

If PowerShell reports a runtime hash mismatch, check the executable you installed. If it exits before the account picker, capture the PowerShell output. If Story Mode starts, capture the last thing you saw and whether a mission prompt appeared. The separate test data folder can be kept for repeat runs or removed after closing the game if you want to start over.

## ReVIvedMP integration

The experimental startup and ReVIvedMP handle different parts of a session. The startup hook gets a local player into the world. ReVIvedMP’s client DLL then connects that player to the server and handles multiplayer sync. [ReVIvedMP 0.1.134](https://github.com/ReVIvedMP/ReVIved-MP/releases/tag/v0.1.134) shipped an experimental **Save-free sandbox** option for Join and Host. The local map result above used the direct test recipe. Verify the same result through the launcher separately.

### Test against a private local server

1. Confirm the offline launch first. Close the game and keep the normal multiplayer installation available for comparison.
2. Download a matching client and server release from [ReVIvedMP Releases](https://github.com/ReVIvedMP/ReVIved-MP/releases). Start a private local server by following that release’s server instructions. Use the address and UDP port printed by the server.
3. Copy that release’s client mod DLL into the test runtime folder’s `mods\` directory. Keep one ReVIvedMP client version in that directory. If the release ships required client presets or companion files, keep them with the client as described by the release.
4. In a fresh PowerShell window, set the following values, then run the launch commands from **First run** in that window, omitting the line that sets `LARP_NO_MODS` so the multiplayer client can load. This example uses port 7777, the default shown by the project’s tester launcher. Change it if your server uses another port.

~~~powershell
$env:REVIVED_SERVER = '127.0.0.1:7777'
$env:REVIVED_NAME = 'SandboxTester'
$env:REVIVED_ENABLED = '1'
$env:REVIVED_DEDICATED = '1'
~~~

5. Check the server console for the player joining and confirm the game stays in free roam. For a second-client test, run a separate test installation on another PC on the same LAN and use the host’s LAN address. Give the second player a different name. Confirm each player sees the other move, then record whether joining, reconnecting, and the pause-menu map work. A successful local spawn alone does not verify any multiplayer behavior.

### Next validation

Run Join and Host through the released launcher with matching client and server builds. Check that both players enter free roam, see each other move, and can open the full map without breaking sync. Keep the campaign save outside the test data folder.

## How it works and what remains

The modified runtime enables the Fatality free-roam hook with `--sandbox`. The launch recipe selects direct startup and applies the broad startup script hold. It uses the Series S profile. The separate `-skipToIIS` argument skips the intro video. Both maps worked with the broad hold, the installed graphics settings, an established shader cache, and a fresh test profile. Several settings changed together after the initial launch crash, so this run verifies the combination without isolating a single cause. The Selective test was not needed for this result.

The local offline run verified free roam and both maps with the runtime identified above. A useful test report gives your GPU model and driver, runtime package and hash, game build, whether the prison intro or any mission prompt appeared, and whether the pause-menu map opened.
