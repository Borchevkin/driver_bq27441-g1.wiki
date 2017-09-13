Driver includes 2 files:

* ***bq27441-g1.h***

* ***bq27441-g1.c***

## 1. Physical connection

Connect BQ27441-G1 with microcontroller using next pins:

* ***SCL***
* ***SDA***
* ***GND***

## 2. Implementation of function for driver

For the driver it is necessary to implement a number of functions for its operation with the following signatures (function names can be changed):

* `void BQ27441_G1_Write(uint16_t addr, uint8_t reg_offset, uint8_t data)` - function for writing data in register.

* `uint16_t BQ27441_G1_Read(uint16_t addr, uint8_t reg_offset)` - function for reading the values ​​of registers.

## 3. Initialization of driver

Before you start using the driver, you need to initialize it with the structure `bq27441_g1_t`

```C
/* Create sctructure var for BQ2425x */
bq27441_g1_t bq27441_g1;

...

/* Assign functions */
bq27441_g1.Read = BQ27441_G1_Write;
bq27441_g1.Write = BQ27441_G1_Read;
```

Typically, the `bq27441_g1` variable must be in the global scope for convenience with the driver.

## 4. BQ27441-G1 - avaliable functions

### 4.1. BQ27441-G1 - implementation of getting temperature
To read value of the temperature in Celsius  use the function `BQ27441_G1_GetTemperature(&bq27441_g1);` where:

* `&bq27441_g1` - address of an initialized variable of type `bq27441_g1`

### 4.2. BQ27441-G1 - implementation of getting flags
To get contents of the fuel gauging status register, depicting the current operating status, use the function `uint16_t BQ27441_G1_GetFlags(bq27441_g1_t * bq27441_g1);` where:

* `&bq27441_g1` - address of an initialized variable of type `bq27441_g1`

### 4.3. BQ27441-G1 - implementation of getting average current
To get value that is the average current flow through the sense resistor (in NORMAL mode, it is updated once per second a use the function `int16_t  BQ27441_G1_GetAverageCurrent(bq27441_g1_t * bq27441_g1);` where:

* `&bq27441_g1` - address of an initialized variable of type `bq27441_g1`

### 4.4. BQ27441-G1 - implementation of getting state of charge
To get value of the predicted remaining battery capacity expressed as a percentage use the function `uint16_t BQ27441_G1_GetStateOfCharge(bq27441_g1_t * bq27441_g1);` where:

* `&bq27441_g1` - address of an initialized variable of type `bq27441_g1`

### 4.5. BQ27441-G1 - implementation of getting status information
To get value of status word which contains status bits that are set or cleared use the function `void BQ27441_G1_GetControlStatus(bq27441_g1_t * bq27441_g1);` where:

* `&bq27441_g1` - address of an initialized variable of type `bq27441_g1`


***Full list of functions is in the header ***bq27441-g1.h*** in the prototypes section.***