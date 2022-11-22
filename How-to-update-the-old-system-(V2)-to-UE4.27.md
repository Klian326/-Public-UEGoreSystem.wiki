In this page I'll show you how to update any plugin to a newer version of Unreal Engine (if compatible).

## 1. Create a new project (UE 4.27)

Setup your project as you with. You can even chose "Blueprint" as setting, you don't need a C++ project.

![image](https://user-images.githubusercontent.com/48155922/155253705-4a276c02-251a-4ea4-945d-d25157f71920.png)

## 2. Download the plugin (UE 4.26)

Download the plugin for UE4.26

![image](https://user-images.githubusercontent.com/48155922/155252186-666248ef-90dd-42c4-bd9a-1b961e75f58b.png)

## 3. Copy the plugin into your project folder

1. Go to "...\EpicGames\UE_4.26\Engine\Plugins\Marketplace\"
2. Copy the plugin folder "KlianGorePlugin"
3. Go into your project folder and create a new folder called "Plugins" if it doens't exist
4. Paste "KlianGorePlugin" into that folder

![image](https://user-images.githubusercontent.com/48155922/155252871-9a82aa48-89b8-483c-8ebe-3d1be7cab8e4.png)

## 4. Change "EngineVersion" parameter

1. Go to "[yourproject]\Plugins\KlianGorePlugin\"
2. Open the file "KlianGorePlugin.uplugin" with the text editor
3. Change "EngineVersion": "4.26.0" to "EngineVersion": "4.27.0"

![image](https://user-images.githubusercontent.com/48155922/155252936-016121f7-2b7e-458d-a934-48056d7e1d03.png)

## 5. Automatically recompile the plugin

![image](https://user-images.githubusercontent.com/48155922/155253320-a4866062-e8ac-459d-b48a-5f934329a96f.png)

![image](https://user-images.githubusercontent.com/48155922/155253893-2b1a21ff-f7b8-4224-95b3-f521ee870104.png)

## 6. Enjoy!


