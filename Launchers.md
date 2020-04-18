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
_Effective stack multiplier:_ **0.41875**  

***

## Powered Launcher

![PLauncherRecipe](https://user-images.githubusercontent.com/31132987/78308525-fcf17880-7548-11ea-815f-bc45d9f1a1ad.png)   

_Base force:_ **2.125**   
_Stack power percentage:_ **29.75%**   
_Effective stack multiplier:_ **0.63218**  

***

## Extreme Launcher

![exLauncherRecipe](https://user-images.githubusercontent.com/31132987/78308521-fbc04b80-7548-11ea-8a37-7ad6fe9a3193.png)  

_Base force:_ **2.95**   
_Stack power percentage:_ **27.5%**  
_Effective stack multiplier:_ **0.81125**     

***

* _**Base force:**_ it represents the base force applied  
* _**Stack power percentage:**_  it represents the percentage of the base force that gets added to the stack multiplier when the launcher is stacked  
* _**Effective stack multiplier:**_  it represents the effective force added when the launcher is stacked (baseForce x stackPowerPercentage)  

***


### Example of a stack force calculation  
  
Given the following stack (starting form the top Launcher): 
1. Powered Launcher   
2. Extreme Launcher   
3. Extreme Launcher
4. Launcher  

The base force **Fb** is applied by the top launcher, the number one, so *Fb = 2.125*.    
Now, with **Stot** as the total stack multiplier starting at 1: *Stot = 1*, each stacked launcher (starting so from the second) will add its own stack multiplier to *Stot*:       
* Numbers 2 and 3 are Extreme Launchers, so they both add the same multiplier -> 
*Stot += 0.81125 + 0.81125 = 2.6225*     
* Number 4 is a Normal Launcher -> *Stot += 0.41875 = 3.04125*   

To obtain the final force **Ftot**, the base force is multiplied by the stack multiplier:  
*Ftot = Fb x Stot = 2.125 x 3.04125 = 6.4626*   

### Height table
The following table can be used to approximate the height that can be reached with a certain force:   
 
Column 1: *force*   
Column 2: *height in blocks*   
Accuracy: *+- 2 blocks*     

![velocity_blocks](https://user-images.githubusercontent.com/31132987/79651258-9f4c6580-81b1-11ea-8fd2-d24f34d20833.PNG)




