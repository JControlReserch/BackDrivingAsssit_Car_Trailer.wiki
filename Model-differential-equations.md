## Car and Trailer Model Equations
The model equations of the car and trailer was obtained by the publication [Back Driving Assistant for Passenger Cars with Trailer](https://www.researchgate.net/publication/228422811_Back_Driving_Assistant_for_Passenger_Cars_with_Trailer).

This model for the car movement is called a bike model you can read more about in [Wiki-Kinematics Bicycle Model](https://github.com/lfc-256/ControlBDA/wiki/Modelling-of-wheeled-vehicles#kinematics-bicycle-model).

Rewriting the model as a differential equation  we arrive at 

![model](https://user-images.githubusercontent.com/57597627/86969092-d5efa780-c132-11ea-99aa-7c50d3ecfad6.JPG)

Where:

_**x1**_, position in the axle x of rear axle P1 (m)

_**y1**_, position in the axle y of rear axle P1 (m)

_**Psi1**_, direction angle of rear axle P1 (rad)

_**DeltaF**_, direction angle "steering wheel" (rad)

_**gamma**_, hitch angle vehicle-trailer Q1 and Q2 (rad)

_**v**_, vehicle speed (m/s)

_**l1**_, distance between front and rear axle (m)

_**l12**_, distance between rear axle and hitch (m)

_**l2**_, trailer length (m)


## Model Validation
To validate the Car-Trailer Model, the differential equations model was implemented in Simulink. The car selected for validation is Volvo xc2019 SUV and the trailer selected is shown in the image below. 


![trailer2](https://user-images.githubusercontent.com/63832061/86286394-fc01ce80-bbab-11ea-939c-d5015dcbe779.PNG)


The dimensions of the volvo xc2019 can be found [here](https://github.com/lfc-256/ControlBDA/blob/master/External/Knowledg_sharing/CAR%20PARAMETERS.pdf).


The jackknife resctriction was added to the Simulink model. The restriction anticipate some impact from the trailer to the car when the car describes a curved trajectory. The sections [Trailer Tongue](https://github.com/lfc-256/ControlBDA/wiki/Model-differential-equations#trailer-tongue) and [Jackknife restrictions](https://github.com/lfc-256/ControlBDA/wiki/Model-differential-equations#jackknife-restrictions) describe the parameters considered for the jackknife 

The next figures are the result of simulations to validate the model. The image shows 4 plots. 
*  First plot, shows the angle of the manoeuver. 
* Second plot, shows angle of the hitch, jackknife angle and the restriction. 
* Third plot, shows two lines representing the car and trailer.Both move according to the model. 
* The last plot,shows the displacement of cart and trailer, but now with squares that representing the car and trailer.
 
1. Straight trajectory simulation with a speed of approximately 10km/h with an 80% tolerance for jackknife angle.

Forward driving.
![straight_positive](https://user-images.githubusercontent.com/63833462/86988948-00eff080-c15f-11ea-8ef6-4fe9fb25ffc9.png)

Backward driving.
![straight_reverse](https://user-images.githubusercontent.com/63833462/86988980-0d744900-c15f-11ea-86f4-2ff1e4dd5e9d.png)

2. Winding trajectory  simulation with a speed of approximately 10km/h and Steering angle of 25° with an 80% tolerance for jackknife angle.

Forward driving.
![winding_positive](https://user-images.githubusercontent.com/63833462/86989005-17964780-c15f-11ea-9848-ff5e09605148.png)

Backward driving.
![winding_reverse](https://user-images.githubusercontent.com/63833462/86989018-21b84600-c15f-11ea-9478-aa4f79711013.png)

In both simulations the results are as expected according to the model used.
### Trailer Tongue
There are 3 main styles of tongue
* The straight tongue
* The Compound tongue
* The "A" frame tongue
The longer a tongue can be (to a point where the tongue weight becomes excessive) the more smoothly and stable the trailer will travel. It will also be more responsive and forgiving when reversing.
Short tongue trailers are prone to rapid and sometimes unexpected turning, slight movements of the towing vehicle can put the trailer into a jackknife in a moment of inattention.

Most trailer manufacturers have their own standard length for a given size of trailer based on experience, trailer stability, turning and reversing responsiveness, axle position and the trailers maximum load capacity.

Trailer tongues need to be at least as long as half the tow vehicles width. Most cars and SUVs’ range between 5' (60" or 1.52m) to 6 1/2' (78" or 1.98m) so the minimum length of tongue needs to be half of this plus a little bit more (say 8-12" or 0.203-0.304m) to gain a margin of clearance when turning and to add stability to the trailer. Many designers make tongues at 30" to 36" (0.76 to 0.91m), but it seems to be the sweet spot when the tongue gets to the 40" to 48" length (1.01 to 1.21m).

In summary, we can set the trailer tongue length (g) between **30" to 48"** (0.76 to 1.21m).
In the following images you can see some examples of the measurement of trailer tongues.

![trailer3](https://user-images.githubusercontent.com/63832061/86286347-e7253b00-bbab-11ea-99c8-87fe03827554.PNG)
![trailer2](https://user-images.githubusercontent.com/63832061/86286394-fc01ce80-bbab-11ea-939c-d5015dcbe779.PNG)
![trailer1](https://user-images.githubusercontent.com/63832061/86286416-06bc6380-bbac-11ea-9b1e-76be91eff347.png)
### Jackknife restrictions
To prevent a possible collision with trailer and vehicle called event jackknife a solution is keep trailer restricted in range of angle movement from hitch. This angle are directly dependent from trailer width (**W**) and trailer tongue length (**g**).
The size of Cargo Trailer and Utility Trailer are showing in the two images below.

![Table1](https://user-images.githubusercontent.com/57429237/86169605-83354080-badf-11ea-964b-3524a04f05bf.png)
![Table2](https://user-images.githubusercontent.com/57429237/86169732-abbd3a80-badf-11ea-8ed7-af5de5e57579.png)

We can obtain the relation of the tongue length and width of trailer, finding the geometrically jackknife angle (in degrees).
Using the equation:
![Equation](https://user-images.githubusercontent.com/57597627/86279946-83e1db80-bba0-11ea-81e9-6e293821b471.png)

The variation of tongue length trailer increases in 1'', from 30'' to 48''. The maximum and minimum jackknife angle is highlighted in yellow.
We can find the worst case scenario for width and tongue length trailer variation showing in the next table.

![Table_jkk](https://user-images.githubusercontent.com/57597627/86279031-fc479d00-bb9e-11ea-876d-fc0d013a6554.png)


