* 8-way demultiplexor:
* {a, b, c, d, e, f, g, h} = {in, 0, 0, 0, 0, 0, 0, 0} if sel == 000        {0, in, 0, 0, 0, 0, 0, 0} if sel == 001        ...{0, 0, 0, 0, 0, 0, 0, in} if sel == 111
```
CHIP DMux8Way {
    IN in, sel[3];
    OUT a, b, c, d, e, f, g, h;

    PARTS:
    // Put your code here:
    //z>z'
    Not(in=sel[0],out=ns0);
    //y>y'
    Not(in=sel[1],out=ns1);
    //x>x'
    Not(in=sel[2],out=ns2);

    //inx
    And(a=in,b=sel[2],out=ins2);
    //inx'
    And(a=in,b=ns2,out=inns2);
    //yz
    And(a=sel[1],b=sel[0],out=s1s0);
    //yz'
    And(a=sel[1],b=ns0,out=s1ns0);
    //y'z
    And(a=ns1,b=sel[0],out=ns1s0);
    //y'z'
    And(a=ns1,b=ns0,out=ns1ns0);

    And(a=ins2,b=s1s0,out=h);
    And(a=ins2,b=s1ns0,out=g);
    And(a=ins2,b=ns1s0,out=f);
    And(a=ins2,b=ns1ns0,out=e);
    And(a=inns2,b=s1s0,out=d);
    And(a=inns2,b=s1ns0,out=c);
    And(a=inns2,b=ns1s0,out=b);
    And(a=inns2,b=ns1ns0,out=a);
}
```