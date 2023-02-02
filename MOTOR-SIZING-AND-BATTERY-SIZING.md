# Motor sizing 
1.T= μ x M x g x D/2 η 

2.μ= Coefficient of Friction

3.T= Load Torque in N-m (convert it into kg-cm)

4.D= Diameter of the pulley in m

5.g= acceleration due to gravity

6.η= Drive efficiency(assuming it as 0.9)

7.P= 2 x π x N x T/60 

8.P= Power in watts/min

9.N= Revolutions per minute(speed)

10.T= Load Torque in kg-cm

|Rated RPM at 12 V|Rated Torque in Kg/-cm at 12 V|
|-----------------|------------------------------|
|1000|0.12|
|500|0.25|
|300|0.35|
|200|0.5|* 
|150|0.8|
|100|1.2|
|60|2|
|30|4|
|15|8|
|10|12|
|3.5|30|

## calculation
* t=m*r
* t=0.025 kg-cm * 5.4cm
* t=0.135kg-cm

We select 1000 rpm motor and 0.12 Kg/-cm Torque

# Battery Sizing

|SL NO|COMPONENTS|QUANTITES|OPERATING VOLTAGE|OPERATING CURRENT OF EACH VOLTAGE|TOTAL CURRENT|
|-----|----------|---------|-----------------|---------------------------------|-------------|
|1|DC Motor|2|12V|300mA|300*2=600mA|
|2|Arduino Mega 2560|1|5V|40mA|40*1=40mA|
|3|Led|1|2V|20mA|20*1=20mA|
