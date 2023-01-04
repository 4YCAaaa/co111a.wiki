* Memory of 64 registers, each 16 bit-wide. Out holds the value
* stored at the memory location specified by address. If load==1, then the in value is loaded into the memory location specified by address 
* the loaded value will be emitted to out from the next time step onward
```
CHIP RAM64 {
    IN in[16], load, address[6];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in=load, sel=address[3..5], a=L0, b=L1, c=L2, d=L3, e=L4, f=L5, g=L6, h=L7);
    RAM8(in=in,load=L0,address=address[0..2],out=a);
    RAM8(in=in,load=L1,address=address[0..2],out=b);
    RAM8(in=in,load=L2,address=address[0..2],out=c);
    RAM8(in=in,load=L3,address=address[0..2],out=d);
    RAM8(in=in,load=L4,address=address[0..2],out=e);
    RAM8(in=in,load=L5,address=address[0..2],out=f);
    RAM8(in=in,load=L6,address=address[0..2],out=g);
    RAM8(in=in,load=L7,address=address[0..2],out=h);
    Mux8Way16(a=a,b=b,c=c,d=d,e=e,f=f,g=g,h=h,sel=address[3..5],out=out);
    
}
```