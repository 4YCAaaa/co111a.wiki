* The ALU (Arithmetic Logic Unit).
* Computes one of the following functions:
* x+y, x-y, y-x, 0, 1, -1, x, y, -x, -y, !x, !y,x+1, y+1, x-1, y-1, x&y, x|y on two 16-bit inputs
* According to 6 input bits denoted zx,nx,zy,ny,f,no.
* In addition, the ALU computes two 1-bit outputs:
   * if the ALU output == 0, zr is set to 1; otherwise zr is set to 0;
   * if the ALU output < 0, ng is set to 1; otherwise ng is set to 0.
```
// Implementation: the ALU logic manipulates the x and y inputs
// and operates on the resulting values, as follows:
// if (zx == 1) set x = 0        // 16-bit constant
// if (nx == 1) set x = !x       // bitwise not
// if (zy == 1) set y = 0        // 16-bit constant
// if (ny == 1) set y = !y       // bitwise not
// if (f == 1)  set out = x + y  // integer 2's complement addition
// if (f == 0)  set out = x & y  // bitwise and
// if (no == 1) set out = !out   // bitwise not
// if (out == 0) set zr = 1
// if (out < 0) set ng = 1
```
```
CHIP ALU {
    IN  
        // 16-bit inputs
        x[16], y[16],
        // zero the x input        
        zx,
        // negate the x input
        nx,
        // zero the y input
        zy,
        // negate the y input
        ny,
        // compute out = x + y (if 1) or x & y (if 0)
        f,
        // negate the out output
        no;

    OUT 
        // 16-bit output
        out[16], 
        // 1 if (out == 0), 0 otherwise
        zr,
        // 1 if (out < 0),  0 otherwise
        ng; 

    PARTS:
   // Put you code here:
    // if (zx == 1) set x = 0 
    Mux16(a=x,b=false,sel=zx,out=x1);

    //if (nx == 1) set x = !x
    Not16(in=x1,out=notx1);
    Mux16(a=x1,b=notx1,sel=nx,out=x2);

    // if (zy == 1) set y = 0
    Mux16(a=y,b=false,sel=zy,out=y1);

    // if (ny == 1) set y = !y
    Not16(in=y1,out=noty1);
    Mux16(a=y1,b=noty1,sel=ny,out=y2);
    
    // if (f == 1)  set out = x + y
    // if (f == 0)  set out = x & y
    Add16(a=x2,b=y2,out=addxy);
    And16(a=x2,b=y2,out=andxy);
    Mux16(a=andxy,b=addxy,sel=f,out=andaddxy);

    // if (no == 1) set out = !out
    Not16(in=andaddxy,out=notandaddxy);
    Mux16(a=andaddxy,b=notandaddxy,sel=no,out[0..7]=out07,out[8..15]=out815, out[15]=ng, out=out);

    // if (out == 0) set zr = 1
    Or8Way(in=out07,out=or1);
    Or8Way(in=out815,out=or2);
    Or(a=or1,b=or2,out=or3);
    Not(in=or3,out=zr);

    // Mux(a=zr1,b=zr,sel=out1,out=zr);

    // if (out < 0) set ng = 1
    // Mux(a=false,b=true,sel=out[15],out=ng);

}
```