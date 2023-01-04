* The complete address space of the Hack computer's memory,including RAM and memory-mapped I/O. 
* The chip facilitates read and write operations, as follows:
  * Read:  out(t) = Memory\[address(t)](t)
  * Write: if load(t-1) then Memory\[address(t-1)](t) = in(t-1)
 * In words: the chip always outputs the value stored at the memory location specified by address. If load==1, the in value is loaded into the memory location specified by address. 
* This value becomes available through the out output from the next time step onward.
* Address space rules:
   * Only the upper 16K+8K+1 words of the Memory chip are used. 
   * Access to address>0x6000 is invalid. Access to any address in the range 0x4000-0x5FFF results in accessing the screen memory map. 
   * Access to address 0x6000 results in accessing the keyboard memory map.
   * The behavior in these addresses is described in the screen and Keyboard chip specifications given in the book.
```
CHIP Memory {
    IN in[16], load, address[15];
    OUT out[16];

    PARTS:
    // Put your code here:
    Not(in=address[14],out=n14);
    And(a=n14,b=load,out=Rload);
    And(a=address[14],b=load,out=Sload);

    RAM16K(in=in,load=Rload,address=address[0..13],out=ram);
    //the address [0..13], [14] that can be determined by RAM16K will = 0
    Screen(in=in,load=Sload,address=address[0..12],out=scr);
    //screen can determine the address [0..12], [14] must be 1, [13] will = 0
    //keyboard can not write, only output => no in line, only out line
    Keyboard(out=kout);

    //choose RAM16K or screen keyboard first, then choose screen or keyboard

    Mux16(a=ram,b=sk,sel=address[14],out=out);
    //determine [14] here is RAM16K when it = 0, and Screen or Keyboard when it = 1
    //determine here that [13] is Screen when it = 0, and Keyboard when it = 1
    Mux16(a=scr,b=kout,sel=address[13],out=sk);

}
```