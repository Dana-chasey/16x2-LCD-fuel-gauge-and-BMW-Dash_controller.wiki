This project uses an [Adafruit RGB LCD](https://www.adafruit.com/product/714)

This screen has a few unique functions that you can find in its library, however most functions work just the same as the Arduino liquid crystal library.

To make the unique characters needed for the bar graphs the display can store 8 unique characters in the form of 8 byte long arrays 

```
uint8_t prog0[8] = {                           //Custom Characters
 	0x0,0x0,0x0,0x0,0x0,0x0,0x0,0x0
  };
  uint8_t prog1[8] = {
	0x0,0x1c,0x1c,0x1c,0x1c,0x1c,0x1c,0x0
  };
  uint8_t prog2[8] = {
	0x0,0x1f,0x1f,0x1f,0x1f,0x1f,0x1f,0x0
  };
  uint8_t prog3[8] = {
	0x0,0x7,0x7,0x7,0x7,0x7,0x7,0x0
  };
  uint8_t prog4[8] = {
  	0x4,0x1c,0x1c,0x1c,0x1c,0x1c,0x1c,0x4
  };
  uint8_t prog5[8] = {
	0x4,0x4,0x4,0x4,0x4,0x4,0x4,0x4
  };
  uint8_t prog6[8] = {
	0x4,0x7,0x7,0x7,0x7,0x7,0x7,0x4
  };
  uint8_t prog7[8] = {
 	0x0,0xf,0xf,0xf,0xf,0xf,0xf,0x0
  };

  lcd.createChar(0, prog0);           //Blank
  lcd.createChar(1, prog1);           //Positive half
  lcd.createChar(2, prog2);           //Full
  lcd.createChar(3, prog3);           //Negative half
  lcd.createChar(4, prog4);           //Negative half indictor
  lcd.createChar(5, prog5);           //Indictor
  lcd.createChar(6, prog6);           //Positive half indictor
  lcd.createChar(7, prog7);           //Blank
```