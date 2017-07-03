## Python/C API
In order to provide methods for interfacing with the EV3 hardware with Python's C API, it will be essential to build the necessary wrapping, module definitions, and module initialization. 

A general overview of the entire Python/C API can be found at this [reference][1] page.
A quick overview of implementation can be found [here][2]. This page demonstrates function wrapping, module definitions, and module initialization. 


## Implementation
Upon confirmation, wrapping, module definitions, and module initialization functions will be added to the source code to provide the functionalities required by the Pencil Code software. 

If needed I will create these necessary implementations for each brick Operation, however from the information provided by one of the developers I feel more broader boilers will be made. Instead of invoking two different API calls to move both motors to turn right, abstraction will be made to provide a move right functionality which will invoke the C functions to move motors.  






[1]:https://docs.python.org/2/c-api/
[2]:http://www.scipy-lectures.org/advanced/interfacing_with_c/interfacing_with_c.html