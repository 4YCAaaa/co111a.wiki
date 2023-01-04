* 4-way demultiplexor:
* {a, b, c, d} = {in, 0, 0, 0} if sel == 00       {0, in, 0, 0} if sel == 01         {0, 0, in, 0} if sel == 10         {0, 0, 0, in} if sel == 11
```
CHIP DMux4Way {
    IN in, sel[2];
    OUT a, b, c, d;

    PARTS:
    // Put your code here:
    Not(in=sel[0],out=ns0);
    Not(in=sel[1],out=ns1);

    And(a=in,b=ns1,out=inns1);
    And(a=in,b=sel[1],out=ins1);

    And(a=inns1,b=ns0,out=a);
    And(a=inns1,b=sel[0],out=b);
    And(a=ins1,b=ns0,out=c);
    And(a=ins1,b=sel[0],out=d);
    
}
```