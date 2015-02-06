# Robot notes and specifications

## Required electronics
### To be attached on the electronics board
| Component                 | Quantity | Length (in) | Width (in) | Height (in) |
|---------------------------|---------:|------------:|-----------:|------------:|
| Overall eboard size        | x        | 19          | 13         | 3           |
| Power Distribution Panel  | 1        | 7.5         | 5          | 1.5         |
| roboRIO                   | 1        | 5.5         | 5.5        | .75         |
| Voltage Regulator Module  | 1        | 1.75        | 2          | .75         |
| Pneumatics Control Module | 1        | 2           | 2.75       | .75         |
| Battery                   | 1        | 3           | 7          | 6.75        |
| Router                    | 1        | 4           | 5.5        | 1.25        |
| Talon SR                  | 6        | 1.75        | 2.75       | 1.5         |

### Mounted elsewhere on robot
- Camera
- LED ring
- 3 Encoders (wheels and conveyer)
- ? Double Solenoids

## Wheel sizing

## Constants
#### Component limits
#### Speed
- 0.1 = 14.807
- 0.3 = 57.99
- 0.7 = 144.99
- 1.0 = 209.131

## Wiring
#### Encoders
- Grayhill encoders
   - Five pins, `G / A + B`
   - `G -> ground, / -> unused, A -> A signal, + -> 5v source, B -> B signal`
   - Wire to roboRIO Digital IO
     - `G -> G, / -> nothing, A -> Signal, + -> 5v, B -> Signal`
     - `G + A, B` (3 pin to one Digital IO, 1/2 pin to another Digital IO)
- Kit encoders

#### Banner
- 
