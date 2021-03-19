This chapter focuses on analysing the results of the hardware implemented and the discussion
on optimisation
## 5.1 Result Analysis
The prototype of the proposed safety device is realized using Arduino Uno Microcontroller and
simulation is shown in the Figure 5.1

The purpose of the device is to protect the women caught in a dangerous situation. Once
the emergency button is pressed or sensors readings exceed the threshold value, the Arduino
Uno Microcontroller gets the required commands and based on those inputs GPS module is
activated which will start calculating the current latitude and longitude values of the victim.
These calculated values are sent to the registered mobile number with caution: Danger Detected!
HELP! message as shown in Figure 5.2 .Along with this a phone call is also sent to the concerned
person via the GSM Module.

The latitude and longitude values are sent to the registered mobile number,along with this a
google map link is also sent with the SMS which when opened using google maps gives the exact
location of the victim as shown in Figure 5.3 .
So tracing the location on the map family member can reach to help the woman in need.This is
how the device works and assists in generating a quick help to protect the victim.
