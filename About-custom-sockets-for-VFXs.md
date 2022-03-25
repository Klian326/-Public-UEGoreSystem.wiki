
# Decoration sockets

As described in the [Data Structure](https://github.com/Klian326/UEGoreSystem/wiki/2.-Fill-the-Data-Structure#bodymap) page, the GoreSystemComponent will spawn a list of Decoration Meshes (both Static and Skeletal are supported) attached to the "parent" skeletal mesh component once a limb is detached.

It is important to follow some simple rules to use this feature of the plugin:

## Use custom sockets

Using custom sockets will allow you to use the editor's tools to set the correct transforms for your decoration meshes.

![image](https://user-images.githubusercontent.com/48155922/155402709-422c829d-6df1-4a05-b6b6-da8a0ce4d717.png)

Open your skeletal mesh asset and select **THE PARENT BONE** of the bone you are setting up (ie. your bone is "upperarm_r", select "clavicle_r") and add a new socket.

![image](https://user-images.githubusercontent.com/48155922/155403549-61948eb1-df94-4072-8fc0-855f877815b7.png)

Rename your socket as you wish, in my case i added "_deco" as suffix for each bone name.
Now you can select a preview asset and tweak location, rotation and scale of your socket to fit your model.

Remember, you can use as many socket you wish if you have to handle multiple models with the same skeleton.

![image](https://user-images.githubusercontent.com/48155922/155403926-991a08fb-ba81-49f8-b972-556dc5dcee52.png)

## Example video [Metahuman skeleton]

### [DecoMesh Sockets Video](https://youtu.be/3_AuTNyB4vU)

# Spill sockets

The system will automatically calculate the blood emitter's (spilling blood) location and rotation, but if you're not happy with the result you can manually set a custom socket with the correct transform relative to the affected bone.

Differently from Decoration Sockets, you'll need to **add your custom socket directly to the interested bone**.

Rename the socket with **the same name of the interested bone followed by "_spill"**, for example if you're setting up the socket for the "upperarm_r", you'll need to rename your socket "upperarm_r_spill"

![image](https://user-images.githubusercontent.com/48155922/160115160-94515741-c4c9-413e-8947-bd77aa7da88d.png)

You can add a preview mesh/vfx attached to your socket, this could be helpful to easily set the correct transform.

![image](https://user-images.githubusercontent.com/48155922/160115302-2f3ac6a9-4caa-438b-9860-81b70bd019d0.png)
