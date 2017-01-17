{

   "bridge": {
      "name": "Homebridge",
      "username": "CC:22:3D:E3:CE:30",
      "port": 80,
      "pin": "555-55-555"
   },
   "platforms": [
   ],
   "accessories": [
{
    "accessory": "Http",
    "name":  "CONTROL CASA MH",
    "on_url": "http://192.168.0.99:99/?oncalle”,
    "off_url": "http://192.168.0.99:99/?offcalle”,
    "http_method": "GET"
}
]
} 
