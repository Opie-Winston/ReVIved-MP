# Save-free sandbox startup for Larp

Opie Winston’s prototype starts a local session directly in free roam from the account picker without loading a Story Mode save. The pause-menu map still needs fixing. Multiplayer compatibility is untested.

## Requirements

- A separate Windows LarpCity v1.3.1 AMD installation, with the runtime dependencies from its normal package.
- Your own compatible Xbox game build. The local test used build 1.0.2.1. Keep your game assets in place.
- The experimental runtime at `bin\larp-freeroam-test.exe`. The tested executable has SHA-256 `177CBD36C696A27C36BA0200BAC8768408BCB9600CBFCFAF03276DCE795F526D`. This fork supplies the launch recipe. The exact runtime and matching source snapshot are pending, and a stock executable cannot run this recipe. Game files and saves are not included.

## Run the test

Open a fresh PowerShell window. Update the example paths and run the commands below. The separate data folder keeps this test away from your campaign saves.

~~~powershell
$root = 'E:\Sandbox\Larp'
$game = 'E:\Game\game_scarlett_master.exe'
$bin = Join-Path $root 'bin'
$runtime = Join-Path $bin 'larp-freeroam-test.exe'
$expected = '177CBD36C696A27C36BA0200BAC8768408BCB9600CBFCFAF03276DCE795F526D'
if (!(Test-Path -LiteralPath $game -PathType Leaf)) { throw 'Set $game to your game executable.' }
if (!(Test-Path -LiteralPath $runtime -PathType Leaf)) { throw 'The experimental Larp runtime is required.' }
if ((Get-FileHash -LiteralPath $runtime).Hash -ne $expected) { throw 'Unexpected runtime build.' }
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

## How it works and what remains

The modified runtime enables the Fatality free-roam hook with `--sandbox`. The launch recipe selects direct startup and applies the broad startup script hold. It uses the Series S profile. The separate `-skipToIIS` argument skips the intro video. The pause-menu map is still missing in the local prototype. One hypothesis is that the broad hold also suppresses scripts needed by the map.

Free roam was confirmed locally with the runtime identified above. The isolated data-folder recipe still needs an in-game verification. A useful test report gives the runtime hash, game build, whether the prison intro or any mission prompt appeared, and whether the pause-menu map opened.
