# Changing the font to something else
1. Download the font you want and save it in `..\spacehud\resource\fonts`.
2. Right-click on the font you downloaded, select `Properties`, then click the `Details` tab and write down what it says under `Title`.
<img width="480" height="400" alt="image" src="https://github.com/user-attachments/assets/8fc36c43-e153-4314-9181-f55af3c88c5f" />

If you have a Unix PC (SteamDeck, Linux, macOS), you'll need to rename the file and make it lowercase.

3. Go to `..\spacehud\resource\clientscheme\fontscheme.res`, open it, and scroll to the bottom.
4. Make a new entry at the bottom. Make sure you have the right path to the file and the name is what you wrote down in step 2.
<img width="523" height="539" alt="image" src="https://github.com/user-attachments/assets/e3d98a39-f45b-41fa-9bfe-66ad12217dd5" />

5. In that same file, Search for all instances of `MADE TOMMY` and replace all of them except the final one with whatever the name of your font is, the same as step 2. In my case, this is `Rapido Racers Two`. If you have CTRL + F and can replace all at the same time, do that, and then scroll down to the bottom to where the `madetommy.ttf` font is and change that name back to MADE TOMMY. 

<img width="720" height="480" alt="image" src="https://github.com/user-attachments/assets/98ff470b-118f-44ef-bca7-9bec0fef603b" />

Some fonts may be larger or smaller than the font I used when I was making SpaceHUD. If that's the case, you'll need to go and update the `tall` values for every font reference to be bigger or smaller, depending on the font. 

If you ever want to undo your font change, you can go back to `..\spacehud\resource\clientscheme\fontscheme.res` and replace all instances of your fonts name to `MADE TOMMY`