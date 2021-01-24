# Concepts: The Pipeline

Unlike previous versions of the Orbotron, based on the Arduino and C++, we're pleased to offer a ton more customizability and power with CircuitPython.  However, with great power comes great responsibility (and technical confusion) so read on to understand how the Orbotron works!

## main() ##

Look in the "basic joystick" program; at the bottom, you'll see the `main()` function, which at the time of writing looked like this:

```python
def main():
   supervisor.set_next_stack_limit(4096*3)
    pipeline = connect_pipeline([
        UARTSource(),
        Packetizer(Packet_lengths_spaceorb),
        PacketProcessor(Packet_processors_spaceorb),
        ChordingAdjustment(),
        SensitivityAdjustment(flatten)
        ])
    print( pipeline[-1])
    
    pipeline[2].attach(StdOutObserver("Processed Packet"))
    pipeline[3].attach(StdOutObserver("Adjusted Packet"))
    pipeline[-1].attach(MemObserver())
    pipeline[-1].attach(HidReporterObserver())
```

As you can see, this sets up a pipeline of stages, and then continuously sets the start of the pipeline to "tick".  What does this do?

## Pipeline stages

1. The SpaceOrb processing pipeline starts with a `UARTSource` stage, which pulls in characters one by one from the serial port
2. These characters then go to a `Packetizer`, which assembles the characters into packets of communications
3. Those packets are then processed by a `PacketProcessor`, which has a number of sub-functions that take SpaceOrb packets and then send messages like "axis status" and "button press" to the next stage in the pipeline
4. The next stage is a `ChordingAdjustment` which takes in the native SpaceOrb button presses (six buttons) and "maps" them to 16 virtual buttons
6. The final stage is a `SensitivityAdjustment` which adjusts the axes according to some sensitivity curve. 

## Observers

At each stage of the pipeline, you can attach "observers" of various types.  Here, we have some for debugging and some for doing what we really want--sending out HID (Human Input Device) messages so that we have a game controller!  Just for fun, let's look at these:

1. Stage 2 (they're labeled from 0, so this is the "PacketProcessor") has a `StdOutObserver` attached, which just prints its label ("Processed Packet") and then the message it got from the previous stage.  If you connect a terminal to the serial data port created by the Orbotron, you will see a lot of messages like `Processed Packet :  {'buttons': 9, 'axes': [23, 114, 1, 97, -2, 0]}`
2. Stage 3 (`ChordingAdjustment`) has more observers attached: first is another `StdOutObserver` which puts out the message `Processed Packet :  {'buttons': 32, 'axes': [23, 114, 1, 97, -2, 0]}` showing you the adjusted packet has modified the `buttons` entry by enabling chording
3. The last stage (-1 in Python means the last element in a sequence) in this example also has a `MemObserver` so you can see how much memory has been used (for example `Mem: 4336`)
4. Finally, the last stage also has the all-important `HidReporterObserver`, which converts the incoming packet into the HID message that appears as the game controller!

You may have noticed that the final stage (4, the `SensitivityAdjustment`) doesn't have any observers.  Try editing `code.py` on your spaceorb and changing the `HidReporterObserver` to attach to stage 4 instead.  You'll see the axes respond slightly differently!

## Don't want chording?

If you don't want chording, try editing `code.py` and deleting the `ChordingAdjustment()` line or disabling it by "commenting it out" by adding a # character to the start.
## Sensitivity

You can see that the `SensitivityObserver` accepts an argument--a function which transforms each axis.  In this case, the function is "flatten", defined earlier in the source code:

```
def flatten(x):
    power = 3
    x = float(x)/512
    x = (x**power)*512
    return int(x)
```

Try setting "power" to different (positive and odd!) values.  The higher it is (up to about 15) the "flatter" the interior of the curve will be and the "steeper" the edges.

## Coming features

Since the pipeline is very customizable, we hope to support multiple devices (like the old desktop spaceballs and magellan spacemouse--they're coming!) as well as other fun features like keyboard and mouse bindings!

# HELP, I BORKED MY ORBOTRON!

Try downloading any of the programs (basicjoystick being the most normal one) and just copying the `code.py` and `lib` files onto the "USB Drive" that represents the Orbotron (usually named "CircuitPy").  You can also try connecting to the `COM` port it creates to see any debug output.  Always feel free to contact me, file an issue, or start a discussion!