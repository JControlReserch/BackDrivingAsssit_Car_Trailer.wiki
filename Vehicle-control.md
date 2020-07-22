To design the controller, we use the following equation linearized around <img src="https://render.githubusercontent.com/render/math?math=\gamma = 0"> and <img src="https://render.githubusercontent.com/render/math?math=\delta_{F}= 0">. In addition, reverse conduction is assumed. The equation linearized was obtained from [Back Driving Assistant for Passenger Cars with Trailer](https://www.researchgate.net/publication/228422811_Back_Driving_Assistant_for_Passenger_Cars_with_Trailer).

<p align="center">
<img width="291" height="72" src="https://user-images.githubusercontent.com/63833462/87590033-c67cdb00-c6ab-11ea-848a-e579d487108a.JPG">  
</p>

The transfer function of the system is obtained from the previous equation by replacing the following:
<p align="center">
<img width="168" height="50" src="https://user-images.githubusercontent.com/63833462/87592449-7f90e480-c6af-11ea-8d9d-b2aba63bf88b.JPG">   
</p>
<p align="center">
<img width="90" height="50" src="https://user-images.githubusercontent.com/63833462/87592712-f1692e00-c6af-11ea-8d15-ab778ae590e1.JPG">  
</p>
Therefore, the transfer function is:
<p align="center">
<img width="283" height="71" src="https://user-images.githubusercontent.com/63833462/87594429-8b31da80-c6b2-11ea-8b26-0305ac176c2d.JPG">  
</p>

## PI Control
PI controller is designed by assigning poles . The polynomial <img src="https://render.githubusercontent.com/render/math?math=(s%2B2)^2"> is chosen to ensure stabilityof the system.
 
The transfer function of PI Controller is

<p align="center">
<img width="197" height="61" src="https://user-images.githubusercontent.com/63833462/87595241-db5d6c80-c6b3-11ea-98b3-f133f8a5a99d.JPG">  
</p>

The closed-loop transfer function is obtained as

<p align="center">
<img width="446" height="63" src="https://user-images.githubusercontent.com/63833462/87595851-d220cf80-c6b4-11ea-8823-c0e6731a9da9.JPG">  
</p>

Ergo
<p align="center">
<img width="135" height="109" src="https://user-images.githubusercontent.com/63833462/87596049-144a1100-c6b5-11ea-8373-4eacfc670957.JPG">  
</p>

## Optimal control
The following control signal is proposed in [Back Driving Assistant for Passenger Cars with Trailer](https://www.researchgate.net/publication/228422811_Back_Driving_Assistant_for_Passenger_Cars_with_Trailer) to implement  Optimal control.

<p align="center">
<img width="271" height="62.5" src="https://user-images.githubusercontent.com/63833462/87725896-b59f9880-c783-11ea-8b98-164475f09b82.JPG">  
</p>

Where:
* <img src="https://render.githubusercontent.com/render/math?math=c_1 = \frac{v}{l_1}">
* <img src="https://render.githubusercontent.com/render/math?math=c_2 = \frac{v}{l_2}">
* <img src="https://render.githubusercontent.com/render/math?math=c_3 = \frac{vl_{12}}{l_1l_2}">
* <img src="https://render.githubusercontent.com/render/math?math=k">, constant to smooth the response of the control signal
* <img src="https://render.githubusercontent.com/render/math?math=r_{\gamma}">, refence value from steering wheel

The proposed control signal replaces the original input <img src="https://render.githubusercontent.com/render/math?math=u=tan \delta_{F}">, so

<p align="center">
<img width="293.5" height="31.5" src="https://user-images.githubusercontent.com/63833462/87726410-92291d80-c784-11ea-8f35-cc36bc3cbd2c.JPG">  
</p>


## Model free control 

