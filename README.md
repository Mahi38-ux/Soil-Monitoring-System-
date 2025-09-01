# Soil-Monitoring-System-
MIT License  

Copyright (c) 2025 Mahi (Team Hacktivists)  

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:  

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.  

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
MIT License  

Copyright (c) 2025 Mahi (Team Hacktivists)  

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:  

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.  

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


💻 soil_monitor.ino
#include <SPI.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET    -1 
#define SENSOR_PIN    A0

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

void setup() {
  
  if(!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    for(;;); 
  }
  display.clearDisplay();
  display.display();
}

void loop() {
  // Soil sensor value
  int value = analogRead(SENSOR_PIN);
 // Convert to percentage (0–100)
  int percent = map(value, 0, 1023, 0, 100);


  display.clearDisplay();

  // Text properties
  display.setTextSize(1);
  display.setTextColor(WHITE);


  display.setCursor(0,0);
  display.println("Embedded System");

  display.setCursor(0,10);
  display.println("Team Hacktivists");

  display.setCursor(0,20);
  display.println("Soil Monitoring");

  // Print soil moisture %
  display.setCursor(0,35);
  display.print("Moisture: ");
  display.print(percent);
  display.println("%");

  display.display();  

  delay(1000); 
}
🖼️ circuit.png
{
  "version": 1,
  "author": "Anonymous maker",
  "editor": "wokwi",
  "parts": [
    { "type": "wokwi-arduino-uno", "id": "uno", "top": -47.4, "left": 191.4, "attrs": {} },
    {
      "type": "board-ssd1306",
      "id": "oled1",
      "top": 195.14,
      "left": 221.03,
      "attrs": { "i2cAddress": "0x3c" }
    },
    { "type": "wokwi-potentiometer", "id": "pot1", "top": -10.9, "left": 566.2, "attrs": {} }
  ],
  "connections": [
    [ "oled1:GND", "uno:GND.2", "black", [ "v0" ] ],
    [ "oled1:VCC", "uno:5V", "red", [ "v0" ] ],
    [ "oled1:SDA", "uno:A4", "green", [ "v0" ] ],
    [ "oled1:SCL", "uno:A5", "green", [ "v0" ] ],
    [ "pot1:GND", "uno:GND.3", "black", [ "v0" ] ],
    [ "pot1:VCC", "uno:5V", "red", [ "v0" ] ],
    [ "pot1:SIG", "uno:A0", "green", [ "v0" ] ]
  ],
  "dependencies": {}
}
📄 .gitignore
# Compiled Arduino files
*.hex
*.elf

# Backup and temporary files
*.bak
*.tmp
*.swp
*~

# OS generated files
.DS_Store
Thumbs.db

# Logs
*.log

# VS Code / PlatformIO specific
.vscode/
.pio/

# Node / Python cache (in case you add docs later)
node_modules/
__pycache__/

# Build directories
build/
dist/
