The MMM Project consists of a Server that sends Midi messages (Musial Commands) to one or more Client Devices that execute the playing of received musical notes. 

## Midi Messages
Raw Midi messages are used for seamless compatibility between MMM and other Midi devices. The Midi protocol has 16 channels over which messages can be sent. Midi channels 1-4 could contain a songs Melody and Harmonies while channel 7 could be a guitar solo, and 10 designated the drum track. 
Midi messages consist of a Header With the MSB (Most Significant Bit) set to 1. The Header contains the Midi messages type and channel followed by associated Data bytes. The most basic Midi messages consist of Note On and Note Off events followed by messages specifying changes in Note velocity and Pitchbending. 

## SysEx Messages
A Custom Midi Message User defined to configure Client Devices

## Server
The server can be any application that takes a midi input such as a Keyboard, DAW (Digital Audio Workstation), or Midi file and forwards the messages to a pool of devices over a Serial, UDP, or MIDI DIN connection. Some examples would be the (Work in Progress) Web Configuration GUI or as all MMM messages are raw MIDI messages a tool such as _Hairless MIDI_. 

## Client Device
The Client Device is responsible for receiving Midi Messages Mapping Notes to Instruments and controlling the playing of physical Instruments. 

Each Device is broken into a Network Handler, a Message Handler, a pool of note Distributors, and an Instrument Controller. The network Handler manages incoming and outgoing messages over Serial, UDP, or DIN. the incoming messages are stored in a MidiMessage struct and passed to the Message Handler.

The MessageHandler is responsible for parsing and sorting messages. The message handler sorts between Instrument specific messages, Device specific messages, and custom SysEx messages. The MessageHandler also keeps track of the message Distributors and forwards instrument-specific messages to their designated Distributors according to channel. 

The Distributors are in charge of distributing messages across a pool of virtual instruments. Each distributor is configured with a list of accepted midi channels a distribution method and a list of instruments to manage. When the device receives a new Note On message the MessageHandler passes the message to the distributors that accept the messages channel. Then based on the distribution method the distributor will sort through all of the instruments in its pool and return the best match based on its position and the number of concurrent notes each instrument is playing.

The InstrumentController keeps track of playing all instruments and IO. There is only one Instrument Controller per device so individual instruments are often stored in arrays. The InstrumentController runs a periodic interrupt to update IO in accordance with the playing of notes. An example of this interrupt might be the toggling of a pin at 440hz producing a squarewave A4 Note. A number of helper functions are used by Distributors such as isNoteActive for determining what instruments to play notes and stop playing notes on.