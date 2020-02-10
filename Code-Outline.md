**src (source)**: all implementation files will are stored here

**include**: any header files that are development-specific are stored here

**lib (library)**: any header files or similar files a user of this program might need are stored here

***

* architecture: responsible for CPU core/cores, RAM, DMA controller, and ISA processing
   * **instructions.h**: the data structures which represent the ISA and memory layout of instructions
   * **harddrive.c**: dynamic library for modular connection of the disc to the system
   * **dma_controller.h**: header for DMA-specific functionalities in architecture.h 
   * **architecture.h**: exposes functions to create and cycle through multiple cores
   * **architecture.c**: CPU core definition, interaction with RAM and DMA devices, ALU definition, and macros
* virtual operating system
   * **archE.h**: header file defining the executable file format for this system
* misc: other aspects of the software
   * **handler.h**: exposes access to error handling, either run-time errors or VMOS-defined errors (e.g. invalid register error)
   * **handler.c**: handles errors, catches abort signals

