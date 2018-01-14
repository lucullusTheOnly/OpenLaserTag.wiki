The XML game file contains all the necessary information about the game logic and behavior. The Android app is shipped with some predefined game types (whose XML files you can download on this website for a starting point in designing your own game). If you are writing your own game file, you are responsible for creating code, that works, like you expected. If you are familiar with programming, than it should be easier to understand, how the code works. When you are unsure about this, you should use one of the predefined game files and change them step by step, always checking for the desired behavior. Bad coding can result in your game logic to stop working at any time in and before the game.

The game logic is build on the execution of code, when defined events (named signals here) occur. So the game programming is event-driven. Every signal, which is used in the "<Signals>" section of the game file, has a name (one of the ones defined in the corresponding table below) and a boolean attribute named "parallel", to declare, if the corresponding code should be executed in the game logic thread (blocking other signals from being processed until it is finished) or in another thread, that is only used for this particular instance of the signal code. You should use the parallel execution, when you are using code, that takes a while to execute (especially with the use of the DELAY command), but you should define as few parallel signals as possible, since every time a new thread will be started for execution. As an optional attribute, you can use the "static" attribute of type boolean. If it is true, the signal code will only be executed, when the last execution of the signal is finished. With this the signal will only be executed once at a time. All other signals of this type, that are queued during the execution are omitted. (that means, that this attribute makes only sense, when parallel execution is activated). The execution starts with the GAME_INITIATED signal and ends with the GAME_OVER signal, after which only the GAME_INITIATED and GAME_STARTED signals are executed. After they were executed all signals will be processed again. This prevents events like shots effecting the status of the game, when it isn't running.
Inside each "<Signal ...>" block, the code is defined, which should be executed, when the signal occurs. You can use the defined commands (table below) and "<IF ...>" statements. In command parameters and IF statements you can use standard calculations like addition, multiplication, division, modulo, etc. Note that string variables and values can be set and compared, but NOT tied together using the + operator. When assigning a value to a string variable, the content of the value attribute is interpreted as string and not evaluated.

It is also possible (and in some cases mandatory) to use variables, which are all kept during the whole time of the game. Some variables are predefined and also used, if they are not defined in the game file (such as LifePoints, AmmoPoints, max_LifePoints,...). In your code you can set a variable to a specific value with the corresponding command. The used variables must be either predefined or defined in the "<GameVariables>" section of the game file (though for readability you should define every variable you use, even when its predefined).

Some of the signals contain data for this specific instance of the signal (for example the SHOT_RECEIVED signal contains information about the player, who shot you, and the weapon he used). You can access these informations in the way, you access game variables. The names of the information in signal data are listed below. Be careful not to use these names for your own game variables, since the signal data has a higher precedence than game variables.

In the "<Definitions>" section you can define teams, weapons, timers and items, you want to use in the game. For further information, you should check the corresponding paragraphs below.

If you want to play sounds over your smartphone during the game (such as shooting sounds, sounds indication player death,...) you can define them in the "<Sounds>" section. For more information read the corresponding paragraph below.

Since the IR command send by the tagger during a shot has only 4 bits reserved for the damage value, you can map arbitrary damage values to the 16 corresponding damage IDs. This is described in the corresponding paragraph below.

The last parts of the game file defines the player stats. These are variables of the type double, which can be used for creating stats, that are evaluated at the end of the game (such as how often a player died, how much damage he took, etc) These can be viewed in detail in the User Stats Section of the app. When the stats from every player are collected after the game, team stats can be created out of them. The app comes with some predefined stats, which are collected automatically (without defining them in the game file). They are listed below. If you are writing your own game file, you are responsible for setting the stats, you defined in the game file, when an corresponding event occurs, in the signal code.

## The IF command:

You can use the IF command in signal code to set conditions. It has three parameters:

    var  (string): name of  the variable from GameVariables, Stats, Definitions or SignalData
    operator  (string): one of {>, <, =, <=, >=, !=}
    value  (string if name of other variable)
    (otherwise type of the variable)

If you want to define alternative behavior, you can use an "<ELSE></ELSE>" tag in an IF command, with the corresponding code in it.

Every IF command has to be ended with "</IF>".

When comparing string, the IF command shows an unusual behavior. The strings are not actually compared lexically but corresponding to the Unicode Code Point of each character from left to right. This leads to a semi-lexically ordering with different values for big or small letters.
Reference:

## Required fields/minimal game file:

<OpenLaserTagGame>
    <GameName value="Name"/>
    <timestamp value="date and time"/>
    <Definitions>
    </Definitions>
    <GameVariables>
    </GameVariables>
    <SignalCode>
    </SignalCode>
</OpenLaserTagGame>

## Sounds section: (enclosed by <Sounds> and </Sounds> tag)

The definition of a sound works through it's name. All sounds used in a game, must be listed in this section. There are sounds shipped with the app as intern resources. They are listed below. If you want to use your own sounds, you can place them in the Sounds folder, which should residue in the apps folder on the shared internal storage. You can find a list of the supported file formats at https://developer.android.com/guide/topics/media/media-formats.html#core, but if possible you should stick to .wav and .mp3 for the greatest portability. When defining your own user sound, you can reference it in the XML game file via it's full file name (including file extension). The predefined app sounds do not use a file extension. To avoid confusion, when writing an own game file, you should name your sound files properly and distinctive (especially towards the predefined sounds). It is a good practice, to use a prefix either for all your user sounds (like "user_") or a prefix, that describes the category of a group of sounds. The definition in the XML game file has the following pattern:

<Sounds>
      <Sound name="test_audio_file.mp3"/>
      <Sound name="some_predefined_sound"/>
</Sounds>

### Predefined sounds:
* activate_1
* activate_2
* activate_3
* countdown_10sec
* danger
* deactivate_1
* deactivate_2
* excellent
* game_over
* good_luck
* laser_gun_shot_1
* laser_gun_shot_2
* laser_gun_shot_3
* laser_gun_shot_4
* laser_gun_shot_5
* laser_gun_shot_6
* nope
* out_of_ammo_1
* out_of_ammo_2
* out_of_ammo_3
* out_of_ammo_4
* overheat
*  reload_1
* reload_2
* reload_long
* shield_hit_1
* shield_hit_2
* shield_hit_3
* warning
* youre_out
* zone_hostile

### Available Signals:
* SHOT_RECEIVED   Data:
  * shot_team  (int)\n
  * shot_damage  (int)
  * shot_playerID  (int)
  * shot_weapon_type  (int)
  * receiver_ID  (int)
* TRIGGER_PULLED
* GET_ITEM   Data:
  * ItemID  (int)
  * ItemData  (int)
* INVOKE_ITEM   Data:
  * ItemID  (int)
  * ItemData  (int)
* GAME_OVER
* FLAG_PICKUP   Data:
  * FlagTeamID  (int)
* FLAG_LOST
* PLAYER_DEAD
* PLAYER_BASE_SIGNAL   Data:
  * BaseID  (int)
  * BaseTeamID  (int)
* RECHARGE_BUTTON
* GAME_STARTED
* GAME_INITIATED
* TIMER_OVER   Data:
  * name  (string)
* TIMER_TICK   Data:
  * name  (string)
  * millisleft  (double)
* GAME_COMMAND   Data:
  * CommandID  (int)
  * CommandData  (int)

### Available Commands:
* DELAY   Parameter:
  * delay time in ms  (int)
* DECREASELIFEPOINTS   Parameter:
  * decrease amount  (int)
* INCREASELIFEPOINTS   Parameter:
  * increase amount  (int)
* DECREASESHIELDPOINTS   Parameter:
  * decrease amount  (int)
* INCREASESHIELDPOINTS   Parameter:
  * increase amount  (int)
* DECREASEAMMOPOINTS   Parameter:
  * decrease amount  (int)
* INCREASEAMMOPOINTS   Parameter:
  * increase amount  (int)
* DECREASEWEAPONDAMAGE   Parameter:
  * decrease amount  (int)
* INCREASEWEAPONDAMAGE   Parameter:
  * increase amount  (int)
* DECREASEEXTRALIFES   Parameter:
  * decrease amount  (int)
* INCREASEEXTRALIFES   Parameter:
  * increase amount  (int)
* DECREASEAMMOPACKS   Parameter:
  * decrease amount  (int)
* INCREASEAMMOPACKS   Parameter:
  * increase amount  (int)
* CHANGECOLOR   Parameter:
  * color  (string) as predefined (see below)
* CHANGETEAM   Parameter:
  * new team ID  (int)
* DISABLETAGGER
* ENABLETAGGER
* ENABLELASERGUNSIGHT
* DISABLELASERGUNSIGHT
* SETMUZZLEFIRE   Parameter:
  * new state  (boolean)
* SETAMMOINDICATOR   Parameter:
  * new state  (boolean)
* SETVARIABLE   Parameter:
  * variable name  (string) (as defined in GameVariables, Stats or SignalData)
  * new value  (string if value of other variable of the same type)(otherwise type of the variable)
* RETURN
* BLINKLEDS   Parameter:
  * frequency in Hz  (double)
  * duration in ms  (int)
* BLINKLEDSUNTILSTOPPED   Parameter:
  * frequency in Hz  (double)
* STOPBLINKLEDS
* PLAYSOUND   Parameter:
  * name of sound (as defined in section <Sounds>)  (string)
  * Comment: You can play at maximum 20 sounds at once (used limit of SoundPool).
* STOPSOUND   Parameter:
  * name of sound (as defined in section <Sounds>)  (string)
  * Comment: It's only useful, if the sound has a big duration (like background music). Note that you only can stop the latest playback of a specific sound (due to simple storage of the stream ID). For all other playbacks, you have to wait, until the sound finishes.
* STARTTIMER   Parameter:
  * timer name (as defined in Definitions)  (string)
* ENDTIMER   Parameter:
  * timer name (as defined in Definitions)  (string)
* LOSEFLAG
* GETITEM   Parameter:
  * ItemID  (int)
  * ItemData  (int)
* INVOKEITEM   Parameter:
  * ItemID  (int)
  * ItemData  (int)
* QUEUESIGNAL   Parameter:
  * Signalname  (string)
* SETWEAPONALLOWED   Parameter:
  * Index (int)
  * value (boolean)
* SENDMESSAGE   Parameter:
  * text  (string)
  * showduration (int) (optional, default: 5 s)
  * message type  (string, one of normal, warning, info)  (optional, default: normal)
* SETMACHINEGUNFUNCTION   Parameter:
  * value  (boolean)

## Colors:
* red
* blue
* green
* yellow
* violett
* white
* black

## Game Variables

You can define game variables in the "<GameVariables>" section of your game file. They must follow the following definition pattern:

<Variable name="name" type="t" value="val"/>

with t ∈ {"int", "double", "string", "boolean"}  and val = a value of the corresponding type

### Reserved variables (declared and used even when not explicitly listed in the game file):
* max_LifePoints (defaults to 100)
* max_ShieldPoints (defaults to 100)
* max_AmmoPoints (defaults to 100)
* max_AmmoPacks (defaults to 3)
* max_ExtraLifes (defaults to 3)
* LifePoints (defaults to max_LifePoints)
* ShieldPoints (defaults to max_ShieldPoints)
* AmmoPoints (defaults to max_AmmoPoints)
* AmmoPacks (defaults to max_AmmoPacks)
* ExtraLifes (defaults to max_ExtraLifes)
* TeamID (defaults to 0)
* WeaponType (defaults to 0)
* WeaponDamage (defaults to 1)
* PlayerID (defaults to 0)

## "<Definitions>" section:

Here you can define weapon types, timers, teams and items.

Weapon types have an unique index, with which they are referenced. The damagesign attribute marks, if a shot of the weapon increases ("+") or decreases ("-") the health of the shot player. The shotfrequency sets the maximal frequency, in which the weapon can be fired. For example you can define a machine gun with a high shotfrequency but low shotdamage and a shotgun with a low shotfrequency but high shotdamage. The range parameter currently has no effect (possibly implemented in future). The allowed attribute is optional and marks, if the corresponding weapon can be used by the player. If the value is false, the player cannot select this weapon in the UI. When not specified, this defaults to true. You can set it to true in signal code, when some special event occurs. When the WeaponFound item is invoked, the "allowed" value of the corresponding weapon is automatically set to true. (For more information on items, read the paragraph about items below)

If you define a Timer, it will run, until it is finished, calling the TIMER_TICK signal every "ticks" seconds. The signal has the Timers name as signal data, so that you can decide what to do for a certain timer in the signal code. When the Timer is finished (after "duration" seconds), it is calling the TIMER_OVER signal, also with the name in signal data. You can use timers, to implement special time dependent behavior. A special case is the GameTimer, which is mandatory and even used, when not defined. It defaults to 900s with with ticks every second (it is used to update the game time in the UI). (Even if you define another ticks value in the game file, it will always be set to 1s, so that the UI can be updated regularly) It also uses the TIMER_TICK signal, but NOT the TIMER_OVER signal. Instead it calls the GAME_OVER signal, when finished. You have to use this timer for setting the maximal duration of a game (without over-game communication you need this to end a game at the maximal condition). It is also possible to trigger the GAME_OVER signal through a IR game signal from a game base (for example, when all players gather at the game base because they are all dead).

With the <Team ..> tag you should define all involved teams with index (with which they are referenced), name and color, though you can define them for each individual game play with the apps user interface, too. Here you should give an default team configuration, which is mostly used with this specific game type.

During the game it is possible to get and invoke items (through a IR command from some game device, like a team base, or through the GETITEM command in signal code. Since the corresponding IR game command reserves 5 bits for the ItemID, it is possible to define at maximum 32 different items. 11 of them are predefined and listed in the corresponding table below. Every item has 4 bits of ItemData, which may or may not be used, depending on the item. When used by the predefined items, they correspond either to a damage (positive or negative)(as defined in the damage mapping), a duration (as defined in the duration mapping) or a TeamID.
Every item has an "invoke_duration", which is the time for which the item is shown as active in the UI. When an item is active, no item of the same type (ItemID and ItemData) can be invoked, until it is finished. The most items use a duration of 2s, to show themselves to the player. Items like Camouflage stay active, until they are completely finished.
When defining your own item, you can define the corresponding "invoke_duration", but it defaults to 2s, when not specified otherwise.
Every item has an icon, which is shown in the UI, when the corresponding GETITEM signal is executed. For your own item, you should put your icon in the "UserIcons" folder in the apps folder in the shared internal storage. Then you can refer to this icon in the "icon" attribute of the item definition through its full file name (including extension).
If you want to use items, you have to add the signals for GET_ITEM and INVOKE_ITEM in your game file. You can either directly invoke every item, the player gets, (through calling the command INVOKEITEM in the GET_ITEM signal with the ItemID and ItemData from signal data), or you can let the player decide, when to invoke an item (through touching the corresponding icon in the UI).
For direct invoke, you can use following configuration in signal code:

<Signal name="GET_ITEM" parallel="false">
  <Command name="INVOKEITEM" par1="ItemID" par2="ItemData"/>
</Signal>
<Signal name="INVOKE_ITEM" parallel="false">
</Signal>

Available definitions:
* Weapon     with parameters:
  * index  (int)
  * damagesign  ("+" or "-")
  * shotfrequency  (double) in Hz
  * range  (int)  (no effect until now)
  * allowed  (boolean)  (optional)
* Timer    with parameters:
  * name  (string)
  * duration  (int) in seconds
  * ticks  (int) in seconds (time difference between the corresponding tick-events)
* Team    with parameters:
  * index  (int)
  * name  (string)
  * color  (string, one of the available colors)
* Item    with parameters:
  * name  (string)
  * ID  (int)
  * icon  (string)
  * invoke_duration  (int) (in seconds) (optional)

## Damage/Duration Mapping

Since the system uses only 4 bits for encoding weapon damage and Item data in IR signals, the values, which are stored in the app, are mapped to the 16 values available in the IR signal. When changing the weapon damage or an item duration with the commands SETVARIABLE and IN-/DECREASEWEAPONDAMAGE the resulting value is rounded to the values defined by the mapping (when the resulting value lies in the first half between two values it is rounded downwards. From the middle of the two values on it is rounded upwards). You can also directly switch between the 16 damage stages with the commands IN-/DECREASEWEAPONDAMAGEBYMAPPINGINDEX. The app provides a default mapping, which is listed below. When defining your own mapping, all stages, which are not defined by you, use the default mapping values. The duration mapping is measured in seconds. The syntax is as follows.

<DamageMapping>
   <DamageValue index="0" value="5"/>
   <DamageValue index="1" value="10"/>
</DamageMapping>
<DurationMapping>
     <DurationValue index="1" value="20"/>
     <DurationValue index="2" value="30"/>
</DurationMapping>

The default mappings, that are used if you don't specify the  are as follows:
Stage value	Default Duration	Default Damage
0	5	0
1	10	1
2	15	5
3	20	7
4	25	10
5	30	15
6	40	20
7	50	25
8	60	30
9	70	40
10	80	50
11	90	60
12	120	70
13	180	80
14	240	90
15	300	100

