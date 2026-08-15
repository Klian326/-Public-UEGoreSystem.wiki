# Reviews and older Q&A

Marketplace reviews and a set of questions that came up often while the wiki was still thin. The answers below are written out; the screenshots are the originals.

For current setup issues start with [Troubleshooting](Troubleshooting).

---

## Short answers (the “hot questions”)

**Do I have to cut the mesh in Blender?**  
No. That is only for pre-cut limb assets. Auto dismemberment clones the whole mesh. You do not sew sections back together in auto mode.

**Can I use Mixamo / a custom skeleton?**  
Yes. You need a `root`, a Physics Asset, and an AnimBP parented to `UEGoreSystemAnimInstance` with a Pose Snapshot. [Video](https://youtu.be/Sef1XSLfpe4).

**Why is `ApplyGoreDamage` not detaching?**  
The bone must be in Body Map, health must reach 0, and `Is Dead` must be true (unless the bone is in Ignore Is Dead).

**Can I break a detached limb again?**  
No. The flying piece is a new component. You also cannot break a parent after a child in that chain is already gone.

**Lyra limbs are invisible.**  
Call `SetVisualMeshComponent` when cosmetics change. [Lyra](4.-Procedural-Control-Rig#invisible-limbs).

**Blood stays after the Lyra dissolve.**  
`DestroyAllAttachedGoreFXs`, then deactivate the component.

**The weapon disappears.**  
You broke `hand_r` / `upperarm_r`. Leave those bones out of Body Map.

---

## Positive reviews

![Review](https://user-images.githubusercontent.com/48155922/213780730-958578ac-638c-468b-a55d-f8516a9e6bb7.png)
![Review](https://user-images.githubusercontent.com/48155922/213780766-fcb688a2-0844-468e-80eb-3d2f4add2dba.png)
![Review](https://user-images.githubusercontent.com/48155922/213780787-37e67c49-3d9d-4319-91c9-6eefbaf2613e.png)
![Review](https://user-images.githubusercontent.com/48155922/213780811-23981959-399f-48e8-bd41-53841c81f8ab.png)
![Review](https://user-images.githubusercontent.com/48155922/213780844-a591bbc9-7b20-4912-a8df-70cd22c3a220.png)
![Review](https://user-images.githubusercontent.com/48155922/213780867-a1171949-1cf9-4811-bed0-a6f650cf9f1b.png)
![Review](https://user-images.githubusercontent.com/48155922/213780920-4d151a22-7e45-4980-af5d-ecea6a765977.png)
![Review](https://user-images.githubusercontent.com/48155922/213780936-00e52aee-ca51-4ca9-af5a-9aff280673a2.png)
![Review](https://user-images.githubusercontent.com/48155922/213780964-e14f3feb-3a2e-45e9-b966-c0f549455ca5.png)
![Review](https://user-images.githubusercontent.com/48155922/213780987-ee158b2a-ba15-4834-9f5a-04326556ae88.png)
![Review](https://user-images.githubusercontent.com/48155922/213781065-708587fe-8f8e-4e46-8e35-3985c26392f3.png)
![Review](https://user-images.githubusercontent.com/48155922/213781089-d9aed79c-fbd9-4cc1-af2d-cd8077d548b7.png)
![Review](https://user-images.githubusercontent.com/48155922/213781129-c9cb711a-3c7f-4e76-b555-0c358b448459.png)

---

## Critical reviews

These were fair. The pages in this wiki exist so the same gaps are covered in writing: AnimBP parent class, Physics Asset bodies, `Is Dead`, Lyra visual mesh, and Mixamo root.

![Review](https://user-images.githubusercontent.com/48155922/213781202-6e8ce81a-5292-4458-9794-2bd56e12f15d.png)
![Review](https://user-images.githubusercontent.com/48155922/213781234-b888d382-1e65-4066-b3c5-761b878be652.png)
![Review](https://user-images.githubusercontent.com/48155922/213781266-3f625998-d36e-4d78-823a-9de2dc756142.png)

---

## Original question screenshots

The reply under the first image is to the **question body**, not the title: you do **not** need to sew the mesh if you use auto-dismemberment.

![Q](https://user-images.githubusercontent.com/48155922/213781820-1f68c48b-fd69-4808-8d97-30a2dc573ca3.png)

![Q](https://user-images.githubusercontent.com/48155922/213781437-b0bec193-945f-496f-9667-1097fa003873.png)
![Q](https://user-images.githubusercontent.com/48155922/213781487-5ed56f81-5c31-4fbe-bd96-00920474b0c4.png)
![Q](https://user-images.githubusercontent.com/48155922/213781511-699fb3c2-6074-4477-9b89-a8713621ebe9.png)
![Q](https://user-images.githubusercontent.com/48155922/213781542-fae04570-b29b-49f8-801b-ac3b6f60567b.png)
![Q](https://user-images.githubusercontent.com/48155922/213781617-312fff3a-5136-428c-b519-6034fba79da4.png)
![Q](https://user-images.githubusercontent.com/48155922/213781649-58071a21-bcfd-4b06-b9ee-aea846894573.png)
![Q](https://user-images.githubusercontent.com/48155922/213781741-a8cd7e0b-cf1c-477c-88c7-67fee8eb7e09.png)
