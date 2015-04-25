=== Using HAL instantiation for HAL device drivers ===

Support for instantiating HAL components has recently been added to machinekit, see 
https://github.com/machinekit/machinekit/blob/master/src/hal/icomp-example/HAL-instance-branch.asciidoc and https://github.com/machinekit/machinekit/blob/master/src/hal/icomp-example/instcomp.asciidoc

Many components have been converted to use this feature, and downstream I think this will be the preferred way to write a component.

It only occurred to me later that instantiation also an elegant way to deal with devices as controlled by HAL device drivers, which - other than components - talk to real hardware.

=== the problem: basic plumbing and per-device support

A HAL device driver typically implements a method of talking to one or several devices of a certain kind - for instance connected via a certain bus (I2C, SPI, some form of Ethernet, CAN etc).

This support entails two aspects:
- basic plumbing on a per-bus level (acquiring the bus device, setup, possibly enumerating any bus clients)
- on a per-device level, creating the logical connection between the device, and typically HAL pins. 

The first step is generic in the sense that it is agnostic about the nature of the device. The second step is device specific: for instance, an I2C-based gyro will require different pins than a I2C magnetometer. Or, for CANbus-connected devices, the same bus will support a number of devices with different profiles.

=== using the HAL instantiation API for device drivers

The two aspects mentioned above map nicely onto the two phases of a component lifecycle as provided by the HAL instantiation API:

- the 'loadrt <driver> <parameters>' step can be used for the basic per-bus plumbing
- a per-device instantiation step will create the device-specific pins, and tells the code to talk to a specific device in its native format.

=== a made up example ==

Let's assume an I2C sensor module like this one: http://www.ebay.com/itm/10DOF-IMU-MS5611-HMC5883L-MPU6050-Flight-Control-Sensor-Module-MWC-/221545330943?pt=LH_DefaultDomain_0&hash=item33952178ff

It combines on-board a triaxial gyroscope, accelerometer, magnetic field sensor, and a barometric pressure and temperature sensor, so 3 different devices with multiple functions connected over a single bus. The chips used are: MPU6050, HMC5883L, and MS5611.

Let's also assume we build an RT-capable HAL driver for I2C, capable of supporting these components. Using the above strategy, this is how functions are assembled:

- rtapi_app_main will take a I2C bus device name (eg 'bus=/dev/i2c-0')
- it will unbind this driver, and setup I/O registers to talk to the device.
- it might scan the I2C bus and probe all device addresses, checking 'what is out there' and log the result.
- rtapi_app_exit will bind the original driver again.

So this step might look like so:

  loadrt hal_i2c bus=/dev/i2c-0 enumerate=1

- the instantiation function will take per-device-type parameters, and do 'the right thing', so it would need I2C address and device type as parameter

- So for instance creating the accelerometer support could look like so:

  newinst hal_i2c accel device=mpu6050 # I2C address is 0x68 - fixed by the MPU-6050
  addf accel sensor-thread

- now adding the pressure sensor might look like so:

 newinst hal_i2c pressure device=ms5611  # I2C address 
 addf pressure sensor-thread

