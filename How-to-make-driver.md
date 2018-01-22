Open hardware folder, there is a schematic. Build it.

Use Eclipse with AVR plugin.
Make new AVR project
Add files with source code and display library to main project folder
Go to project settings>C/C++ Build>Settings>AVR C Linker.
In general, add this other arguments: "-Wl,-u,vfprintf "
In Libraries, add "m" and "printf_flt".
Set fuse bits for low as "E2"
Set MCU Clock frequency as "8000000"
Build project and load to atmega via your programmer.