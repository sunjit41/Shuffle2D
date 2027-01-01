# Shuffle 2D

Shuffle 2D is a desktop 15-puzzle for Windows. Arrange the numbered tiles in ascending order, from 1 through 15, leaving the bottom-right cell empty.

The application is built with C# and Windows Forms on .NET 10.

## Features

- 4-by-4 sliding tile board
- Randomized new games
- Move counter
- Persistent best score
- About dialog
- Low-resource desktop UI

## Requirements

- Windows
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- Visual Studio 2022 or later is recommended for Windows Forms development

## Getting Started

### Run from Visual Studio

1. Open `Shuffle2D.sln`.
2. Select the `Debug` configuration.
3. Start the application.

### Run from the command line

From the repository root:

```powershell
dotnet restore .\Shuffle2D.sln
dotnet run --project .\Shuffle2D\Shuffle2D.csproj
```

To build a distributable Debug or Release configuration:

```powershell
dotnet build .\Shuffle2D.sln --configuration Release
dotnet publish .\Shuffle2D\Shuffle2D.csproj --configuration Release --output .\publish
```

## How to Play

1. Select **Shuffle** to start a new game.
2. Select a tile next to the empty cell to move it.
3. Continue moving tiles until the board contains 1–15 in reading order and the empty cell is in the lower-right corner.
4. The move count is displayed below the board.

The best score is the lowest number of moves used to win. It is stored in the Windows registry at:

```text
HKEY_CURRENT_USER\SOFTWARE\Sunjit41\Shuffle2D
```

The value is named `BestScore`.

## Project Structure

```text
Shuffle2D/
  Shuffle2D.csproj       Project configuration and Windows Forms settings
  Program.cs             Application entry point
  Shuffle.cs             Main form behavior and UI event handlers
  Shuffle.Designer.cs    Visual Studio-generated form layout
  GameBoard.cs           Board state, move logic, shuffling, and win detection
  Shuffle.resx           Form resources
  Shuffle.ico            Application icon
docs/
  architecture.md        Implementation and state-flow overview
CONTRIBUTING.md          Repository contribution guidance
```

## Architecture

`GameBoard` owns the 16-position game state. Positions 1–15 contain tile numbers, while position 16 represents the empty cell. `CheckMove` validates a requested tile position against orthogonal neighbors and swaps the tile into the empty position when the move is valid.

`FormShuffle` adapts board state into the 16 Windows Forms buttons, handles user interactions, updates the move and best-score labels, and persists the best score through `Registry.CurrentUser`.

See [docs/architecture.md](docs/architecture.md) for the implementation overview.

## Development

Contributions are welcome. Before submitting a change, run:

```powershell
dotnet build .\Shuffle2D.sln --configuration Debug
```

Please keep UI behavior and game-state logic separated, follow the existing C# conventions, and include focused tests when adding testable logic.

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

