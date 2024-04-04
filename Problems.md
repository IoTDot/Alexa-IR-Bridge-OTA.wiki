When compiling code for ESP32 in the terminal, warnings may appear:

<br/>

```jsx
/home/admin/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-uart.c: In function 'uartSetPins':
/home/admin/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-uart.c:153:9: warning: 'return' with no value, in function returning non-void
return;
^~~~~~
/home/admin/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-uart.c:149:6: note: declared here
bool uartSetPins(uint8_t uart_num, int8_t rxPin, int8_t txPin, int8_t ctsPin, int8_t rtsPin)
```

![image](https://github.com/IoTDot/Alexa-IR-Bridge-OTA/assets/160416758/17a7001e-33aa-4416-8012-ee643c2af7c4)

<br/>

and in the PROBLEMS tab:

<br/>

```jsx
[{
"resource": "/home/admin/Desktop/IOT_pilot/Alexa IR Bridge OTA/home/admin/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-uart.c",
"owner": "cpp",
"severity": 4,
"message": "'return' with no value, in function returning non-void",
"startLineNumber": 153,
"startColumn": 9,
"endLineNumber": 153,
"endColumn": 9
}]
```

![image](https://github.com/IoTDot/Alexa-IR-Bridge-OTA/assets/160416758/184e894d-76f6-4801-b678-1cd66e70a51e)

<br/>

**We can ignore these problems because they do not affect our software, and when recompiling the code, they can disappear**

<br/>

***

