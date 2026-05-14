We have the BIG-RAS/HR azimuth and elevation rotor, purchased from RFHAm (https://www.rfhamdesign.com/products/spid-hr-antenna-rotators/bigrashr/index.php). It works with the provided power supply and controller, which interfaces with the computer through the `rot2prog` protocol. The MIT Haystack code provides a Python class to easily communicate with the rotor. Below is the process used for setup.

**Motor Setup**
* Needed to select Rot2 protocol on MD-02 controller, was initially set to Rot1:
	* `MOTOR CONFIGURATION --> PROT. AE: SPID ROT2`
* Set baud rate to `115200` on the controller
* Current port is `/dev/ttyUSB0`,  can be found by:
	* `> lsusb` , should show up as "Future Technology Devices International, Ltd FT232 Serial (UART) IC"
	* Then running `> sudo dmesg | grep tty` shows `usb 3-2: FTDI USB Serial Dvice converter now attached to ttyUSB0`.
* Note that the USB control does not work if the MD-02 is still in the settings menu
* In the `srt` code, update the following in `config.yaml`:
  * `MOTOR_TYPE: ALFA_SPID`  
  * `MOTOR_PORT: /dev/ttyUSB0`  
  * `MOTOR_BAUDRATE: 115200`    

We will also need to adjust the boundary values for azimuth and elevation (defining the allowed movement range), which can also be set in `config.yaml`. Manuals for the rotor and controller are located in the Google Drive under `/Design/Hardware/RFHam Parts Manuals`. These also specify suggested values for counterweights and how to measure motor current to find the correct balance of the attached dish and counterweights.

Basic Python operation of the motor is demonstrated in `/scripts/test_motor.py`. A minimal example is provided below:

```python
from srt.daemon.rotor_control.rotors import Rotor, RotorType

az_limit = (38, 355)  # Set limit values
el_limit = (0, 89)

rotor = Rotor(RotorType.ROT2, "/dev/ttyUSB0", az_limit, el_limit)
az, el = rotor.get_azimuth_elevation()
print("Current AzEl: " + str((az, el)))

rotor.set_azimuth_elevation(az + 15, el + 10)
```