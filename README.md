# moisturealarm-esp32

# ESP32 Soil Moisture Alarm

**[Live Demo](https://wokwi.com/projects/484881267132079105)

A simple embedded systems project using an ESP32. Since I didn't have physical parts, I built it as an online simulation using a potentiometer instead of a soil moisture sensor.

## Why I Made This
I have an orchid and I was trying really hard to keep it alive. I came up with this alarm idea so I wouldn't miss when to water it. I built it to bring this idea to life and to practice C and embedded systems without hardware.

## How It Works
- I turn the potentiometer to change the soil moisture value (between 0 and 4095).
- If the value drops below **1500**, the soil is considered dry; the screen prints `Dry`, and the LED and buzzer give a synchronized beeping/blinking alert.
- If the value is **1500 or higher**, everything is fine; the screen prints `Good`, and the alarm stays off.

## Pin Connections
- **Potentiometer:** VCC -> 3V3, Middle pin (SIG) -> 34, GND -> GND
- **LED (with resistor):** Long leg -> 2, Short leg -> GND
- **Buzzer:** (+) -> 4, (-) -> GND
