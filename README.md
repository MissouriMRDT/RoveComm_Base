# RoveComm Base

This is the repository that contains `manifest.json`, which is used by all RoveComm implementations as a schema for
sending and parsing RoveComm packets. These are the current implementations of RoveComm so far:

- [RoveComm_Arduino](https://github.com/MissouriMRDT/RoveComm_Arduino) -- Used by embedded microcontrollers.
  Written for the Arduino framework.
- [RoveComm_CPP](https://github.com/MissouriMRDT/RoveComm_CPP) -- Used by
  [Autonomy_Software](https://github.com/MissouriMRDT/Autonomy_Software) and the
  [Simulator](https://github.com/MissouriMRDT/RoveSoSimulator). Written in multithreaded C++.
- [RoveComm_Python](https://github.com/MissouriMRDT/RoveComm_Python)
  -- Used by [RoveCommTester](https://github.com/MissouriMRDT/RoveComm_Tester_Software) and
  [Old Autonomy](https://github.com/MissouriMRDT/Autonomy_Software_Python). It is also used where shell scripts need to
  interact with RoveComm, such as on [NavBoard](https://github.com/MissouriMRDT/Differential_GPS) and on the Camera PIs.
- [RoveComm_CSharp](https://github.com/MissouriMRDT/RoveComm_CSharp) -- Used by
  [New BaseStation](https://github.com/MissouriMRDT/Basestation_Software_Blazor). Written for C# .NET projects.
  Hosted on [nuget.org](https://www.nuget.org/packages/RoveComm).
- [RoveComm_TypeScript](https://github.com/MissouriMRDT/BaseStation_Software/blob/dev/src/Core/RoveProtocol/Rovecomm.ts)
  -- Used by [Old BaseStation](https://github.com/MissouriMRDT/BaseStation_Software). Written for Node.js apps.
- Though not actively maintained, there are also implementations for
  [Dart](https://github.com/MissouriMRDT/RoveSoRemote/blob/master/rove_so_remote/lib/RoveComm.dart) and
  [Swift](https://github.com/MissouriMRDT/RoveComm_Swift).

# RoveComm Manifest

## Bridge1 Board

**IP**: 192.168.2.111

### Commands

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **WatchdogMode** | 1000 | `UINT8_T` | 1 | [0: Disabled, 1: Enabled] |
| **DiagnosticsMode** | 1001 | `UINT8_T` | 1 | [0: Disabled, 1: Enabled] |

### Telemetry

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **NodePing** | 1100 | `UINT8_T` | 5 | [Core, PMS, Drive, Arm, Science] (ping time ms) |
| **DroppedPackets** | 1101 | `UINT16_T` | 6 | [Total, Core, PMS, Drive, Arm, Science] |
| **CANbusBandwidth** | 1102 | `FLOAT_T` | 1 | [Bandwidth] (0 - 100) -> (0% - 100%) |
| **RXCount** | 1103 | `UINT32_T` | 6 | [Total, Core, PMS, Drive, Arm, Science] |
| **TXCount** | 1104 | `UINT32_T` | 6 | [Total, Core, PMS, Drive, Arm, Science] |

### Errors

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **CANbusError** | 1200 | `UINT16_T` | 1 | [ErrorCode] (bitmasked error, LSB -> MSB) |

### Enums

**CANbusErrorCode**
```
0: NONE
1: TIMEOUT
2: NOT_INITIALIZED
3: NOT_READY
4: NOT_STARTED
5: NOT_SUPPORTED
6: PARAM
7: PENDING
8: RAM_ACCESS
9: FIFO_EMPTY
10: FIFO_FULL
```
## Bridge2 Board

**IP**: 192.168.2.112

### Commands

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **WatchdogMode** | 2000 | `UINT8_T` | 1 | [0: Disabled, 1: Enabled] |
| **DiagnosticsMode** | 2001 | `UINT8_T` | 1 | [0: Disabled, 1: Enabled] |

### Telemetry

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **NodePing** | 2100 | `UINT16_T` | 5 | [Core, PMS, Drive, Arm, Science] (ping time ms) |
| **DroppedPackets** | 2101 | `UINT32_T` | 6 | [Total, Core, PMS, Drive, Arm, Science] |
| **CANbusBandwidth** | 2102 | `FLOAT_T` | 1 | [Bandwidth] (0 - 100) -> (0% - 100%) |
| **RXCount** | 2103 | `UINT32_T` | 6 | [Total, Core, PMS, Drive, Arm, Science] |
| **TXCount** | 2104 | `UINT32_T` | 6 | [Total, Core, PMS, Drive, Arm, Science] |

### Errors

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **CANbusError** | 2200 | `UINT16_T` | 1 | [ErrorCode] (bitmasked error, LSB -> MSB) |

### Enums

**CANbusErrorCode**
```
0: NONE
1: TIMEOUT
2: NOT_INITIALIZED
3: NOT_READY
4: NOT_STARTED
5: NOT_SUPPORTED
6: PARAM
7: PENDING
8: RAM_ACCESS
9: FIFO_EMPTY
10: FIFO_FULL
```
## Core Board

**IP**: 192.168.2.110

### Commands

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **WatchdogMode** | 3000 | `UINT8_T` | 1 | [0: Disabled, 1: Enabled] |
| **GimbalIncrement** | 3001 | `INT8_T` | 6 | [LeftPan, LeftTilt, RightPan, RightTilt, BackPan, BackTilt] (deg) |
| **MastSpeed** | 3002 | `INT16_T` | 1 | [Speed] (-32768 - 32767) -> (-100% - 100%) |
| **WinchSpeed** | 3003 | `INT16_T` | 1 | [Speed] (-32768 - 32767) -> (-100% - 100%) |
| **GripperServo** | 3004 | `UINT8_T` | 1 | [Position] (0 - 255) |
| **FanSpeed** | 3005 | `UINT8_T` | 3 | [Fan1, Fan2, Fan3] (0 - 255) |
| **BackDisplayState** | 3006 | `UINT8_T` | 1 | [State] (Enum DisplayState) |
| **BackRGB** | 3007 | `UINT8_T` | 3 | [R, G, B] (brightness 0 - 255) |
| **BackImage** | 3008 | `UINT32_T` | 256 | [Color] (RGBA) |
| **BackText** | 3009 | `CHAR` | 256 | [Message] (null terminated string) |
| **InternalMode** | 3010 | `UINT8_T` | 1 | [Mode] (Enum InternalLEDMode) |
| **InternalRGB** | 3011 | `UINT8_T` | 3 | [R, G, B] (brightness 0 - 255) |
| **InternalImage** | 3012 | `UINT32_T` | 256 | [Color] (RGBA) |

### Telemetry

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **Thermal** | 3100 | `FLOAT_T` | 4 | [FanSpeed1, FanSpeed2, FanSpeed3, InternalTemperature] (rpm, rpm, rpm, C) |
| **ActuationMotorCurrent** | 3101 | `FLOAT_T` | 2 | [Mast, Winch] (A, A) |
| **ActuationPosition** | 3102 | `FLOAT_T` | 2 | [Mast, Winch] (in, in) |
| **ActuationLimitSwitch** | 3103 | `UINT8_T` | 1 | [Mast+, Mast-, Winch+, Winch-] (bitmask triggered, LSB -> MSB) |
| **GimbalPosition** | 3104 | `UINT16_T` | 6 | [LeftPan, LeftTilt, RightPan, RightTilt, BackPan, BackTilt] (0 - 360) |
| **SMoCoPing** | 3105 | `UINT16_T` | 2 | [Mast, Winch] (ping time ms) |

### Enums

**DisplayState**
```
0: TELEOP
1: AUTONOMY
2: REACHED_GOAL
```
**InternalLEDMode**
```
0: OFF
1: STATIC
2: STROBE
3: RAINBOW
4: FADE
5: FLASH
```
## PMS Board

**IP**: 192.168.2.102

### Commands

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **EStop** | 4000 | `UINT8_T` | 0 | Power off all systems except network (PMS will stay on) |
| **Suicide** | 4001 | `UINT8_T` | 0 | Power off all systems including network, cannot recover without physical reboot (PMS will stay on) |
| **Reboot** | 4002 | `UINT8_T` | 0 | Cycle all systems including network off and back on (PMS will stay on) |
| **EnableBus** | 4003 | `UINT8_T` | 1 | [Core, Networking, Motors, Aux, Cameras] (bitmask enable, LSB -> MSB) |
| **DisableBus** | 4004 | `UINT8_T` | 1 | [Core, Networking, Motors, Aux, Cameras] (bitmask disable, LSB -> MSB) |
| **SetBus** | 4005 | `UINT8_T` | 1 | [Core, Networking, Motors, Aux, Cameras] (bitmask enabled, LSB -> MSB) |

### Telemetry

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **Current** | 4100 | `FLOAT_T` | 6 | [Pack, Core, Networking, Motors, Aux, Cameras] (A, A, A, A, A, A) |
| **Voltage** | 4101 | `FLOAT_T` | 7 | [Pack, Cell1, Cell2, Cell3, Cell4, Cell5, Cell6] (V, V, V, V, V, V, V) |
| **BusStatus** | 4102 | `UINT8_T` | 1 | [Core, Networking, Motors, Aux, Cameras] (bitmask enabled, LSB -> MSB) |

### Errors

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **PackOvercurrent** | 4200 | `UINT8_T` | 0 | Higher current draw than the battery can support. Rover will Reboot automatically |
| **CellUndervoltage** | 4201 | `UINT8_T` | 1 | [Cell1, Cell2, Cell3, Cell4, Cell5, Cell6] (bitmask undervolt, LSB -> MSB) Rover will EStop automatically |
| **CellCritical** | 4202 | `UINT8_T` | 1 | [Cell1, Cell2, Cell3, Cell4, Cell5, Cell6] (bitmask critical, LSB -> MSB) Rover will Suicide automatically |
| **AuxOvercurrent** | 4203 | `UINT8_T` | 0 | Aux system current draw too high. Rover will disable Aux bus automatically |

## Drive Board

**IP**: 192.168.2.104

### Commands

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **WatchdogTimeout** | 6000 | `UINT16_T` | 1 | [Timeout] (ms) (0: Disabled) |
| **SwerveDrive** | 6001 | `FLOAT_T` | 3 | [VX, VY, VR] (-1 - 1) -> (-100% - 100%) VX+/-: right/left speed, VY+/-: forward/backward speed, VR+/-: CW/CCW speed |
| **TankDrive** | 6002 | `FLOAT_T` | 2 | [LeftSpeed, RightSpeed] (-1 - 1) -> (-100% - 100%) |

### Telemetry

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **GPSLatLonAlt** | 6100 | `DOUBLE_T` | 6 | [Lat, Lon, Alt, HorizontalAccuracy, VerticalAccuracy, HeadingAccuracy] (deg, deg, m, m, m, deg) |
| **CompassHeading** | 6101 | `FLOAT_T` | 1 | [Heading] (0 - 360) |
| **SatelliteCount** | 6102 | `UINT8_T` | 1 | [Satellites] |
| **WheelSpeed** | 6103 | `FLOAT_T` | 4 | [FL, FR, BL, BR] (-1 - 1) -> (-100% - 100%) |
| **WheelPosition** | 6104 | `FLOAT_T` | 4 | [FL, FR, BL, BR] (deg, deg, deg, deg) |
| **WheelTarget** | 6105 | `FLOAT_T` | 4 | [FL, FR, BL, BR] (deg, deg, deg, deg) |
| **LimitSwitch** | 6106 | `UINT8_T` | 1 | [FL, FR, BL, BR] (bitmask depressed, LSB -> MSB) |
| **MotorCurrent** | 6107 | `FLOAT_T` | 8 | [FLW, FLT, FRW, FRT, BLW, BLT, BRW, BRT] (A, A, A, A, A, A, A, A) |
| **VESCCurrent** | 6108 | `FLOAT_T` | 8 | [FLW, FLT, FRW, FRT, BLW, BLT, BRW, BRT] (A, A, A, A, A, A, A, A) |
| **IMUData** | 6109 | `FLOAT_T` | 2 | [Roll, Pitch] (deg) |
| **AccelerometerData** | 6110 | `FLOAT_T` | 3 | [X, Y, Z] (m/s2) |
| **GPSVelocity** | 6111 | `FLOAT_T` | 1 | [Speed] (m/s) |

### Errors

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **GPSLockError** | 6200 | `UINT8_T` | 0 |  |
| **VESCFault** | 6201 | `UINT8_T` | 2 | [MotorID, VESCFaultCode] |

### Enums

**MotorID**
```
0: FRONT_LEFT_WHEEL
1: FRONT_LEFT_TURN
2: FRONT_RIGHT_WHEEL
3: FRONT_RIGHT_TURN
4: BACK_LEFT_WHEEL
5: BACK_LEFT_TURN
6: BACK_RIGHT_WHEEL
7: BACK_RIGHT_TURN
```
**VESCFaultCode**
```
0: NONE
1: OVER_VOLTAGE
2: UNDER_VOLTAGE
3: DRV
4: ABS_OVER_CURRENT
5: OVER_TEMP_FET
6: OVER_TEMP_MOTOR
7: GATE_DRIVER_OVER_VOLTAGE
8: GATE_DRIVER_UNDER_VOLTAGE
9: MCU_UNDER_VOLTAGE
10: BOOTING_FROM_WATCHDOG_RESET
11: ENCODER_SPI
12: ENCODER_SINCOS_BELOW_MIN_AMPLITUDE
13: ENCODER_SINCOS_ABOVE_MAX_AMPLITUDE
14: FLASH_CORRUPTION
15: HIGH_OFFSET_CURRENT_SENSOR_1
16: HIGH_OFFSET_CURRENT_SENSOR_2
17: HIGH_OFFSET_CURRENT_SENSOR_3
18: UNBALANCED_CURRENTS
19: BRK
20: RESOLVER_LOT
21: RESOLVER_DOS
22: RESOLVER_LOS
23: FLASH_CORRUPTION_APP_CFG
24: FLASH_CORRUPTION_MC_CFG
25: ENCODER_NO_MAGNET
26: ENCODER_MAGNET_TOO_STRONG
27: PHASE_FILTER
```
## SignalStack Board

**IP**: 192.168.100.101

### Commands

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **WatchdogMode** | 7000 | `UINT8_T` | 1 | [0: Disabled, 1: Enabled] |
| **StackSpeed** | 7001 | `INT16_T` | 1 | [Speed] (-32768 - 32767) -> (-100% - 100%) |
| **StackTargetAngle** | 7002 | `FLOAT_T` | 1 | [Heading] (0 - 360) |
| **StackGPSTarget** | 7003 | `FLOAT_T` | 4 | [RoverLat, RoverLon, BasestationLat, BasestationLon] (-90 - 90, -180 - 180, -90 - 90, -180 - 180) |

### Telemetry

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **CompassHeading** | 7100 | `FLOAT_T` | 1 | [Heading] (0 - 360) |

## Arm Board

**IP**: 192.168.2.107

### Commands

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **WatchdogMode** | 8000 | `UINT8_T` | 1 | [0: Disabled, 1: Enabled] |
| **JointSpeed** | 8001 | `INT16_T` | 5 | [J1, J2, J3, J4, J5] (-32768 - 32767) -> (-100% - 100%) |
| **GripperSpeed** | 8002 | `INT16_T` | 1 | [Speed] (-32768 - 32767) -> (-100% - 100%) |
| **SetJointTarget** | 8003 | `FLOAT_T` | 5 | [J1, J2, J3, J4, J5] (in, deg, deg, deg, deg) |
| **JointTargetIncrement** | 8004 | `FLOAT_T` | 5 | [J1, J2, J3, J4, J5] (in, deg, deg, deg, deg) |
| **IKPosition** | 8005 | `FLOAT_T` | 5 | [X, Y, Z, Pitch, Roll] (in, in, in, deg, deg) |
| **IKPositionIncrement** | 8006 | `FLOAT_T` | 5 | [X, Y, Z, Pitch, Roll] (in, in, in, deg, deg) |
| **Laser** | 8007 | `UINT8_T` | 1 | [0: Disabled, 1: Enabled] |
| **LinearServo** | 8008 | `UINT8_T` | 1 | [Position] (0 - 255) |
| **Cache** | 8009 | `UINT8_T` | 1 | [Position] (0 - 255) |
| **LimitSwitchOverride** | 8010 | `UINT8_T` | 1 | [J1+, J1-, J2+, J2-, J3+, J3-, J4+, J4-] (bitmask override enabled, LSB -> MSB) |
| **SoftLimitOverride** | 8011 | `UINT8_T` | 1 | [J1+, J1-, J2+, J2-, J3+, J3-, J4+, J4-] (bitmask override enabled, LSB -> MSB) |
| **ClosedLoopOverride** | 8012 | `UINT8_T` | 1 | [J1, J2, J3, J4, J5] (bitmask override enabled, LSB -> MSB) |
| **CalibrateJoint** | 8013 | `UINT8_T` | 1 | [J1, J5] (bitmask start calibration, LSB -> MSB) |
| **GimbalIncrement** | 8014 | `INT8_T` | 4 | [Gimbal1Pan, Gimbal1Tilt, Gimbal2Pan, Gimbal2Tilt] (deg) |

### Telemetry

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **JointPosition** | 8100 | `FLOAT_T` | 6 | [J1, J2, J3, J4, J5, J4toGround] (in, deg, deg, deg, deg, deg) |
| **JointTarget** | 8101 | `FLOAT_T` | 5 | [J1, J2, J3, J4, J5] (in, deg, deg, deg, deg) |
| **LimitSwitch** | 8102 | `UINT8_T` | 1 | [J1+, J1-, J2+, J2-, J3+, J3-, J4+, J4-] (bitmask depressed, LSB -> MSB) |
| **SoftLimit** | 8103 | `UINT8_T` | 1 | [J1+, J1-, J2+, J2-, J3+, J3-, J4+, J4-] (bitmask triggered, LSB -> MSB) |
| **SMoCoPing** | 8104 | `UINT16_T` | 6 | [J1, J2, J3, J4, J5, Gripper] (ping time ms) |

## Science Board

**IP**: 192.168.2.108

### Commands

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **WatchdogMode** | 9000 | `UINT8_T` | 1 | [0: Disabled, 1: Enabled] |
| **GantrySpeed** | 9001 | `INT16_T` | 2 | [ScienceGantry, AugerGantry] (-32768 - 32767) -> (-100% - 100%) |
| **LimitSwitchOverride** | 9002 | `UINT8_T` | 1 | [ScienceGantry+, ScienceGantry-, AugerGantry+, AugerGantry-] (bitmask override enabled, LSB -> MSB) |
| **CalibrateGantry** | 9003 | `UINT8_T` | 1 | [ScienceGantry, AugerGantry] (bitmask start calibration, LSB -> MSB) |
| **SetAugerSpeed** | 9004 | `INT16_T` | 1 | [Speed] (-32768 - 32767) -> (-100% - 100%) |
| **AutofluorescenceLED** | 9005 | `UINT8_T` | 1 | [State] (Enum AFLEDState) |
| **SoilDistributionServoPosition** | 9006 | `UINT8_T` | 2 | [Servo1, Servo2] (0 - 255) |
| **ChemicalWashServoPosition** | 9007 | `UINT8_T` | 2 | [Servo1, Servo2] (0 - 255) |
| **GimbalIncrement** | 9008 | `INT8_T` | 2 | [Pan, Tilt] (deg) |
| **UVVisAmplification** | 9009 | `UINT8_T` | 1 | [0: None, 1: Amp1, 2: Amp2, 3: Amp3] |
| **UVVisLEDMode** | 9010 | `UINT8_T` | 1 | [0: Disabled, 1: Enabled] |
| **UVVisReadingRequest** | 9011 | `UINT8_T` | 0 | Request UV Vis reading of chemical absorbance |

### Telemetry

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **Position** | 9100 | `FLOAT_T` | 2 | [ScienceGantry, AugerGantry] (in, in) |
| **AugerSpeed** | 9101 | `FLOAT_T` | 1 | [Speed] (rpm) |
| **LimitSwitch** | 9102 | `UINT8_T` | 1 | [ScienceGantry+, ScienceGantry-, AugerGantry+, AugerGantry-] (bitmask depressed, LSB -> MSB) |
| **SensorHubs** | 9103 | `FLOAT_T` | 2 | [Temperature, Humidity] (C, relative %) |
| **UVVisReading** | 9104 | `UINT16_T` | 1 | [Absorption] (0 - 65535) -> (0% - 100%) |
| **AugerCurrent** | 9105 | `FLOAT_T` | 1 | [Current] (A) |
| **SMoCoPing** | 9106 | `UINT16_T` | 2 | [ScienceGantry, AugerGantry] (ping time ms) |

### Enums

**AFLEDState**
```
0: OFF
1: WHITE
2: UV
```
## Autonomy Board

**IP**: 192.168.3.100

### Commands

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **StartAutonomy** | 11000 | `UINT8_T` | 1 | Start Autonomy_Software |
| **DisableAutonomy** | 11001 | `UINT8_T` | 1 | Return Autonomy_Software to Idle state |
| **AddPositionLeg** | 11002 | `DOUBLE_T` | 3 | [Lat, Lon, AUTONOMYWAYPOINTTYPES] |
| **AddMarkerLeg** | 11003 | `DOUBLE_T` | 4 | [Lat, Lon, AUTONOMYWAYPOINTTYPES, MarkerRadius (meters)] |
| **AddObjectLeg** | 11004 | `DOUBLE_T` | 4 | [Lat, Lon, AUTONOMYWAYPOINTTYPES, ObjectRadius (meters)] |
| **ClearWaypoints** | 11005 | `UINT8_T` | 1 | Clear queued positions, markers, and objects waypoints. |
| **SetMaxSpeed** | 11006 | `FLOAT_T` | 1 | A multiplier from 0.0 to 1.0 that will scale the max power effort of Autonomy. |
| **SetMinTravScore** | 11007 | `FLOAT_T` | 1 | A multiplier from 0.0 to 1.0 that will filter points from the traversability map. Higher values will result in more conservative pathing. |
| **SetBetaBias** | 11008 | `FLOAT_T` | 1 | A multiplier from 0.0 to 1.0 that will bias the pathing algorithm towards shorter paths (lower values) or safer paths (higher values). |
| **SetLoggingLevels** | 11009 | `UINT8_T` | 3 | [Enum (AUTONOMYLOG), Enum (AUTONOMYLOG), Enum (AUTONOMYLOG)] {Console, File, RoveComm} |
| **AddObstacle** | 11010 | `DOUBLE_T` | 3 | [Lat, Lon, ObstacleRadius (meters)] |
| **ClearObstacles** | 11011 | `UINT8_T` | 1 | Clear queued permanent obstacles. |
| **DriveClawAxis** | 11012 | `FLOAT_T` | 1 | [Motor Power] (-1.0 - 1.0) |
| **DriveClawEndEffector** | 11013 | `FLOAT_T` | 1 | [Motor Power] (-1.0 - 1.0) |
| **BootAutonomy** | 11014 | `UINT8_T` | 1 | Boot Autonomy binary |

### Telemetry

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **CurrentState** | 11100 | `UINT8_T` | 1 | [State] (AUTONOMYSTATE) |
| **StateDisplay** | 11101 | `UINT8_T` | 1 | [State] (0: Teleop 1: Autonomy 2: Reached Goal) |
| **ThreadFPS** | 11103 | `UINT32_T` | 2 | [Thread, FPS] (AUTONOMYTHREADS, fps) |
| **PathWaypoints** | 11104 | `DOUBLE_T` | 1000 | [Lat, Lon, Lat, Lon, ...] (deg, deg, deg, deg, ...) |
| **TimeRemaining** | 11105 | `DOUBLE_T` | 1 | [EstimatedTimeToGoal] (s) |

### Enums

**AUTONOMYSTATE**
```
0: Idle
1: Navigating
2: SearchPattern
3: ApproachingMarker
4: ApproachingObject
5: VerifyingGPS
6: VerifyingMarker
7: VerifyingObject
8: Reversing
9: Stuck
```
**AUTONOMYLOG**
```
0: TraceL3
1: TraceL2
2: TraceL1
3: Debug
4: Info
5: Notice
6: Warning
7: Error
8: Critical
```
**AUTONOMYTHREADS**
```
0: NotSet
1: MainProcess
2: MainCam
3: RearCam
4: TagDetector
5: ObjectDetector
6: StateMachine
7: RoveCommUDP
8: RoveCommTCP
```
**AUTONOMYWAYPOINTTYPES**
```
-99: ContinuousNavigate
-4: RockPick
-3: WaterBottle
-2: Mallet
-1: Any
0: Tag0
1: Tag1
2: Tag2
3: Tag3
```
## Camera1 Board

**IP**: 192.168.4.100

### Commands

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **TakePicture** | 12000 | `UINT8_T` | 2 | [Camera, Restart] |
| **ToggleStream** | 12001 | `UINT8_T` | 2 | [Camera, Restart] |
| **SetFFMPEGArguments** | 12002 | `CHAR` | 16384 | [Arguments] (0x1f delimited, 0x00 terminated list with maximum length of 16383 characters for RPi-Camera/config.toml/ffmpeg_arguments, first byte is camera index. See RPI-Camera/config.toml for substitutions) |
| **SetPictureArguments** | 12003 | `CHAR` | 16384 | [Arguments] (0x1f delimited, 0x00 terminated list with maximum length of 16383 characters for RPi-Camera/config.toml/picture_arguments, first byte is camera index. See RPI-Camera/config.toml for substitutions) |
| **ZMQCommands** | 12004 | `CHAR` | 16384 | [Command] (0x1f delimited, 0x00 terminated list of commands, first byte is camera index) |
| **V4L2SetControls** | 12005 | `CHAR` | 16384 | [Command] (0x00 terminated argument passed to v4l2-ctl --set-ctrl, first byte is camera index) |

### Telemetry

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **AvailableCameras** | 12100 | `UINT8_T` | 2 | [Connected, Streaming] (bitmask indexes, bitmask indexes) |
| **PictureTaken** | 12101 | `UINT8_T` | 0 | Picture has been taken. |
| **Utilization** | 12102 | `UINT8_T` | 7 | [cpu0, cpu1, cpu2, cpu3, mem, storage, temp] (% usage, % usage, % usage, % usage, % usage, C) |

## Camera2 Board

**IP**: 192.168.4.101

### Commands

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **TakePicture** | 13000 | `UINT8_T` | 2 | [Camera, Restart] |
| **ToggleStream** | 13001 | `UINT8_T` | 2 | [Camera, Restart] |
| **SetFFMPEGArguments** | 13002 | `CHAR` | 16384 | [Arguments] (0x1f delimited, 0x00 terminated list with maximum length of 16383 characters for RPi-Camera/config.toml/ffmpeg_arguments, first byte is camera index. See RPI-Camera/config.toml for substitutions) |
| **SetPictureArguments** | 13003 | `CHAR` | 16384 | [Arguments] (0x1f delimited, 0x00 terminated list with maximum length of 16383 characters for RPi-Camera/config.toml/picture_arguments, first byte is camera index. See RPI-Camera/config.toml for substitutions) |
| **ZMQCommands** | 13004 | `CHAR` | 16384 | [Command] (0x1f delimited, 0x00 terminated list of commands, first byte is camera index) |
| **V4L2SetControls** | 13005 | `CHAR` | 16384 | [Command] (0x00 terminated argument passed to v4l2-ctl --set-ctrl, first byte is camera index) |

### Telemetry

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **AvailableCameras** | 13100 | `UINT8_T` | 2 | [Connected, Streaming] (bitmask indexes, bitmask indexes) |
| **PictureTaken** | 13101 | `UINT8_T` | 0 | Picture has been taken. |
| **Utilization** | 13102 | `UINT8_T` | 7 | [cpu0, cpu1, cpu2, cpu3, mem, storage, temp] (% usage, % usage, % usage, % usage, % usage, C) |

## CameraServer Board

**IP**: 192.168.4.102

### Commands

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **TakePhoto** | 14000 | `UINT8_T` | 1 | [Camera] |
| **TakePano** | 14001 | `UINT8_T` | 1 | [Camera] |
| **ToggleStream** | 14002 | `UINT8_T` | 2 | [Camera, Action] (id, 0: Shutdown 1: Startup 2: Restart) |
| **SetStreamBinaryArguments** | 14011 | `CHAR` | 16384 | [Arguments] (0x1f delimited, 0x00 terminated list with maximum length of 16383 characters for RPi-Camera/config.toml/ffmpeg_arguments, first byte is camera index. See RPI-Camera/config.toml for substitutions) |
| **SetPictureArguments** | 14012 | `CHAR` | 16384 | [Arguments] (0x1f delimited, 0x00 terminated list with maximum length of 16383 characters for RPi-Camera/config.toml/picture_arguments, first byte is camera index. See RPI-Camera/config.toml for substitutions) |

### Telemetry

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **AvailableCameras** | 14100 | `UINT8_T` | 1 | [Camera0, Camera1, Camera2, Camera3, Camera4, Camera5, Camera6, Camera7] (bitmask able to stream) |
| **StreamingCameras** | 14101 | `UINT8_T` | 4 | [Port0, Port1, Port2, Port3] (currently streaming on each port) |
| **PictureTaken** | 14102 | `UINT8_T` | 0 | Picture has been taken |

### Errors

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **CameraUnavailable** | 14200 | `UINT8_T` | 1 | [Camera] (id) Camera has errored and stopped streaming |

## RoveSoSimulator Board

**IP**: 127.0.0.1

### Telemetry

| name | dataId | type | count | description |
| :--- | ------ | ---- | ----- | ----------- |
| **IMU** | 18100 | `DOUBLE_T` | 10 | [Accel X, Accel Y, Accel Z, Gyro X, Gyro Y, Gyro Z, Quat X, Quat Y, Quat Z, Quat W] |

# Network Devices

| name | ip  |
| :--- | --- |
| **BasestationSwitch** | `192.168.254.2` |
| **RoverSwitch** | `192.168.254.1` |
| **Rover900MHzRocket** | `10.0.0.3` |
| **Basestation900MHzRocket** | `10.0.0.4` |
| **Rover5GHzRocket** | `10.0.0.19` |
| **Basestation5GHzRocket** | `10.0.0.20` |
| **Rover2_4GHzRocket** | `10.0.0.11` |
| **Basestation2_4GHzRocket** | `10.0.0.12` |
