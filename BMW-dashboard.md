As the purpose of this project already has access to the CAN Bus of the Imeiv systems, we figured we could also use information taken from said bus to also control the necessary gauges on the BMWs stock dashboard.

![](https://user-images.githubusercontent.com/60119374/100047522-88709e80-2e77-11eb-9570-6ba5317b086c.jpg)

Should the Arduino read a motor message from the CAN Bus (ID: 0x298): The Arduino will mimic a tone that the dashboard would typically use to set the position of the gauges. This is done by taking the data from both the temperature and tachometer and running them through simple calculations to return a value that is suitable for the dashboard to interpret.   