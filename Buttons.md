## Standard Buttons

MPG uses a generic button labeling for gamepad state, which is then converted to the appropriate input type before sending. Here are the mappings of generic buttons to each supported platform/layout:

| MPG    | XInput | Switch  | PS3          | DirectInput  | Arcade |
| ------ | ------ | ------- | ------------ | ------------ | ------ |
| **B1** | A      | B       | Cross        | 2            | K1     |
| **B2** | B      | A       | Circle       | 3            | K2     |
| **B3** | X      | Y       | Square       | 1            | P1     |
| **B4** | Y      | X       | Triangle     | 4            | P2     |
| **L1** | LB     | L       | L1           | 5            | P4     |
| **R1** | RB     | R       | R1           | 6            | P3     |
| **L2** | LT     | ZL      | L2           | 7            | K4     |
| **R2** | RT     | ZR      | R2           | 8            | K3     |
| **S1** | Back   | Minus   | Select       | 9            | Coin   |
| **S2** | Start  | Plus    | Start        | 10           | Start  |
| **L3** | LS     | LS      | L3           | 11           | LS     |
| **R3** | RS     | RS      | R3           | 12           | RS     |
| **A1** | Guide  | Home    | -            | 13           | -      |
| **A2** | -      | Capture | -            | 14           | -      |

The MPG class contains helper methods for checking the state of each button, for instance `MPG::pressedB1()`, `MPG::pressedR3`, etc.

## Function Buttons

There are also two virtual buttons for handling various gamepad functions - `F1` and `F2`. By default, they are mapped to:

* `F1` = `S1` + `S2`
* `F2` = `L3` + `R3`

The default button mapping can be overridden and/or mapped to physical buttons but extending the `MPG` class and defining your own implementation for the `MPG::pressedF1` and `MPG::pressedF2` methods.
