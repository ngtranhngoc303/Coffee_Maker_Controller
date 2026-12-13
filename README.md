# Coffee Maker Controller 

An 8-state Moore finite state machine that controls a coffee maker,
designed and simulated in Digital.

## Overview
- 3 D flip-flops with asynchronous set/reset, 8 states (IDLE to DONE)
- 2-bit input G selects the drink; green/red LEDs and a 7-segment display show the state
- Next-state and output logic derived with Karnaugh maps and logic gates

## Drinks
| G  |     Drink      |                       State path                       |
|----|----------------|--------------------------------------------------------|
| 01 |  [Americano]   | IDLE → HEAT → SHOT → DILUTE → CLEAN → DONE → IDLE 
| 10 |    [Latte]     | IDLE → HEAT → SHOT → MILK → FROTH → CLEAN → DONE → IDLE 
| 11 |  [Cappuccino]  | IDLE → HEAT → SHOT → FROTH → CLEAN → DONE → IDLE 

## Design process
1. Stakeholder interviews and requirements
2. State diagram and state transition table
3. K-maps and equations
4. Comparison of two designs with a weighted decision matrix
5. Implementation and simulation in Digital

## How to run
Open `CoffeeMakerController.dig` in Digital, set input G, and step the clock.

## Result
See in file Coffee_Maker_Controller_Documentation.pdf

