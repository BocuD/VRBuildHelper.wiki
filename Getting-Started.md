### Requirements
* [Unity 2019.4.31f1](https://unity3d.com/get-unity/download/archive)
* [Latest version of VRCSDK / Udon](https://vrchat.com/home/download)
* [Latest version of UdonSharp](https://github.com/vrchat-community/UdonSharp/releases)
* [Latest version of VRChatApiTools](https://github.com/BocuD/VRChatApiTools/releases)
### Installation
To start using VR Build Helper, import the latest Unity Package from the [releases](https://github.com/BocuD/VRBuildHelper/releases) section. To open the main window, use the [Window/VR Build Helper] menu item. From here you can set up Build Helper in the scene.
### Creating your first branch
Branches are the main objects everything else in VR Build Helper use to manage data, and contain settings and information about your world. You can use branches to quickly switch between setting presets without manually making changes in your world, for example to quickly switch between a release or test build. To create a new branch, click the '+' button on the branch list or click `Create new branch` in the welcome section. You can then name the branch and (optionally) provide a blueprint ID if you want to link it to an existing world.

![image](https://user-images.githubusercontent.com/24632962/162556654-4ef6fb0e-705d-41a9-869d-0d938e9fdd64.png)

From here you can modify basic world information, like your world name, description or capacity. Anything you change in here can be applied immediately (as long as the blueprint id for your branch is set), or will be applied automatically the next time you upload your world from this branch.

### [Next page: GameObject Overrides](https://github.com/BocuD/VRBuildHelper/wiki/GameObject-Overrides)
