# HA-ThermWet
Home Assistant ThermWet/Korado Ventbox integration using native web interface

This is a set of basic [Home Assistant](https://www.home-assistant.io/) RESTful [sensors](https://www.home-assistant.io/integrations/sensor.rest/) and [switches](https://www.home-assistant.io/integrations/switch.rest/) to control [ThermWet](https://www.thermwet.cz/) unit using it's built in web interface.

Flow speed control is implemented via RESTful Command calling Plus/Minus buttons in a sequence by a script as there is no native function to set speed directly via WEB interface 

Tested with Ventbox II 300 Premium, firmware 2.440

note: see [ha-ventbox-modbus](https://github.com/luboshl/ha-ventbox-modbus/) for Modbus TCP implementation.

![Home Assistant ThermWet card](ha-thermwet-card.png)
