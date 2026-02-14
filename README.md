This simple LC-3 simulator, written in C, is a basic implementation of the LC-3 virtual machine. It provides a command-line interface for loading and running LC-3 programs, and includes a simple debugger for inspecting the state of the virtual machine.

I followed https://www.jmeiners.com/lc3-vm/ to implement this simulator.

The above link is a great resource for learning about the LC-3 architecture and virtual machine implementation. This blogpost has a lot of information regarding the implementation and it is very beginner-friendly and simple to understand.

The 2048.obj file in this directory can be run along with the VM, to test it out.

To run the VM, use the following commands:

`$ gcc lc3.c -o lc3`

`$ ./lc3 /path/to/2048.obj`
