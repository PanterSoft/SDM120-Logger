# SDM120-Logger

## Details
This Logger is Intended to run on an ESP32 based MCU and collect data from Eastron 120M Power Meters via Modbus (RS485). The Data then gets sent to an RPI Zero where it gets further processed/stored

## Hardware
- Norvi
- RPI 3b

## Requirements
- ESP-IDF
- ESP-Modbus

## Useful Links
Meter (Eastron SDM120-Modbus): https://www.eastroneurope.com/products/view/sdm120modbus
Register list (Modbus protocol): https://www.eastroneurope.com/images/uploads/products/protocol/SDM120-MODBUS_Protocol.pdf
ESP Modbus Libary Doku: https://docs.espressif.com/projects/esp-modbus/en/latest/esp32/
Get STarted Guide Norvi: https://norvi.lk/docs/norvi-iiot-ae01-t-datasheet/#14-toc-title

@PanterSoft

## License

[MIT](LICENSE), except `SDM120-Logger-Arduino/SDM_Config_User.h`: the settings file of [reaper7/SDM_Energy_Meter](https://github.com/reaper7/SDM_Energy_Meter), by Reaper7.
