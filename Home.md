# Intro
This script uses unity native components to create illusion of a solid screen surface.
Here are some examples :
![](https://cdn0.artstation.com/p/assets/images/images/002/046/000/large/alexander-antonov-fobn0bn.jpg?1456458041)
![](https://cdn3.artstation.com/p/assets/images/images/002/045/995/large/alexander-antonov-kktj0di.jpg?1456458066)
![](http://i.imgur.com/FONZH6c.jpg)

It is done with canvas/camera setup that renders canvas into texture and passes it to special shader.
As a result you get a solid surface that receives proper ui clicks, so it WYSIWYG.

# Usage

1. Remember that demo uses some project settings that can potentially override yours. So first open this repo as a separate project and then copy the contents of UnityLib/LCDScreen to your target project.

2. After importing you will find a menu on top 
![](http://i.imgur.com/aH5Qjkt.png)

Newly made screens are scaled to roughly human kinda size, and the SCALE is controlled by screen camera orthographic size. 
In tool, size means pixels. That size is applied to render texture which in turn affects the camera, which sets proper canvas size. You can freely resize the screen afterwards.

On creation screen copies the default screen material so you can tweak it to your liking. If you wish to restore default one - press Reset Material. Also if you decide to change default one, press that so that your changes are applied to screen.


