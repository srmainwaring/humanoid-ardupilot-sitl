# End-to-End Integration Test Results

## Date: April 13, 2026

## Pipeline verified
## Results

- ArduPilot Rover SITL boots with humanoid.param (1266 parameters)
- MAVLink: 72,000+ packets, 0 lost, 100% link quality
- JSON FDM bridge bidirectional (Gazebo IMU -> ArduPilot, servo -> Gazebo)
- humanoid.lua runs inside ArduPilot, outputs AP: STAND PWM:1500
- gz topic -i confirms ArduPilotPlugin publishes on /l_hip_pitch/cmd
- l_hip_pitch holds stable at -0.044 rad for 700+ seconds
- Robot stays standing throughout

## Known limitations

- Only channel 0 (l_hip_pitch) uses COMMAND mode
- Other 7 joints still have old gains and spring_stiffness=500
- Lua only sends STAND pose (no dynamic motion yet)

## Next steps

1. Apply JPC gains and spring removal to all 8 joints
2. Change channels 1/2/3 to COMMAND mode
3. Test dynamic PWM sweep via modified Lua
4. Begin ZMP gait controller (GSoC Phase 1)
