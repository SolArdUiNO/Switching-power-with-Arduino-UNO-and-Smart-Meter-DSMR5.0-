# Switching-power-with-Arduino-UNO-and-Smart-Meter-DSMR5.0-
Use or save your own solar energy while it is produced.
Data protocol: 
The Dutch Smart Meter Requirements, are published by "Netbeheer Nederland".
You can find the protocol in their "P1 Companion Standard".
This project is tested with the use of our Landis Gyr+ E360 smart meter.
The data is provided by the smart meter through the P1 port via a RJ12 jack.

The RJ12 connector is a telephone-line style plug but with 6 lines of which 5 are used:
1: +5V Power for external use (measuring or control - max 250 mA)
2: Data Enable (DE)
3: Data 115200 baud 8N1 TTL
4: Not connected
5: Data ground
6: Power ground
I bought a factory made male-male 1 meter cable and cut it in two to make the connections with the Arduino UNO

<img width="3027" height="3227" alt="20261017_ArduinoPoort1Picture061057" src="https://github.com/user-attachments/assets/55762819-766a-4826-8995-dc1e43604b90" />


1. The power needed for the Arduino is taken from 1/6. My Arduino consumes approx 26 mA  monitoring the data and 105 mA when it triggers one relay.
As  I want to control several relay modules, in or near the sockets, using approx 67 mA each, I use a secondary power source for them (A 5V adapter). This adapter is switched ON by the Arduino during the time the solar panels can produce and the switching of the relays can be needed. (Say between 9:00 and 20:00).

2-3.  By putting 5 V on the Data Enable, a data-telegram is send, at least once a second. For our smart meter the data train contains about 700 characters. This, and the high baud rate, is a lot to cope with for the Arduino UNO. You need to be speed conscious while programming like putting your data gathering in the main loop() in stead of a separate function. I also use the direct serial input D0.

The data signal from the Smart Meter isn't directly plug and play. It has to be inverted and it took some measuring with a scoop to find a weak 1 V signal. The illustrated setup with the BC547 and two 2k "pull-up" resistors to 5V made the signal  useful.

<img width="1106" height="686" alt="261211 SmartMeterToArduinoInterface" src="https://github.com/user-attachments/assets/ae45494b-9e40-48ff-a796-e63064ea9644" />

To see the content of the telegram you can use the attached program.
[Listing_261014_DSMR_5_Telegram.pdf](https://github.com/user-attachments/files/36307440/Listing_261014_DSMR_5_Telegram.pdf)

The result on your serial monitor (set to the proper baud rate) looks like this:

1-3:0.2.8(50)

0-0:1.0.0(261014051503S)

0-0:96.1.1(45METERNUMBER123456789123456789230)

1-0:1.8.1(004038.066*kWh)

1-0:1.8.2(003841.584*kWh)

1-0:2.8.1(003545.381*kWh)

1-0:2.8.2(007857.414*kWh)

0-0:96.14.0(0001)

1-0:1.7.0(00.625*kW)

1-0:2.7.0(00.000*kW)

0-0:96.7.21(00017)

0-0:96.7.9(00005)

1-0:99.97.0(5)(0-0:96.7.19)(200406072957S)(0000000717*s)(220331063641S)(0000004905*s)(220621150105S)(0000004315*s)(230531120533S)(0000001145*s)(240124100842W)(0000004310*s)

1-0:32.32.0(00020)

1-0:32.36.0(00013)

0-0:96.13.0()

1-0:32.7.0(231.8*V)

1-0:31.7.0(002*A)

1-0:21.7.0(00.625*kW)

1-0:22.7.0(00.000*kW)

0-1:24.1.0(003)

0-1:96.1.0(47GASMETER912345678912345678912345)

0-1:24.2.1(261014051003S)(00349.072*m3)

!12B0

/XM12345NUMBER1234567

OBIS codes 
The line with OBIS code 1.7.0, shows the used power from the grid in kW
The line with OBIS code 2.7.0, shows the injected power in kW. One of them will always be zero. By subtracting the used power from the injected power, you know the solar power left  to be used. In the example above at 5:15 it is still negative: -625 Watts. (Day and time group is in the line with OBIS code 1.0.0)
If you want to consume all your solar power you can choose your socket switch OFF point negative. In that case the grid also supplies a part of the needed power (which can be necessary to use your boiler in the winter time.) 

Extracting the values from the telegram (Program Listing attached)
[Listing_261123_DSMR_5_ExtractingData.pdf](https://github.com/user-attachments/files/36307475/Listing_261123_DSMR_5_ExtractingData.pdf)

Just printing the data on your serial monitor isn't problematic as the data flows though the 64 byte buffer. However, if you want to take your small data pick from the telegram you have to be very quick. After numerous attempts I found a working solution for my goal to obtain the time from the 1.0.0 line and the powers from 1.7.0 and 2.7.0 lines: 
I enable the data stream at the beginning of the loop() by setting RJ12-2 (Arduino's port D6) HIGH. When the data is available I read the characters and put them in a line. Once a line is completed I will check its OBIS code to see if I need the value. Comparing three individual characters of them works in this case. (Comparing string(parts), might look neater but takes to much time.)  Also, to get the time updated, I needed a separate (!)  while((Serial.available() > 0) loop. I couldn't find the why in this case. 

The switching of sockets
For the boiler I dare to use a remote controlled (RC) socket as the boiler has it's own thermostat which will switch off when the water is hot. But as RC sockets need to be switched off with an actual signal from the Arduino, I feel safer at this stage to use hard wired sockets for the heaters which will switch off when the 5V to the relays fails.
RC sockets are less cumbersome off-course (once you have sorted out the TX codes)
Be careful to check the power rating of the sockets before use, some RC types can only handle 1000W.  

<img width="1523" height="851" alt="261024 Port1 Schematics" src="https://github.com/user-attachments/assets/06bef57d-0ed0-4bc7-b791-a6624ef58427" />

The program listing of our current setup is attached. The data gathering and switching is tested but the settings  and delays might need adjusting for summer time use. 

[Listing_261213_DSMR_5_SwitchingSockets.pdf](https://github.com/user-attachments/files/36307691/Listing_261213_DSMR_5_SwitchingSockets.pdf)

This file in pdf:
[261214 Switching power with Arduino UNO and Smart Meter .pdf](https://github.com/user-attachments/files/36307969/261214.Switching.power.with.Arduino.UNO.and.Smart.Meter.pdf)
