# 3.1 Hardware Setup

The hardware setup steps are detailed below:

The goal is to mimic the Traffic light systems in the United Kingdom:
* 2 LEDs red and green for the pedestrian traffic light system
* 3 LEDs red, yellow and green for the car traffic light system, 
* push button to switch between state (i.e. permission to proceed for the pedestrians and stopping the vehicles).
* 2 ultrasonic sensors to mimic 
* buzzer along 3 small red LEDs acting as the warning signal when the emergency state fires 

However, to make this traffic system smart, throughout the operation of the traffic light system, the checking system ultrasonic sensors are employed to detect motion and a camera to identify the cars (to make sure that the motion detected is a car’s). The ultrasonic sensors are always on to check if a pedestrian is crossing the road, and if there is a car picked up by the ultrasonic sensor and the camera, the warning system made up of red LEDs and a buzzer to alarm the pedestrian visually and aurally are activated to avoid missing the alarms if the pedestrian is looking at his phone or has earbuds or headphones on. At the same time, the cars' traffic light system turns to the warning phase (yellow) and then the stopping phase (red). The following steps are implemented to develop the hardware for this project.

Firstly, the pinouts used were based on the first generation of Raspberry Pi model and the library used and was obtained from the [Raspberry Pi GPIO pinout guide](https://pinout.xyz/). The table below provides the  

![image](https://github.com/saleemhamo/traffic-light-system/assets/147757303/a1faf4b0-2760-47ac-aee5-ddcae4f1f719)

Secondly, a schematic of the model was developed following the following steps:
1)	Installed KiCad
2)	Created a new schematic
3)	Imported Raspberry Pi symbol from the symbol library to the schematic
4)	Imported red and green LEDs from the symbol library for both traffic pole and pedestrian pole 
5)	Imported yellow LED from the symbol library for traffic pole.
6)	LEDs need 330Ω resistors
7)	Imported the Ultrasonic sensor HC-SR04 component
8)	Imported additional two resistors with values 330 Ω and 470 Ω resistances for the connection to the echo pin in the HC-SR04
9)	Imported the buzzer to the schematic
10)	Imported a push button switch for the pedestrian pole 
11)	Imported a resistor with a value of 270 Ω for the switch
12)	Connected the components to the Raspberry Pi and the connections were as follows:

![image](https://github.com/saleemhamo/traffic-light-system/assets/147757303/72ae4596-0521-44be-a6bc-63c559e05481)

However, since the symbol of the Raspberry Pi model and the library used was not available on KiCad, the incorrect GPIO pins were used just to demonstrate the idea and avoid complicated connections in the schematic.

Lastly, the pins used for the physical implementation are listed in the table below:
![image](https://github.com/saleemhamo/traffic-light-system/assets/147757303/59220fb2-3a5f-4605-8c3c-5a09f935aae6)

# 3.2 Software Development

In developing the CrossGuard traffic light management system, we employed an Agile methodology to maintain flexibility and adaptability in our workflow. Our tasks and sprints were managed using a Kanban board, which can be accessed [here](https://github.com/users/saleemhamo/projects/2/views/1).

The software development process was initiated with a `cmake_minimum_required` version of 3.10 to ensure compatibility and ease of setup across development environments. The project, named CrossGuard, is structured with modern C++17 standards to leverage the latest language features for improved performance and reliability.

We utilized the `FetchContent` module of CMake to manage external content. Notably, the CPR library, a C++ HTTP/REST client, was integrated via a Git submodule, fetching the latest master branch. It is recommended to lock the CPR version to a specific release tag in production to ensure consistency.

Our application's structure includes various directories for actuators, sensors, models, and utility functions, enabling a modular design. The `add_executable` function is used to compile the source code into the main executable, CrossGuard.

For the hardware-specific components, conditional compilation is used to include the `pigpio` library for GPIO manipulation on the Raspberry Pi, which is a critical part of our hardware interaction layer.

Testing is an integral component of our development cycle, facilitated by the Boost Unit Test Framework. We've ensured the availability of Boost either through local installation or by fetching and compiling the library within our CMake configuration. Custom functions such as `add_hardware_test` and `add_unit_test` abstract the test creation process, allowing for efficient generation of test suites for both hardware and non-hardware components.

As a best practice, tests are enabled via `enable_testing()` in CMake, making use of CTest to organize the test cases effectively.

Overall, our development process is comprehensive, integrating modern C++ practices, effective library management, and thorough testing strategies to deliver a robust and reliable traffic light management system.
