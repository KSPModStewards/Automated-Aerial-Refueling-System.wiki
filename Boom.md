# **Boom**

![](https://i.imgur.com/CReViaN.png)
![](https://i.imgur.com/Ku3kP7U.png)

This is the basic structure of a Boom

***

![](https://i.imgur.com/ZIeqaMX.png)

**Base**

No moving part

***

![](https://i.imgur.com/NoIHbfh.png)

**Hinge**

Moveable, controlled by module `FuelBoom`

Hinge and the following structure will rotation based on its Transform

The name must be `Hinge`

***

![](https://i.imgur.com/NoIHbfh.png)

**Rod**

An object carries `Animation` component

***

![](https://i.imgur.com/NoIHbfh.png)

**Probe**

An empty object(I don't know why there is an object like this, it is not necessary)

***

![](https://i.imgur.com/s4I6PIz.png)

**Wing**

Moveable part, controlled by animation

***

![](https://i.imgur.com/97Qx3pX.png)

**tube**

Moveable part, controlled by animation

***

![](https://i.imgur.com/fA2FIBV.png)

**Trigger**

An object carries a `Collider`

Scale is `(0,0,0)` when tube is stowed

Scale become `(1,1,1)` after extending as shown below(Remove the front part)

![](https://i.imgur.com/eYGQ8zK.png)

***

![](https://i.imgur.com/oTgwXEV.png)

After the animation execution

***

**CFG**

```
MODULE
{
	name = FuelDrogue
	hasDeployAnimation = true
	deployAnimName = **Your Animation Name**
}
MODULE
{
	name = FuelBoom
}
MODULE
{
	name = IsAARSpart
	ShowLog = true
	Broken = false
}

```	