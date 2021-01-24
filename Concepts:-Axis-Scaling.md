For several years I thought the axes on the original SpaceOrb were scaled individually, and thought the scaling itself was a straightforward cubic scaling.  I owe some gratitude to Tindie user Barful, who was unsatisfied with the feel and inspired me to seek out the original designer of the spaceorb's curves, who had this to say:

> Here is the curve I came up with:
> Any values greater than 1.0, Y = X
> For values between 0.0-1.0:
>    The SpaceOrb 360 curve is Y = 0.5*(X^3 + X^2) which is the curve I developed
>    Other Spaceball devices used Y = X^2.45 developed by John Hilton

> I believe both curves are nearly identical, but that should be historically accurate. The curve should look like this. Notice it goes linear for values 
> greater than 1.0

![SpaceOrb scaling curve](https://github.com/thingotron/orb9k_circuitpython/blob/master/doc/images/orb_curve.png?raw=true)

What I've been doing *even more wrong* for many years:

> One major detail I forgot to mention is that we did vector tuning, 
> not individual axis tuning. We tuned the translation vector and rotation 
> vector separately, and they were each tuned using the same method. 
> The X and Y from my previous email is the magnitude of the vector. 
> For each vector (translation and rotation) we computed the length of 
> the vector (X) and then computed the desired length of the vector (Y)
> using the equations from my previous email, normalized the input 
> vector and scaled it by Y. Make sense?