Atlas (Bossart) Performance calculations
----------------------------------------
The atlas launch vehicle uses a stage and half design so the process to calculate its Δv capability is more complicated than for a standard launch vehicle like the Titan II. A stage and half rocket has two flight phases, the booster phase (before the booster skirt jettison) and the sustainer phase. The Δv capability depends on the payload mass AND the propellant burned by the sustainer phase while in standard rockets the Δv capability depends only on the payload mass.

![](https://i.imgur.com/UymS4E6.png)

First let's understand the information in this chart.
* On the horizontal axis we have the _payload mass_ in tons (same unit as ksp). It includes everything that goes on top of the rocket (spacecraft, upper stage, fairing, decoupler and so on).
* On the vertical axis we have the _Fuel burned by sustainer phase_ as a percentage of the total fuel in the Atlas rocket. (it does not include the upper stage!)
* On the vertical axis to the right we have the _Skirt jettison time_ in seconds after launch, pretty self explanatory.
* The colorful contours show the delta v.
* We have 4 diagonal lines, each showing the TWR before and after booster skirt separation. Set up your rocket so it would be between to the TWR = 1 line (solid line) and the TWR = 4 (upper dashed line), this way you maximize the delta v without having a small TWR after separation.

You can find a detailed manual describing how to read these maps using a graphic method in the following link. 

[Atlas Performance Analysis](https://www.dropbox.com/s/lz9xn5vmy4uvi1z/Atlas%20Performance%20Analysis.pdf?dl=0)

It is highly recommended to read the Atlas performance manual before using the Δv maps. The manual also describes the mathematical procedures used to calculate the Δv capability. It is not necessary to understand the mathematics used to create the maps, but some users might want to know it. (It’s not rocket surgery) 

the Δv maps all have quite big dimensions (9000 x 3000), so it is recommended to open them in a new tab.

ICBM Generation (XLR-89-1)
-------------------------
The first Atlases were derived directly from ICBMs. Reduce the booster engines thrust to 90%

**Atlas-B**
Construction: B T

![](https://i.imgur.com/WpxufbC.png)

**Atlas-D**
Construction: B M T

![](https://i.imgur.com/LkZq0wd.png)


First Generation (LR79-5)
-------------------------

**LV-3A & LV3-B**
Construction: B M T

![](https://i.imgur.com/zQCnPpS.png)

**LV-3C**
Construction: B M M

![](https://i.imgur.com/1enYwhE.png)

**LV3-D**
Construction: B M C(1.5m conical adapter)

![](https://i.imgur.com/719LXKS.png)

First Upgrade (LR79-7)
--------------------------
**SLV-3**
Construction: B M T

![]

**SLV-3A**
Construction: B M S T

![]

**SLV-3B**
Construction: B M M

![]

**Atlas I**
Construction: B M M S

![]

Second Upgrade (RS56-OBA)
--------------------------

**Atlas II**
Atlas II is recommended for high energy orbits.
Atlas II has a very narrow payload range due to its large amount of propellant (LFO). Without boosters, it can only lift 3.6t payload, anything heavier than that would result in a very small TWR at launch. However, its Centaur-II upper stage is very efficient, which substantially increase the delta-v budget.
The delta V difference between the Atlas II and Atlas IIA isn't very big as the payload fairing mass IS included in the payload mass.
without upper stage:


**Atlas IIAS**
Atlas IIAS - without upper stage.
In this map, the payload mass includes the upper stage and fairings.
![](https://i.imgur.com/ITFqUJI.png)


**Atlas III**
This one doesn't use a stage and half design, so KSP can calculate its delta V  accurately.