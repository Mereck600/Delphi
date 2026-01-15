### Delphi OS

This is a work-in-progress OS with local LLM integration
# Tools used:
- Linux OS 
- Micro text editor
- nasm assembler
- QEMU 
- MAKE
- mtools
- bochs
- C compiler: openWatcom

# Currently working on the bootloader
- Uses floppy disk as bootloader
# To run:
Install the nedded tools, you can just find them online and apt install if on linux if on windows good luck 
As of right now you just cd into the project, run 'make' in the teminal then run 'qemu-system-i386 -fda build/main_floppy.img'
run this together to simply run the below code 
``` make && qemu-system-i386 -fda build/main_floppy.img ```


# Explanation:
Bootloader starts off as a floppy disk for ease of use, universal support across vms and FAT12 because its simple 

# Next steps:
- Create shell and user interface
- Add locally hosted small LLM
- Link LLM to OS to allow the LLM to make changes to the computer
- Add a way to switch between Normal and AI mode
- 
# Link to milestone document:
[Here is the document](https://docs.google.com/document/d/1CeYN01fNjsUeX4mi8UBWF8d0gh0gLLb_SnjgK8kwe7M/edit?tab=t.0)

# Relevant Papers/Research:
- [PerOs](https://arxiv.org/abs/2404.00057)
- [AIos](https://github.com/agiresearch/AIOS)
