<p align="center">
  <img src="https://user-images.githubusercontent.com/31132987/78310953-c23f0e80-754f-11ea-972a-0d55f31e4f3d.png">
</p>

Launchers can be stacked up to increase their power.  
The _max amount of stackable launchers_ is **4**. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/31132987/78309969-ccabd900-754c-11ea-86ed-ae5672b8027f.gif">
</p>


Keep in mind that the top launcher is the _main_ one and it is responsible for setting the base force multiplier. That basically means that using a Powered Launcher on top of a Normal Launcher is more effective than using a Normal one on top of a Powered one. 

To activate a launcher a redstone pulse is needed. Falling on a launcher will prevent the player from taking any damage, even if crouching. However, it is important to remember that because of the way Minecraft manages blocks borders, falling onto the extreme border of the block may cause the player to actually take fall damage.

Launchers can move only if they are retracted and the block position above is not occupied.

## Launcher

![launcherRecipe](https://user-images.githubusercontent.com/31132987/78308522-fc58e200-7548-11ea-9195-2e9faa4cc247.png)   

_Base force:_ **1.25**   
_Stack power percentage:_ **33.5%**    
_Effective stack force:_ **0.41875**  

***

## Powered Launcher

![PLauncherRecipe](https://user-images.githubusercontent.com/31132987/78308525-fcf17880-7548-11ea-815f-bc45d9f1a1ad.png)   

_Base force:_ **2.125**   
_Stack power percentage:_ **29.75%**   
_Effective stack force:_ **0.63218**  

***

## Extreme Launcher

![exLauncherRecipe](https://user-images.githubusercontent.com/31132987/78308521-fbc04b80-7548-11ea-8a37-7ad6fe9a3193.png)  

_Base force:_ **2.95**   
_Stack power percentage:_ **27.5%**  
_Effective stack force:_ **0.81125**     

***

* _**Base force:**_ it represents the base force applied  
* _**Stack power percentage:**_  it represents the percentage of the base force that gets applied when the launcher is stacked  
* _**Effective stack force:**_  it represents the effective force added when the launcher is stacked (baseForce x stackPowerPercentage)  

 

## Example of a stack force calculation  
Given the following stack (starting form the top Launcher): 
1. Powered Launcher   
2. Extreme Launcher   
3. Extreme Launcher
4. Launcher  
    
With **Fi** as the force applied by the i-esim launchers, the total force **Ft** can be calculated as follows:    
* The main launcher is the top one, the number 1, it means that it applies its base force --> *F1 = 2.125*   
* The second and the third apply their effective stack force, both are extreme launchers --> *F2 = F3 = 0.81125*   
* The last one is a normal launcer and it applies its effective stack force --> *F4 = 0.4175*    


*Ft = F1 + F2 + F3 + F4 = 4.165*

Because of the obviously non linear gravity implementation in Minecraft and because of the numerous possible configurations of Launcher stacks, it is difficult to implement a correspondence between the force applied and the number of vertical blocks travelled. That basically means: test various configurations in order to find the best one for your current situation!
