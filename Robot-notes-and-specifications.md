# Robot notes and specifications

## Required electronics
### To be attached on the electronics board
| Component                 | Quantity | Length (in) | Width (in) | Height (in) |
|---------------------------|----------|-------------|------------|-------------|
| Overal eboard size        | x        | todo        | todo       | todo        |
| Power Distribution Panel  | 1        | todo        | todo       | todo        |
| roboRIO                   | 1        | todo        | todo       | todo        |
| Voltage Regulator Module  | 1        | todo        | todo       | todo        |
| Pneumatics Control Module | 1        | todo        | todo       | todo        |
| Battery                   | 1        | todo        | todo       | todo        |
| Router                    | 1        | todo        | todo       | todo        |
| Talon SR                  | 4        | todo        | todo       | todo        |

### Mounted elsewhere on robot
- Camera
- LED ring
- 3 Encoders (wheels and conveyer)
- ? Double Solenoids

## Wheel sizing

## Constants
#### Component limits
#### Speed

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
