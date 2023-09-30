Coordinate systems are dumb and confusing. Sometimes sensors aren't even consistent about them! This page describes the coordinate system for the FCBs, how this relates to the world coordinate system, and how to transform readings from each sensor into the board coordinate system.

# World and Rocket Coordinate Frames

The world reference frame uses Z up and X and Y parallel to the ground. However, the rocket reference frame uses X as the direction of travel and X and Y perpendicular to the direction of travel. Note that, because the rocket isn't always pointed vertically, these axes are not trivially transformed to each other by just switching names (although this is what our orientation estimator does currently).

![Rocket_Reference_Frame](https://github.com/AerospaceNU/stm32-avionics/assets/29715865/dc7d5fd5-6f9b-4f4e-84d5-c30cc0172e2c)

# FCB V0

We mount the FCB in the rocket with the long axis on the rocket X axis. Note that the FCB might be rotated around, which we detect on the pad and subsequently rotate the sensor values in software to keep it consistent with the rocket.

The lsm9ds1s are located at AC2 and AC4. Note that the accel/gyro are left-handed, while the magnetometer is right-handed. The high-g accelerometer is AC1 (middle). The overall coordinate system is marked on the STM32 in the middle. 

![V0_Reference](https://github.com/AerospaceNU/stm32-avionics/assets/29715865/e9132af9-ae9c-400c-b218-7ec2980d5412)

| FCB coordinates | IMU axis | High-G |
|-----------------|----------|--------|
| A<sub>board, x</sub> | A<sub>IMU,y</sub> | -A<sub>HighG,x</sub> |
| A<sub>board, y</sub> | -A<sub>IMU,x</sub> | A<sub>HighG,y</sub> |
| A<sub>board, z</sub> | -A<sub>IMU,z</sub> | -A<sub>HighG,z</sub> |
| ω<sub>board, x</sub> | ω<sub>IMU,y</sub> |  |
| ω<sub>board, y</sub> | -ω<sub>IMU,x</sub> |  |
| ω<sub>board, z</sub> | -ω<sub>IMU,z</sub> |  |
| B<sub>board, x</sub> | B<sub>IMU,y</sub> |  |
| B<sub>board, y</sub> | B<sub>IMU,x</sub> |  |
| B<sub>board, z</sub> | -B<sub>IMU,z</sub> |  |

# FCB V1

![V1_Reference](https://github.com/AerospaceNU/stm32-avionics/assets/29715865/5d1e5829-23ec-46ad-9ef5-8076bd71a1a0)

| FCB coordinates | IMU 1 | IMU 2 | High-G |
|-----------------|-------|-------|--------|
| A<sub>board, x</sub> | A<sub>IMU1, x</sub> | A<sub>IMU2, y</sub> | -A<sub>HighG, y</sub> |
| A<sub>board, y</sub> | A<sub>IMU1, y</sub> | A<sub>IMU2, x</sub> | -A<sub>HighG, x</sub> |
| A<sub>board, z</sub> | -A<sub>IMU1, z</sub> | -A<sub>IMU2, z</sub> | -A<sub>HighG, z</sub> |
| ω<sub>board, x</sub> | ω<sub>IMU1, x</sub> | ω<sub>IMU2, y</sub> |  |
| ω<sub>board, y</sub> | ω<sub>IMU1, y</sub> | ω<sub>IMU2, x</sub> |  |
| ω<sub>board, z</sub> | -ω<sub>IMU1, z</sub> | -ω<sub>IMU2, z</sub> |  |
| B<sub>board, x</sub> | -B<sub>IMU1,x</sub> | -B<sub>IMU2,y</sub> |  |
| B<sub>board, y</sub> | B<sub>IMU1,y</sub> | B<sub>IMU2,x</sub> |  |
| B<sub>board, z</sub> | -B<sub>IMU1,z</sub> | B<sub>IMU2,x</sub> |  |

# FCB V2

![fcb_v2_coordinate_system drawio](https://github.com/AerospaceNU/stm32-avionics/assets/29715865/603f5e9b-e764-44a5-94f7-29df6bae6b9d)

![fcb_v2_coordinate_system](https://github.com/AerospaceNU/stm32-avionics/assets/29715865/7d0a8783-0f53-490e-8b24-bc59c5339154)


