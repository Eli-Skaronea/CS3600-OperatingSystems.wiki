# Program Snapshots

### Creating Unix Processes
This program will fork a child process and then execute it 5 times, the parent process will then wait until the child has finished executing and then give the status of the program.

### Sending and Receiving Signals
This program creates a custom signal handler and then sends those signals through a forked process. Three of the same signal are then sent to show the behavior that some signals will not be caught if they are repeated similar to hardware interrupts.

