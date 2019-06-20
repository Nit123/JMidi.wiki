# MidiTester #
[MidiTester](https://github.com/Nit123/JMidi/blob/master/src/MidiTester.java) is an optional tester file created for JMidi for the purposes of testing out new features.

Currently, MidiTester simply prints out all the JMidi objects created in the order they are created. In MidiTester.java, you will find the following line:

`public static final String FILE_NAME = `

On this line, you need to enter the file path of the MIDI file you wish to analyze. This can be either *relative* or *absolute* file paths. 

For example:

`public static final String FILE_NAME = ".\\MIDI_Files\\Fur_Elise.mid";` represents a relative file path to the Fur_Elise.mid file located in the MIDI_Files directory of this repository (or wherever the project is).

An absolute file path depends on where in the computer/system you are storing the file. For more information, see this [site](https://phpdelusions.net/articles/paths#absolute).

A final note: you will encounter these commented lines in the main method of MidiTester.java:

`// PrintStream out = new PrintStream(new FileOutputStream("output.txt"), true);`

`//  System.setOut(out); `

These lines will create an output text file to store the results of the MidiTester run rather than printing it out to the console.

This section will update when more is added to MidiTester.

