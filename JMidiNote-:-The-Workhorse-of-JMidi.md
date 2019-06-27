# JMidiNote: The Workhorse of JMidi
Oh boy...here we go:

JMidiNote is arguable the most important class in this coding library. It stores the information for MIDI note messages, the most common MIDI message. Usually there are two MIDI note messages for each corresponding note in the music --- an NOTE ON message and a NOTE OFF message (or a NOTE ON message that turns the last note off, usually through *having no velocity*). However, there will only be one JMidiNote per note in the music as JMidi consolidates the 