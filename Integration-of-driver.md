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

List of functions is in the header ***bq27441-g1.h*** in the prototypes section.

For example function `BQ27441_G1_GetTemperature(&bq27441_g1);` allows to read temperature (obviously)
* `&bq27441_g1` - address of an initialized variable of type `bq27441_g1`