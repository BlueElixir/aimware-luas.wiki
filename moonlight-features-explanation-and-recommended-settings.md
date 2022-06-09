# Script introduction
This script primarily focuses on enhancing your legit cheating experience. It has some features that are not present in aimware, but are very useful when playing. At first this script was meant to be a simple indicator for when my aimbot was on and what backtrack time I had set, but later it turned out to be a fun little project to work on and, to this day, I still feel happy to deliver a script someone might find useful.

Thanks for taking interest in moonlight.

Latest wiki edit was for release v0.7. If you spot any mistakes, please let me know.

# Main tab
## Master Switch
![image](https://user-images.githubusercontent.com/35626159/172787462-a3f6d965-a6ab-45c1-88f2-9ffedb465b99.png)

The master switch is a box that, until checked, will disable all of the script's features, except the ones found in the "Other" category.

## Visual Interface
![image](https://user-images.githubusercontent.com/35626159/172800783-933627fc-d943-429f-b4ad-3185887ae2ca.png)


### Display Watermark
![image](https://user-images.githubusercontent.com/35626159/172787596-c8ff592b-6d2a-49fd-a685-9e37ae7221e6.png)

![image](https://user-images.githubusercontent.com/35626159/172787908-6b479216-55a9-4534-a643-7d1cd59fad83.png)

Shows the moonlight watermark.

### Display Logo
![image](https://user-images.githubusercontent.com/35626159/172788043-8a8b6464-133f-406d-becb-e811257c081c.png)

![image](https://user-images.githubusercontent.com/35626159/172787977-e609838e-f412-45d9-a406-594070ad129f.png)

Adds the moonlight logo to the watermark.


### Show Indicators
![image](https://user-images.githubusercontent.com/35626159/172788855-aa4b1b17-d188-4d29-a6ec-c52abeb1fd04.png)

![image](https://user-images.githubusercontent.com/35626159/172788926-ee0e2801-def6-4415-8633-97726ad453e6.png)

Shows the moonlight indicators.

Colour 1 - changes the colour of text "Toggles" and the top line; Default: 57, 108, 255, 255 or #396cffff<br>
Colour 2 - changes the colour of indicator text (eg. "aimbot"). Default: 255, 255, 255, 255 or #ffffffff


### Indicator Style (hidden until you enable "Show Indicators")
![image](https://user-images.githubusercontent.com/35626159/172789708-7cec562a-56b9-4dea-aadb-c5d0c3d9d7a0.png)

Allows you to choose an indicator style.

New - added in v0.5, dramatically improved in v0.7

![image](https://user-images.githubusercontent.com/35626159/172790002-e55586ec-d643-4c20-9e97-697a715a1aaa.png)

Old - added in v0.1 (before v0.7 showed backtrack, but as it was reworked, the indicator was removed)

![image](https://user-images.githubusercontent.com/35626159/172790082-ff88fb57-b9b9-4362-9375-e461138fe7eb.png)

Enabling the Old style also gives you an option to "Draw Indicator Box" to make indicators stand out a bit more.

# Legit tab
## Legit Toggle
![image](https://user-images.githubusercontent.com/35626159/172794466-c370697d-a9c5-40d4-8855-524285a4688a.png)

Master switch for the Legit tab.

## Backtrack Settings
![image](https://user-images.githubusercontent.com/35626159/172800890-c7a332e5-2f63-4e6f-bedc-d275b0d3f039.png)

### Backtrack Weapon Group and Weapon Backtrack Time
![image](https://user-images.githubusercontent.com/35626159/172794808-65ab126b-aae1-4342-968b-b4ea2034e347.png)

![image](https://user-images.githubusercontent.com/35626159/172795157-d81c1a34-78a7-45e4-b1f2-5e683aa71d59.png)

The "Backtrack Weapon Group" allows you to select a weapon group (eg. pistols or rifles) to configure backtrack time for that weapon group.

### Decrease, Increase and Backtrack Change Value
![image](https://user-images.githubusercontent.com/35626159/172795326-e2174944-eed9-4d0c-81ec-5788fb3256e9.png)<br>
Decrease is a keybox that, when pressed (or held), will decrease the backtrack time for the current weapon group.<br>
Increase is a keybox that, when pressed (or held), will increase the backtrack time for the current weapon group.<br>
Backtrack Change Value determines by how much backtrack will be increased or decreased.<br>


Example:<br>
Your current backtrack time is 100, the Backtrack Change Value is 20.<br>
After you press the Decrease keybind, your backtrack time will be lowered by 20, totaling 80.<br>
After you press the Increase keybind 3 times, your backtrack time will be increased by 60, totaling 140.<br>


### Randomise Backtrack Value and Randomisation Amount
![image](https://user-images.githubusercontent.com/35626159/172797117-fabce5aa-929b-4bfd-bc72-1eb9e3c2ede1.png)<br>
Allows you to enable backtrack randomisation and select a custom randomisation amount.

Example:<br>
Your backtrack time is 100, the Randomisation Amount is 10.<br>
If Randomise Backtrack Value is enabled, the backtrack value will remain unchanged, however your backtrack time will be randomised depending on the current value. In this case, it would be from 90 to 110. You can see the randomisation in effect only when looking at Legitbot -> Other -> Extra.

### Backtrack + Ping and Ping Multiplier
![image](https://user-images.githubusercontent.com/35626159/172797899-f416c2a0-58df-40c7-9522-005553e89680.png)<br>
Depending on the Ping Multiplier, adds your ping to the backtrack time.

If Ping Multiplier is 0.5, your ping is 100 and your backtrack value is 100, then your backtrack time will be 100 + 100 * 0.5 = 150.<br>
How to calculate: Backtrack Value + Scoreboard Player Ping * Ping Multiplier

## Triggerbot Settings
![image](https://user-images.githubusercontent.com/35626159/172801101-8f2cca99-7bbf-4da5-85e7-37f8b79d7a66.png)

### Magnet Triggerbot Toggle
![image](https://user-images.githubusercontent.com/35626159/172801118-b01f3ec6-66f7-4a48-9cf2-586b11073ee6.png)

Enable Magnet Triggerbot. To use magnet triggerbot, set a triggerbot key in Legit -> Triggerbot.

### Triggerbot Weapons Configuration
![image](https://user-images.githubusercontent.com/35626159/172801437-e6afbccb-d4a5-42ae-9bf0-5ec211e697c6.png)

Choose one or more weapon groups to configure backtrack for multiple weapon groups more easily.

# ESP tab
![image](https://user-images.githubusercontent.com/35626159/172802006-4b456102-b04e-4e94-a419-4d0693a3d741.png)
![image](https://user-images.githubusercontent.com/35626159/172802134-5e3fe240-b679-4934-9a3d-e2a834e465cf.png)
