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


## Vehicle-trailer model

The model of the vehicle + trailer was obtained from the publication [_"Back Driving Assistants for Passenger Cars with Trailer"_](http://wolfgang-reinelt.de/papers/LundquistR_2006_SAE.pdf) written by Christian Lunquist, Wolfgang Reinelt y Olof Enqvist in 2006. 
The model used described the movement of the vehicle, it's commonly known as Bicycle Model. This is from two middle points (**P_0** y **P_1**) located in the front and rear axle you can analyze the movements it makes. See figure below.

![image](https://user-images.githubusercontent.com/57597627/87144302-2703b680-c26d-11ea-96e6-23585eb047df.png)

The front wheel of the car will be referred to as body 0, the car as a body 1 and the trailer as a body 2. See figure below.
![image](https://user-images.githubusercontent.com/57597627/87148403-ef4c3d00-c273-11ea-8257-95b72a7a92bd.png) 

The position of body _i_ in the plane is specified by the global coordinates of the origin _P_i_. The point _P_0_ on body 0 is fixed in the _L_1_ frame. The point _Q_1_ concide with the point _Q_2_ on body 2.  See figure below.

![image](https://user-images.githubusercontent.com/57597627/87149825-9500ab80-c276-11ea-90ea-d138509aaaca.png)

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


