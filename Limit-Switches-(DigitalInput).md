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