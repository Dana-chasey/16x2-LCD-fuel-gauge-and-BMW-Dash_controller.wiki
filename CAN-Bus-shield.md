To read CAN bus messages this setup uses a [CAN bus shield from Sparkfun](https://www.sparkfun.com/products/13262)

The shield itself comes with a library that includes examples of read, write and other features. For this project I modified the read example to use the following equations for extracting the fuel and energy consumption data.

```
case 0x696:
    consumption = (message.data[2]*256 + message.data[3] - 500) / 20;
    negConsumption = (message.data[7]*256 + message.data[8] - 500) / -20;

    if(negConsumption*-1>consumption){
        consumption = negConsumption;
    }
    gauge.displayEnergy(consumption);
break;

case 0x374:
   power = message.data[1]/2.56;
   gauge.displayFuel(power);
break;
```