## Vatu System call convention Requirements
The Vatu system call calling convention requires : 
* Variadic function
* A defined interrupt handler for system call
* Method descriptor.

## Inside VSysCall
### Declaring a Vatu system call
`variadic vsyscall(0x75, 45) void print(){ // code here }`

### What happens in call
These things will happen if you call the function print("Hello World");
* Push parameters from right to left into the stack
* Move to AX the method descriptor which is 45 for this example
* Mov to SI the current Stack pointer SP
* Interrupt 0x75 (int 75h)
Assembly code :
`push word Hello_World_COnstant`
`mov word ax, 45`
`mov si,sp`
`int 75h`