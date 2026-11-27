# basic_read_registers

This application demonstrates how to retrieve data from the ICM sensor data registers using the basic driver. DRDY interrupt is configured on INT1. Accel and gyro ODR are set to 50 Hz.

## Command interface

This application allows the following command to be sent through UART:
* `s`: to toggle print data in SI unit (defaults to enable).
* `l`: to toggle print data in LSB (defaults to disable).
* `a`: to toggle enable/disable accel (defaults to enable).
* `g`: to toggle enable/disable gyro (defaults to enable).
* `p`: to select low-noise or low-power sensor mode, common to accel and gyro (defaults to low-noise).
* `c`: to print current configuration.
* `h`: to print help screen.

## Terminal output

### Data format

Data are printed on the terminal as follow:

* When print in SI unit is enabled :
```
SI <timestamp> us Accel: <acc_x> <acc_y> <acc_z> g Gyro: <gyr_x> <gyr_y> <gyr_z> dps Temp: <temp> degC
```
* When print in LSB is enabled :
```
LSB <timestamp> us Accel: <raw_acc_x> <raw_acc_y> <raw_acc_z> Gyro: <raw_gyr_x> <raw_gyr_y> <raw_gyr_z> Temp: <raw_temp>
```

With:
* `<timestamp>`: Time in microsecond read from MCU clock when latest INT1 was fired
* `<raw_acc_x|y|z>`: Raw accelerometer value
* `<acc_x|y|z>`: Raw accelerometer value converted in g
* `<raw_gyr_x|y|z>`: Raw gyroscope value
* `<gyr_x|y|z>`: Raw gyroscope value converted in dps
* `<raw_temp>`: Raw temperature value
* `<temp>`: Raw temperature value converted in °C

### Example of output

```
[I] ###
[I] ### Example Read registers (using basic API)
[I] ###
[I] SI        7475 us   Accel:       -        -        -     Gyro:       -        -        -       Temp:  23.38 degC
[I] SI       27363 us   Accel:   -0.09    -0.01     1.01 g   Gyro:       -        -        -       Temp:  23.25 degC
[I] SI       47251 us   Accel:   -0.09    -0.01     1.01 g   Gyro:       -        -        -       Temp:  23.50 degC
[I] SI       67140 us   Accel:   -0.09    -0.01     1.01 g   Gyro:       -        -        -       Temp:  23.56 degC
[I] SI       87029 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.56 degC
[I] SI      106918 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.44 degC
[I] SI      126807 us   Accel:   -0.09    -0.01     1.00 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.06 degC
[I] SI      146695 us   Accel:   -0.09    -0.01     1.00 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.31 degC
[I] SI      166584 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.25 degC
[I] SI      186473 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.38 degC
[I] SI      206362 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.31 degC
[I] SI      226251 us   Accel:   -0.09    -0.01     1.00 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.19 degC
[I] SI      246139 us   Accel:   -0.09    -0.01     1.00 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.44 degC
[I] SI      266028 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.13 degC
[I] SI      285917 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.31    -0.12     0.12 dps   Temp:  23.31 degC
[I] SI      305806 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.31    -0.12     0.12 dps   Temp:  23.44 degC
[I] SI      325695 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.38 degC
[I] SI      345583 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.38 degC
[I] SI      365472 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.44 degC
[I] SI      385361 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.13 degC
[I] SI      405250 us   Accel:   -0.09    -0.01     1.00 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.06 degC
[I] SI      425139 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.18     0.12 dps   Temp:  23.38 degC
[I] SI      445027 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.18     0.12 dps   Temp:  23.31 degC
[I] SI      464916 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.25 degC
[I] SI      484805 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.13 degC
[I] SI      504694 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.00 degC
[I] SI      524583 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.25 degC
[I] SI      544471 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.13 degC
[I] SI      564360 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.19 degC
[I] SI      584249 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.31    -0.18     0.12 dps   Temp:  23.31 degC
[I] SI      604138 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.18     0.12 dps   Temp:  23.25 degC
[I] SI      624027 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.44 degC
[I] SI      643915 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.31    -0.12     0.12 dps   Temp:  23.38 degC
[I] SI      663804 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.31    -0.12     0.12 dps   Temp:  23.31 degC
[I] SI      683693 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.31 degC
[I] SI      703582 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.63 degC
[I] SI      723471 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.44 degC
[I] SI      743359 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.19 degC
[I] SI      763248 us   Accel:   -0.09    -0.01     1.00 g   Gyro:    0.37    -0.18     0.12 dps   Temp:  23.50 degC
[I] SI      783137 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.18     0.12 dps   Temp:  23.44 degC
[I] SI      803026 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.56 degC
[I] SI      822915 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.19 degC
[I] SI      842803 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.06 degC
[I] SI      862692 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.31    -0.12     0.12 dps   Temp:  23.31 degC
[I] SI      882581 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.50 degC
[I] SI      902470 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.38 degC
[I] SI      922359 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.19 degC
[I] SI      942247 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.50 degC
[I] SI      962136 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.31 degC
[I] SI      982025 us   Accel:   -0.09    -0.01     1.00 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.25 degC
[I] SI     1001914 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.19 degC
[I] SI     1021803 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.31    -0.12     0.12 dps   Temp:  23.38 degC
[I] SI     1041691 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.38 degC
[I] SI     1061580 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.25 degC
[I] SI     1081469 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.31 degC
[I] SI     1101358 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.44 degC
[I] SI     1121247 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.31 degC
[I] SI     1141135 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.44 degC
[I] SI     1161024 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.13 degC
[I] SI     1180913 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.44 degC
[I] SI     1200802 us   Accel:   -0.09    -0.01     1.00 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.31 degC
[I] SI     1220691 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.25 degC
[I] SI     1240579 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.18     0.12 dps   Temp:  23.13 degC
[I] SI     1260468 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.31 degC
[I] SI     1280357 us   Accel:   -0.09    -0.01     1.00 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.06 degC
[I] SI     1300246 us   Accel:   -0.09    -0.01     1.00 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.13 degC
[I] SI     1320135 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.19 degC
[I] SI     1340023 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.25 degC
[I] SI     1359912 us   Accel:   -0.09    -0.01     1.00 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.13 degC
[I] SI     1379801 us   Accel:   -0.09    -0.01     1.01 g   Gyro:    0.37    -0.12     0.12 dps   Temp:  23.44 degC
[I] Disabling SI print.
[I] Enabling LSB print.
[I] LSB    1399690 us   Accel:    -734      -82     8231     Gyro:       6       -2        2       Temp:   -248
[I] LSB    1419578 us   Accel:    -735      -86     8234     Gyro:       6       -2        2       Temp:   -216
[I] LSB    1439467 us   Accel:    -734      -84     8238     Gyro:       5       -2        2       Temp:   -216
[I] LSB    1459356 us   Accel:    -732      -82     8232     Gyro:       6       -2        2       Temp:   -200
[I] LSB    1479245 us   Accel:    -731      -84     8235     Gyro:       6       -2        2       Temp:   -224
[I] LSB    1499134 us   Accel:    -732      -84     8233     Gyro:       5       -2        2       Temp:   -200
[I] LSB    1519022 us   Accel:    -736      -82     8234     Gyro:       5       -2        2       Temp:   -208
[I] LSB    1538911 us   Accel:    -735      -83     8236     Gyro:       6       -2        2       Temp:   -208
[I] LSB    1558800 us   Accel:    -732      -84     8227     Gyro:       6       -2        2       Temp:   -240
[I] LSB    1578689 us   Accel:    -733      -83     8231     Gyro:       5       -2        2       Temp:   -224
[I] LSB    1598578 us   Accel:    -733      -82     8237     Gyro:       5       -3        2       Temp:   -192
[I] LSB    1618466 us   Accel:    -732      -83     8238     Gyro:       6       -2        2       Temp:   -208
[I] LSB    1638355 us   Accel:    -733      -83     8235     Gyro:       6       -2        2       Temp:   -208
```

