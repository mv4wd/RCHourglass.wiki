# Welcome to the RCHourglass wiki!
Here you'll find information about the project status and building instructions

# What is RCHourglass?
RC Hourglass is a project to develop a DIY automatic timing system that can be used in RC racing and other sporting events.
The focus of the project is hardware design of the pieces of the system. The hardware is compatible with existing lap timing software.The project idea comes from two threads in RCTech.net forums about lap timing devices design by Howard Cano.The scope of the project is to simplify the design, document the building process and 
add new features.

# How does it work?
The system is made of 
* an active transponder, installed in every car. The circuit is usally battery powered by the ESC or battery in the model. Every transponder sends out a radio signale that contains a unique number.
* a detection loop, on the track. This is simply a loop of wire fixed on the finish line of the circuit, either on the ground or above the track.
* a loop amplifier. It's a small circuit located at the loop, that connects to the decoder with a coax cable (like sat TV cable).
* a decoder. It's a USB interface between the loop amplifier and the computer. The purpose is to decode the radio signal and identify the passing transponders. This information feeds the timing software.
* a computer with a timing software. The computer reads passing timestamps and transponder numbers from the decoder. The timing software records lap times and decides who wins the race.

[[https://github.com/mv4wd/RCHourglass/blob/master/Schematic/System schematic.png|alt=RCHourglass sytem]]

# License
See licensing terms in the GitHUB repository main page.
