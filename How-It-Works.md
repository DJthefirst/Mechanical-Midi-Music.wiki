## Project Overview
The MMM Project consists of a Server that sends MIDI messages (Musial Commands) to one or more Client Devices that execute the playing of received musical notes. The Server receives MIDI Messages from MIDI Files, Keyboards, and DAWs (Digital Audio Workstation).

![image](https://github.com/DJthefirst/Mechanical-Midi-Music/assets/37967524/529b4a9e-b0d1-4637-b100-8ff20cb0fc21)

## MIDI Messages
Raw MIDI messages are used for seamless compatibility between MMM and other MIDI devices. The MIDI protocol has 16 channels over which messages can be sent. MIDI channels 1-4 could contain a songs Melody and Harmonies while channel 7 could be a guitar solo, and 10 designated the drum track. 

![image](https://github.com/DJthefirst/Mechanical-Midi-Music/assets/37967524/d0eb085d-8564-49f9-9d86-fbcfbf196dd6)

MIDI messages consist of a Header With the MSB (Most Significant Bit) set to 1. The Header contains the MIDI messages type and channel followed by associated Data bytes. The most basic MIDI messages consist of Note On and Note Off events followed by messages specifying changes in Note velocity and Pitchbending. 

## SysEx Messages
A Custom MIDI Message User defined to configure Client Devices

## Server
The server can be any application that takes a MIDI input such as a Keyboard, DAW (Digital Audio Workstation), or MIDI file and forwards the messages to a pool of devices over a Serial, UDP, or MIDI DIN connection. The Server sends standard MIDI messages to every connected device and SysEx configuration commands to individual devices. Some examples would be the Web Configuration GUI or as all MMM messages are raw MIDI messages a tool such as [_Hairless MIDI_](https://projectgus.github.io/hairless-midiserial/?source=post_page---------------------------). 

![image](https://github.com/DJthefirst/Mechanical-Midi-Music/assets/37967524/e1dd2a7a-d08b-4360-a184-07a9a55fdb3f)

## Client Device
The Client Device is responsible for receiving MIDI Messages Mapping Notes to Instruments and controlling the playing of physical Instruments. 

Each Device is broken into a Network Handler, a Message Handler, a pool of note Distributors, and an Instrument Controller. The network Handler manages incoming and outgoing messages over Serial, UDP, or DIN. the incoming messages are stored in a MidiMessage struct and passed to the Message Handler.

The MessageHandler is responsible for parsing and sorting messages. The message handler sorts between Instrument-specific messages, Device-specific messages, and custom SysEx messages. The MessageHandler also keeps track of the message Distributors and forwards instrument-specific messages to their designated Distributors according to channel. 

The Distributors are in charge of distributing messages across a pool of virtual instruments. Each distributor is configured with a list of accepted MIDI channels a distribution method and a list of instruments to manage. When the device receives a new Note On message the MessageHandler passes the message to the distributors that accept the messages channel. Then based on the distribution method the distributor will sort through all of the instruments in its pool and return the best match based on its position and the number of concurrent notes each instrument is playing.

![image](https://github.com/DJthefirst/Mechanical-Midi-Music/assets/37967524/9d279484-fa0e-4a92-a82e-523c1bf28e9d)

The InstrumentController keeps track of playing all instruments and IO. There is only one Instrument Controller per device so individual instruments are often stored in arrays. The InstrumentController runs a periodic interrupt to update IO in accordance with the playing of notes. An example of this interrupt might be the toggling of a pin at 440hz producing a squarewave A4 Note. Several helper functions are used by Distributors such as isNoteActive for determining what instruments to play and stop playing notes on.

## Instrument Types
Currently, there are two main instrument types PWM-based and Toggled. 

PWM-based instruments include FloppyDrives, StepperMotors, Piezo Buzzers, and other devices that have a motor. These devices produce music by toggling a pin at the frequency of the desired note. ex. 440hz for A4. PWM instruments do not produce accurate pitches at high frequencies as the microprocessor can not toggle pins fast enough. 

Toggled instruments include mallet instruments such as drums and bells where each note requires only a pin pulse and resonant instruments like Trumpet, Piano, and Guitar where instruments have states of playing or not playing. Toggled instruments require less overhead as they naturally produce pitches.