# How to update the old system (V2) to UE 4.27

This page shows how to move a Marketplace plugin to a newer Unreal Engine version when the builds are compatible. The example is **4.26 → 4.27**.

## 1. Create a new project (UE 4.27)

Set the project up as you wish. A **Blueprint** project is enough; you do not need C++.

![New project](https://user-images.githubusercontent.com/48155922/155253705-4a276c02-251a-4ea4-945d-d25157f71920.png)

## 2. Download the plugin (UE 4.26)

Download the plugin build for UE 4.26.

![Download](https://user-images.githubusercontent.com/48155922/155252186-666248ef-90dd-42c4-bd9a-1b961e75f58b.png)

## 3. Copy the plugin into your project folder

1. Go to `...\Epic Games\UE_4.26\Engine\Plugins\Marketplace\`
2. Copy the folder **KlianGorePlugin**
3. In your project folder, create **Plugins** if it does not exist
4. Paste **KlianGorePlugin** there

![Copy the plugin](https://user-images.githubusercontent.com/48155922/155252871-9a82aa48-89b8-483c-8ebe-3d1be7cab8e4.png)

## 4. Change EngineVersion

1. Open `[YourProject]\Plugins\KlianGorePlugin\`
2. Open `KlianGorePlugin.uplugin` in a text editor
3. Change `"EngineVersion": "4.26.0"` to `"EngineVersion": "4.27.0"`

![EngineVersion](https://user-images.githubusercontent.com/48155922/155252936-016121f7-2b7e-458d-a934-48056d7e1d03.png)

## 5. Let the editor recompile the plugin

![Rebuild prompt](https://user-images.githubusercontent.com/48155922/155253320-a4866062-e8ac-459d-b48a-5f934329a96f.png)

![Rebuild finished](https://user-images.githubusercontent.com/48155922/155253893-2b1a21ff-f7b8-4224-95b3-f521ee870104.png)

## 6. Enjoy
