# Enabling HUD-based Crosshairs
1) Go to `spacehud/_customizations/xhairs`.
2) Open `crosshairs.res`.
3) Change the value for `visible` from `0` to `1`.
* You may also want to disable the base TF2 crosshair by typing `crosshair 0` in console.
![image](https://user-images.githubusercontent.com/73761963/169671682-3356cde7-a6a5-4011-ac57-0c5715af3829.png)

# Changing the crosshair style
![tf2crosshairs](https://user-images.githubusercontent.com/73761963/169671313-15e2ebdd-1473-45ba-941d-1a6f097131cf.png)
1) In `spacehud/_customizations/xhairs/crosshairs.res` change the symbol for `labelText` to the symbol of the crosshair you want above.
![image](https://user-images.githubusercontent.com/73761963/169671628-aab2c554-0db1-4e00-bd0f-f7832571e4ed.png)

# Changing the crosshair size
1) In `spacehud/_customizations/xhairs/crosshairs.res` change the number for `size` to `Crosshair[number goes here]`. 
* The # must be an even number between 10 and 30 (e.g. `Crosshair18`, `Crosshair22`). 
![image](https://user-images.githubusercontent.com/73761963/169671858-1f7701dc-e568-4f85-a9d4-ef8f55ca99b8.png)


# Changing crosshair color
1) Go to `spacehud/resource/clientscheme/colorscheme.res`
2) Change the RGBA values to the color you want
* The first number is the red value, second is green, third is blue, fourth is the transparency (alpha)
![image](https://user-images.githubusercontent.com/73761963/169671716-ea403813-c5dd-485a-adf0-70d45fd169bd.png)
