* Computes the sum of three bits.
```
CHIP FullAdder {
    IN a, b, c;  // 1-bit inputs
    OUT sum,     // Right bit of a + b + c
        carry;   // Left bit of a + b + c

    PARTS:
    // Put you code here:
    Xor(a=a,b=b,out=xorab);
    Xor(a=c,b=xorab,out=sum);
    
    And(a=a,b=b,out=andab);
    And(a=b,b=c,out=andbc);
    And(a=a,b=c,out=andac);
    Or(a=andab,b=andbc,out=Orab);
    Or(a=Orab,b=andac,out=carry);

}
```