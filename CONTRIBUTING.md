# Contributing to Weekly Contracts

## Report a Bug

Open a [GitHub issue](https://github.com/GKJ-Super-Fantasy-Kingdom/weekly-contracts/issues) with the mod, game, and BepInEx versions, your kingdom and day, and the steps to reproduce the problem. Include the relevant log excerpt. For interface or input issues, include the UI scale and whether you used a controller or keyboard and mouse.

## Build and Test

Use the .NET SDK, Python 3, a reviewed Super Fantasy Kingdom build, and a BepInEx 5 profile. Set both paths in the PowerShell session that runs the build and packaging recipe.

~~~powershell
$env:GameDir = 'C:/path/to/Super Fantasy Kingdom'
$env:ProfileDir = 'C:/path/to/BepInEx profile'
dotnet build WeeklyContracts.csproj -c Release
python package.py
~~~

Use the game directory containing `Super Fantasy Kingdom_Data/Managed` and the profile directory containing `BepInEx/core`. Individual builds accept `-p:GameDir=…` and `-p:ProfileDir=…`. Install any Python dependencies required by the package recipe. See the [test directory](tests) for this mod’s checks. Live playtests use a reviewed private player and copied saves.

### Repository Checks

Use the installed game's managed assemblies, a BepInEx 5 profile, .NET SDK 8+ and Python with Pillow. Set `GameDir` to your game installation and `ProfileDir` to your BepInEx profile when the project defaults differ from your machine.

```powershell
dotnet run --project tests/ContractChecks.csproj -c Release
python package.py
./tests/VerifyPackage.ps1 -GameDir $env:GameDir -ProfileDir $env:ProfileDir
```

Set both environment variables before using these commands, or omit the verifier arguments to use its defaults. The packager uses the manifest version for the ZIP name in `dist/`, checks every entry against its source and decodes the 256 × 256 icon.

For a controller playtest, use a disposable kingdom. Move left and right between cards, open terms and use Back to return to the same card. Move down to **Later** or **Decline…** and up to return to that card. Select **Later**, reopen from the calendar and accept an offer with a stock shortfall. Back out of delivery once to verify stock stays intact. Confirm the delivery, collect the reward and Continue after the next native save to check the settled balance. For the bread reward, verify that all three saved relics fit side by side at 1× and 1.5×. Navigate to the middle and right cards, open a confirmation and go back, then use Later and reopen the same choices. Collect one relic and verify that the reward settles once.

The offer cards embed the copper frame from Hold the Line's `src/Art/CoinFrame.png` (GKJ-Super-Fantasy-Kingdom contributors, MIT).

## Submit a Change

Fork the repository, create a branch, and follow the build and verification instructions below. Use the assemblies from your own game installation and BepInEx profile as build references. Keep game binaries, save files, and local build output out of commits.

Describe the player-visible change in your pull request. List the checks you ran and, where relevant, which controller actions and UI scales you tested.

## Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for each commit. Start the subject with a type, an optional scope, and a short description. Use an exclamation mark before the colon for a breaking change.

Examples include `feat(ui): show controller prompts`, `fix(save): restore the current day`, and `chore: update build tooling`.

Accepted types are `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`. Use the same format for pull request titles so GitHub can use the title as the merge or squash commit subject.

The optional [calendar query and binding sample](docs/visitor-calendar-api.md) describe how companion mods can read an accepted delivery and its deadline.
