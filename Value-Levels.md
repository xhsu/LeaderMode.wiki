# Damage
* Formula: `f(x) = POWER(1.4, x) * 20`
* **LUNA**: As for the exponential model, perhaps we can use a formula: `damage * (base ^ -distance)`
* In that case, we can have some beautiful curve. For example, let the base equal 1.0013873, the damage will be halved at 500.
* Halved point formula: `root[distance](2)`

|Damage|Level|Description|
|:-:|:-:|:--|
|20~27|1|Low|
|28~38|2|Moderate-low|
|39~54|3|Moderate|
|55~76|4|Moderate-high|
|77~107|5|High|
|108~151|6|Extremely High|

# Mobility/Reload time
* The baseline of reload time, i.e. this _Extremely High_ time is defined by the sum of _Draw_ and _Holster_.
> **_Gaz_**: Remember - switching to your pistol is always faster than reloading. All right Soap, come this way. Using your knife is even faster than switching to your pistol. Knife the watermelon.

|Time|Level|Description|
|:-:|:-:|:--|
|3.5|1|Low|
|3.08|2|Moderate-low|
|2.66|3|Moderate|
|2.24|4|Moderate-high|
|1.82|5|High|
|1.4|6|Extremely High|

# Precision/Spread
* When it applies to pistols, multiply by 10.
> Aiming: `-75%`  
> Ducking: `-25%`  
> Standing: `0%`  
> Walking: `+100%`  
> Jumping: `+400%`  

|Spread|Level|Description|
|:-:|:-:|:--|
|<0.0025|1|Extremely High|
|0.0025~0.01|2|High|
|0.01~0.0175|3|Moderate-high|
|0.0175~0.025|4|Moderate|
|0.025~0.0325|5|Moderate-low|
|0.0325~0.04|6|Low|