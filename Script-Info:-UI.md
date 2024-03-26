This page of the wiki explains how the Main Menu and Pause Menu functions. 

While the pause menu is connected to the player holder prefab, the main menu is its very own scene.

<img width="171" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/c23c0223-8e1e-433b-88d9-73ee70ce7811">

<img width="126" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/94ec04cc-0b52-4bc7-8807-bcff2e94f0ea">

The script itself is attached to a menu controller.

<img width="311" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/81d95381-8ef2-4e1f-9900-fe375830f159">

**Main Menu**

First I will explain the main menu. 

<img width="419" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/99b941f4-3e06-4362-9c4f-111043b1b6ae">

The main menu has 4 buttons, Play, Options, Credits, Exit To Desktop. If the player clicks the play button the main menu will disappear while the play menu will become visible.

<img width="281" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/c4b2026f-8599-49c6-ba40-65f242611d3c">

If the player clicks the Options menu just like the play button the main menu will disappear while the options menu will become visible.

<img width="281" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/6a1a726b-ca84-413c-ae1a-3522865173ac">

If the player clicks on the Credits button just like with both the play and options button the main menu will disappear and the Credits menu will be displayed.

<img width="284" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/bd4798c8-6f1f-490b-839c-8f31ef91b163">

If the player clicks on the Quit To Desktop button they will quit the application and return to their desktop menu.

<img width="280" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/eedadb5d-8318-4d4a-a0a2-1938ce651fe7">

Next I will explain the Play Menu. 

<img width="411" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/4456a44a-109c-405d-bf62-98fff91df234">

The play menu has 3 buttons, New Game, Load Game and Close. Both new game and load game once clicked will bring up a pop up. 

<img width="398" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/cee4b6cb-6b64-4233-b1b2-3d6f458b7ca0">
<img width="401" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/ebf83347-698c-4ef5-8565-c7d858f92e84">
<img width="281" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/37952f1a-234a-4e6d-a6ab-0f426f591515">
<img width="278" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/abbe7c6e-25df-4b2a-81bc-fe15325dacbb">

When the new or load game pop up the player will be able to press two more buttons Yes and No. Both no buttons will close the pop up that occurred. If the player clicks yes on the new game pop up it will override their save data and allow them to begin the game from the beginning. However if the player clicks yes on the load menu it will load their current save.

<img width="284" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/80019f55-cf59-4b5a-9f33-be8bc188261f">
<img width="280" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/96fefa53-0761-41af-a004-ff25fbc3898e">
<img width="283" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/84e1dc1e-8625-493c-b54e-4695f98d6966">
<img width="286" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/fb9f7880-799f-4d1c-8344-ce3186f80810">

If the player clicks the close button the play menu will close and the player will return back to the main menu.

<img width="280" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/8c0004f5-0aff-468e-b403-fb964e044b07">

Next is the Options Menu. This menu allows the player to change their settings at will. These settings include volume, mouse sensitivity, and toggle crouch.

<img width="402" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/9cf33849-f7b3-453b-8fbd-24f12adebd69">

Both the volume and mouse sensitivity are controlled by sliders. As the name suggest they control both the volume of the game and the sensitivity of the mouse. Both settings have a min and Max value to them.

<img width="281" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/f73f594f-2a82-4c5f-b572-f8c681d104cc">
<img width="278" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/069be44e-6bb4-413e-bfcb-cfda06b253e2">

Toggle crouch lets the player decide if they want to have it where they hold down the crouch button (CTRL key) or toggle/press the button down to crouch then again to un-crouch.

<img width="288" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/2094f7d8-a949-4d2e-a06d-8eb037e774e8">

Next are the three buttons that are on the options page. Save settings, Delete Save Data, and close buttons. Just like the play menu the close button closes the options menu and has the player return to the main menu. This also automatically saves the settings if they have changed or not.

<img width="278" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/880a6fa5-4f24-4ea7-aa20-4dd0d0dd2f20">

The next button is save settings. As it says this saves the current/changed settings once pressed. It activates a pop up letting the player know that they have saved their settings and are free to leave the page. The pop up is set on a timer so it will disappear after a few seconds.

<img width="283" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/3a0e8ecd-353f-48a7-9942-c2388e4fe7dd">
<img width="374" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/b9494fbb-340e-48d2-a214-224100763a16">

The delete saved data button once clicked, allows the player to delete any saved data that they may have.

<img width="279" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/f909e159-15c8-4293-9800-2dc8b7d1b0d1">

The last thing on the main menu is the credits menu. 

<img width="782" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/351bea75-89a1-4341-82ed-9d222e5810ec">

Just like the play menu and options menu, the credits menu has a close button which once pressed closes the credits menu and send the player back to the main menu.

<img width="281" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/78a2ce7e-d2e1-4cfd-9040-01940b9477c1">

Once the player goes into the credits menu a animation will automatically play which are the credits. The credits show things such as roles, teams, and members.

<img width="191" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/80a8de7e-3022-4a22-b719-793e252c0cb6">

This is the link to the Main Menu Script

[Main Menu Script](https://github.com/Smash-Keyboard-Studios/Meltdown/blob/Staging/MeltdownUnity/Assets/Scripts/UI/MainMenu.cs)

**Pause Menu**

Next I will explain the pause menu.

Unlike the main menu where the menu is already loaded the player has to press a key once they are in the game to bring up the pause menu. The script is attached game object in the player prefab.

<img width="307" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/7c798b24-e98e-4ed3-bedc-3b8d8f7fb7a2">

This button is the esc key. Once the player presses this the menu will load. When this menu is up everything around the player will freeze. The only thing that will be active is their mouse.

<img width="388" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/84fa4269-1b38-4d17-8192-27168fdaf11a">

The pause menu has four different buttons. Resume, Options, Quit Game, and Quit to Desktop. The Resume button once press will close the pause menu and resume the game. The player can also resume the game when the press the esc key again.

<img width="279" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/248aabb5-b79f-49d9-a5b1-01885089bd95">

If the player clicks the Options button just like the main menu, the pause menu will disappear while the options menu will become visible.

<img width="278" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/fe6fff8d-863f-4823-9bc1-c90bc4e5793e">

If the player presses the Quit game button they will return back to the main menu.

<img width="283" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/f80ca9d8-a250-4d69-9c69-a09663a1c4a1">

If the player presses the Quit To Desktop button they will quit the application and return to their desktop.

<img width="282" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/07f388c6-d16b-48bd-81bd-c9145ce5b0ab">

Now I will explain the option menu. This menu is similar to the main menu except it doesn't have a delete save data button

<img width="394" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/18227efe-fb24-4cd9-8f20-2dac5c97844c">

This menu allows the player to change their settings at will. These settings include volume, mouse sensitivity, and toggle crouch. Both the volume and mouse sensitivity are controlled by sliders. As the name suggest they control both the volume of the game and the sensitivity of the mouse. Both settings have a min and Max value to them.

<img width="282" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/48c734b5-154a-4869-9a9e-9dc5aa1d7828">
<img width="281" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/823521a9-7e40-4daa-8275-8782e1e8aec1">

Toggle crouch lets the player decide if they want to have it where they hold down the crouch button (CTRL key) or toggle/press the button down to crouch then again to un-crouch.

<img width="290" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/427c241b-83d1-45d4-94fd-9840f9962a6b">

Next are the two buttons that are on the options page. Save settings, and close buttons. The close button closes the options menu and has the player return to the pause menu. This also automatically saves the settings if they have changed or not.

<img width="284" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/08b5a0e6-662a-424e-9ed2-12f0d060ae5c">
<img width="383" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/4bc4b1b6-3982-46f2-a3dc-5afa76796346">

The second button is save settings. As it says this saves the current/changed settings once pressed. It activates a pop up letting the player know that they have saved their settings and are free to leave the page. The pop up is set on a timer so it will disappear after a few seconds.

<img width="280" alt="image" src="https://github.com/Smash-Keyboard-Studios/Meltdown/assets/145476104/2fc4f367-6e70-49ba-92f4-37aaf291492c">

I have attached the pause menu script to the page.

[Pause Menu Script](https://github.com/Smash-Keyboard-Studios/Meltdown/blob/Staging/MeltdownUnity/Assets/Scripts/UI/PauseMenu.cs)
