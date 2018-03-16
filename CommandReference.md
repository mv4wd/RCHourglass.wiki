# Decoder protocol and command references

RCHourglass decoder uses the CANO protocol to notify transponder passings to the lap timing software.

The protocol is quite simple and is made of lines ended by Carriage Return and Line Feed.

The passing record is 14 characters long in the format nnnnnntttttttt, where nnnnnn is an ASCII HEX string that represents the transponder number.

The tttttttt part is an 8 character ASCII string representing the passage time in quarters of milliseconds from decoder startup.



# Decoder commands/operations

RCHourglass decoder can execute commands. A software configurator called RCHourglassManager is available for download here.
The source of RCHourglassManager can be used as a starting point to port to other platform or to study the protocol.

To issue manual commands, a terminal program like PUTTY or Hyperterm can be used to connect to the COM port. 
**NOTE**: manual command does not have any feedback while typing, so you might want to type 'blind' or enable feedback in terminal options.
When **ENTER** is hit, the command is executed.

# VERSION and LICENSE

The **VERSION** command will show the current firmware version.

The **LICENSE** command will show the licensing terms for RCHourglass project. Notice that any derivative work MUST respond to this command with the same licensing terms.

# Mode setup

The mode setup commands will make the decoder change the emulation mode.

**CANO MODE** restores the decoder as the standard at startup. The decoder works in CANO emulation mode but decodes the RC3 and hybrid transponder numbers

**CANO CLASSIC MODE** The decoder works in CANO emulation mode but doesn't decode the RC3 and hybrid transponder numbers. This is kept for compatibility
in case 'CANO' transponder numbers have been registered in the lap timing software database, but should not be used.

**MONITOR MODE** this is a mode that writes to serial *every* packet read by the loop, without any decoding. Useful to check circuit performance/issues.

**AMBRC MODE** this is an experimental emulation for AMBRC protocol. Just passage records with number of hits are supported. This should make the decoder work with other lap timing softwares.

# Transponder management

The RC4 transponders can be detected only after they've been registered in the decoder memory. RC4 Hybrid should not need registration.

As for version Beta 3, a maximum of 40 transponders can be kept in the memory and persist even in case of power disconnection.

## How to register RC4 transponder

Place and stop the car above the wire. 

The blue LED on the PSOC board should be well lit.

Avoid any other car passage. Issue the command **REGISTER _tx number_**, for example **REGISTER 3462137**

The decoder will start learn and return success or failure. In case of failure, reposition the car and/or check correct loop connection. 

In case of success, the 12 most important 'packets' of the transponder are reported, with the number of hits for each one.

A minimum number of hits above 30, with the maximum above 100 is a very good target. 

The registration can use a nickname for the transponder, like **REGISTER 3462137 MARCO**. The nick name will appear in the list of registered transponders.

The last option is to make a transponder 'important' that is it's never going to be 'kicked out' of the memory if the limit of 40 transponders is reached.

Important transponders can be only deleted manually. When the memory is full, the oldest non important transponders are deleted to make room for the last registered one.

For example, to register yours as an important transponder, write **REGISTER I 3462137 MINE** where MINE is the optional nickname.

Learn process can be interrupted with the **ABORT** command, but it will  timeout if no transponder is detected.

The **LIST** command will show the registered transponders.

The **DELETE _tx number_**, for example **DELETE 3462137**, will remove a transponder registration from the decoder memory.

The **INFO _tx number_**,  will show registration informations for a specific transponder. 

This commands are made to backup on the computer registration informations.

**Flashing a new firmware will EREASE the registrations done.**

# Beeper and led management

The beeper duration and frequency can be reported with the **GET BEEPER** command. 

First parameter is beep duration in ms (*from 0 to 255*), second is the divider used to set the tone frequency.

The frequency is calculated as 20kHz/divider, where divider must be *between 6 and 30*.

Command **SET BEEPER _ms_ _divider_** will set the beep duration, for example for a 50 ms 2000 Hz beep, **SET BEEPER 50 10**

Command **GET LED** will report led blink duration, and **SET LED _ms_** will control led duration. 

**NOTE** a 50 ms blank time is always inserted in case of multiple close car passages.

# PIC programming

This is a feature to be implemented, if the optional components of the schematic are added to the decoder to allow direct PIC programming.
Right now the only command available is **DETECT** that will detect the PIC model in the socket. A value of 3066 sould be reported for PIC 16F18313.

**WARNING** Do NOT connect unsupported PIC models or LF PIC models. The voltage might destroy the component.

 


