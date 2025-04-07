# **Function 45 - Music**

This function is responsible for changing or playing the music on the mini-map. Its parameter takes a value starting from 0x0, where 0 indicates the first music track of the game, which corresponds to file `0x1127`.

For battle music, it is found in the **GCSF** file, which is responsible for configuring the battle.

# **Function 78 - Load a Character**

This function loads a character on the mini-map, taking values from the third BBQ file of the chapter, which contains the character IDs.

It has 5 parameters:
1. This parameter is unknown, and is usually 0x0.
2. This parameter is unknown, and is usually 0x0.
3. This parameter indicates which slot the game should choose to load, acting like a key.
4. Refers to CC_00 or CC_01, where 0 is CC_01 and 1 is CC_00.
5. This value is used to differentiate between characters on the mini-map. For example, if you want to change a character's position, this value indicates which character to affect.

# **Function 79 - Remove Character from Mini-map**

This function completely removes the character from the mini-map. Its parameter takes the value used in parameter 5 of `Function 78`, referred to as **character link**.

Note: If you try to use a **character link** that doesn't exist on the mini-map, the game will crash.

# **Function 7A - Change Character Position**

This function changes the character's position on the mini-map. Note that it `does not trigger an animation` when changing position.

It has 3 parameters:
1. This is the vertical position.
2. This is the horizontal position.
3. Here goes the value linked when loading the character (i.e., parameter 5 in `Function 78`).

Note: If you try to use a **character link** that doesn't exist on the mini-map, the game will crash.

# **Function 24 - Delay**

This function executes a timer or delay, basically preventing the next instructions from executing until after a certain time.

# **Function D8 - Camera Position**

This function sets a `fixed` position for the camera.

It has 3 parameters:
1. Unknown.
2. Vertical position.
3. Horizontal position.

# **Function D9 - Moving Camera**

Moves the camera position from point `a` to point `b`, creating a `moving` animation toward `point b`.

It has 5 parameters:
1. Time it takes to move from `point a` to `point b`
2. `Point b` vertical position
3. `Point b` horizontal position
4. `Point a` vertical position
5. `Point a` horizontal position

# **Function 59 - Load Story Frames**

Loads story frames or large images. The parameter takes a value starting from 0x0.

Internally, a sum is made to the value passed in the parameter, where 0x0 indicates file `0x350E`.

# **Function 5A - Remove Story Frames**

This function removes the story frame from the screen.

# **Function AC - Animations Without Effects**

Loads animations on the character without effects.

# **Function D0 - Load Animations or Anime Line Effect**

Loads animations on characters, also used for the anime line effect.

It has two parameters:
1. This parameter indicates the animation, starting from 0x0. The anime line effect is triggered with values `0x3` and `0x4`.
2. Here goes the character link of the character to apply the animation or effect to.

# **Function 9D - Return Character Link (User)**

This function returns the character link of the user, meaning the character currently being controlled.

# **Functions 7D and 7C - Return Character Position**

These functions return the character's position. `7D` returns the vertical position and `7C` the horizontal.

Their parameter is the character link of the character whose position you want to get.

# **Function DB - Guide Marker**

This function places a guide on the mini-map, used to indicate where the user should go.

The first parameter is the vertical position and the second is the horizontal.

# **Function 82 - Hide Character**

Makes the character invisible on the mini-map. It can also make them visible again.

# **Function 9E - Change User Character**

Changes the character controlled by the user. You pass the character you want to control via its character link.

# **Function BB - Assign Combat Partner**

This function assigns a combat partner. Both characters must be loaded in the scene.

1. The first parameter indicates the partner. You can also use `0xFFFFFFFF` to remove the partner.
2. This indicates which character will receive the partner.

# **Function D2 - Expressive Bubble**

1. Time of appearance  
2. Bubble content value  
3. Character link  

# **Function 81 - Move Character**

Moves the character in a specific direction without effect, only using the flying animation.

1. Vertical  
2. Horizontal  
3. Character link  

# **Function 7E - Rotate Character Without Animation**

Rotates the character without animation.

1. Rotation value  
2. Character link  

# **Function 80 - Rotate Character With Animation**

Rotates the character with a spin animation. The first parameter indicates the angle.

![image](https://github.com/user-attachments/assets/281c1ec6-e91b-4cb7-9197-123ae6c12295)

# **Function 80 - Rotate Character With Animation Toward Another Character**

Rotates the character with animation toward another character.

![image](https://github.com/user-attachments/assets/5a9b71f7-1fc5-4ca1-acac-41908c0f36bb)

# **Function CF - Move Character to Another Position With Effects**

Move character with animation and flying effect:

![image](https://github.com/user-attachments/assets/ea7c629c-3bae-4293-ba1c-9bdaecd90c75)

Move character with teleportation effect:

![image](https://github.com/user-attachments/assets/edd9e948-d12b-4480-b423-94a5be484a83)

# **Function 56 - Chapter Title Background**

Its parameter is the image file used for the chapter title background.

# **Function E9 - Assign GCSF File**

Assigns the GCSF file to the battle, which controls most combat-related elements.

Parameters:
1. Always 1 when GCSF is used  
2. GCSF file  
3. Enemy character link  
4. User character link  

# **Function BC - ID Comparator**

This function compares the chibi IDs with the character links. Character links also contain chibi IDs, so it's effectively comparing ID with ID internally.

The game can detect if our character has a partner, so only the character link is passed—same for the enemy. The provided chibi IDs are those we want to be present in the character links. This function will return 1 if all the IDs are present, otherwise it returns 0, indicating that one or more IDs are missing.

This function works in conjunction with `Function E9`. As mentioned earlier, Function BC compares the IDs to ensure they match what’s required for a specific **GCSF** file, which is then passed to `Function E9`.

Parameters:
1. Enemy's partner ID  
2. Enemy's ID  
3. User's partner ID  
4. User's ID  
5. Enemy character link  
6. User character link  

# **Function ED - Change Mini-map**

Changes the mini-map. Its parameter is the file of the mini-map to be loaded.

# **Function EB - Activate Effects**

This function activates various effects.

If `0x0` is used as the effect parameter:

![image](https://github.com/user-attachments/assets/e9b70a9c-bcc3-44d5-826c-848917bd77f1)

If `0x1` is used:

![image](https://github.com/user-attachments/assets/cf0beaae-93a7-4617-a95f-8b9705911569)

If `0x2` is used:

![image](https://github.com/user-attachments/assets/4fde9733-6d7a-48d3-9a5e-48e87729a0cb)

If `0x3` is used:

![image](https://github.com/user-attachments/assets/eff854f0-d6bf-4688-986a-b4a85d540549)

If `0x4` is used:

![image](https://github.com/user-attachments/assets/c36a0e9b-ede6-45b9-98f8-e5e4d0b8b3ac)

# **Function DA - Camera Shake**

Activates the camera shake effect.

# **Function 76 - Dialogue Shake**

Activates the shaking effect for dialogues.

Parameters:
1. On/Off  
2. Top or bottom dialogue  

# **Function 50 - Remove On-screen Dialogues**

Removes dialogues from the screen. The parameter indicates `0x0` or `0x1` for which dialogue to remove.

# **Function 3A - Clear Screen (White/Black)**

Can be used to make the screen white or black.

Parameters:
1. Unknown  
2. On/Off  
3. White effect `0x1`  
