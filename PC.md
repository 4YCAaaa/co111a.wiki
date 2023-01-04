* A 16-bit counter with load and reset control bits.
* if      (reset[t] == 1) out[t+1] = 0    else if (load[t] == 1)  out[t+1] = in[t]    else if (inc[t] == 1)   out[t+1] = out[t] + 1  (integer addition) 
   else                    out[t+1] = out[t]
```
CHIP PC {
    IN in[16],load,inc,reset;
    OUT out[16];

    PARTS:
    // Put your code here:
    Inc16(in=out1,out=inc16);
    //inc
    Mux16(a=out1,b=inc16,sel=inc,out=mux1); 
    //load
    Mux16(a=mux1,b=in,sel=load,out=mux2);
    //reset
    Mux16(a=mux2,b=false,sel=reset,out=mux3); 
    //PC is a register
    Register(in=mux3,load=true,out=out,out=out1);

}
```