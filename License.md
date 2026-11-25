# License

TinyUVC is licensed under the
[Apache License 2.0](https://github.com/pschatzmann/TinyUVC/blob/main/LICENSE).

It uses the TinyUSB device stack (MIT license) that comes with the platform:
the ESP32 Arduino core, the Pico SDK of arduino-pico or the Adafruit TinyUSB
Library. TinyUVC does not contain TinyUSB code; the desktop simulator
(`src/TinyUVC/desktop/TinyUSBSim.h`) re-declares a few TinyUSB types and keeps
TinyUSB's MIT notice.

The optional integrations `TinyUVCCamera.h` (TinyCamera) and
`TinyUVCAudioTools.h` (arduino-audio-tools) use libraries that are licensed
under the GPLv3. The Apache License 2.0 is compatible with the GPLv3, but a
program that includes one of these headers must be distributed under the
terms of the GPLv3.
