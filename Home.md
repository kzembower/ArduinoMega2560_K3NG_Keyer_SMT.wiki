Welcome to the ArduinoMega2560_K3NG_Keyer_SMT wiki!

This project is an attempt to replicate the [K3NG/K5BCQ Morse Code
Keyer](https://groups.io/g/radioartisan/files/K5BCQ%20-%20MEGA%202560%20MINI%20K3NG%20K5BCQ%20KEYER), using Surface Mount Technology devices for all on-board
components. My goal is to have a device that can be completely
manufactured economically, with the user only responsible for
connecting the desired input and output devices. I'm going to make this
an Open Source project, with no attempt to license it or restrict its
use and development.

All input and output devices (switches, rotary encoder, input and
output jacks, power connections, etc) will be located off-board, and
will connect to the board with 0.1 inch pitch pin headers. This will
allow connections using manufactured Dupont female connector wire
assemblies, or the connection can be directly soldered to the board.
None of the pin headers will be assembled on the board by the PCB
fabricator. These will be the only through-hole mounted devices, that
the user can easily hand solder.

Another idea I hope to implement is to terminate all the unused pins on
the Mega2560 into multi-pad strips, like perfboard, for future
connections and experimentation.

I'd also like to implement a USB keyboard connection to the keyer,
while not removing the PS/2 keyboard connection. This is in addition to
the existing USB connection on the Mega2560, which I reserve for
programming and debugging. This would allow folks to use a more modern,
more available, keyboard. I'll have to investigate the components and
software required to communicate between the Mega2560 and a USB
keyboard.
