# Decoder build instructions

This instruction will guide you through building:

* the loop amplifier
* the decoder
* programming the PSOC board with the firmware

The loop amplifier is the same as **Cano** decoder, so you can use that if you already have it.

# General building tips
The project can be built on perfboard. A PCB might be useful, but I think it's better to wait the final design before investing in a PCB. One of the advantages of the PSOC module is that all the higher frequency logic is within the chip. Still the circuit amplifies the weak 5MHz transponder signal, so using a breadboard might not be a good idea.  I use to build by bending the components pins and twist/solder them, so only a couple of bridge wires are used.  

I don't say that component selection is critical, but when possible I tried to match the paired BJT's HFE and resistors values. I've used a plastic case with no shielding. Shield can be added later if necessary with aluminum foil, and probably it's mostuseful in the loop amplifier where the signal is lower.

For the loop connectors I've used banana style plugs, for the shielded antenna cable I've used sat TV F connectors.

**NOTE for the photos**. You might notice that BJTs on my **decoder board** photo are 'swapped'. This is because I used pairs of BC547 and BC307 instead of 2N3904 and 2N3906.

**In the build instructions I've overlayed a BJT shape to show 2N39xx orientation. The photos of the loop amplifier are for
2N3904 & 2N3906 BJTs.**

# Loop amplifier build

The loop amplifier is the original 'Cano' schematic

## Step 1.
Select the components and lay them on the schematic, to check that nothing is missing. Check markings/values twice before soldering.
Notice that J4, C6 and R12 have not been used.

![Checking the components](./images/DecoderBuild/Decoder%201.jpg)

[[https://github.com/mv4wd/RCHourglass/blob/master/Decoder/Schematic/LoopAmplifierRevB6.jpg|alt=The original loop amplifier schematic]]








