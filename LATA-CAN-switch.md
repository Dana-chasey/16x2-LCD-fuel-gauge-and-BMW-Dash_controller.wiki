To test the receiving of CAN bus messages I used a USB <> CAN switch following a guide from Greenstage NZ (https://wiki.greenstage.co.nz/saker/USB-CAN)

Commands for Lata switch:

![](https://user-images.githubusercontent.com/60119374/74495187-f2006b80-4f3b-11ea-9d42-266a04b06d25.png)

T1a5a000080000000000000000 

T 1a5a0000 8 00 00 [00] [00] 00 00 [00] [00]

This command will send a can message with an ID of 393 and 8 2byte hex pieces of data.
Changing the 4 left-most sellected bytes will set the power draw and the 4 right-most bytes will set the negative power draw (regeneration) (00 - FF). These within the context of the I-miev will represent the motors power draw.

T0dd0000020000

T 0dd00000 2 00 [00]

This command will send a CAN message detailing the current charge state. The 2 selected bytes will change the charge state. (00 - FF)
