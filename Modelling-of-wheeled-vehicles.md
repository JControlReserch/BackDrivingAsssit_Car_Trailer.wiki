## Kinematics Bicycle Model

### In this page we develops the Kinematics Bicycle Model

This model has a great response with the vehicle motion in normal driving conditions. The model has long been used because of its simplicity and adherence to the nonholonomic constraints of a car (it is assumed the vehicle operates on a 2D plane).

Front Wheel Steering Model.- The front wheel orientation can be controlled relative to the heading of the vehicle. 


To analyze the kinematics of the bicycle model is selected a reference point X, Y on the vehicle wich can be placed at:
* The center of the rear axle
* The center of the front axle
* The center of gravity (CG)

![Reference Points of the Kinematic Bicycle Model](https://miro.medium.com/max/1400/1*HqL41nnKnn99tAI7nlJk8Q.png)

### Kinematic Ecuations with a reference point X, Y at rear axle. 

![](https://miro.medium.com/max/1198/1*X43uFcD2_D_tMiZ6v6NPiA.png)

The elements of the image above are:
* Points xr, yr: The location of the rear axle reference
* θ (Theta): Heading of the bicycle
* L: Length of the bicycle (Measured between the two wheel axles)
* 𝛿 (Delta): Steering angle for the front wheel
* v (velocity): Points in the same direction as each wheel

![](https://miro.medium.com/max/1244/1*fQ_x52-TsFIn8OpKpqWRgA.png)

When applying Instantaneous Center of Rotation (see the image above) the following values are obtained.

* ω (Omega): Rotation rate of the bicycle
* θ (Theta): Heading of the bicycle
* Points xr, yr: The location of the rear axle reference
* ![f6] : Velocity component of the reference point in the x direction
* ![f7] : Velocity component of the reference point in the y direction


![f1]

![f2]

![f3]

![f4]

![f5]


### Kinematic Ecuations with a reference point X, Y at front axle. 

![](https://miro.medium.com/max/1154/1*quYLIB8xnQhziE6tNnohyA.png)

When applying Instantaneous Center of Rotation (see the image above) the following values are obtained.

* ω (Omega): Rotation rate of the bicycle
* θ (Theta): Heading of the bicycle
* Points xf, yf: The location of the rear axle reference
* ![f8] : Velocity component of the reference point in the x direction
* ![f9] : Velocity component of the reference point in the y direction

![f10]

![f11]

![f12]

### Kinematic Ecuations with a reference point X, Y at  the center of gravity.

![](https://miro.medium.com/max/1022/1*xPrzxv8Pwhj6j9Sx0faCLg.png)

When applying Instantaneous Center of Rotation (see the image above) the following values are obtained.

* ω (Omega): Rotation rate of the bicycle
* θ (Theta): Heading of the bicycle
* β (Beta): Slip angle
* Points xc, yc: The location of the rear axle reference
* ![f13] : Velocity component of the reference point in the x direction
* ![f14] : Velocity component of the reference point in the y direction

![f15]

![f16]

![f17]


## The general _n_-trailer
The _n_-trailer system, i.e. a mobile robot pulling an arbitrary number of trailers is a typical example of system in which the nonholonomic kinematic constraints, due to the assumption of rolling without slipping of the wheels, play a determinant role. The configuration of the system is given by two position coordinates and _n_+1 angles and, normally, two are the available inputs, representing the steering and translational actuators of the pulling cart. The number of trailers can be increased at will: adding a trailer simply means adding a nonholonomic constraint to the system or, equivalently, an orientation angle to the configuration space.

The usual model for the pulling cart and for the trailers consistes of a single axle with two wheels that are assumed parallel, neglecting, in the steering pair, the difference due to the fact that rotations must occur around a single center of rotation. Each axle is hitched to the preceding trailer by means of a rigid bar. Every axle is hitched exactly in the middle of the axle in front of it, i.e. only axle-to-axle connection are present. We will call this the _standard n_-trailer problem. The peculiarity of this kind of system is that its nonholonomic structure, which "permits" controllability even if the system is underactuated, is directly visible in the model formulation as a collection of nonholonomic constraints on the velocity. In geometric terms, the _n_-trailer can be seen as an higher order contact manifold whose defining functions are the set of non-integrable one forms corresponding to the velocity constraints on the wheels. The resulting system can be converted into a particular canonical form, called chained form for which the handling of the problems result simplified. Although nonlinear, it has an underlying linear structure, reminiscent of the Brunovsky normal form. Since it was introduced, the chained form has been extensively used to treat all of the relevant control problems of the nonholonomic systems.

In many practical situations, the standard n-trailer is not a realistic configuration: in fact, to improve maneuverability or due to the cumbersome shape of the trailer body, it happens that a trailer can be attached not exactly in the middle of the preceding axle but at a positive distance from it. When one or more trailers present off-hitching, we will name the system _general n_-trailer. Examples of such systems are the truck and trailers that we normally see on our highways or a real car pulling a trailer, or special articulated vehicles. The general n-trailer problem is known not to be flat because the off-axle hitches introduce irregularities.

![generalntrailer](https://user-images.githubusercontent.com/63832061/81509376-cdfcbe00-92cf-11ea-8345-d75e7f143fb3.PNG)

## Model Validation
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

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{\theta}=\omega=\frac{v}{R}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=tan\delta=\frac{L}{R}
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{\theta}=\omega=\frac{v}{R}=\frac{vtan\delta}{L}
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{x_r}=vCos\theta
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{y_r}=vSin\theta
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{x_r}
[f7]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{y_r}
[f8]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{x_f}
[f9]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{y_f}
[f10]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{\theta}=\omega=\frac{vSin\delta}{L}
[f11]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{x_f}=vCos(\theta\+\delta)
[f12]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{y_f}=vSin(\theta\+\delta)
[f13]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{x_c}
[f14]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{y_c}
[f15]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{\theta}=\omega=\frac{vCos\beta\tan\delta}{L}
[f16]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{x_c}=vCos(\theta\+\beta)
[f17]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{y_c}=vSin(\theta\+\beta)


