# Nodes | Modules

**LGML** works with a nodal interface composed of blocks with various functionalities. These **Nodes** contribute to the great modularity of the software. These **Nodes** are composed of inputs and outputs signified by blue squares for sound and green squares for MIDI information. The **Nodes** each have an associated **Inspector** where you can customize the characteristics of each of these modules.

<h2 id="cables"> Cables (routing nodes) </h2>

<img width="553" alt="LGML Cables" src="https://user-images.githubusercontent.com/61836797/175042943-37af1840-1991-4e96-8e79-fc7c6a2f424b.png">

In the Node 2D panel, the user can route the signal between two **Nodes** using cables connecting these different objects.
We create cables with the mouse between an output of a **Node** and the input of another.
These cables can be moved by drag and drop from the blue circle at their end.
By selecting a cable, in the **Inspector** you can route the signal inside the cable itself between the outputs and inputs of the corresponding nodes. The properties of each of the nodes make it possible to define the number of inputs and outputs of these (cf: Num Channels in the Nodes)

<h2 id="audio">Audio</h2>

<h3 id="audioin">Audio In</h3>

Sound input modules, user definable number of input channels and one output channel. Several parameters are also available, volume, activity (active or not) and level display (**RMS**). The analog sound necessarily enters through this **node**.

<img width="164" alt="Audio In" src="https://user-images.githubusercontent.com/33526688/175060935-83aed727-3b73-40d2-b352-dcaa35636c1b.png">

- **Gain**: manages the audio gain;
- **Active**: activates or deactivates the audio;
- **RMS**: volume indicator.

<h3 id="audiooutput">Audio Output</h3>

<img width="149" alt="Audio Out" src="https://user-images.githubusercontent.com/33526688/175061137-c808c2c8-204b-4b61-b4ed-c85425ef2f07.png">

Very similar to the input module but with outputs.
The settings are also the same. The analog sound necessarily comes out of the software through this **Node**.

- **Gain**: manages the audio gain;
- **Active**: activates or deactivates the audio;
- **RMS**: volume indicator.

<h3 id="audiolooper">Audio Looper</h3>

The looper is an important part of LGML. It allows you to record audio tracks so that you can loop or play them later.

<img width="373" alt="AUDIO LOOPER" src="https://user-images.githubusercontent.com/33526688/175062363-9c30ae78-18df-4729-9654-292e07686979.png">

Audio Looper Node

- **Is Node Playing**: lights up when the looper is playing
- **Channel Per Track**: number of audio channels circulating in each track, this affects the number of inputs and outputs of the node
- **Output Mode**: Mixed Only, Track Only, Mixed and Tracks

**Out**: audio output

**View**: defines which parameter to display in the nodal view in 2D

**Track Parameters**: track parameters

- **Track Count**: number of tracks
- **Current Track**: current track selected (useful for mapping)
- **Current Section**: current track section selected (useful for mappings)
- **Play Stop Fade**: duration in ms of the fade out of the track

**Recording**: recording parameters:

- **Recording State:** recording status
- **Quantization:** quantization mode (Default, First Loop, Bar, Beat, Free)
- **Fill Mode**: defines how to fill the buffer when the measurement is incomplete
- **Double Rec Mode:** defines the behavior when the REC button is already pressed
- **Double Rec Value**: the recording time defined by the mode just above.
- **Temp Mute Mode:** defines how to mute the next measure
- **First Rec Threshold:** if the Rec button is not activated, defines a detection threshold activating recording
- **Monitor Mode:** defined how to monitor (Always, Armed Track, When Recording, Off)
- **Fade Time:** number of ms of fade between the beginning and the end of the loop

**Controls**: allows you to activate looper controls

**Save and Load**: settings for saving and loading behaviors

- **Save and Load Mode**: None, Auto, Auto no Overwrite, Load only, Save Only
- **Sample Directory**: directional path for saving or loading a sample
- **Save Samples**: activates the recording of the sample
- **Load Samples**: activates the loading of the sample
- **Clear Samples**: activates the clear of the sample

**Tracks**: properties specific to each looper track

- **Gain**: Volume of the track
- **Active**: Mute or not the track
- **State**: State of the track (Iddle - will record - recording - finish record)
- **Record**: To start a recording
- **Play**: Playing the track
- **Stop**: Stop playing the track
- **Clear**: Deletes the content of the track
- **Current Beat**: Current beat during sample playback
- **Current Bar**: Current bar during loop playback
- **Progress**: Temporal progression of the sample
- **Num beat**: Adapts the size of the loop to a precise number of measures, on 0 the playback of the loop is done at the speed where it was recorded.
- **Section**: Allows you to assign the loop to a group.

<h3 id="sampler">Sampler</h3>

The sampler allows you to sample an audio source into non-quantized and easily triggered sound events. His **Node** is a piano keyboard. It offers standard possibilities such as the type of playback [**Play Mode**] or options on the envelope (Attack, Delay, Sustain, Release). You can also import or export the samples that are made by the user.

<img width="261" alt="Sampler" src="https://user-images.githubusercontent.com/61836797/175043366-1af689ac-3106-4cc1-b5d2-760e65f56895.png">


- **Num Channels**: number of channels used for recording and playing.
- **Monitor**: audio input monitor.
- **Play Mode**: how samples are processed (Hit Loop, Hit One Shot, Peek Continuous, Keep Hold).
- **Auto Key**: defines whether the triggering of an unrecorded note is made from the nearest recorded note or not.
- **Fade Time MS**: number of ms of fade between the beginning and the end of the sample
- **Is Recording**: recording indicator
- **Clear Mode**: choice of clear mode for played or recorded notes
- **Clear Last Mode**: Last Played or Last Recorded
- **Clear Last**: activation of clear last
- **Clear All Notes**: activation of Clear all notes
- **Attack**: attack time in ms
- **Attack Curve**: shape of the attack
- **Decay**: decay time in ms
- **Sustain**: sustain value in dB
- **Release**: release time in ms
- **Release Curve**: shape of the release
- **Samples Folder**: sample folder
- **Export Samples**: activation of sample recording.

<h3 id="vst">VST</h3>

**LGML** offers the possibility of integrating **VST**s in its interface. First of all in the global settings, **LGML** offers the possibility to scan the whole disk to find the VSTs **(Global Settings → VST Plugin Paths → Rescan)**.

<img width="211" alt="VST" src="https://user-images.githubusercontent.com/33526688/175062667-39e3c6ed-3efd-4cc7-9a9b-7a3a001aa94c.png">

- **Audio Input**: choose the number of audio inputs
- **Audio Output**: choose the number of audio outputs
- **VST**: selection of the desired VST
- **Preset**: preset selection
- **Num Macros**: selection of the number of macros for this vst
- **Auto Bypass Macro**: choose which macro index is bypassed
- **Auto Bypass Range**: scale on which the VST is bypassed

<h3 id="mixer">Mixer</h3>

A simple mixing function is also available, where you choose the number of inputs and outputs. You can then choose to mute the inputs or outputs (with the toggle [Active]), as well as the gain of these tracks. The index is used to route an input to the outputs.

<img width="213" alt="Mixer_Node" src="https://user-images.githubusercontent.com/61836797/175043623-92980ddf-9ca5-4e10-a6f6-4e80f62489fe.png">

<h3 id="spat">Spat</h3>

In the same philosophy as the mixer, **LGML** makes it possible to spatialize the sound. This interface can be customized with a number of defined inputs and outputs. The different Modes allow you to define the type of spatialization and their shape. This **node** allows you to do quadraphony for example.

- **Audio Input**: number of inputs
- **Audio Output**: number of outputs
- **Mode**: spatialization mode (Circle or Free)
- **Position**: point position
- **Radius**: size of the circles
- **Circle Radius**: spacing of the circles
- **Circle Angle**: rotation of circles
    
<img width="608" alt="SPAT" src="https://user-images.githubusercontent.com/33526688/175064825-e4369df7-82e3-4bcb-b536-78a9d0d1a163.png">
    

<h3 id="audiorouter">Audio Router</h3>

Allows different inputs and outputs to be routed together with different groups.

<img width="239" alt="AUDIO ROUTER" src="https://user-images.githubusercontent.com/33526688/175064926-f4971f81-5548-446d-a0dc-cf9e195ac57c.png">

- **Audio Inputs**: number of audio inputs
- **Audio Outputs**: number of audio outputs
- **Channels Per Group**: number of channels per group
- **Input**: current input selection
- **Output**: output selection
- **Transition**: transition time between outputs in ms

<h3 id="audiorecorder">Audio Recorder</h3>

Allows you to record sound. You can choose to record synchronously with the various events of the LGML device.

<img width="214" alt="AUDIO RECORDER" src="https://user-images.githubusercontent.com/33526688/175065025-94a7e25a-99c0-4f70-9852-0e50027e0225.png">

- **Audio Inputs**: number of inputs
- **Rec Folder**: file folder
- **Base Filename**: file name
- **Auto Rec On Play**: activates recording on a play
- **Auto Stop on Stop**: activates the stop on the global stop
- **Separate Channels**: activates the separation of channels
- **Rec**: activation of recording
- **Is Recoding**: recording indicator

<h3 id="audioanalysis">Audio Analysis</h3>

Allows you to analyze the input sound in several ways, notably in frequency analysis with an FFT.

<img width="224" alt="AUDIO ANALISYS" src="https://user-images.githubusercontent.com/33526688/175065115-841b2d50-d7a3-4e63-bb59-0ae1fc5a00bf.png">

- **Activity Threshold**: activity detection threshold
- **Pitch Detection Method**: pitch detection method (None, MPM, YIN)
- **Keep Values**: keeps the previous value in memory when nothing is detected

<h2 id="midi"> **MIDI** </h2>

<h3 id="midio">MIDI IO</h3>

<img width="240" alt="MIDI IO" src="https://user-images.githubusercontent.com/33526688/175059283-c3d45b84-c7f9-48d1-a3da-adf476ab0baf.png">

- **Node** allowing MIDI interfacing with external devices.
- **MIDI device**: The setting of the MIDI inputs **IN** and **OUT** allows you to select the tool with which you want to communicate in MIDI.
- **Pedal Sustain**: If checked, MIDI CC 64 will be interpreted as sustain data.
- **Force sustain**: If checked, the sustain will be determined manually.
- **Force note offs on enable**: Cuts all MIDI note data on state change.
- **Log incoming** messages: Display incoming MIDI data in the **Logger**.
- **Auto Feedback**: Sends incoming MIDI messages to the Output.
- **Send clock**: Sends Clock data to the connected MIDI device.


<h3 id="midilooper">MIDI Looper</h3>

**LGML** also offers a MIDI Looper operating in the same way as the **Audio Looper** both in terms of organization and interface but looping midi signals.

<img width="378" alt="MidiLooper_Node" src="https://user-images.githubusercontent.com/61836797/175044971-65bcbf14-2d09-4d40-bfcd-4a78e7936219.png">

<h2 id="container">**Container**</h2>

The Container allows you to optimize the display and create your own personalized **Nodes** from the functions described above.

<img width="261" alt="Container_Node" src="https://user-images.githubusercontent.com/61836797/175045003-e8e6ac65-b156-46d0-ab7e-cd30430206cd.png">


Container Node

Once the **Container** has been created, you can click on the blue button with a key to access its content.

<img width="496" alt="Containeer_Contenu" src="https://user-images.githubusercontent.com/61836797/175045033-c52c3e14-a40c-478f-a773-4f495ccb2d1f.png">


For example in the image above we have created an audio input and output. The output of the **Container** will be the **Audio Out**.
