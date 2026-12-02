# Competitive Programming

A collection of competitive programming solutions, templates, and algorithm study notes across multiple online judges, written primarily in C++ and Python (with a C playground file and a Brainfuck SPOJ solution).

## Repository Structure

| Directory / File | Contents | Languages |
| :--- | :--- | :--- |
| [AtCoder/](AtCoder/) | Solutions for AtCoder Beginner Contest problems (PracticeA, ABC081 - ABC088) | C++ |
| [CSES/](CSES/) | CSES Problem Set solutions (Weird_Algorithm, Missing_Number, Two_Knights, Tower_of_Hanoi, Apple_Division, etc.) and [study articles](CSES/_Articles/) | C++, Python, Markdown |
| [Codeforces/](Codeforces/) | Codeforces problem solutions (4A, 59A, 69A, 96A) and [Codeforces Beta Round 1](Codeforces/Codeforces_Beta_Round_1/) with sample inputs | C++, Python |
| [Codewars/](Codewars/) | Kata solutions (Camelcase, CardGame, ISBN_10_validation) | Python |
| [Kattis/](Kattis/) | Kattis problem solutions (leidibio, ifa, hipphipp, leggjasaman, lvable, ovissa, 	akkfyrirmig, 	ilhamingju, elkomin, idsnuningur) | C++ |
| [ProjectEuler/](ProjectEuler/) | Solutions to Project Euler problems 1 and 2 | C++ |
| [SPOJ/](SPOJ/) | SPOJ solutions (TEST, TESTINT, PRIME1, STRHH, SBSTR1) and a [starter template](SPOJ/template/template.cpp) | C++, Brainfuck |
| [Theory/](Theory/) | Algorithm and data structure notes, including [Binary Trees (C++)](Theory/binarytrees.md) | Markdown |
| [Playground/](Playground/) | Scratch code and experiments (
oughwork.cpp, snakes_and_ladders.c) | C++, C |
| [Template.cpp](Template.cpp) | General C++ competitive programming template with fast I/O, math helpers, and macros | C++ |
| [Meme_template.cpp](Meme_template.cpp) | Playful C++ template with English-like preprocessor macros | C++ |

## Study Notes & Articles

- [Theory/binarytrees.md](Theory/binarytrees.md): Detailed chapter covering binary tree theory, traversals, C++ implementations, and complexity analysis.
- [CSES/_Articles/Missing_Number.md](CSES/_Articles/Missing_Number.md): Study guide for CSES 1083 (Missing Number).
- [CSES/_Articles/Weird_Number.md](CSES/_Articles/Weird_Number.md): Walkthrough for CSES 1068 (Weird Algorithm).

## Templates

- **[Template.cpp](Template.cpp)**: Standard competitive programming setup using <bits/stdc++.h>, astio, ll/ld aliases, modular arithmetic helper (modfix), floating-point comparison (equal_ld), and distance2D.
- **[SPOJ/template/template.cpp](SPOJ/template/template.cpp)**: Contest template with FAST_IO, local debug / debugv macros guarded by #ifdef LOCAL, common type aliases, and a solve() stub.
- **[Meme_template.cpp](Meme_template.cpp)**: A lighthearted macro-based C++ template (egin_story, sayln, 	ake, etc.).

## Running Solutions Locally

Compile and run a C++ solution:

`ash
g++ -std=c++17 -O2 -Wall -Wextra path/to/solution.cpp -o solution
./solution
`

Compile with local debug output when using [SPOJ/template/template.cpp](SPOJ/template/template.cpp):

`ash
g++ -std=c++17 -O2 -DLOCAL path/to/solution.cpp -o solution
./solution
`

Run a Python solution:

`ash
python path/to/solution.py
`

Compile and run the C playground file:

`ash
gcc -O2 -Wall Playground/snakes_and_ladders.c -o snakes_and_ladders
./snakes_and_ladders
`

> Note: [SPOJ/sbstr1_pos0.bf](SPOJ/sbstr1_pos0.bf) is written in Brainfuck and requires a Brainfuck interpreter or compiler.
