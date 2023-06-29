#Layout

**(Menu → View → Layout )**

![LGML_View_general view JPG](https://user-images.githubusercontent.com/61836797/175047277-bdb500a4-6b17-47d2-8a5f-0c90c1ca031d.jpg)


The default **Layout** (understand the default **LGML** graphic layout) consists of different **panels** which each have their functions and locations.

To display the default layout: **(Menu → View → Layout → Load Default Layout).**

<img width="360" alt="View layout" src="https://user-images.githubusercontent.com/61836797/175047312-cfc751b9-5c8f-444c-8b07-09dfc5efe867.png">


The interface of **LGML** is based on a subsystem called "Organic UI", which includes a "ShapeShifter" mechanism. This means that you can remove, add and move different **panels**, and thus modify the **Layout**. Then you can save a layout to easily come back to it later (**View → Save Current Layout**)

Depending on your use of **LGML**, you can navigate between different **Layout** via the menu (**View → Layout** → **[**Name given to the layout**]**)

You can also find the layout of your last session quickly (**View** → **Layout** → _lastSession)

The **Lock Panel** function present in the **View** drop-down menu will also allow you to lock the layout to avoid false manipulations.

To display **LGML** in full screen: **(Menu →View → Toggle Full Screen)** or **F11**

<h1 id="panels">Panels</h1>

The **Panels** are the different work tables present in the software, they all have a particular function and are modular.

- To display a **Panel**, go to **(Menu → View)**, there you will find the list of the different panels.
    
<img width="263" alt="panels" src="https://user-images.githubusercontent.com/61836797/175047367-c0e7e3e4-66fe-40cb-adca-7670c715997f.png">

    
- To delete a **panel**, you can click on the red cross to the right of its name.
- To display a **panel** in large, you can double click on the name of the **panel** at the top left. Double-click again to return to the previous layout.
- The **panels** can be moved where you want, by clicking - dragging and moving them on the screen, orange markers will appear to indicate the places where they can potentially be placed.
- Several **panels** can be placed in the same place, they overlap and then behave like tabs.

<img width="319" alt="Tabs" src="https://user-images.githubusercontent.com/61836797/175047417-afb56f78-b879-4063-a0da-ed9c779032e8.png">


<h2 id="nodeslist">Nodes (List View)</h2>

You can find the list of your modules. This panel is useful for quickly navigating between your different modules and displaying their **Inspector** and position in the **Panel Node** (2D View) by left-clicking on it

<img width="302" alt="Node list view" src="https://user-images.githubusercontent.com/61836797/175047493-fc3bd994-2eed-4bd6-8109-20f9cccd8606.png">


<h2 id="nodes2d">Nodes (2D View)</h2>

<img width="843" alt="Nodes 2D view" src="https://user-images.githubusercontent.com/61836797/175047678-5f23507f-8940-4108-84ec-98261bd3e057.png">

Spatial view of your **Nodes** allowing you to move them in space and weave the links between them. This section will allow you to create your own interaction rules to have real-time control of your system. To do this, you can hold the left click on a handle at the end of a module and connect another handle, respecting the type of link (green handle = data | blue handle = audio)

<img width="343" alt="Nodes 2D view" src="https://user-images.githubusercontent.com/61836797/175047794-67e27da5-6b6f-4bcc-a7c1-35ce1445303a.gif">


To change the size of a module, you can keep clicking on the 3 small lines at the bottom of a module then move in space

To gain visibility, you can collapse the module by clicking on the symbol at the top right of the module

To activate or deactivate the module, you can press the button at the top left of the module.

<h2 id="transport">Transport</h2>

This **panel** allows you to control the time in your composition:

<img width="343" alt="View transport" src="https://user-images.githubusercontent.com/61836797/175047941-05a63ff9-ceb3-49ed-a6fd-7b33c8ad96e7.jpg">


- Quantization (drop-down list): allows you to choose whether the loops lock on a parameter or not:
     - **First loop**: for the first loop to define the BPM (depending on the chosen metric)
     - **Bar**: The recorded loops will lock onto the measures
     - **Beat**: The recorded loops will lock onto the beats
     - **Free**: the loops do not lock onto anything in particular
    
     The quantization can be defined in a personalized way in the inspector of each looper
    
- Play stop buttons (bottom left): allows you to launch your composition by forcing a BPM
- **BPM**: choice of tempo
- Meter (squares at the bottom right): choice of the meter of the composition

<h2 id="presets">Presets</h2>

<img width="343" alt="presets" src="https://user-images.githubusercontent.com/61836797/175048172-052dee50-b28c-4f68-9d36-ffb238ee05e0.jpg">


**Presets** allow you to save the state of your **modules** and their settings at one time and then call them up at any other time. To create one, click on (+) at the top right of the panel.

You can call a **preset** by clicking on **load** to the right of your **preset.**

<img width="351" alt="LGML preset right click settings" src="https://user-images.githubusercontent.com/61836797/175048268-5a710c46-c307-4aec-bb67-06cb8275a39e.png">


To save parameters in your preset you must first make them **presetable**.
To make a parameter **Presetable** you have to right click on it and click on **“Pressetable”**.

Saving and clearing a parameter value in a preset:

Once the value has been set, on a parameter, by right-clicking on it you can select:

- **“Save to current”** to save the value in the currently loaded preset.
- **“Save to…”** to select another preset in which you want to save the value.
- **“Remove from current”** to erase the value in the currently loaded preset.
- **“Remove from…”** to select another preset in which you want to remove the value.

To delete the values you can also select the preset and in **( Inspector → Values )** click on a deletion cross to the right of the desired value

<img width="469" alt="LGML Preset Remove value" src="https://user-images.githubusercontent.com/61836797/175048505-5712d6d8-48bd-409b-97e3-9201cd4ecd81.png">


**Save Current:** To save the general state of all the parameters declared as presettable in the software in a **preset**, you can click on **save current** to save in the **preset** loaded. You can also left-click on a **preset** and then click on the **save** button in the **inspector** .

**Save child pressetable to current:** On an object you can right-click “**Save child pressetable to current”** this saves in the loaded **preset** only the parameters of this object.

You can also create **sub-presets** inside presets by clicking on the little (+) to the right of a preset. By loading a **sub-preset**, it will retrieve this will load the values of the parent preset by integrating the specific parameters saved **sub-preset**.

**Transitions: (TODO)**

<h2 id="mappings">Mappings</h2>

The different mappings allow you to interface your LGML device with other software or controllers.

For a MIDI mapping, we act as follows:

<img width="511" alt="Mapping" src="https://user-images.githubusercontent.com/61836797/175048579-a5412c40-f161-4e8b-8aa8-29a6bb87813c.png">


- **Interface**: choice of source;
- **Type**: type of MIDI message (CC, Note or Pitchwheel);
- **Channel**: selected midi channel;
- **Number**: CC message number;
- **Learn MIDI**: activation of automatic detection of incoming MIDI signals;
- **Target**: target of the MIDI mapping;
- **Input Range**: scale of input values;
- **Output Range**: output value scale;
- **Outside Behaviour**: defines the behavior of the mapping when the input value is outside the scale.
- **Boolean Behaviour**: defines the behavior of the mapping when the target is a boolean (True or False), Non-Zero means that everything positive is **true**.

For a Generic mapping:

<img width="510" alt="Mapping_Generic" src="https://user-images.githubusercontent.com/61836797/175048632-f11b7436-6f2d-4f23-ac85-45cbc3e27713.png">

This mapping makes it possible to create connections and exchanges of variables in LGML between the different modules or with other software.

- **Source**: origin of the signal;
    
<img width="172" alt="GenericList" src="https://user-images.githubusercontent.com/61836797/175048690-f4273a3e-4ee5-42fc-804e-b8bc3820fa23.png">

    
- **Target**: mapping target;
- **Input Range**: scale of input values;
- **Output Range**: output value scale;
- **Outside Behaviour**: defines the behavior of the mapping when the input value is outside the scale.
- **Boolean Behaviour**: defines the behavior of the mapping when the target is a boolean (True or False), Non-Zero means that everything positive is **true**.

<h2 id="mappingmacro">Mapping Macro:</h2>

<img width="511" alt="Mapping_macro" src="https://user-images.githubusercontent.com/61836797/175048738-b161b33d-6615-4af4-9956-9546f1ec02f7.png">


You can choose a value to map to a target in LGML.

- **Value**: arbitrary value;
- **Target**: mapping target;
- **Input Range**: scale of input values;
- **Output Range**: scales output values;
- **Outside Behaviour**: defines the behavior of the mapping when the input value is outside the scale.
- **Boolean Behaviour**: defines the behavior of the mapping when the target is a boolean (True or False), Non-Zero means that everything positive is **true**.

<h2 id="interfaces">Interfaces</h2>

**LGML** provides the ability to interact with external systems and other protocols through controller modules called Interfaces.

<h3 id="midi">MIDI</h3>

LGML can communicate with different systems, in particular with the MIDI protocol. This system allows mapping corresponding to the types of hardware controls desired by the user.

- **Log Incoming Data**: MIDI data reception indicator;
- **Log Outgoing Data**: MIDI data sending indicator;
- **Devices**: choice of MIDI input and output devices;
- **Is Connected**: MIDI device connection indicator.

<img width="503" alt="Midi_Interfaces" src="https://user-images.githubusercontent.com/61836797/175048961-a0a7f42b-6687-4587-9e2c-95ca5237ef63.png">


If you want to send MIDI data to another software on the same computer (like Ableton Live) you will need a **MIDI Loopback,** which will allow you to create virtual MIDI devices on your computer, which you can use in Output on Chataigne and in Input on your other software.

- On MacOS, you can use the "IAC Bus Manager"
- On Windows, I personally recommend **[[loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html)](https://www.tobias-erichsen.de/software/loopmidi. html)**, which is free, simple, stable and allows you to create as many virtual devices as you want.

You can even send MIDI data to another computer over the network using an **RTP MIDI device.**

- On MacOS, you can activate "MIDI Network" in the "MIDI Studio" panel
- On Windows, you can use **[[rtpMIDI](http://www.tobias-erichsen.de/software/rtpmidi.html)](http://www.tobias-erichsen.de/software/rtpmidi. html)**, which works the same way as Mac's "MIDI Network".

<h3 id="osc">OSC</h3>

The great strength of **LGML** is also its interactivity via the OSC protocol. You can then communicate in OSC with other software, such as [[Chataigne](http://benjamin.kuperberg.fr/chataigne/en)](http://benjamin.kuperberg.fr/chataigne/en), [ [Blux](http://benjamin.kuperberg.fr/blux/en)](http://benjamin.kuperberg.fr/blux/en) or any other software communicating in this way. In the **Inspector** you can modify the input and output OSC port of this interface and choose how many inputs and outputs.

- **OSC Input:** The OSC Input section manages the OSC receive settings. *If your module is not intended to receive messages, but only to send, then I advise you to deactivate this section (with the red button to the left of the title). In the list of modules in the "Modules" panel, you will see that the "Incoming Data" icon will become hidden when deactivating the reception. ***Local Port:** This is the port on which your external software goes send OSC messages.
- **OSC Outputs:** The OSC Outputs section manages settings for sending OSC messages. If your module is not intended to send messages, but only to receive, then I advise you to deactivate this section (with the red button to the left of the title). In the list of modules in the "Modules" panel, you will see that the "Outgoing Data" icon will become hidden when deactivating the sending. You can create as many Outputs as you want, each Output will send exactly the same data at the same time when a command is triggered.
     - **Local:** This forces the sending to the same computer and does not use the "Remote Host" field. Convenient for quickly switching between remote or local computer control.
     - **Remote host:** This is the IP address of the computer you are sending OSC messages to. You must disable "Local" to use this setting.
     - **Remote port:** The port to send messages to.
     - **Listen to Feedback**: allows you to listen to the response of the OSC source.

<img width="506" alt="OSC_Interfaces" src="https://user-images.githubusercontent.com/61836797/175049057-ae63d5d5-7893-4d4d-aa2c-4b310db88c78.png">


<h2 id="inspector">Inspector (Property Editor)</h2>

<img width="343" alt="View inspector" src="https://user-images.githubusercontent.com/61836797/175049095-e4be46a8-c1f7-4a2e-be07-5a603c4fd3c7.jpg">


The **inspector** is your main configuration panel, you'll spend a lot of time there! All properties of each selected object are displayed in detail in this panel.
If you select another object, then the display in this panel changes to show the properties of this newly selected object.

<h2 id="outliner"> Outliner</h2>

<img width="343" alt="Outliner" src="https://user-images.githubusercontent.com/61836797/175049226-18bf3ecb-0c4e-46a8-9d45-6414ec5aed41.jpg">


The **Outliner** allows you to access your **LGML** session tree with all the details and variables of your session.

You can click on the eye to the right of each element to choose whether or not it is visible from outside the software via OSC Querry.

<h2 id="dashboard">Dashboard</h2>

This **Panel** allows you to create a dashboard to easily interact with your session. You can place and customize all the elements; you can also create as many **Dashboards** as you want.

<img width="843" alt="View Dashboard" src="https://user-images.githubusercontent.com/61836797/175049344-cbd30181-f4fe-4cb7-ae7a-38a7869223ab.jpg">


**(+)** at the top right allows you to add a **Dashboard**
**Edit Mode**: allows you to switch from customizing your **Dashboard** mode to using the **Dashboard** mode (click on the buttons, drag the sliders, etc.)
**Snaping**: Activates snapping when you move objects to facilitate alignments

**List Icons**

<img width="40" alt="icon dashboard 1" src="https://user-images.githubusercontent.com/107990569/175055165-a6833adb-b5df-4da6-b0c7-85e624733aec.png"> Align left side elements on the leftmost element

<img width="40" alt="icon dashboard 2" src="https://user-images.githubusercontent.com/107990569/175056099-a19892b6-6f98-4cd3-9bd8-9ca5342b13aa.png"> Center elements vertically

<img width="40" alt="icon dashboard 3" src="https://user-images.githubusercontent.com/107990569/175056119-f9fd5445-c1d2-4f4c-9567-120b8e7423e9.png"> Align the right side elements on the rightmost element

<img width="40" alt="icon dashboard 4" src="https://user-images.githubusercontent.com/107990569/175056142-543251d0-e2b1-4724-96e6-5b230bff52b3.png"> Align the top of the elements on topmost element

<img width="40" alt="icon dashboard 5" src="https://user-images.githubusercontent.com/107990569/175056181-9beb081d-f26c-4d92-a4f2-3b2765549468.png"> Center elements horizontally

<img width="40" alt="icon dashboard 6" src="https://user-images.githubusercontent.com/107990569/175056211-235f8c00-669f-42d6-b9ab-5f8f93375c54.png"> Align the bottom of the elements on the lowest element

<img width="40" alt="icon dashboard 7" src="https://user-images.githubusercontent.com/107990569/175056251-2d234bff-4db3-4476-9672-b00a5b36c257.png"> Distributes elements evenly horizontally

<img width="40" alt="icon dashboard 8" src="https://user-images.githubusercontent.com/107990569/175056274-760adbfc-32f2-4a5c-8fd7-63c7f475f983.png"> Evenly distributes elements vertically

<img width="40" alt="icon dashboard 9" src="https://user-images.githubusercontent.com/107990569/175056292-aba1b3da-7dfa-45a4-a9a5-51cdec89f9e4.png"> Enable snapping of elements on the grid

<img width="40" alt="icon dashboard 10" src="https://user-images.githubusercontent.com/107990569/175056311-1eac5a38-1969-412a-bcf0-6b814cc459a9.png"> Displays the magnetic grid

<img width="90" alt="icon dashboard 11" src="https://user-images.githubusercontent.com/107990569/175056337-6943bb22-747d-41a4-b019-0e32eefa9960.png"> Modifies the size of the magnetic grid cells

To add an element to the Dashboard you can, on most buttons/variables of the software, do (right click → send to dashboard → [Dashboard name])

To customize your buttons (modify the way of interacting, the text, the colors, add images…), click on an element and modify its characteristics in the **panel** **inspector**

<h2 id="logger">Logger</h2>

The **Logger** is your talkative friend. It will give you information about everything that happens in the software:

- Software version
- Your computer's IP address
- If something is good or bad
- Incoming and outgoing communication flows. (Preferences → OSC Remote Control → Log Incoming or Log Outcoming)

<h2 id="parrots">Parrots</h2>

The **panel** **parrots** is a recorder, a parrot. It allows you to record the evolution of a value or an object over time and then replay it whenever you want. This tool is very practical when you use material at a time T to which you will not have access for some time; in order to record its behavior in LGML and replay it later.

To use the **parrots** on a value, you can press the (+) at the top right of the **panel**. You can also do (right click → **set in Parrot** → choice of parrot).

Then, in the **inspector:**

- **Current Record**: Choice of component where to record
- **Status**: status of the **parrot**
- **Start Record**: start recording
- **Stop Record**: Stop recording
- **Play**: play the recording
- **Pause**: Pause recording
- **Stop**: Stop recording
- **Trim to first Data**: Go to the first record value
- **Trim to last Data**: Go to the last value of the record
- **Force Start Value**: ***(TO BE COMPLETED)***
- **Play progress**: playback progress status
- **Loop**: Play in a loop
- **Targets**: choice of elements to be recorded in the record
- **Records**: List of recording files

<h2 id="detective">The Detective</h2>

**The Detective** allows you to follow the evolution of a parameter over time.

right click on a parameter → **watch this with the detective**

<h2 id="warnings">Warnings</h2>

The **Warning** panel gathers all errors detected in the software such as broken links, badly initialized OSC or TCP servers, etc.

<h2 id="help">Help</h2>

This panel is an ideal reminder to start with, and will show you information and keyboard shortcuts for the item you are hovering over with the mouse.
