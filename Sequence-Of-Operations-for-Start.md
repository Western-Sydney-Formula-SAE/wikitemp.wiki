
## 1. Remote Emergency System (RES)
* **Purpose:** A safety feature in driverless vehicles that allows the vehicle to be safely stopped by remotely cutting power and activating the brakes in emergencies.
* **Form:** A remote device connected to an on-board receiver unit 
* **Process:** 
1. When triggered, either by pressing a button or due to signal loss, the RES deactivates the vehicle’s main power (Tractive System) and engages the Emergency Brake System (EBS) to bring the vehicle to a halt.
## 2. Shutdown Circuit (SDC)
* **Purpose:** Controls the Tractive System (TS) and ensures all safety-critical checks are passed before activating the TS.
* **Form:** A hardware control line
* **Process:**
1. Manual Mode: Verifies ASMS is off and ASB is not energized to prevent accidental EBS activation during manual driving.
2. Autonomous Mode: Confirms ASMS is on and EBS is energized before allowing TS activation via the ASR's external button.
3. Opening the SDC: A critical safety operation that shuts down the TS and activates the EBS, ensuring a safe vehicle state.
## 3. Autonomous System Master Switch (ASMS)
* **Purpose:** Ensures that all actuators of the Autonomous System (AS) can be safely deactivated.
* **Form:** Additional master switch that is a hardwired, non-programmable component
* **Process:** 
1. Should be kept in the "Off" position whenever possible to prevent unintended actuation of the steering or braking systems during manual driving, maintenance, or in case of software issues.
## 4. System Critical Signals (SCS)
* **Purpose:** Detect and respond to any critical issues by transitioning the system to a safe state
* **Form:** Various signals monitored by the system
* **Process:** 
1. Monitor SCS continuously for failures.
2. Engage EBS immediately upon failure detection.
## 5. Autonomous System Status (ASS)
* **Purpose:** Monitors and displays the vehicle's state to ensure safety through real-time updates​.
* **Form:** A software function
* **Process:**
1. AS Off: AS is inactive; safe to approach when ASMS is off and TS is deactivated.
2. AS Ready: ASMS on, TS activated; a 5-second safety delay is enforced before movement.
3. AS Driving: Vehicle begins its mission after the safety delay.
## 6. Autonomous System Status Indicator (ASSI)
* **Purpose:** Communicate the current operational status of the autonomous vehicle to team members, officials, and anyone nearby.
* **Form:** LED lights indicating AS status, sound generator for Emergency state.
## 7. Autonomous Mission Indicator (AMI)
* **Purpose:** Displays the selected autonomous mission to ensure correct operation before the vehicle starts​.
* The dashboard will be repurposed for something from electrical??** Follow Up


## 8. Autonomous System Brake (ASB) [to be reviewed]
* **Purpose:** Controls autonomous brake actuation, ensures emergency braking.
* **Form:** Emergency Brake System (EBS), redundant system, mechanical part, supervisor.
* **Process:**
1. Supervisor initializes system checks.
2. ASB monitors for failures.
3. EBS activates upon failure, with possible redundant system engagement.

![start operations v2 drawio](https://github.com/user-attachments/assets/f1b3c8f1-4cd4-472b-b6d8-a81869475520)


