**Note:you must measure temp before measure pressure.**

`BMP180(int addr)`  
Create a BMP180 object.  
Param:address of sensor  
Return value:none  
  
`bool begin(BMP180modes_t mode,uint8_t sda,uint8_t scl)`  
init the sensor using given mode.  
*sda & scl is optional parameter,if not given,use default(sda=4,scl=5)*  
Param:  
`BMP180_MODE_ULTRALOWPOWER`  
`BMP180_MODE_STANDARD`  
`BMP180_MODE_HIRES`  
`BMP180_MODE_ULTRAHIRES`  
Return:true if success,false if failed.  
  
`void changeMode(BMP180modes_t mode)`  
change BMP180 mode.  
Param:  
`BMP180_MODE_ULTRALOWPOWER`  
`BMP180_MODE_STANDARD`  
`BMP180_MODE_HIRES`  
`BMP180_MODE_ULTRAHIRES`  
Return:none
  
`uint32_t requestMeasurementT()`   
Send sensor a start temperature measurement command.  
Param:none  
Return:Time required for the measurement operations(in ms).
```cpp
uint32_t interval = bmp180.requestMeasurementT();
vTaskDelay(interval);
```
  
`uint32_t requestMeasurementP()`  
Send sensor a start pressure measurement command.  
Param:none  
Return:Time required for the measurement operations(in ms).   

`bool getResultT()`  
Verify if temperature data can be read.  
Param:none  
Return:true if success,false if failed.  

`bool getResultP()`  
Verify if pressure data can be read.  
Param:none  
Return:true if success,false if failed.  

`double getTempInC()`  
Get calculated temperature in 'C .  
Param:none  
Return:temperature.    

`int32_t getPressure()`  
Get calculated pressure in Pa.  
Param:none  
Return:pressure  
  
`double getTempInCDirect()`  
Get temperature directly(without calling measurement and getResult function) in 'C.  
Param:none  
Return:Temp(-273.15 if measurement failed)  
  
`int32_t getPressureDirect()`  
Get pressure directly(without calling measurement and getResult function) in Pa.  
*using this function needn't call temp measurement first.*  
Param:none  
Return:Pressure(INT_MAX if measurement failed)   