# General configuration

<h2 id="preferences">Preferences</h2>

(Displayed in the **Inspector)**

<img width="702" alt="Preferences" src="https://user-images.githubusercontent.com/61836797/175036995-51f6fbba-98ea-4194-aba3-0c90f6345884.png">


The preferences settings menu is accessible via **(Menu → File → Preferences)** or **[cmd ,]**, it is then displayed in the **Inspector**.

<h3 id="startup">Startup and Update</h3>

- **Launch minimized:** Launches **LGML** in the background, accessible via the taskbar
- **Allow Multiple Instances**: Allow several **LGML** instances to be opened at the same time.
- **Check updates on startup:** checks on startup if new updates are available.
- **Check for beta updates:** checks on startup if new betas are available.
- **Update help on startup:** Updated help on startup**.**
- **Load last .lgml on startup:** Loads the last project on startup.
- **Load specific .lgml on startup:** Loads a designated project on startup. ****
- **File to load on startup:** the designated project in question.
- **Auto reopen crashed files:** automatic reopening of crashed files.

<h3 id="interface">Interface</h3>

- **Close to system tray**: if checked, closing the **LGML** window removes the display of the software but the software continues in the background, it reappears by clicking on the logo accessible on the toolbar tasks.
- **Front size:** Font setting.
- **Help language:** Help language (complete in English - in the future for other choices)

<h3 id="save"> Save and load </h3>

- **Enable auto-save**: If checked, a backup file will be saved every 5 minutes.
- **Auto-save count**: Number of backup files in buffer.
- **Auto-save time**: Number of minutes between each backup save.
- **Compress file:** Whether or not to compress the JSON recording file, ****When opening the recorded file with a text editor, the compressed version is on a single line, if it is not compressed it will be readable over several lines, but the file is larger.
- **Enable Crash upload:** If checked, sends a **Crash log** to the developer.
- **Crash test:** Simulates a crash **(warning)**
- **Save logs:** if checked, create a file containing the information of the **logger**

<h3 id="editing">Editing</h3>

- **Ask before removing items:** A confirmation will be requested before each item removal.
- **Default easing:** Default transition mode when creating a new point on a curve.

<h3 id="osc">OSC remote control</h3>

The switch allows to activate or not the control of **LGML** externally.

- **Local Port** sets the communication channel.
- **Log Incoming** and **Log Outcoming** display incoming and outgoing data in the **Logger**.

<h3 id="keymappings">Key Mappings</h3>

This window is used to modify the keyboard shortcuts, data is implemented by default.

<h3 id="vst">VST Paths plug-in</h3>

Allows you to choose the different kinds of **plug-in** accepted in **LGML**

- **VST**: Checking VST allows the scanner to take VST type plugins into account
- **AU:** Checking AU allows the scanner to take into account Audio Unit type plugins
- **Rescan**: allows you to search for different **VST** in a designated folder.
- **Path**: Allows you to point a folder of plugins to scan
- **(+)**: Allows you to add a folder of plugins to scan

<h2 id="projectsettings>Project Settings…</h2>

<img width="316" alt="project settings" src="https://user-images.githubusercontent.com/61836797/175037150-e4762cf9-776c-4580-8987-94d70815cdd0.png">


The preferences settings menu linked to the project is accessible via **(Menu →** **File** → **Project settings…)** or **[cmd;]**, it is then displayed in the 'Inspector**.

- **Full screen on load**: If checked, the project opens in full screen when loaded.
- **Save layout in file**: If checked, the **Layout** of the project is saved in the project.
- **Unlock only once**: if checked, the access password for the **Dashboard** is only requested once per session.

<h3 id="dashboard" Dashboard Settings </h3>

- **Show Dashboard on startup**: Displays the **Dashboard** at the start of the session
- **Click to select an element**: selection of the **Dashboard** that is displayed at startup, this option is only available if the first option **[Show Dashboard on startup]** is activated.
- **Password**: Definition of an access password for the **Dashboard**. The password request to access the **Dashboard** can be set to be requested only once per session in the **tab (Project Settings → Unlock Only Once).**
- **Server Port**: Defines the local port to access the **Dashboard** via an external device.
- **Defaults Values:** Adjustments of display values of the **Dashboard** (size of blocks, colors…), default values are implemented. To modify them, activate the switch corresponding to the value you wish to modify.

<h3 id="customdefinition">Custom Definition</h3>

Allows you to create predefined **Range** values. They can then be applied to different parameters by doing **(right click → set range).**

Values are implemented by default (0:1; -1:1; 0: 180; -180: 180; 0: 360), the **Custom definition** tab allows you to add custom values to this list, for the project.
<img width="316" alt="custom settings" src="https://user-images.githubusercontent.com/61836797/175037351-b72b18dd-99e4-4111-9112-bd0f6b23fdb8.png">


<h3 id="audiosettings>Audio Settings</h3>

- **Output**: Setting the audio output.
- **Test**: Sends a sound signal to test the audio output.
- **Input**: Audio input setting, the blue indicator on the right shows an incoming sound signal.
- **Active Output channels**: Activation of audio output channels (Left/Right)
- **Active Input** **channels**: Activation of audio input channels (Left/Right)
- **Sample rate**: Sampling frequency adjustment.
- **Audio buffer size**: Adjustment of the size of the buffer memory.

<h2 id="shortcuts">Shortcuts/Tips</h2>

<h3 id="hover">Hover item info</h3>

Most LGML variables, items and parameters have a description internal to the software. To display it, simply hover over the object with your mouse.

<img width="316" alt="overview" src="https://user-images.githubusercontent.com/61836797/175037662-61f81a30-84a8-44e3-97f9-4786194362bc.gif">



<h3 id="right-click">Right-click options</h3>

In general, in software, it's good to try right-clicking to see if there are more options. For example, right-clicking on a parameter in the **Inspector** will allow you to have expanded options about it. You can modify its range of values [set range] (if it is allowed for the parameter), send it to the **Dashboard**, copy its script or its OSC control address.. You can also choose the way of control a parameter [control mode] and thus refer to an external variable

<img width="316" alt="right click shortcut" src="https://user-images.githubusercontent.com/61836797/175037831-0321a5ed-c6f4-436c-b5d7-b5c5a82fbac0.gif">


<h3 id="common shortcuts"> Common shortcuts </h3>

Default shortcuts are defined in LGML. You can access and customize them at any time in **(Menu → File → Preference)** then **Key Mapping** in the **Inspector**

To rename an object/module/preset: double click on its name

<html>
<body>
<!--StartFragment-->


Shortcut | Description
-- | --
(Ctrl or ⌘) + N | Create a new file
(Ctrl or ⌘) + O | Open a file
(Ctrl or ⌘) + Shift + O | Open last opened file
(Ctrl or ⌘) + S | To safeguard
(Ctrl or ⌘) + Shift + S | save as
(Ctrl or ⌘) + A | Select all
(Ctrl or ⌘) + C | To copy
(Ctrl or ⌘) + X | Cut
(Ctrl or ⌘) + V | To stick on
(Ctrl or ⌘) + D | Duplicate
Delete or Backspace | DELETE
(Ctrl or ⌘) + E | Switch to Dashboard Edit mode
(Ctrl or ⌘) + , | Go to Preferences
(Ctrl or ⌘) + ; | Access the Project Setting
F11 | Full screen
Up Arrow | Select previous object
Down Arrow | Select next object
(Ctrl or ⌘) + Z | Cancel
(Ctrl or ⌘) + Y or (Ctrl or ⌘) + shift + Z | Redo
(Ctrl or ⌘) + Q | Exit the application
(Ctrl or ⌘) + alt + S | Save current preset
(Ctrl or ⌘) + alt + L | Load current preset
Space bar | Play/Pause Transportation
|


<!--EndFragment-->
</body>
</html>
