# Contributing

## Development Setup

1. Install the .NET 10 SDK and a Windows Forms-compatible Visual Studio installation.
2. Clone the repository and open `Shuffle2D.sln`.
3. Use the `Debug` configuration while developing.

## Build

```powershell
dotnet restore .\Shuffle2D.sln
dotnet build .\Shuffle2D.sln --configuration Debug
```

For the Release build:

```powershell
dotnet build .\Shuffle2D.sln --configuration Release
```

## Making Changes

- Keep `GameBoard` responsible for board state and move rules.
- Keep `FormShuffle` responsible for Windows Forms interactions and presentation.
- Preserve the 1-based tile position convention used by `GameBoard.CheckMove`.
- Do not edit Visual Studio-generated sections manually unless the corresponding form layout has been changed in the designer.
- Avoid unrelated formatting changes in existing files.
- Use clear names and keep methods focused.

## Validation

Before opening a change, verify that:

- The solution builds in both Debug and Release configurations.
- A new game can be shuffled.
- Legal moves update the board and move count.
- Illegal moves leave the board unchanged.
- Winning updates the best score and win message.
- Loading and saving the best score do not crash when the registry key is absent or inaccessible.

## Pull Requests

Include a short summary of the behavior changed, the files involved, and the manual validation performed.

