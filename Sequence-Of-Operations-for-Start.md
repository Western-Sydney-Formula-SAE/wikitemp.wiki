
## 1. Remote Emergency System (RES)
* Ensures safety by allowing remote shutdown and activation of the Emergency Brake System (EBS).
* Consists of a remote device connected to onboard receiver unit, hardwired to the shutdown circuit.
* Sequence:
1. Pressing RES shutdown button or signal loss activates EBS.
2. Go-signal received via RES after a safety delay of five seconds activates Ready-to-drive (R2D) mode.
## 2. Shutdown Circuit (SDC)
* Controls Tractive System (TS) activation
* Ensures safety checks before vehicle movement.
* Components: Autonomous System Master Switch (ASMS), EBS, TS activation button.
* Sequence:
 1. Manual Mode: ASMS off, ASB not energized, EBS not activated.
 2. Autonomous Mode: if  ASMS on AND  EBS energized →  TS activation by ASR via external button.
 3. Closing SDC activates TS, ensuring brake system functionality.
## 3. Autonomous System Master Switch (ASMS)
* Safely deactivates all AS actuators
* Controls actuator supply.
* Hardwired (non-programmable) so that all actuators can be safely de-activated
* Sequence: Kept off whenever possible to prevent unintended actuation during manual driving or maintenance.
## 4. System Critical Signals (SCS)
* React to signal failures by immediately activating EBS to prevent uncontrolled behavior.
## 5. Autonomous System Status (ASS)
* Defines vehicle's internal status based on ASB, TS, R2D state.
* Sequence: AS transitions from Off to Ready to Driving states based on ASB and TS status, with a safety delay before moving.
* Sequence:
1. Off: AS is inactive; safe to approach when ASMS is off and TS is deactivated.
2. Ready: ASMS on, TS activated; a 5-second safety delay is enforced before movement.
3. Driving: Vehicle begins its mission after the safety delay.
## 6. Autonomous System Status Indicator (ASSI)
* Reflects current AS status for team members and officials.
* LED lights indicating AS status, sound generator for Emergency state.
* Checked during technical inspection for correct illumination, visibility, and sound level.
## 7. Autonomous Mission Indicator (AMI)
* Indicates selected autonomous mission.
* The dashboard will be repurposed for something from electrical??** Follow Up


## 8. Autonomous System Brake (ASB) [to be reviewed]
* Controls autonomous brake actuation, ensures emergency braking.
* Components: Emergency Brake System (EBS), redundant system, mechanical part.
* Sequence:
1. Supervisor initializes system checks.
2. ASB monitors for failures.
3. EBS activates upon failure, with possible redundant system engagement.



