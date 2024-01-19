To add your own sensor, find the section "Settings LEVEL 2"

First, add data to LoRa data package `struct DATA`. 

# struct DATA

This is the structure of the LoRa data package. If you want to send additional data between AGLoRa trackers
you should add it to this section. Note that all software version must be the same for all trackers.

```
struct DATA {
  char name[NAME_LENGTH];  // name

  float lat;  // coordinates
  float lon;

  unsigned char year;  // the Year minus 2000
  unsigned char month;
  unsigned char day;

  unsigned char hour;
  unsigned char minute;
  unsigned char second;

  unsigned char sat;
  unsigned char hdop;

  // Add more data fields here if you need
  // ...
  unsigned char battery;
  // unsigned char speed;
  // unsigned char sensor1;
  // unsigned char sensor2;
  // ...
};
```

# function sendToPhone

Second, edit function `sendToPhone`. This function sends data to the app via BLE.

Data packets are sent using OsmAnd-like protocol: `id=name&lat={0}&lon={1}&timestamp={2}&speed={3}&altitude={4}`

Example:

`AGLoRa-point&ver=2.1&name=Rover&lat=-33.9468605&lon=151.1425741&timestamp=2024-01-17T13:21:04Z&sat=4&hdop=78&batt=100`


```
String sendToPhone(DATA *package) {

  String result;

  result += F("&name=");  //other tracker's name
  result += package->name;  //NAME_LENGTH bytes

  result += F("&lat=");       // cordinates
  result += String(package->lat, 6);  // latitude
  result += F("&lon=");       // record separator
  result += String(package->lon, 6);  // longitute

  //Date and time format: 2023-06-07T15:21:00Z
  result += F("&timestamp=");      // record separator
  result += package->year + 2000;  // year
  result += F("-");                // data separator
  if (package->month < 10) result += F("0");
  result += package->month;        // month
  result += F("-");                // data separator
  if (package->day < 10) result += F("0");
  result += package->day;          // day
  result += F("T");                // record separator
  if (package->hour < 10) result += F("0");
  result += package->hour;         // hour
  result += F(":");                // time separator
  if (package->minute < 10) result += F("0");
  result += package->minute;       // minute
  result += F(":");                // time separator
  if (package->second < 10) result += F("0");
  result += package->second;       // second
  result += F("Z");                // UTC

  // Sensors and additional data
  result += F("&sat="); 
  result += package->sat;  // satellites  1 byte

  result += F("&hdop="); 
  result += package->hdop;  // HDOP  1 byte

  // Add more data here if you need ...
  // result += "&speed=";       // data's name in app
  // result += package->speed;   // value

  result += "&batt=";
  result += package->battery;

  // result += "&alienSensor=";
  // result += package->sensor1;

  // result += "&C-137-level=";
  // result += package->sensor2;

  return result;
}
```

So you just add to the string `result` any parameters that you want to see in the application.

```
result += "&parameterName=";
result += parameterValue; 
```

BLE output example, if `int parameterValue = 777`:

`AGLoRa-point&ver=2.1&name=Rover&lat=-33.9468605&lon=151.1425741&timestamp=2024-01-17T13:21:04Z&sat=4&hdop=78&batt=100&parameterName=777`

# function updateSensors()

Find and upgrade `void AGLORA::updateSensors(DATA *loraDataPacket)` 
This function fills the data packet with sensor values.

Template: `loraDataPacket->battery = 100;`