[comment]: <> (Errors & Bugs)
### Description
I used to use a mechanical keyboard, concretely Ducky One2 mini and also I use iMac. The problem was that when I tried to write '<' on the screen appeared 'º'. The own keyboard worked correctly, aparente the problem only affects the mechanical keyboard.

### What was it happening?
The layout of the keyboard was not correct and also can let me change. To check the layout of the keyboard you must go to:
**Preferences** > **Keyboard** > ****

### Solution
Reinstall the layout by default, how? You can follow the next steps:
1. Open the terminal.
2. Write the following code in your terminal: **sudo rm /Library/Preferences/com.apple.keyboard type.plist**
3. Press **Enter**
4. Introduce the password of your user.
5. Restart the iMac, to make sure that the change are implemented.

I hope this solution can help you.