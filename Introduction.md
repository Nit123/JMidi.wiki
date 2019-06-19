# What is JMidi? #
JMidi is a Java library used to parse and interpret MIDI files for the purpose of data analysis. It is currently being developed by Nitesh Kartha and the first beta (v0.1-larghessimo-beta) has been released. 

The library is under the MIT License, whose rights and privileges granted are explained on [this site](https://www.techopedia.com/definition/3287/mit-license) as well as the license [page](https://github.com/Nit123/JMidi/blob/master/LICENSE) of this project.

## What is MIDI? ##
MIDI stands for *Musical Instrument Digital Interface* and according to [Wikipedia](https://en.wikipedia.org/wiki/MIDI), it is a a technical standard that describes a communications protocol, digital interface, and electrical connectors that connect a wide variety of electronic musical instruments, computers, and related audio devices for playing, editing and recording music. The MIDI standard is maintained by the [MIDI Manufacturers Association](https://www.midi.org/).

Most importantly for JMidi, MIDI does not store the actual audio waves/sound files required in order to listen to music. Rather it stores MIDI messages that tell a MIDI sequencer (or other MIDI devices) what to play, how long, how fast, etc. This allows a MIDI file to be a lot smaller than an equivalent MP3 or WAV file as well as allows us to interpret music without needing to interpret the sound waves produced.

For more information about MIDI, the [Wikipedia](https://en.wikipedia.org/wiki/MIDI) page is a good place to start.

## Why Java? ##
This is more of a personal preference on my part given that I am most experienced with Java. However, Oracle already provides great support for MIDI through its [MIDI Package](https://docs.oracle.com/javase/tutorial/sound/overview-MIDI.html). Though Oracle's MIDI package is mainly used for creating software to run and edit MIDI files, JMidi harnesses the package and gears it towards data analysis of music/MIDI files.

# UNDER CONSTRUCTION #