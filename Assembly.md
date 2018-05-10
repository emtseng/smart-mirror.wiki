Our smart mirror consisted of five physical components:
- HDMI-compatible monitor (ET's personal)
- Raspberry Pi
- Arduino-connected Sharp IR distance sensor GP2Y0A21YK
- Cardboard chassis
- One-way mirror

### Step 1. Deploy content to live web page

First, a web app was built to pull tweets and weather info from their respective APIs every 2 minutes. The full app, built on a Node/Express/React stack, was deployed to Heroku and is live here: [https://thawing-ravine-47191.herokuapp.com/](https://thawing-ravine-47191.herokuapp.com/).

The app uses [a rule-based tweet parser](https://github.com/emtseng/smart-mirror/blob/master/app/components/train_helpers.js) to derive train status. An ongoing effort is to add more rules to the parser to improve its capabilities.

### Step 2. Connect distance sensor to Arduino and Raspberry Pi

The distance sensor was connected to ground, 5V, and digital pin A0 on the Arduino Uno, and a micro USB cable connected the Arduino to Raspberry Pi. Three Arduino libraries were used to aid in the simplification and logging of sensor data : Wire, Running Median, and Distance Sensor. 

### Step 3. Set Raspberry Pi to serve the live display on boot

Once ssh-d into the Pi, its autostart file was modified to serve the live webpage in its Chromium browser in kiosk mode on boot. 

```cli
sudo nano /home/pi/.config/lxsession/LXDE-pi/autostart
``` 

In the resulting file, the following lines were added:

```
@xset s off
@xset -dpms
@xset s noblank
@chromium-browser --incognito --kiosk https://thawing-ravine-47191.herokuapp.com/
```

### Step 4. Build cardboard chassis for mirror

Then, using the leftover cardboard from the Amazon box that the mirror came in, we constructed a chassis for the mirror that would envelop the monitor and give it the appearance of glass. 

**TODO: add photos**

### Step 5. Tape Arduino and distance sensor to cardboard chassis

A combination of duct and electrical tape was used to secure the electronic components safely to the chassis. To enable easy connection to the Pi, a USB-C to USB cable was secured to the Arduino and led out of the chassis. 

**TODO: add photos**

### Step 6. Connect Pi

Finally, the Raspberry Pi was connected to the monitor via HDMI, the Arduino via USB, and the power supply via its external adapter.

To activate the distance sensor after boot, 
```
ssh pi@ixe
cd smart-mirror
node sensor.js
```

**TODO: add photos**