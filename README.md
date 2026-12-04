# BumaSoft.GamblingGoblin

> A dice emulator for .NET applications.

GamblingGoblin is a small, dependency-free library for simulating dice rolls and calculating the odds of a roll landing within a range. It ships with ready-made common dice, supports custom dice, and accepts an optional seed so rolls can be made reproducible, which is useful for games, tabletop RPG tools and tests.

## Features

- **Common dice out of the box**: `Die.Coin`, `Die.D4`, `Die.D6`, `Die.D8`, `Die.D10`, `Die.D20`.
- **Custom dice**: build a die from a number of sides and an optional step, or from any explicit set of side values.
- **Single or multiple rolls**, with an optional seed for deterministic results.
- **Odds calculation**: the percentage chance of a roll falling within a `Range`, with open-ended ranges supported.
- **Input validation**: creating a die with zero or negative sides, or a non-positive step, throws an `InvalidDieException`.

## Installation

The package is published on NuGet as `BumaSoft.GamblingGoblin` and targets **.NET 10**.

```bash
dotnet add package BumaSoft.GamblingGoblin
```

## Usage

```csharp
using BumaSoft.GamblingGoblin;
// The library's Range type shares its name with System.Range, so alias it.
using Range = BumaSoft.GamblingGoblin.Range;

// Roll the dice
int attack = Die.D20.Roll();
IEnumerable<int> damage = Die.D6.Roll(3);   // three rolls of a d6
int replayable = Die.D20.Roll(seed: 42);     // same seed, same result

// Custom dice
var evens = new Die(6, step: 2);             // sides 2, 4, 6, 8, 10, 12
var weird = new Die([1, 1, 2, 3, 5, 8]);     // any explicit set of sides

// Odds, as a percentage
decimal natural1 = Die.D20.CalculateOdds(new Range(1, 1));   // 5
decimal twoToNine = Die.D20.CalculateOdds(new Range(2, 9));  // 40
decimal anything = Die.D20.CalculateOdds(Range.Endless);     // 100
decimal atLeast15 = Die.D20.CalculateOdds(new Range(start: 15)); // 30
```

A `Range` has an optional `Start` and `End` (both inclusive); leaving either one out makes that side open-ended. `Range.IsInRange(int)` checks a single value, and `ApplyModifier(int)` shifts both bounds by the given amount.

## License

Distributed under the [MIT License](LICENSE).
