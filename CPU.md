* The Hack CPU (Central Processing unit), consisting of an ALU,two registers named A and D, and a program counter named PC.
* The CPU is designed to fetch and execute instructions written in the Hack machine language. 
* In particular, functions as follows:
   * Executes the inputted instruction according to the Hack machine language specification. The D and A in the language specificationrefer to CPU-resident registers, while M refers to the external memory location addressed by A, i.e. to Memory[A]. 
   * The inM input holds the value of this location. If the current instruction needs to write a value to M, the value is placed in outM, the address of the target location is placed in the addressM output, and the writeM control bit is asserted. (When writeM==0, any value may appear in outM).
* The outM and writeM outputs are combinational: 
   * they are affected instantaneously by the execution of the current instruction. 
   * The addressM and pc outputs are clocked: although they are affected by the execution of the current instruction, they commit to their new values only in the next time step. 
   * If reset==1 then the CPU jumps to address 0 (i.e. pc is set to 0 in next time step) rather than to the address resulting from executing the current instruction. 
```
CHIP CPU {

    IN  inM[16],         // M value input  (M = contents of RAM[A])
        instruction[16], // Instruction for execution
        reset;           // Signals whether to re-start the current
                         // program (reset==1) or continue executing
                         // the current program (reset==0).

    OUT outM[16],        // M value output
        writeM,          // Write to M? 
        addressM[15],    // Address in data memory (of M)
        pc[15];          // address of next instruction

    PARTS:
    // Put your code here:
    //ng -> ALU is used to judge whether the leftmost bit is 1, if it is negative (binary), the function is equivalent to "<" in the CPU.(if x-y<0 -> x<y)
    //zr -> It is used in the ALU to judge whether all bits are 0, and the function is equivalent to "=" in the CPU.(if x-y=0 -> x=y) & now we need a ">" to judge whether to JUMP, so it is necessary to connect a line (PO)
    //PO = ng'&zr'---------ng' (the opposite of less than) is equivalent to greater than , zr' (the opposite of equal to) is equivalent to greater than or less than.

    //rename all lines of the instruction with Or16
    Or16(a=false,b=instruction,out[15]=isC,out[14]=true,out[13]=true,out[12]=aa,out[11]=c1,out[10]=c2,out[9]=c3,out[8]=c4,out[7]=c5,out[6]=c6,out[5]=d1,out[4]=d2,out[3]=d3,out[2]=j1,out[1]=j2,out[0]=j3);

    //space c1
    Mux16(a=instruction,b=aluout,sel=isC,out=CorA);

    //A temporary storage & space c2
    Not(in=isC,out=isA);
    And(a=isC,b=d1,out=andisCd1);
    Or(a=isA,b=andisCd1,out=cc2);
    ARegister(in=CorA,load=cc2,out=Areg,out[0..14]=addressM);

    //space c3 & used to select from A or from M to do calculations
    Mux16(a=Areg,b=inM,sel=aa,out=muxAM);

    //space c4 -> zr & ng
    Not(in=ng,out=notng);
    Not(in=zr,out=notzr);
    And(a=notng,b=notzr,out=PO);

    //jump -> any situation of j1=ng || j2=zr || j3=PO
    And(a=j1,b=ng,out=out1);
    And(a=j2,b=zr,out=out2);
    And(a=j3,b=PO,out=out3);
    Or(a=out1,b=out2,out=out4);
    Or(a=out3,b=out4,out=jnj);

    //careful to temporary register A & D -> filtered by isC 
    And(a=isC, b=jnj, out=PCload);
    PC(in=Areg,load=PCload,inc=true,reset=reset,out[0..14]=pc);

    //space c5 & c8
    ALU(x=Dreg,y=muxAM,zx=c1,nx=c2,zy=c3,ny=c4,f=c5,no=c6,out=aluout,out=outM,zr=zr,ng=ng);

    //space c6
    And(a=isC,b=d2,out=Dload);
    DRegister(in=aluout,load=Dload,out=Dreg);

    //space c7
    And(a=isC,b=d3,out=writeM);

}
```