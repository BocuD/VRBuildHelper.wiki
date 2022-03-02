### Requirements
* [Unity 2019.4.31f1](https://unity3d.com/get-unity/download/archive)
* [Latest version of VRCSDK / Udon](https://vrchat.com/home/download)
* [Latest version of UdonSharp](https://github.com/vrchat-community/UdonSharp/releases)
* [Latest version of VRChatApiTools](https://soon.tm/)
### Installation
To start using VR Build Helper, import the latest Unity Package from the [releases](https://github.com/BocuD/VRBuildHelper/releases) section. To open the main window, use the [Window/VR Build Helper] menu item. From here you will be presented with the branch list. 
### Creating your first branch
Branches are the main objects everything else in VR Build Helper use to manage data, and contain settings and information about your world. You can use branches to quickly switch between setting presets without manually making changes in your world, for example to quickly switch between a release or test build. To create a new branch, click the '+' button on the branch list. You will then be asked to name the branch and (optionally) provide a blueprint ID if you want to link it to an existing world.
![image](https://user-images.githubusercontent.com/24632962/156255481-b234e6e4-ae27-488b-8c64-ba74b06f97fe.png)

From here you can modify basic world information, like your world name, description or capacity. Anything you change in here can be applied immediately (as long as the blueprint id for your branch is set), or will be applied automatically the next time you upload your world from this branch.

### [Next page: GameObject Overrides](https://github.com/BocuD/VRBuildHelper/wiki/GameObject-Overrides)
