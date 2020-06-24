## Project Overview

Handling behavior of articulated vehicles is more complex and less predictable than of non-articulated vehicles.
This posses challenges to non-expert drivers of passenger vehicles, who occasionally town recreational trailers and may not have good understanding of dynamics complexities of the vehicle-trailer combination.

The task of controlling this kind of vehicle scenarios become more complex when the system converge to unstable conditions. Apart from rollover, which is not covered in this project, the articulated vehicle may experience two types of instability in the yaw plane.

The fist one is a divergent instability such as jackknifing, in which the hitch angle increase without experiencing oscillations. This occurs when, at particular operating condition, the under-steer gradient of a vehicle-trailer combination becomes negative and the speed is above critical velocity. Find an example in [here](https://www.youtube.com/watch?v=EIHrzcrB_3E).

The second type is dynamics in nature and may lead to oscillatory response with increasing amplitude known as shaking or sway.Find an example in [here](https://www.youtube.com/watch?v=6mW_gzdh6to).

### Justification:
Since no direct feedback information about the trailer motion or even knowledge of trailer parameters is one of the most important issues for system intended for production

**In this project, dynamic, stability, and stabilizing control of the articulated vehicle is investigated using first an analytical model and then combination of testing and full vehicle simulations. Model-free control is introduced as principal stabilizing technique of lateral behavior in passenger vehicle with trailer system.**

## Scope.

The projects is spited in three main sections. As development team, is expected covered full project build in time following information provided in [milestones](https://github.com/lfc-256/ControlBDA/milestones).