# Blackjack in x86 Assembly

A command-line implementation of the classic Blackjack card game, developed in x86 Assembly (MASM) using the Irvine32 library.

The project applies low-level programming concepts to implement card scoring, player interactions, dealer behavior, and game logic.

## Overview

This project recreates a simplified Blackjack experience using Assembly language rather than a high-level programming language.

Players compete against the dealer by attempting to reach a hand value as close to 21 as possible without exceeding it.

The application demonstrates how fundamental game mechanics can be implemented through assembly instructions, registers, memory operations, and conditional branching.

## Features

- Command-line Blackjack gameplay.
- Initial two-card player hand.
- Hit and Stand player decisions.
- Card value calculations.
- Ace handling (1 or 11).
- Face card scoring (Jack, Queen, King = 10).
- Dealer gameplay logic.
- Bust detection.
- Win and loss determination.

## Game Rules

- The objective is to reach a score as close to 21 as possible without exceeding it.
- Number cards are worth their face value.
- Jack, Queen, and King are worth 10 points.
- Aces can be valued at either 1 or 11.
- Players can choose to Hit or Stand.
- Exceeding 21 results in a bust.
- The dealer draws cards until reaching at least 17.
- The highest valid hand wins.

## Technologies Used

- **x86 Assembly (MASM)** — Primary programming language.
- **Irvine32 Library** — Console input/output and supporting procedures.
- **Microsoft Macro Assembler (MASM)** — Assembly development and compilation.
- **Windows** — Target execution environment.

## Project Structure

```text
BlackJack/
│
├── final.asm
└── README.md
```

## Requirements

- Windows operating system.
- Microsoft Macro Assembler (MASM).
- Irvine32 library.
- Compatible Visual Studio development environment.

## Setup

### 1. Install the Development Environment

Configure Visual Studio with MASM and the Irvine32 library.

Irvine32 setup instructions:

https://www.asmirvine.com/gettingStartedVS2022/index.htm

### 2. Configure Irvine32

Ensure the Irvine32 include and library paths are correctly configured.

The assembly source references:

```asm
INCLUDE C:\Irvine\Irvine32.inc
INCLUDELIB C:\Irvine\Irvine32.lib
```

Update these paths if your Irvine32 installation is located elsewhere.

### 3. Build and Run

Open the project in a compatible Visual Studio MASM environment, build the assembly source, and execute the resulting program.

## Concepts Demonstrated

- Low-level programming with x86 Assembly.
- Register and memory manipulation.
- Conditional branching and control flow.
- Procedures and modular program organization.
- Arithmetic operations and score calculations.
- Console input and output.
- Implementation of game logic without high-level language abstractions.

## Author

**Arian Rasoli**

- [GitHub](https://github.com/ArianR03)
- [LinkedIn](https://www.linkedin.com/in/arian-rasoli/)
