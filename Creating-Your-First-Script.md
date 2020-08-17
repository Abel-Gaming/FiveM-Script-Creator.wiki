1. You will want to begin my downloading the FiveM Script Creator if you have not already done so.

2. After downloading the script creator, open up the program.

3. After opening the program, in the top left, click File > New Project. If you get the following message, select "Yes"
![](https://i.imgur.com/careOCO.png)

For this script, we will be creating a script that shows your YouTube channel name when you do /youtube in chat

4. Place your cursor on line 14, below "Tick += OnTick", like in the image below
![](https://i.imgur.com/NYfrrDv.png)

5. Next, at the top, click "Insert" then "Register Command". You will notice some code has been placed on the editor. You might also get a notification box like the following:                                              
![](https://i.imgur.com/AhDbeD3.png)

6. Press "OK" on the notification box

7. Directly below the closing main bracket, paste the code that has been copied to your clipboard (CONTROL + V). Your editor should now look like this
![](https://i.imgur.com/M3y6tcT.png)

8. Clean up and format the code if you wish. This will help keep your work organized. Make sure all code is tabbed properly. [THIS STEP IS OPTIONAL]
![](https://i.imgur.com/iXZz0Zv.png)

9. Now, in the private static void CommandAction area, we are going to do the code that will happen when /youtube is entered in the chat.

10. We will begin by placing our cursor the line under "//COMMAND CODE GOES HERE" like so:
![](https://i.imgur.com/0wyHkOj.png)

11. Now we will go back to the "Insert" section at the top, select "Screen", then select "Show Notification"

12. You will notice some code has been added to the editor. Replace "NOTIFICATION TEXT GOES HERE" with your YouTube name or link.
![](https://i.imgur.com/zrhQKWl.png)

13. You are now ready to export your script. Do so by going to File > Compile Mod > **Name your mod when the save dialog appears, but be sure to put .net after the name. Please note that the name cannot contain spaces.**
![](https://i.imgur.com/jvUOegU.png)

14. Click save. You have created your mod. The code for the __resource.lua and the code for the project can be found in the code section of this Github in the folder, "[Creating Your First Script](https://github.com/Abel-Gaming/FiveM-Script-Creator/tree/master/Creating%20Your%20First%20Script)"

Video Tutorial: https://www.youtube.com/watch?v=_w_p5c8f5Ok