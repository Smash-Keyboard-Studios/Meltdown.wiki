# Summery
The debug console is a tool that allows us to test the game more efficiently. There are commands we can use to quickly test the sections of the game without having to start from the beginning.


# How to use the console
To open the console press the [`] grave key on your keyboard.

![image](https://github.com/solent-group/StudioModule2024/assets/98326467/b569ff1a-d359-494e-975a-22593278b630)
This menu will open. This menu is called the console.

The bottom section that says enter text is how you will enter commands.
Type help and then press enter.

# All commands

![image](https://github.com/solent-group/StudioModule2024/assets/98326467/db73e2ec-c3a2-4e70-8576-e284bd7e166f)

|Comand|Syntax|What it does|
|-|-|-|
|test|`test`|sends a debug message into the console|
|send|`send <string[] message>`|sends the message you typed into the console|
|help|`help`|generates the help message|
|loadlevel|`loadlevel <int>`|loads that level with the given build index number|
|togglemouse|`togglemouse`|closes the debug console and makes the mouse visible, useful on the main menu|
|tp|`tp <float x> <float y> <float z>`|will teleport the player in the direction given|
|obliterate|`obliterate`|deletes the game object you are currently looking at 50m in front|
|sprintspeed|`sprintspeed <float>`|will change the player's sprint speed to that value, default is 7|
|infammo|`infammo`|grants infinite ammo for the player|

# Code stuff
Here is how to use the code.

## Sending a message to the console

by using the `TextToConsole(string)` function, you can display a message to the console.

<details>
<summary>How to code</summary>

```csharp
string message = "example"
DebugConsole.Instance.TextToConsole(message)
```

</details>

## Creating a command
Before you create a command, you will need to make sure there is a valid type and the console can parse it.

You cannot overload commands, each command ***Must*** have a unique command invoke.

<details>
<summary>Does your command take in more than 3 parameters, for example, `command x y z w`?</summary>
<br>
with the current state of the console, you will need to create the data type. Don't fear, it is not hard to add another data type.

Look for the script called `CommandBaseTypes` and open it.

go to the bottom copy the last function and paste it at the bottom. Then add another generic variable (the T[num] value).
</details>

<details>
<summary>Can your command be parsed?</summary>
<br>
Open the DebugConsole script and go to the function called ParseCommand(string input).

Look through the if statements and check if your command can be parsed, if not, you will need to add another if statement.

to add another if statement, find where the command parse would fit best in the list (this is organised with the different types of variables and then the length of the command arguments).

it is best to copy and paste and then change the arguments, if you are typing this in manually, then make sure to return something. (0 - successful, 1 - unknown command, 2 - internal error)
</details>

<details>
<summary>Creating the command</summary>
<br>
At the top of the DebugConsole script, there is a List and then under the list static commands.
Under the long list of commands, add your command. For example `public static Command<string> LoadLevelName`.

Now find the function called `InitCommands()`.

Got to the bottom until you see the list object.
```csharp
commands = new List<object>
{
Test,
TestMessage,
Help,
LoadLevel,
ToggleMouse,
TP,
DestroyObjectCommand,
SetSprintSpeed
};
```

Add your command above this.

It is very important to know to NOT add variables to this script other than your command. No, you cannot add a player variable to the script. You are required to get the reference in the code and check if null. If you don't follow this, then your command will cause the game to crash.

Going to use the example.
```csharp
//The first parameter is the command to type in the console, the second is the description and the third is for the help message.
LoadLevelName = new Command<string>("loadlevelname", "load the level with the build index name", "loadlevelname <string>", (buildName) => 
{
SceneManager.LoadScene(buildName);
});
```

Once you have created and programmed your command catch any potential errors (ideally in a try catch method).

You will need to add your command to the list from earlier.

You just add a comma at the last item and add your command to the list.

```csharp
commands = new List<object>
{
Test,
TestMessage,
Help,
LoadLevel,
ToggleMouse,
TP,
DestroyObjectCommand,
SetSprintSpeed,
LoadLevelName // <-- I added this
};
```

Once you are done, you can now save and test your command.

</details>