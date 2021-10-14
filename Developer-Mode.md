>How can I access developer mode?

The "Developer Mode" function was developed from 5.8.1-alpha as the bot had many problems with the recognition of the various images from pc to pc

By accessing the bot, button 4 will allow you to view the mini menu.

Menu:

## 1) Check&Click:

This option allows you to test the sensitivity of the bot in recognizing the specific image and click it

**The functionality of this option is recommended to test if the bot sees the image and clicks in the right place you want (center of the button)**

The options it asks are:
1) the image directory:
You can put:
```
- image
- raid
- dungeons
```
2) the name of the image
```
example:
- accept.png
- cimento.png
```

3) The sensitivity:
```
 -float number(from 0.3 to 1 reccomended)
example:
0.5 
```

**RETURN:**
```
NONE = image not found
cords = (x,y) coordinates of the image
```

**WATCH OUT:**
The sensitivity must be from 0.3 to 1 this means that at 1 the bot looks for the image perfectly as it was saved while with 0.3 it will be less sensitive.
So I advise you to start from 0.5 which is by default and then gradually increase or decrease
**IF THE BOT DOES NOT RECOGNIZE THE IMAGE WITH ALL POSSIBLE VARIABLES, I INVITE YOU TO CHANGE THE IMAGE WITH A SCREENSHOT DIRECTLY FROM YOUR GAME**

<a href="https://imgbb.com/"><img src="https://i.ibb.co/SVmSJmN/screen1.png" alt="screen1" border="0"></a>

## 2) Check:

This option allows you to test the sensitivity of the bot in recognizing the specific image

**Compared to the aforementioned function, this does not click the button so it is less efficient.**

The options it asks are:
1) the image directory:
You can put:
```
- image
- raid
- dungeons
```
2) the name of the image
```
example:
- accept.png
- cimento.png
```

3) The sensitivity:
```
 -float number(from 0.3 to 1 reccomended)
example:
0.5 
```
**RETURN:**
```
NONE = image not found
cords = (x,y) coordinates of the image
```
<a href="https://imgbb.com/"><img src="https://i.ibb.co/SVmSJmN/screen1.png" alt="screen1" border="0"></a>

**WATCH OUT:**
The sensitivity must be from 0.3 to 1 this means that at 1 the bot looks for the image perfectly as it was saved while with 0.3 it will be less sensitive.
So I advise you to start from 0.5 which is by default and then gradually increase or decrease
**IF THE BOT DOES NOT RECOGNIZE THE IMAGE WITH ALL POSSIBLE VARIABLES, I INVITE YOU TO CHANGE THE IMAGE WITH A SCREENSHOT DIRECTLY FROM YOUR GAME**

## 3)Debug mode:

**Check that you can see each single image in the main screen**
```
ex:
raid, pvp, gvg etc.
```

Additional function