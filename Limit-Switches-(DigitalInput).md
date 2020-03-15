```
       /¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯
------/  -----------------
|                         |-- normally true
|                         |
|                         |-- normally false
|                         |
---------------------------
          (COM)  |-- ground
```
`DigitalInput d = new DigitalInput(int DIO_Port);`


If you connect the white (signal) wire to the **top** prong, `d.get()` will return `true` when unpressed and `false` when pressed.  
If you connect the white (signal) wire to the **middle** prong, `d.get()` will return `false` when unpressed and `true` when pressed.  
Always connect black (ground) to the COM port, and red does not need to connect to anything. In fact, tape off the unused prong to avoid false signaling if the red wire is not cut back.

As Eric has already figured out, the simplest way to detect the first press of a limit switch is to set a flag for it:
```java
boolean pressed;
// robotPeriodic() {
if (d.get()) {
  if (!pressed) {
    /* run code here */
  }
  pressed = true;
} else { // when switch unpressed
  pressed = false;
}
```