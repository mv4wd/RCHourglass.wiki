# Decoder and transponder compatibility chart

Transponder and decoder compatibility chart

| *Decoder* | *RCHourglass*    | *Cano* | *AMBRc/Dp* | *RC4* | *RC4 Hybrid* | *MRT* |
|-----------|:----------------:|:------:|:----------:|:-----:|:------------:|:-----:|
|RCHourglass decoder v0.5|*|*|*|*(1)|*(2)|*|
|Cano decoder|*|*|*|||*|
|RC3 decoder|*|*|*|||*|
|Mylaps RC4 < v4.5|*|*|*|*|*|*|
|Mylaps RC4 >= v4.5||||*|*||
 


# Software compatibility chart

These lap timing software have been tested with RCHourglass decoder.

**SETUP HINTS** Some (older) software support only COM ports from 1 to 4.

The USB serial port number can be changed in windows setup.

* Open *device manager* 
* right click on the serial port under *Ports (COM LPT)* > *Properties.*
* Go to the *Port Settings* tab and click *Advanced...*. 
* Select the COM port in the drop down menu.

Also it seems that access to the lower number COM Ports requires running the software as administrator. 

**This applies also to RCHourglass Manager.**


| *Software* | *Cano Mode*    | *AMBRc Mode* | *TranX Mode* | *Notes* |
|--------|:------------:|:---------:|:----------:|------|
|ZRound|*|*|||
|FlipSide|*|*||(1)|
|Alycat v.9| |*|||
|LapsFree| |*|||
|RCTiming 6.3| |*|||
|Rentix| ||*||
 
 *Note 1*: Tested with version 13.3.0.23 supplied in Howard Cano ZIP 