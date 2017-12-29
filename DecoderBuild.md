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
![Checking the components for the loop apmplifier](./images/DecoderBuild/Loop%20amplifier%201.png)

[[https://github.com/mv4wd/RCHourglass/blob/master/Schematic/Decoder/LoopAmplifierRevB6.jpg|alt=The original loop amplifier schematic]]

## Step 2.

Mount the components. Beware of the connection of *R5* (see the red modification) and the connection from *C5* to *C8*.
To make the assebly fit I did join *C7* and *R13*. *R10* on my board is a series of two resistors because I didn't have 300 ohm.
The last image shows that ground lines are connect in a 'star' way, so that each component has its own ground path.

![Loop amplifier step 2](./images/DecoderBuild/Loop%20amplifier%202.png)
![Loop amplifier step 3](./images/DecoderBuild/Loop%20Amplifier%203.png)
![Loop amplifier step 4](./images/DecoderBuild/Loop%20Amplifier%204.png)
![Loop amplifier step 5](./images/DecoderBuild/Loop%20Amplifier%205.png)
![Loop amplifier step 6](./images/DecoderBuild/Loop%20Amplifier%206.png)
![Loop amplifier step 7](./images/DecoderBuild/Loop%20Amplifier%207.png)
![Loop amplifier step 8](./images/DecoderBuild/Loop%20Amplifier%208.png)
![Loop amplifier step 9](./images/DecoderBuild/Loop%20amplifier%209.png)






