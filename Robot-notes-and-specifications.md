# Robot notes and specifications

## Required electronics
- Power Distribution Panel
- roboRIO
- Voltage Regulator Module
- Pneumatics Control Module
- Battery
- Router
- Camera
- LED ring
- 3 Encoders (wheels and conveyer)
- ? Double Solenoids
- 4 Talons (wheels)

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
