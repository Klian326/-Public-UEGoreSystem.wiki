## Locate your Character class

Locate the Blueprint class you want to use with this plugin, any Actor is supported (not just Character class) as long as it owns a skeletal mesh component which will be the target mesh for the system.

In my case, I'm gonna use a fresh new Character class:

![image](https://user-images.githubusercontent.com/48155922/155356613-20124531-9b4c-47b7-bc85-7b79490abf3a.png)

## Add the GoreSystemComponent

Add the "GoreSystemComponent" like any other ActorComponent!

![image](https://user-images.githubusercontent.com/48155922/155357255-ae3f75fe-f03f-41fd-a500-e65f6858544f.png)

## [Optional] Initialize "GoreSystemComponent"

The component will automatically look for a "SkeletalMeshComponent" inside his owning actor but you can manually set which Skeletal Mesh should be affected by the system using the function "Init"

![image](https://user-images.githubusercontent.com/48155922/155357770-e64b5f2e-3cbf-44e5-af65-ab288a01f3b1.png)

## Fill the data structure

![image](https://user-images.githubusercontent.com/48155922/155359197-c805a89c-9c2b-46ec-af3c-1006be7e785d.png)

## UEGoreSystemHit

This struct contains 3 fundamental parameters needed for the system to work properly.
The data you decide to feed into the system is up to you. Most of the time a Trace or Physical Hit Event is the most preferible way to gather those data.

![image](https://user-images.githubusercontent.com/48155922/203402004-5eeba851-bc39-44b5-8fa6-288fa6c17ca2.png)

* **BoneName** = Name of the bone you're damaging
* **Location** = The exact spot your damage landed
* **Normal** = Normal of the surface you hit

## Apply Gore Damage Function

This is the main fuction you should use to handle damage to your character.

![image](https://user-images.githubusercontent.com/48155922/203403120-7ba90c50-a219-4b85-9556-78a753662ef7.png)

Each bone has its set of variables you can customize, like [HealthMap](https://github.com/Klian326/UEGoreSystem/wiki/2.-Fill-the-Data-Structure#healthmap), [DamageMultiplierMap](https://github.com/Klian326/UEGoreSystem/wiki/2.-Fill-the-Data-Structure#damagemultipliermap) and [IgnoreIsDead](https://github.com/Klian326/UEGoreSystem/wiki/2.-Fill-the-Data-Structure#ignoreisdead).
Those informations will be taken in account by the system when you use this function.

### Inputs
* **In_Damage** = Base damage you want to apply
* **In_IsDead** = Notify the system if this character is dead (easy to integrate with your game's damage system)
* **In_DetachmentForce** = Impulse force the system will apply to the limb when detached. The direction of this impulse depends on the normal given
* **In_BoneHit** = [Data structure](https://github.com/Klian326/UEGoreSystem/wiki/1.-Starting-with-the-Gore-System#uegoresystemhit) containing base informations about the damage location

### Outputs
* **NewBoneHealth** = Health after the specified bone received damage. It's **[CurrentBoneHealth - (DamageIn * [DamageMultip](https://github.com/Klian326/UEGoreSystem/wiki/2.-Fill-the-Data-Structure#damagemultipliermap))]**
* **DamageApplied** = The total damage applied to your bone. It's **[DamageIn * [DamageMultip](https://github.com/Klian326/UEGoreSystem/wiki/2.-Fill-the-Data-Structure#damagemultipliermap)]**
* **ReturnValue** = It will return false if the bone you're trying to destroy is not on contained in [BodyMap](https://github.com/Klian326/UEGoreSystem/wiki/2.-Fill-the-Data-Structure#bodymap)

## DestroyBones

This function will batch-destroy a list of bones, ignoring any variable related to health status of those bones.
The function will return false if no bone can be destroyed.

![image](https://user-images.githubusercontent.com/48155922/203406748-f15c79cb-c2bc-4ee0-b276-af8b74007328.png)

It's pretty much a simplified version of [Apply Gore Damage](https://github.com/Klian326/UEGoreSystem/wiki/1.-Starting-with-the-Gore-System#apply-gore-damage-function) for multiple bones.
You can also use its variant for a single bone

![image](https://user-images.githubusercontent.com/48155922/203408008-8c65125d-3169-4abf-ad69-d8e0e54d78eb.png)


## OnBoneBroken

This is a simple event dispatcher that will fire every time a new bone is broken, returning its name

![image](https://user-images.githubusercontent.com/48155922/203407660-5a93fcd4-7208-41ec-96de-e4b629aaa988.png)

