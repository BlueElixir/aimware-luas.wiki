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
## ESP Settings
![image](https://user-images.githubusercontent.com/35626159/172802758-677ff3aa-19c5-4ef4-9e82-b2d261d201c1.png)

### ESP Toggle
![image](https://user-images.githubusercontent.com/35626159/172802808-20ee2842-0565-40ea-a753-d0407fc106e3.png)
<br>Toggle all of the settings in the ESP tab.

### ESP When Dead
![image](https://user-images.githubusercontent.com/35626159/172803053-36975d49-0b21-4d1e-9e05-203bb7ec1847.png)
<br>When you die ESP is enabled, when the next round starts ESP is disabled.
<br>You can turn on the ESP Toggle when you're alive and "ESP When Dead" will turn it off at round start.

### ESP Display and ESP Flags
![image](https://user-images.githubusercontent.com/35626159/172803705-5b46accf-5beb-4059-b274-76cd6cecf1f0.png)
![image](https://user-images.githubusercontent.com/35626159/172803724-ae648a8e-ec81-4dc2-a360-0f3e23ea2604.png)

Choose which parts of the ESP to render when ESP Toggle is enabled.

### Enhance ESP Precision
![image](https://user-images.githubusercontent.com/35626159/172803917-eb8e90a1-6ed7-47d1-b18b-0977bf827bd9.png)
<br>Improves the ESP drawing accuracy by moving all the ESP elements closer to the model.

### Item, Defuser and Bomb ESP
![image](https://user-images.githubusercontent.com/35626159/172804067-a44fd8c2-6930-46ab-8de2-3329ed084644.png)
<br>Show items and defusers on the ground. Also shows remaining bomb timer.

## Other Settings
![image](https://user-images.githubusercontent.com/35626159/172804201-b4617abd-d8ba-472a-98ef-01d643685d30.png)

### Other ESP Toggle
![image](https://user-images.githubusercontent.com/35626159/172804266-d2150d85-7035-40c6-925e-46bb96c70044.png)
<br>Enables all of the settings under "Other Settings" in ESP tab.

### Engine Radar
![image](https://user-images.githubusercontent.com/35626159/172804411-86333148-9e88-41da-8810-85d82436daa7.png)
<br>Show enemies as red dots on the CS:GO radar (not aimware radar).

### Rank Reveal
![image](https://user-images.githubusercontent.com/35626159/172804490-59fb34d0-cfef-4805-9fdb-4a61b2bc276b.png)
<br>Show everyone's rank in the scoreboard.

### Force Crosshair
![image](https://user-images.githubusercontent.com/35626159/172804585-ddea8caa-97e2-4849-951c-151d7a9397c5.png)
<br>Force enables your crosshair when holding snipers.

### Anti-OBS and Anti-Screenshot
![image](https://user-images.githubusercontent.com/35626159/172804700-a064ebec-2633-4306-9371-ec1402d47f0c.png)
<br>Enables Anti-OBS and Anti-Screenshot, hiding esp features from recording software.

### Share ESP with team
![image](https://user-images.githubusercontent.com/35626159/172804881-22bc10fa-90a7-4979-9fa5-71bf513ec6b7.png)
<br>Shares all of your ESP information with your team members. Please be careful if you don't want to give yourself away, as this setting can make it pretty obvious to other aimware users on your team that you're cheating.

## Healthbar Settings
![image](https://user-images.githubusercontent.com/35626159/172805176-22ce3f40-6e41-4072-b8a9-a7ec3b7db052.png)

### Toggle Healthbar
![image](https://user-images.githubusercontent.com/35626159/172805286-2e07a3bf-a5c8-44e6-969a-ddeb1b5747ad.png)
<br>Disables the built-in healthbar and replaces it with a custom one.

### Mode
![image](https://user-images.githubusercontent.com/35626159/172805397-891a2b81-c4a8-4d91-b9db-d3e986df21b5.png)
<br>Choose whether to hide, show team/enemy only or to show all players' healthbars.

### HP Colours
![image](https://user-images.githubusercontent.com/35626159/172805608-59e31f3b-7491-4bf7-957d-a7d60236a850.png)
<br>Choose healthbar colours based on current player health.

### Enemy and Team colours
![image](https://user-images.githubusercontent.com/35626159/172805866-99eafa51-5e72-40ad-8264-5b0c3ef88529.png)
<br>Select healthbar and health number colours for enemies and teammates.

### Show Number
![image](https://user-images.githubusercontent.com/35626159/172806206-05399a4a-96ae-47be-a93b-893e57c17d05.png)
<br>Show the number of health remaining.

### Mode
![image](https://user-images.githubusercontent.com/35626159/172806312-b6f6a7de-430e-40e6-9390-669559631b5a.png)
<br>Choose which side the healthbar will be drawn on.

# Other tab
## Other Settings
![image](https://user-images.githubusercontent.com/35626159/172806485-1c325a96-a5fb-4f9d-bca5-e780ad756cea.png)

### Aspect Ratio Changer
![image](https://user-images.githubusercontent.com/35626159/172806562-097f9346-e6b6-4332-a072-d4ec70835c27.png)
<br>Changes CS:GO's aspect ratio without changing your resolution.

### Imports
![image](https://user-images.githubusercontent.com/35626159/172806892-ad7f3c5e-c48d-4918-8303-d184909cca4b.png)
<br>Allows you to import:
<br>- a decent, legit viewmodel (using official CS:GO commands available in MM)
<br>- your autoexec config from the CS:GO directory
<br>- the moonlight menu theme (blue+black)

## Fun
![image](https://user-images.githubusercontent.com/35626159/172807309-81e4f5f9-e354-413f-9b0c-cc109b49530e.png)

### Start and Stop MM Queue
Start or stop the MM queue.

## Information Settings
![image](https://user-images.githubusercontent.com/35626159/172807490-c53b6d00-adaf-4d2e-9dea-66ba152b40a5.png)

### Spectator List
![image](https://user-images.githubusercontent.com/35626159/172823612-497b90b7-9eca-403b-a7f8-0437f8adbfb4.png)
<br>Show the moonlight spectator list.
Colour 1 - changes the colour of text "Spectators" and the top line; Default: 57, 108, 255, 255 or #396cffff<br>
Colour 2 - changes the colour of spectating player name (eg. "xBlue"); Default: 255, 255, 255, 255 or #ffffffff

### Toggle Avatars
![image](https://user-images.githubusercontent.com/35626159/172823910-311cc5bd-136d-4c77-877a-4704df20583e.png)
<br>Toggle showing spectating players' avatars.
Colour - changes the colour of spectating players' avatars (applies a colour filter). Default: 255, 255, 255, 255 or #ffffffff

### Avatar Update Mode and Update Avatars
![image](https://user-images.githubusercontent.com/35626159/172824246-e0e32742-76e2-4c74-b426-daca2416dbc7.png)
<br>Avatar Update Mode downloads new players' avatars on certain conditions.

Example:<br>
If "On Round Start" is enabled, the new avatars will be downloaded when a new round starts (when you enter freeze time)

Speaking of freeze time, updating avatars will freeze your game, depending on how many new avatars it has to download, meaning if you join a MM competitive server 5th (5 players are still missing) and download the avatars, when the other 5 join their avatars will have to be updated.<br>
It's important to note, that you should only use "On Player Connect/Disconnect" in official competitive/wingman matchmaking, because no new players will join and no avatars will have to be redownloaded.

The Update Avatars checkbox will only be enabled if you turn on "Manual" in Avatar Update Mode.

### Bomb Information

#### coming in v1.0

## Buy Bot
![image](https://user-images.githubusercontent.com/35626159/172825412-3764d063-07ed-4063-9f58-1970a1a05a52.png)

### Primary, Secondary, Equipment and Grenades
![image](https://user-images.githubusercontent.com/35626159/172825717-8f26caaa-29b7-4706-8b1e-63f75cee7740.png)
<br>Select weapons and items to purchase.

### Purchase Items
![image](https://user-images.githubusercontent.com/35626159/172825689-382537c4-6e9c-4350-979c-b1558f82eedc.png)
<br>Buys selected weapons and items.

It is important to note, that spamming this checkbox will most likely get you kicked from the server because of sending too many commands. Press it just once (or bind it to a key) and you will be fine.

### Autobuy on Round Start
![image](https://user-images.githubusercontent.com/35626159/172825978-8afa7f8c-ae12-44a2-a569-809b83eea5b8.png)
<br>Buys all selected weapons and items automatically when a new round starts. Not recommended for full legit players.

# Final Information and Recommended Settings
The default backtrack settings found in the lua are what I recommend using. As for everything else, it's up to you.

More information to be added at a later date.
