* Multiplexor:
* out = a if sel == 0
* b otherwise
```
CHIP Mux {
    IN a, b, sel;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=sel,out=notsel);
    And(a=a,b=notsel,out=andasel);
    And(a=b,b=sel,out=andbsel);
    Or(a=andasel,b=andbsel,out=out);
}
```