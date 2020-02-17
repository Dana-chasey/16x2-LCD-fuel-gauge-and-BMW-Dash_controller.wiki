To read CAN bus messages this setup uses a [CAN bus shield from Sparkfun](https://www.sparkfun.com/products/13262)


` 
void loop() {
    tCAN message;
    long compare;
if (mcp2515_check_message()) 
  {
    if (mcp2515_get_message(&message)) 
    {
         Serial.println(message.id,HEX);
         switch(message.id){
          case(0x696):
              
              compare = message.data[6];
              compare *= 256;
              negEnergy = (compare + message.data[7] - 500) / -20;
              
              compare = message.data[2];
              compare *= 256;
              energy = (compare + message.data[3] - 500) / 20;

              if(negEnergy*-1>energy){
                energy = negEnergy;
              }

              Serial.print("Energy consumption: ");
              Serial.println(energy);
              Serial.println("--------------------");
              gauge.displayEnergy(energy);
          break;
          case(0x374):
               fuel = (message.data[1])/2.56;
               Serial.print("Fuel percentage: ");
               Serial.println(fuel);
               Serial.println("--------------------");
               gauge.displayFuel(fuel);
          break;
        }  
    }
  }
  //Serial.print(" Energy:");
  //Serial.println(energy);
  //Serial.print(" Fuel:");
  //Serial.println(fuel);
  delay(2000);
}`