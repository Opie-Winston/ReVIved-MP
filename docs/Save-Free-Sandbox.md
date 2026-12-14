# Opie Winston’s Save-Free Sandbox Prototype

Opie Winston’s prototype starts a local session directly in free roam from the account picker without loading a Story Mode save. The pause-menu map still needs fixing. Multiplayer compatibility is untested.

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

Open a fresh PowerShell window. Update the example paths and run the commands below. The separate data folder keeps this test away from your campaign saves.

~~~powershell
$root = 'E:\Sandbox\Larp'
$game = 'E:\Game\game_scarlett_master.exe'
$bin = Join-Path $root 'bin'
$runtime = Join-Path $bin 'larp-freeroam-test.exe'
$expected = '177CBD36C696A27C36BA0200BAC8768408BCB9600CBFCFAF03276DCE795F526D'
if (!(Test-Path -LiteralPath $game -PathType Leaf)) { throw 'Set $game to your game executable.' }
if (!(Test-Path -LiteralPath $runtime -PathType Leaf)) { throw 'The experimental Larp runtime is required.' }
if ((Get-FileHash -LiteralPath $runtime -Algorithm SHA256).Hash -ne $expected) { throw 'Unexpected runtime build.' }
$test = Join-Path $root 'sandbox-test'
New-Item -ItemType Directory -Force -Path $test | Out-Null
Get-ChildItem Env: | Where-Object Name -Match '^(LARP_|FATALITY_FREEROAM)' | Remove-Item
$env:LARP_CACHE_DIR = Join-Path $test 'cache'
$env:LARP_DATA_DIR = Join-Path $test 'data'
$env:LARP_DLSS_PATH = Join-Path $bin 'dlss'
$env:LARP_FSR_PATH = Join-Path $bin 'fsr'
$env:LARP_LOG = 'info'
$env:LARP_FRAME_RATE = '240'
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

The experimental startup and ReVIvedMP handle different parts of a session. The startup hook gets a local player into the world. ReVIvedMP’s client DLL then connects that player to the server and handles multiplayer sync. The current Join flow uses the standard runtime launch command, so the command above must be selected explicitly to test the prototype.

### Test against a private local server

1. Confirm the offline launch first. Close the game and keep the normal multiplayer installation available for comparison.
2. Download a matching client and server release from [ReVIvedMP Releases](https://github.com/ReVIvedMP/ReVIved-MP/releases). Start a private local server by following that release’s server instructions. Use the address and UDP port printed by the server.
3. Copy that release’s client mod DLL into the test runtime folder’s `mods\` directory. Keep one ReVIvedMP client version in that directory. If the release ships required client presets or companion files, keep them with the client as described by the release.
4. In a fresh PowerShell window, set the following values, then run the same launch commands from **First run** in that window. This example uses port 7777, the default shown by the project’s tester launcher. Change it if your server uses another port.

~~~powershell
$env:REVIVED_SERVER = '127.0.0.1:7777'
$env:REVIVED_NAME = 'SandboxTester'
$env:REVIVED_ENABLED = '1'
$env:REVIVED_DEDICATED = '1'
~~~

5. Check the server console for the player joining and confirm the game stays in free roam. For a second-client test, run a separate test installation on another PC on the same LAN and use the host’s LAN address. Give the second player a different name. Confirm each player sees the other move, then record whether joining, reconnecting, and the pause-menu map work. A successful local spawn alone does not verify any multiplayer behavior.

### Proposed launcher changes

Add a **Save-Free Sandbox (Experimental)** option to Join and Host. When selected, validate the experimental runtime and use the direct startup command from this guide. Pass the existing ReVIvedMP server and player settings through to the mod, use separate test data and cache folders, and skip campaign save selection, copying, and restoration. Keep the existing release-matched mod installation and the usual server connection flow. Validate with offline startup, one local client, then two clients before offering the option to regular players.

## How it works and what remains

The modified runtime enables the Fatality free-roam hook with `--sandbox`. The launch recipe selects direct startup and applies the broad startup script hold. It uses the Series S profile. The separate `-skipToIIS` argument skips the intro video. The pause-menu map is still missing in the local prototype. One hypothesis is that the broad hold also suppresses scripts needed by the map.

Free roam was confirmed locally with the runtime identified above. The isolated data-folder recipe still needs an in-game verification. A useful test report gives your GPU model and driver, runtime package and hash, game build, whether the prison intro or any mission prompt appeared, and whether the pause-menu map opened.
