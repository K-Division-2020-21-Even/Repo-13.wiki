# We have concluded with the horizontal working model
### Horizontal Force
 Fh = mgu   
 Fh = Mass x gravity x Coefficient of friction    
 Fh = (0.1040) x (9.8) x 0.45    
 Fh = 0.45N    
### Calculation of Fa
 Fa = Area x (stress)     
 Fa = (0.050272) x (81.99)    
 Fa = 4.121N    
## Total Force
 F = Fa + Fh    
 F = (4.121) + (0.45)    
 F = 4.571N     
## TORQUE
 T = F(h) x r    
 T = F(h) x (D/2)     
 T = 4.571 x (0.036/2)  T = 0.082278Nm    
## Power
  Power = (2 x 3.142 x N x T)/60      
  P = (2 x 3.142 x 30 x 0.082278)/60     
  P = 0.2585 Watt     

# Adapter Selection :
From the specifications, load current for 30rpm DC motor is 300mA @ 12V       
Number of DC motors used = 1      
So current required = 1 x 300mA = 300mA        
As we use other components like Arduino UNO, IR Sensor, LCD display etc. it's better to consider Factor Of Safety, FOS = 1.2       
Now, Total Current = 300mA x 1.2 = 360mA @ 12V      
### Hence, the adapter will be of 12V 1A. 
  