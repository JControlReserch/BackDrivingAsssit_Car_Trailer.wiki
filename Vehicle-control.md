To design the PI controller, we use the following equation linearized around <img src="https://render.githubusercontent.com/render/math?math=\gamma = 0"> and <img src="https://render.githubusercontent.com/render/math?math=\delta_{F}= 0">. In addition, reverse conduction is assumed. The equation linearized was obtained from [Back Driving Assistant for Passenger Cars with Trailer](https://www.researchgate.net/publication/228422811_Back_Driving_Assistant_for_Passenger_Cars_with_Trailer).

<p align="center">
<img width="291" height="72" src="https://user-images.githubusercontent.com/63833462/87590033-c67cdb00-c6ab-11ea-848a-e579d487108a.JPG">  
</p>

From the previous equation, a transfer function of the system is obtained.The following is replaced:
<p align="center">
<img width="111" height="35" src="https://user-images.githubusercontent.com/63833462/87592449-7f90e480-c6af-11ea-8d9d-b2aba63bf88b.JPG">   
</p>
<p align="center">
<img width="55" height="32" src="https://user-images.githubusercontent.com/63833462/87592712-f1692e00-c6af-11ea-8d15-ab778ae590e1.JPG">  
</p>
The transfer function is:
<p align="center">
<img width="257" height="65" src="https://user-images.githubusercontent.com/63833462/87594429-8b31da80-c6b2-11ea-8b26-0305ac176c2d.JPG">  
</p>

##PI Control
By assigning poles the PI controller is designed. The polynomial <img src="https://render.githubusercontent.com/render/math?math=(s-2)^2"> is chosen to ensure stabilityof the system.
 
The transfer function of Controller PI is

<p align="center">
<img width="197" height="61" src="https://user-images.githubusercontent.com/63833462/87595241-db5d6c80-c6b3-11ea-98b3-f133f8a5a99d.JPG">  
</p>

The closed-loop transfer function is obtained

<p align="center">
<img width="893" height="126" src="https://user-images.githubusercontent.com/63833462/87595851-d220cf80-c6b4-11ea-8823-c0e6731a9da9.JPG">  
</p>

therefore
<p align="center">
<img width="135" height="109" src="https://user-images.githubusercontent.com/63833462/87596049-144a1100-c6b5-11ea-8373-4eacfc670957.JPG">  
</p>

