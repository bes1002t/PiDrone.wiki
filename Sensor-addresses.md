origin: [https://github.com/jrowberg/i2cdevlib/blob/master/Arduino/MPU6050/MPU6050.h](https://github.com/jrowberg/i2cdevlib/blob/master/Arduino/MPU6050/MPU6050.h)

# Hardware Address of the sensor
    MPU6050_ADDRESS_AD0_LOW     0x68 // address pin low (GND), default for InvenSense evaluation board
    MPU6050_ADDRESS_AD0_HIGH    0x69 // address pin high (VCC)

# Accelerometer offset addresses
read 2 Bytes from this

    MPU6050_RA_XA_OFFS_H        0x06 //[15:0] XA_OFFS
    MPU6050_RA_YA_OFFS_H        0x08 //[15:0] YA_OFFS
    MPU6050_RA_ZA_OFFS_H        0x0A //[15:0] ZA_OFFS

# Gyroscope offset addresses
read 2 Bytes from this

    MPU6050_RA_XG_OFFS_USRH     0x13 //[15:0] XG_OFFS_USR
    MPU6050_RA_YG_OFFS_USRH     0x15 //[15:0] YG_OFFS_USR
    MPU6050_RA_ZG_OFFS_USRH     0x17 //[15:0] ZG_OFFS_USR
