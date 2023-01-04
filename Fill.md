* Runs an infinite loop that listens to the keyboard input.
* When a key is pressed (any key), the program blackens the screen,i.e. writes "black" in every pixel;
* the screen should remain fully black as long as the key is pressed. 
* When no key is pressed, the program clears the screen, i.e. writes "white" in every pixel;
* the screen should remain fully clear as long as no key is pressed.
```
// Put your code here.
//the total number of repetitions of changing the screen (n)
@8192
D=A
@0
M=D
@24576
D=M
@18
//if out!=0, jump to line 18
D;JNE
@0 
D=M 
M=M-1 
@0
//if out<0, break the loop
D;JEQ
//16384 is the screen
@16383 
A=D+A 
M=0 	
@8
//repeat the loop
0;JMP
//loop for black screen
@0
D=M
M=M-1
@0
//if out<0 -> break the loop
D;JEQ 
@24576
// go to RAM[24576 - n]
A=A-D
//set RAM[24576 - n] value into -1 (black screen)
M=-1 
@18
//repeat loop
0;JMP
```