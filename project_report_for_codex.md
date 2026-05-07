# Wheel-Legged Hybrid Metamorphic Obstacle-Crossing Robot

> Extracted from the uploaded PDF for use in a GitHub repository / Codex environment.

> Suggested repo path: `docs/project_report_for_codex.md`.

> Keep the original PDF in the repo too if images/layout are important.


---

## Page 1

Wheel-Legged Hybrid Metamorphic Obstacle-Crossing Robot Design, Integration, and Testing of a Low-Cost Wheel-Legged Platform Introduction to Intelligent Engineering - Final Project Report Team: Passion Members: Clay, Ken, Nick, Kevin1, Roman, Tim Supervisors: Zhong Yong; Glenn Joseph Violett Completion date: May 2026 Project duration:
9 weeks (March 11, 2026 - May 13, 2026)


---

## Page 2

Abstract
This project was developed for the course Introduction to Intelligent Engineering. It addresses the engineering trade-off between mobility, obstacle-crossing capability, structural cost, and debugging time in a compact mobile robot. The final prototype is a wheel-legged hybrid metamorphic robot that combines four 2-degree-of-freedom (2-DOF) linkage legs with four 60 mm mecanum wheels. On flat ground, the robot uses the mecanum wheels for forward and backward motion, lateral translation, and in-place rotation. During obstacle crossing, it uses the leg mechanism to squat, support, lift, climb a step in reverse, re-orient itself on the platform, and recover to a stable standing posture. The main design principle is to use mecanum wheels to compensate for the limited lateral workspace of a low-cost 2-DOF leg, while using the legs to overcome the inability of a purely wheeled chassis to climb a 50 mm step. The robot was designed around three required tasks: omnidirectional ground motion, lowering its body to pass under a height limit, and climbing a 50 mm step. The system was divided into four major subsystems: mechanical transformation, power and actuation, sensor perception, and control logic. Mechanically, the final version uses an interlocked fiberglass-board chassis, ABS load-bearing legs, TPU foot pads, and centrally mounted mecanum wheels; a CNC aluminum leg design was also completed as a backup upgrade but was not adopted because the optimized ABS version was barely sufficient for the course tests and the CNC option would have increased the cost. Electrically, an ESP32-based controller coordinates a commercial ESP32 expansion board, TB6612 motor drivers, a PCF8574 I/O expander, a TCA9548A I2C multiplexer, two VL53L1X distance sensors, an MPU6050 IMU, bus servos, and grouped high-current power modules. In software, the robot integrates Wi-Fi web control, mecanum-wheel kinematics, diagonal trot gait generation, manual teaching-and-replay, squat/rise sequences, IMU-based yaw confirmation, and a semi-closed-loop obstacle-crossing state machine. The development process also exposed many practical engineering problems: poor layer quality in large PLA+ prints, an overly soft TPE 83A foot pad, an overly hard TPU 95A foot pad, hidden pin limitations on the ESP32 expansion board, boot-sensitive GPIO behavior, missing common ground between high-power and low-power circuits, I2C address conflicts, inconsistent bus-servo zero positions, mecanum-wheel slip near the step edge, and instability around 180-degree yaw correction. These problems were solved through material changes, structural reinforcement, grouped power supply, multimeter-based debugging, I2C multiplexing, servo calibration, single-leg teaching, mirrored gait generation, and an IMU success threshold for critical rotations. The final prototype successfully completed the required tasks in testing. It reached a maximum obstacle height of 60 mm, a maximum omnidirectional speed of about 1.0 m/s, a squat height of about 140 mm, and an operating time of about 1.5 hours. Including failed prints, trial processing, and repeated redesign costs, the total project investment was approximately 2100 RMB. Overall, the project demonstrates a feasible low-cost wheel-legged hybrid robot platform and documents the full engineering path from an ideal concept to a working prototype. Abstract Highlights Core tasks Omnidirectional motion, height-limited squatting, reverse step climbing, post-climb recovery Mechanical route 2-DOF legs, 60 mm mecanum wheels, interlocked fiberglass chassis Electronics ESP32, commercial expansion board, TCA9548A, dual VL53L1X, MPU6050, grouped power Debugging method Module-level validation, manual teaching, gait mirroring, IMU success thresholds Measured results
60 mm obstacle, 1.0 m/s motion,
140 mm squat height, about 1.5
h runtime Total investment About 2100 RMB including failed prints, redesign losses, and trial fabrication Keywords: wheel-legged robot; mecanum wheel; 2-DOF leg mechanism; ESP32; teaching replay; automatic obstacle crossing
1 / 18


---

## Page 3

Contents
Abstract
1 1 Introduction 3 1.1 Research background................................................. 3 1.2 Project background and task definition....................................... 3 1.3 Requirement decomposition and design logic................................... 4 2 Mechanical Design 4 2.1 Overall architecture.................................................. 4 2.2 2-DOF leg mechanism................................................. 4 2.3 3D-printing material and foot-pad iteration.................................... 6 2.4 Version iteration from V1 to V12........................................... 6 2.5 Mechanical challenge: wheel-leg switching without interference....................... 6 3 Electronic and Control System 7 3.1 Hardware architecture................................................. 7 3.2 ESP32 interface planning and redesign....................................... 7 3.3 Bus-servo solution and grouped power supply.................................. 8 3.4 Sensor system...................................................... 9 3.5 Wi-Fi and web control................................................. 10 4 Control Algorithm and Software Architecture 10 4.1 Overall software architecture............................................. 10 4.2 Diagonal trot gait algorithm.............................................. 10 4.3 Squat and rise sequence................................................ 10 4.4 Mecanum-wheel kinematics............................................. 11 4.5 Servo teaching-and-replay system.......................................... 11 4.6 Automatic obstacle-crossing workflow....................................... 11 5 Experimental Process and Testing 11 5.1 Development timeline................................................. 11 5.2 Key troubleshooting cases............................................... 12 5.3 Debugging method and engineering experience................................. 13 6 Results and Discussion 14 6.1 Performance results.................................................. 14 6.2 Cost analysis....................................................... 14 6.3 Discussion........................................................ 14 7 Conclusion and Future Work 15 7.1 Project summary.................................................... 15 7.2 Highlights and innovations.............................................. 16 7.3 Future work....................................................... 16
References
16
Team Contribution and Acknowledgements
17
Appendix A: Complete Bill of Materials
17
Appendix B: Core Code File List
18
2 / 18


---

## Page 4

Wheel-Legged Hybrid Metamorphic Robot Final Project Report
Chapter 1 Introduction
1.1 Research background
Mobile robots are increasingly required to operate in complex terrain. Traditional wheeled robots are fast and efficient on flat surfaces, but their ability to pass over steps, rubble, and uneven obstacles is limited. Legged robots are more adaptable to irregular terrain, but their speed and energy efficiency are often lower than those of wheeled systems. Wheel-legged hybrid robots attempt to combine both advantages; however, advanced international platforms, such as wheeled quadrupeds with three or more degrees of freedom per leg, are usually expensive, mechanically complex, and difficult to tune within an undergraduate project cycle. This project explores a lower-cost and more easily debugged solution. Each leg uses a 2-DOF linkage mechanism, and four 60 mm mecanum wheels provide omnidirectional motion. Under a budget of roughly 2000 RMB and a development period of about nine weeks, the project verifies whether a simplified wheel-legged hybrid robot can still complete continuous ground motion, height-limited squatting, and step-climbing tasks. (a) Wheeled omnidirectional mode (b) Legged obstacle-crossing mode
Figure 1
Two core motion modes of the robot
1.2 Project background and task definition
The project is a practical final assignment for Introduction to Intelligent Engineering. Its purpose is to help first-year students experience a complete robotics engineering workflow: requirement analysis, conceptual design, 3D modeling, hardware selection, circuit planning, part manufacturing, system assembly, software development, and field testing. Potential application scenarios include terrain exploration, logistics handling, and post-disaster inspection. The test field can be understood as a continuous task chain consisting of a flat mobility area, a heightlimited gate, and a step-climbing area. Therefore, the robot must not only complete isolated actions, but also maintain a recoverable posture between actions. Main constraints included a 9-week schedule, a first-year student team, an approximate 2000 RMB budget, interference-free switching between wheel and leg modes, and only 2 DOF per leg. Task decomposition
• Omnidirectional motion: use mecanum wheels for forward/backward motion, lateral translation, and in-place rotation.
• Height-limited passage: squat below 150 mm and then return to a walking posture.
• Step climbing: approach, align, turn, back into the edge, support, lift, and recover orientation on
a 50 mm step.
3 / 18


---

## Page 5

Wheel-Legged Hybrid Metamorphic Robot Final Project Report
Figure 2
Competition and test-field layout
1.3 Requirement decomposition and design logic
This project is not a single mobile-base design, but a wheel-legged system-integration task. The robot must move flexibly on flat ground, lower its body before a height limit, recover after passing the gate, and complete a sequence of alignment, support, lifting, climbing, and re-orientation when facing a 50 mm step. The team decomposed the robot into four subsystems: mechanical transformation, motor drive, sensor perception, and control decision-making. The mechanical subsystem switches between wheeled and legged configurations; the drive subsystem executes omnidirectional motion; the sensor subsystem measures distance and attitude; and the control subsystem combines sensor states, action sequences, and actuator commands into a complete workflow. The overall strategy is to rely on mecanum wheels during flat-ground motion for speed and maneuverability, then switch to leg support and lifting during obstacle crossing. The mecanum wheels are also used for lateral alignment and in-place turning before the step. After climbing, the IMU yaw angle is used to verify that the robot has recovered its forward-facing direction before it moves further on the platform.
Chapter 2 Mechanical Design
2.1 Overall architecture
The robot consists of two major motion subsystems: a wheeled drive system and a legged walking system. The chassis uses 3 mm fiberglass boards joined by interlocking plates and standoff nuts. Five panels - front, rear, side, bottom, and top panels - form a rigid body. The complete robot weighs about 3.25 kg including the battery. Four 60 mm mecanum wheels are driven independently by four DC gear motors. The legged system contains four 2-DOF serial-link legs, each driven by one hip servo and one knee servo. The design layout separates the leg drives, wheel modules, batteries, and control boards into different regions of the chassis. The mecanum wheels are placed near the center to preserve symmetry during omnidirectional motion. The leg servos are placed at the four corners to enlarge the swing workspace, while the battery and controller are kept close to the center to reduce yaw inertia and limit center-ofmass shift during climbing. Figure 3 corresponds to the final implemented version without CNC leg parts.
2.2 2-DOF leg mechanism
Each leg is a serial two-link mechanism. The hip servo is mounted on the front or rear chassis plate and drives the upper leg through a servo horn. The knee servo is mounted near the distal end of the upper leg and drives the lower leg and foot pad. This structure has three advantages: only two actuators are needed per leg, a single right-front leg trajectory can be mirrored to generate other legs, and the material cost of one leg remains relatively low.
Figure 4 shows the serial relationship among the hip servo, upper leg, knee servo, lower leg, and foot
pad. The upper white linkage and black horn form the hip drive chain. The ribbed upper-leg print bears most of the bending load, while the lower leg and foot pad provide ground contact, support, and impact damping. Since all four legs share a modular design, once one leg was verified, the other three could be
4 / 18


---

## Page 6

Wheel-Legged Hybrid Metamorphic Robot Final Project Report
Figure 3
SolidWorks design of the final non-CNC implementation
Figure 4
Front view of the 2-DOF linkage leg and joint details
5 / 18


---

## Page 7

Wheel-Legged Hybrid Metamorphic Robot Final Project Report assembled quickly through mirrored geometry.
Table 1
Key dimensions of the leg mechanism Parameter Value Unit Upper-leg length 85 mm Lower-leg length including foot 85 mm Hip-to-knee center distance 28 mm Leg outward tilt angle 10 degree Shaft-hole diameter 3.4 mm
2.3 3D-printing material and foot-pad iteration
Most non-metallic load-bearing parts were manufactured by 3D printing. Material choice strongly affected strength, toughness, assembly accuracy, and landing impact. Early prototypes used PLA+ for large structural parts. Although PLA+ is easy to print and dimensionally stable, it created two problems in this project: large integrated prints required long build time and suffered from inconsistent inter-layer bonding, and the material was stiff but brittle under repeated impact and bending. The orange part shown in Figure 5(a) is one of the early PLA+ versions. After multiple consultations and comparisons, the main structural parts were changed to ABS, which provided better toughness while maintaining sufficient stiffness. The foot pad also went through several iterations. The first soft-material attempt used TPE 83A, aiming for strong compliance and damping. In practice, it was too soft and caused severe stringing during printing, so it was abandoned. The team then tried TPU 95A with four wall layers and 30% honeycomb infill. This version printed more reliably and was more wear resistant, but it became too hard; the damping effect was weak and impact load was transferred back into the leg, even contributing to local tearing of the upper-leg section. This showed that the foot pad could not be optimized by simply choosing the softest or hardest material. The final version kept TPU-based foot pads while tuning shape and internal compliance. A CNC aluminum version of the upper and lower legs was also modeled and could be sent for machining if needed. However, considering cost and course requirements, the CNC version was not implemented. It would have added roughly 100 RMB to the total cost, and the optimized ABS leg was barely strong enough for the required tests. Therefore, the final robot kept the ABS printed legs and reserved the CNC model as a backup upgrade for higher-impact testing. (a) Early large PLA+ printed part (b) Final ABS leg and foot structure
Figure 5
Iteration of structural material and foot-pad design
2.4 Version iteration from V1 to V12
The mechanical design went through twelve versions within nine weeks. The key milestones are summarized in Table 2. The table connects each structural change with the problem it solved, making the design process easier to review.
2.5 Mechanical challenge: wheel-leg switching without interference
The central mechanical challenge was to switch between wheeled and legged modes within a compact chassis while avoiding collision among moving parts. The initial design placed the wheels and legs on the same side of the body. Larger 75 mm wheels collided with the folded legs. The final solution combined
6 / 18


---

## Page 8

Wheel-Legged Hybrid Metamorphic Robot Final Project Report Stage Version range Main design update Engineering purpose Concept verification V1-V2 Verified the serial 2-DOF leg, body size, interlocked chassis plates, centered IMU mount, and internal wiring space. Established a feasible body-leg layout before expensive manufacturing. Wheel-leg integration V3-V5 Added 60 mm mecanum wheels, moved the legs to front/rear plates, mirrored servo mounts, opened battery access, and added first sensor/foot-pad mounts. Reduced wheel-leg interference and improved access for batteries and sensors. Joint reliability V6-V7 Improved shaft fits, bearings, retaining rings, wiring guides, front/rear plates, side plates, and lightening holes. Reduced joint friction, protected servo wires, and improved assembly reliability. Workspace recovery V8 Restored the leg length from 65 mm to 85 mm. Solved insufficient swing height during step climbing. Strength reinforcement V9-V10 Corrected standoff holes, reduced unnecessary top-plate openings, added ribs, enlarged pin holes to 3.4 mm, and shortened the horn distance to 28 mm. Improved bending strength, hole clearance, and motion safety. Power and foot iteration V11 Added buck-converter holders and semi-open TPU95A foot pads. Improved heat dissipation, grouped power placement, and foot deformation behavior. Backup upgrade V12 Completed a CNC aluminum backup model for the upper and lower legs. Reserved a higher-strength option without increasing the final prototype cost.
Table 2
Key mechanical iteration record spatial separation, size optimization, and software limits: legs were installed on the front and rear plates at the four corners, while the mecanum wheels were concentrated near the center; wheel diameter was reduced to 60 mm; the horn connection distance was shortened to 28 mm; and hip-joint motion was limited in software. No major structural interference occurred during the final test period.
Chapter 3 Electronic and Control System
3.1 Hardware architecture
The hardware system is centered on an ESP32 controller and divided into sensor, computing, drive, and power layers. The ESP32 sends commands to the bus-servo controller through UART2 at 115200 baud. It reads two VL53L1X sensors and one MPU6050 IMU through I2C and a TCA9548A multiplexer. Four LEDC channels generate PWM signals for the TB6612FNG motor drivers, while a PCF8574T I/O expander controls motor direction pins. The ESP32 also runs a Wi-Fi access point and WebSocket server for browser-based control.
Figure 6
Simplified control-system block diagram
3.2 ESP32 interface planning and redesign
The early design used a commercial ESP32 open-source expansion board to reduce wiring time. During integration, however, the team found that the board did not provide as many stable general-purpose I/O
7 / 18


---

## Page 9

Wheel-Legged Hybrid Metamorphic Robot Final Project Report
Table 3
Core hardware list Category Component/model Function Controller ESP32-S + commercial expansion board Main program, Wi-Fi, interface transition, and system control Controller expansion ESP32-S commercial expansion board Mounting, interface routing, and power access; later found to have pin-level restrictions Driver TB6612FNG ×2 Four-channel DC motor driving I/O expansion PCF8574T (0x20) Motor-direction signal expansion Actuation
8 bus servos + 4 TT gear motors + 60
mm mecanum wheels Leg motion and omnidirectional movement Sensors VL53L1X ×2 + MPU6050 Distance measurement, attitude sensing, and critical-action confirmation I2C multiplexer TCA9548A Address management for multiple I2C sensors Power 3S 4000 mAh LiPo + 18650 pack + XT30 distribution board Grouped power for servos, motors, and ESP32 with common ground Distribution XT30/XT60 distribution board Multi-branch high-current distribution and common-ground connection (a) Near-complete assembly before cable routing (b) TCA9548A wiring and sensor debugging
Figure 7
Electronics assembly and debugging details pins as expected. GPIO16 and GPIO17 were affected by the board’s Bluetooth-related interface design and could not be used reliably as ordinary GPIO pins. GPIO2 and GPIO12 are boot-sensitive ESP32 pins;
if external circuits pull them to inappropriate levels during power-up or uploading, the program may
fail to download or the board may remain in an abnormal boot state. These problems were not obvious from the product description and were gradually located using a multimeter. The team first tried to solve the I/O shortage by adding a GPIO expander. On paper, this provided enough pins, but the two laser sensors required bidirectional I2C communication and XSHUT-based address assignment. Together with other stable-I/O requirements, the GPIO-expander route became impractical. The system was then redesigned so that the two laser sensors and the MPU6050 were connected through a TCA9548A I2C multiplexer. This reduced the main controller’s I/O requirement and provided a more reliable way to access multiple I2C devices. (a) Early commercial ESP32 expansion board (b) Early I/O expander candidate
Figure 8
Key boards encountered during interface planning
3.3 Bus-servo solution and grouped power supply
The servo system was one of the most difficult parts of integration. The team first considered using eight ordinary PWM servos, but their response delay was too large for consistent multi-leg motion. The design therefore switched to bus servos. Bus servos improved consistency, but they introduced new engineering challenges. Since two servos on each leg had to be stacked, the power, ground, and signal
8 / 18


---

## Page 10

Wheel-Legged Hybrid Metamorphic Robot Final Project Report wires needed to pass through printed joint parts. This made wiring and disassembly complex. During servo ID assignment, only one unknown servo, or one known-ID servo plus the target servo, could be connected at a time, so repeated disassembly was unavoidable. Power supply was another major challenge. The initial idea was to use a 12.7 V battery and step it down to the 7 V operating voltage required by the servos. This proved unrealistic: each servo can draw about 3 A under stall, so eight servos can theoretically require 24 A before even counting motors, sensors, and the controller. A centralized high-current 7 V buck module would be too large and thermally risky for the chassis. The final system used grouped power: the two servos on each leg were powered by one local buck module, so each module only needed to handle roughly 6 A peak. Four buck modules were distributed near the legs, while the battery fed a high-current distribution board that provided multiple XT30/XT60 outputs and a common-ground point for the low-power circuit. (a) Motor driver module (b) Power distribution board (c) Single-leg servo buck module
Figure 9
Key power and driver modules in the high-current circuit
3.4 Sensor system
Two VL53L1X laser distance sensors (ST FlightSense, 40-4000 mm range) were installed at the front and rear of the robot for distance measurement and step positioning. Since both sensors have the default I2C address 0x29, direct connection would cause an address conflict. Therefore, a TCA9548A eight-channel I2C multiplexer was added: the two VL53L1X modules were connected to channels 0 and 1, and the MPU6050 was connected to channel 2. The ESP32 accesses them by time-division channel switching. The MPU6050 is mounted near the center of the body and provides pitch, roll, and yaw information during critical turning and obstacle-crossing stages.
Figure 10 shows the final I2C sensor modules. The actual TCA9548A wiring and harness debugging
are already shown in Figure 7(b), so they are not repeated here. (a) VL53L1X module (b) MPU6050 module
Figure 10
Key I2C sensor modules
Code Fragment 1
Core initialization logic for sensors and servos
1 void initSensors() {
2 Wire.begin(I2C_SDA, I2C_SCL); 3 tca.begin(); 4 tca.selectChannel(0); vl53_0.begin(); vl53_0.startRanging(); 5 tca.selectChannel(1); vl53_1.begin(); vl53_1.startRanging(); 6 tca.selectChannel(2); mpu.begin(); 7 mpu.setAccelerometerRange(MPU6050_RANGE_8_G); 8 mpu.setGyroRange(MPU6050_RANGE_500_DEG);
9 }
9 / 18


---

## Page 11

Wheel-Legged Hybrid Metamorphic Robot Final Project Report
3.5 Wi-Fi and web control
The ESP32 runs as a Wi-Fi access point. After a phone or computer connects to it, the user can control the robot through a WebSocket-based web interface. The command set includes leg actions (start, stop, squat, rise, stand), mecanum-wheel motion (F, B, L, R, TL, TR, S), and speed adjustment (speed, rotspeed). Individual wheel-test buttons were also used to determine the physical positive direction of each motor, after which sign macros such as LF_SIGN and RF_SIGN were adjusted.
Code Fragment 2
Core WebSocket command dispatch logic
1 if
(msg == "start") startWalking();
2 else if (msg == "stop")
stopWalking();
3 else if (msg == "squat") squat();
4 else if (msg == "stand") allStand();
5 else if (msg == "F")
mecanumMove(0,
globalSpeed, 0);
6 else if (msg == "B")
mecanumMove(0, -globalSpeed, 0);
7 else if (msg == "L")
mecanumMove(-globalSpeed, 0, 0);
8 else if (msg == "R")
mecanumMove( globalSpeed, 0, 0);
9 else if (msg == "TL") mecanumMove(0, 0,
rotSpeed);
10 else if (msg == "TR") mecanumMove(0, 0, -rotSpeed);
11 else if (msg == "S")
stopAll();
Chapter 4 Control Algorithm and Software Architecture
4.1 Overall software architecture
All embedded programs were developed in the Arduino IDE. The software follows a sensor reading - state decision - actuator output pipeline. The final version integrates system initialization, sensor reading, WebSocket communication, state decisions, gait generation, mecanum kinematics, and servo/motor execution. Initialization Sensor reading State decision WebSocket control Gait generation Mecanum kinematics Servo/motor output
Figure 11
Data flow of the software modules
4.2 Diagonal trot gait algorithm
Classical quadruped gaits include walking, trotting, and bounding. Considering the limited kinematics of the 2-DOF legs, the final robot uses a diagonal trot. The four legs are divided into two groups: group A (LF + RR) and group B (RF + LR). The two legs in each group swing together, and the two groups alternate with a 180-degree phase difference. Each group moves through several taught posture points from lifting to landing, forming one full step cycle. The team did not start with the diagonal trot. Since the robot weighs nearly 3 kg, the early concern was that swinging two legs simultaneously would overload the remaining two support legs, causing body sag, foot slip, or structural stress. Therefore, an initially conservative scheme was tested: one leg steps forward first, and then all four legs pull the body forward together. Although this appeared more stable because only one leg was airborne at a time, real testing showed several problems: walking was extremely slow, motion continuity was poor, the body vibrated periodically, and the foot pads experienced severe dragging friction. After repeated trials, the team returned to the more mainstream diagonal trot and achieved a better balance among speed, stability, and foot-pad wear. The gait data were generated through a teaching-and-mirroring method. The operator first manually adjusted the right-front leg to complete one feasible step and recorded key hip/knee angles. Using the standing posture as the reference, the other three legs were generated through mirror transformations. The gait is then executed by a finite-state machine, and the step period is adjusted by stepTimeMs.
4.3 Squat and rise sequence
The squatting action contains seven posture points. It gradually moves the robot from standing to a fully lowered body posture. In implementation, the rear legs are first retracted so that the rear half lowers, and then the front legs are retracted so that all four legs reach the lowest posture. The rise sequence is the reverse process: the front legs extend first, then the rear legs. The posture data were acquired by
10 / 18


---

## Page 12

Wheel-Legged Hybrid Metamorphic Robot Final Project Report serial teaching: manually move, record, replay, verify, and save.
4.4 Mecanum-wheel kinematics
The omnidirectional capability of the mecanum wheel comes from free rollers arranged at approximately 45 degrees around the wheel rim. By decomposing the desired velocity vector, the four wheel speeds can be written as vLF = vy + vx -ωz, vRF = vy -vx + ωz, vLR = vy -vx -ωz, vRR = vy + vx + ωz. (1) Here LF_SIGN, RF_SIGN, LR_SIGN, and RR_SIGN are used to correct motor wiring and gearbox output direction differences.
Code Fragment 3
Core implementation of mecanum-wheel kinematics
1 void mecanumMove(int vx, int vy, int wz) {
2 int lf = LF_SIGN * (vy + vx - wz); 3 int rf = RF_SIGN * (vy - vx + wz); 4 int lr = LR_SIGN * (vy - vx - wz); 5 int rr = RR_SIGN * (vy + vx + wz); 6 int m = max(abs(lf), max(abs(rf), max(abs(lr), abs(rr)))); 7
if (m > 255) { float k = 255.0 / m; lf*=k; rf*=k; lr*=k; rr*=k; }
8 motorLeftFront (lf >=0 ? FORWARD: BACKWARD, abs(lf)); 9
motorRightFront(rf >=0 ? FORWARD : BACKWARD, abs(rf));
10 motorLeftRear (lr >=0 ? FORWARD: BACKWARD, abs(lr)); 11 motorRightRear (rr >=0 ? FORWARD: BACKWARD, abs(rr));
12 }
4.5 Servo teaching-and-replay system
To reduce the difficulty of gait-data acquisition, the project implemented a serial teaching-and-replay system. The free command releases servo torque so that the operator can manually move a leg to a desired pose. The lock command locks the pose, and rec records the hip and knee values. Several posture points can be recorded repeatedly, verified through play, and saved to EEPROM through save. After power cycling, load restores the saved data. The team also tried to let AI propose gait adjustments, similar to an automatic learning or automatic tuning system. This approach quickly reached a fundamental limitation: the robot did not have footforce sensors, joint-torque feedback, or a stable closed-loop evaluation metric. AI could not directly know whether a step was more stable, more efficient, or closer to the target. It could only rely on the operator’s visual description. Because this feedback loop was not closed, the automatic-tuning route was slow and error-prone. The team therefore abandoned this idealized approach and adopted the more reliable manual-teaching method.
4.6 Automatic obstacle-crossing workflow
The final demonstration version connects nine actions through a state machine: omnidirectional wheeled motion →step distance detection →lateral and yaw alignment →180-degree turn → reverse docking to the step →reverse step climbing →180-degree head-forward turn on the platform →slow forward movement of about 5 cm →standing recovery. This is a semi-closedloop system based on a preset motion sequence and sensor-state confirmation, not a full autonomous navigation system. The final 180-degree turn is a hard success gate: only when the IMU confirms the relative turn is successful can the robot move forward and stand. Reverse climbing was selected instead of direct front-side climbing because the front leg workspace was limited. When climbing from the front, the leg could barely reach the upper surface of the step, the load was concentrated, and three-leg support was unstable. Turning around and using the rear legs for docking and lifting reduced structural risk and improved success rate.
Chapter 5 Experimental Process and Testing
5.1 Development timeline
The project lasted from March 11 to May 13, 2026. The process included concept generation, mechanical modeling, part manufacturing, assembly, electronic integration, software iteration, pre-testing, formal testing, and report preparation. It was not a linear process, but a repeated cycle of modeling, printing, assembly, debugging, and redesign. Mechanical, electronic, and control work often proceeded in parallel, and many problems only appeared during integration.
11 / 18


---

## Page 13

Wheel-Legged Hybrid Metamorphic Robot Final Project Report
Table 4
State machine of the automatic obstacle-crossing workflow State Action Main actuators Decision condition Purpose S1 Flat-ground omnidirectional motion Four mecanum wheels Manual or preset direction Reach the step area S2 Step distance detection VL53L1X Distance enters threshold Start alignment S3 Lateral and yaw alignment Wheels + IMU Distance difference and yaw error decrease Reduce step-climbing skew S4 180-degree turn Wheels + IMU Yaw near target Point the rear toward the step S5 Reverse docking Wheels Time + experimental calibration Position the rear leg root S6 Reverse climbing Eight servos Preset sequence completed Support and shift center of mass S7 Platform 180-degree turn Wheels + IMU IMU confirms relative 180 degrees Point the head forward again S8 Slow forward motion Wheels Short low-speed motion Move fully onto platform S9 Standing recovery Eight servos Sequence completed Return to normal standing posture
Figure 12
Posture debugging near the step edge before climbing
Figure 12 shows a typical step-edge alignment scene before
formal testing. Before the automatic obstacle-crossing sequence begins, the distance, yaw angle, and relative position of the rear leg root must be repeatedly calibrated. This relationship directly affects reverse docking, rear-leg support, lifting, and post-climb yaw recovery. Pre-testing from May 1 to May 5 was mainly used to record failure modes and correct the workflow, while the formal second-stage test around May
13 verified whether the three core tasks could be completed
continuously.
Table 5
Key project milestones Date Stage Key output Mar. 11-13 Concept Confirmed wheel-legged route and abandoned track-based design Mar. 18-23 Scheme finalization Confirmed 8 servos, 4 mecanum wheels, and 2-DOF leg structure Mar. 28-Apr. 1 SolidWorks modeling Completed V1-V5 3D models and interference analysis Apr. 2-5 Part manufacturing 3D printing, fiberglass-board processing, and bearing purchase Apr. 7-10 Assembly Chassis assembly, leg assembly, and circuit soldering Apr. 11-13 Electronics integration ESP32-servo-sensor integration and common-ground debugging Apr. 14-20 Software iteration Gait tuning, Wi-Fi interface, and squat calibration Apr. 21-30 Integrated optimization Module-level tests for walking, gate passing, and step climbing May 1-5 Pre-test Pre-tested flat motion, height gate, and step workflow; recorded problems May 6-12 Report writing Backup CNC evaluation, image organization, first report draft, and layout May 13 Formal second-stage test Full workflow test and final acceptance
5.2 Key troubleshooting cases
3D-printing material and foot-pad parameter selection: Early PLA+ structural parts showed weak inter-layer bonding and brittle fracture under impact. Foot-pad materials also went through TPE 83A
12 / 18


---

## Page 14

Wheel-Legged Hybrid Metamorphic Robot Final Project Report and TPU 95A trials. TPE 83A was too soft and caused severe stringing, while TPU 95A with four wall layers and 30% honeycomb infill became too hard, provided little damping, and transferred impact to the leg. The team ultimately used ABS for the main load-bearing structure and continued to tune TPU foot-pad geometry. Servo power-on zero inconsistency and gait calibration: Each bus servo had a slightly different PWM/angle position after power-on reset, which made synchronized four-leg motion difficult. To establish a common reference, the team first folded all legs into the mecanum-wheel posture and carefully aligned the four feet. Later, a single-leg motion was taught and the other legs were generated through mirror and same-side functions. However, small zero-offset errors, assembly gaps, and 3D-printing tolerance accumulated during continuous motion. Some legs still landed at slightly different positions or moved out of rhythm, so the problematic leg had to be manually taught again. This process was timeconsuming but necessary for reliable wheel-legged motion. (a) Local tearing of an upper-leg part (b) Damage from a hard foot pad (c) Cracked thigh connection part
Figure 13
Structural failures during material trials Servo resets caused by missing common ground: The servos frequently reset after power-on, and the ESP32 occasionally failed to download through USB. The causes included accidental use of boot-sensitive GPIO and the lack of a shared ground between the 7.4 V servo supply and the ESP32 3.3 V circuit. The solution was to connect all grounds at the PCB distribution board, avoid boot-sensitive pins, and move external devices to safer GPIO pins. Hidden limitations of the ESP32 expansion board: A time-consuming electrical issue came from the hidden limitations of the commercial ESP32 expansion board. GPIO16/17 were affected by the board’s Bluetooth-related circuitry and were not stable as normal GPIO pins. GPIO2 and GPIO12 affected the boot state when pulled to inappropriate levels. This was a board-level integration issue rather than a program bug. Bus-servo wiring and power pressure: Bus servos improved response consistency, but the stackedleg structure forced wires to pass through the joint parts, increasing assembly complexity. More importantly, the stall current was much higher than initially expected. A centralized high-current 7 V power supply was too bulky and thermally risky. Grouped supply, with one buck module per leg, made the design more manageable. I2C address conflict: Both VL53L1X sensors have the default address 0x29. Direct connection caused one sensor to return abnormal or zero readings. The final solution was to connect the two VL53L1X sensors to different TCA9548A channels and access them by channel switching. 180-degree yaw recovery after step climbing: The robot needs two 180-degree turns in the automatic workflow: before climbing, it turns from head-facing-step to tail-facing-step; after climbing, it turns back to head-forward. In testing, it sometimes stopped near 150 degrees or spun around the +180/-180 boundary. The causes were wheel slip near the platform edge, yaw drift from gyroscope integration, and angle wrapping. The final program uses relative IMU yaw change and a hard success threshold: if the robot does not stably reach the required relative angle, it stops and does not execute forward movement or standing recovery.
5.3 Debugging method and engineering experience
The project used a three-level debugging strategy: single-module validation, combined subsystem integration, and full-workflow testing. Individual wheels, servos, I2C devices, laser readings, and IMU outputs were verified first. Only then were the wheel, leg, sensor, and power systems integrated. For wheeled motion, the team used web-based single-wheel tests to determine each motor’s positive direction before setting sign macros. For leg motion, the teaching-and-replay method recorded key pos-
13 / 18


---

## Page 15

Wheel-Legged Hybrid Metamorphic Robot Final Project Report ture points, and small modifications to joint angles and timing were made until the robot could squat, stand, support, and climb reliably. For the automatic workflow, safety was prioritized over continuity. Critical stages such as 180-degree turning, reverse docking, and post-climb movement all include stop conditions or sensor confirmation.
Chapter 6 Results and Discussion
6.1 Performance results
Table 6
Performance targets and measured results Metric Target Measured result Status Maximum obstacle height >=50 mm
60 mm
Exceeded Maximum omnidirectional speed >=0.8 m/s
1.0 m/s
Exceeded Runtime per full charge >=1 h
1.5 h
Exceeded Squatting height <=150 mm about 140 mm Achieved Robot mass <=3.5 kg
3.25 kg
including battery Achieved Installed material cost <=2000 RMB about 1415 RMB Achieved Total investment including trials <=2000 RMB about 2100 RMB Slightly over Gait cycle <=2 s about 1.6 s Achieved The robot passed all three core tasks in field testing. On flat ground, it performed forward/backward motion, lateral translation, and in-place rotation. The squat command completed the seven-stage bodylowering sequence in about 3.5 seconds and reduced total height to about 140 mm. In the automatic workflow, the robot used a multi-stage leg sequence to climb the 50 mm step.
Figure 14 summarizes three representative verification scenes. The straight-line test was used to
compare mecanum-wheel motion with encoder and MPU6050 feedback so that the robot could travel a longer path with less yaw drift. The weighing test confirmed the final mass of 3.25 kg including the battery. The ruler measurement verified that the near-height under the wiring and top structures was about 14 cm when the robot was equipped with mecanum wheels, which allowed it to satisfy the heightlimited passage requirement. (a) Straight-line mecanum calibration (b) Mass measurement: 3.25 kg (c) Height check: about 14 cm
Figure 14
Representative physical verification and calibration tests
6.2 Cost analysis
The installed material cost was about 1415 RMB, which was within the nominal course budget. Including failed prints, redesign losses, and trial fabrication, the total investment reached about 2100 RMB, slightly above the 2000 RMB target. The extra cost mainly came from the iterative nature of prototyping. If the CNC aluminum leg upgrade is adopted in the future, another roughly 100 RMB would be added.
6.3 Discussion
The 2-DOF leg plus mecanum-wheel design completed the course tasks under limited cost and schedule, but several engineering limitations remain. First, the 2-DOF leg reduces mechanical complexity and control difficulty, but it limits the workspace
14 / 18


---

## Page 16

Wheel-Legged Hybrid Metamorphic Robot Final Project Report
Table 7
Bill of material cost summary Item Cost (RMB)
8 bus servos
480
4 DC gear motors
120
4 60 mm mecanum wheels
200 ESP32-S development board 35 TB6612FNG + PCF8574T + TCA9548A 60
2 VL53L1X + MPU6050
80 3S 4000 mAh LiPo battery 150 XL4016 modules ×2 + fiberglass boards ×3 140 3D-printing filaments (PLA + TPU + ABS) 150 Bearings, screws, copper standoffs, and accessories 200 CNC aluminum leg upgrade (backup, not used) about +100 Installed material subtotal about 1415 Trial processing and failed-print losses about 685 Total investment about 2100 of the foot. Unlike a 3-DOF quadruped leg, it cannot independently adjust lateral foot placement. Therefore, low-speed climbing is sensitive to center-of-mass location and support timing. Second, mecanum wheels improve flat-ground maneuverability, but they are easily affected by friction, slip, and load redistribution near the step edge. A fixed PWM command does not always produce a stable angular velocity, so IMU confirmation and output boosting are required for reliable yaw recovery. Third, material choice has a strong effect on reliability. PLA is suitable for quick dimensional verification, but it is prone to fatigue and brittle failure in load-bearing parts. Although the team completed a CNC aluminum leg model, it was not used because the optimized ABS version was barely sufficient for the course task and the CNC route would increase cost. For future projects, 3D printing can be used for early iteration, while metal, carbon-fiber plate, or high-strength nylon can be reserved for final loadbearing parts. The step-climbing strategy was also an important engineering trade-off. The team initially considered climbing from the front, but the front-leg workspace was too limited, the leg barely reached the upper step surface, and three-leg support was not stable for the heavy robot. The final reverse-climbing strategy, supported by mecanum alignment, was more complex but safer and more reliable. Finally, system integration was harder than any individual mechanical or electrical issue. Servo reset could come from missing common ground or voltage drop; yaw failure could come from wheel slip or IMU logic; and gait asymmetry could come from servo zero offset or mechanical tolerance. Future projects should establish standard logs for power voltage, sensor data, videos, and parameter versions as early as possible.
Chapter 7 Conclusion and Future Work
7.1 Project summary
Within about nine weeks, the team completed a full development cycle for a wheel-legged hybrid metamorphic obstacle-crossing robot. Starting from the course tasks, the team decomposed the robot into mechanical structure, electronics, sensors, and control algorithms, and iterated from concept design to physical testing. Mechanically, the robot uses an interlocked fiberglass chassis, four 2-DOF linkage legs, and four
60 mm mecanum wheels. Electrically, the ESP32 coordinates Wi-Fi communication, motor PWM outputs, I2C sensor reading, and bus-servo commands. Software-wise, the system implements web control,
mecanum kinematics, diagonal trot gait, squat/rise sequences, attitude confirmation, and automatic obstacle crossing. The measured results show that the robot met the course requirements and exceeded several design targets. Mechanical strength problems, grounding issues, I2C conflicts, motor-direction confusion, and unstable 180-degree turning were all gradually solved through material changes, wiring optimization, module isolation, single-wheel calibration, and IMU-based state confirmation. The project validates the feasibility of a low-cost wheel-legged hybrid robot in an undergraduate engineering course.
15 / 18


---

## Page 17

Wheel-Legged Hybrid Metamorphic Robot Final Project Report
7.2 Highlights and innovations
1. Simplified 2-DOF leg: only two actuators per leg, reducing cost and mechanical complexity while
retaining usable gait generation through mirroring.
2. Interlocked fiberglass chassis: no welding or adhesive is required, making disassembly and redesign easier.
3. Wheel-legged engineering compromise: mecanum wheels compensate for limited leg lateral motion, reverse climbing reduces structural risk, and teaching replay reduces gait-modeling difficulty.
4. Integrated Wi-Fi browser control: WebSocket control runs directly on the ESP32, allowing phones
and computers to control the robot without installing an app.
5. IMU success gate: the final platform 180-degree turn must be confirmed by the IMU before forward
motion and standing recovery are allowed.
7.3 Future work
Future improvements can proceed in four directions. First, if the budget allows, critical load-bearing legs can be upgraded to CNC aluminum or carbon-fiber plates for higher impact reliability. Second, the gait could be optimized in physics simulation environments such as MuJoCo or Isaac Gym using reinforcement learning. Third, adding a hip-roll degree of freedom to each leg would improve lateral stability. Fourth, low-cost vision, such as ESP32-CAM or OpenMV, could be added for higher-level autonomous navigation.
References
[1] Bellicoso C. D., Bjelonic M., Wellhausen L., et al. Advances in real-world applications for legged
robots[J]. Journal of Field Robotics, 2018, 35(8): 1311-1326.
[2] Bjelonic M., Bellicoso C. D., de Viragh Y., et al. Keep Rollin’ - Whole-Body Motion Control and Planning for Wheeled Quadrupedal Robots[J]. IEEE Robotics and Automation Letters, 2019, 4(2): 2116-
2123.
[3] Espressif Systems. ESP32-S Series Datasheet[Z]. 2024.
[4] STMicroelectronics. VL53L1X Proximity and Ranging Sensor Datasheet[Z]. 2018.
[5] InvenSense. MPU-6000 and MPU-6050 Product Specification[Z]. 2013.
[6] Texas Instruments. TCA9548A Low Voltage 8-Channel I2C Switch Datasheet[Z]. 2018.
[7] Huazhu Vision. Zhongling Bus Servo User Manual[Z]. 2026.
[8] Lynch K. M., Park F. C. Modern Robotics: Mechanics, Planning, and Control[M]. Cambridge University
Press, 2017.
[9] Siegwart R., Nourbakhsh I. R., Scaramuzza D. Introduction to Autonomous Mobile Robots[M]. 2nd
ed. MIT Press, 2011.
[10] 3D-Printed-Robot-Dog (ARES). Open-source quadruped robot[EB/OL]. GitHub, accessed 2026-05.
16 / 18


---

## Page 18

Wheel-Legged Hybrid Metamorphic Robot Final Project Report
Team Contribution and Acknowledgements
Table 8
Team contribution summary Role category
Member(s)
Main responsibilities and contributions Project planning and chassis lead Clay Led the mechanical chassis-frame modeling, project planning, schedule management, and overall presentation coordination. Also participated in chassis assembly, experiment recording, report writing, and poster production. Core technical implementation Ken Led the foot and printed-leg structure design, main electrical-component selection and purchase, circuit-system planning, control-algorithm design, mechanical main-body assembly, and most of the on-site testing and parameter tuning. Also organized technical figures and assisted with poster and presentation-slide design. Supporting work Nick, Kevin1, Roman, Tim Assisted with code-reference search, sensor-data organization, battery-management discussion, component information collection, progress communication, report discussion, poster/PPT preparation, and general test support. The team sincerely thanks Professor Zhong Yong and Glenn Joseph Violett, as well as all instructors of the School of Future Technology, South China University of Technology, for their guidance. We also thank the college laboratory for providing 3D-printing equipment and test space, Zhu Zikai for experience sharing on CNC processing, JLCPCB for CNC-solution references, and the open-source ARES (3D-Printed-Robot- Dog) project for mechanical design inspiration.
Appendix A: Complete Bill of Materials
Table 9
Detailed bill of materials No. Item Specification/model Quantity 1 ESP32-S development board ESP32-S, 38-pin 1 2 Bus servo ZL-25T, 7.4 V 8 3 DC gear motor TT motor, 6 V, 200 rpm 4 4 Mecanum wheel
60 mm, D-shaft hole
4 5 TB6612FNG driver module Dual channel, 1.2 A/channel 2 6 PCF8574T I/O expander I2C, 0x20 1 7 TCA9548A I2C multiplexer
8 channels
1 8 VL53L1X laser distance sensor ST, 0x29 2 9 MPU6050 IMU 6-axis, 3.3 V 1 10 LiPo battery 3S 4000 mAh 30C 1 11
18650 battery pack
3.7 V cells
1 pack
12 XL4016 buck module
5 V/3.3 V output
2 13 Fiberglass board
3 mm, 250 x 500 mm
3 14 Hexagonal standoff nut
8 x 8 x 40/25 mm
12 each
15 Thrust ball bearing
3 mm inner diameter
16 16 Retaining collar
3 mm inner diameter
16 17 Cylindrical pin
3.4 mm stainless steel
8 18 Printing filament PLA/ABS/TPU, 1.75 mm
3.5 kg
total
17 / 18


---

## Page 19

Wheel-Legged Hybrid Metamorphic Robot Final Project Report
Appendix B: Core Code File List
Table 10
Core code files (selected) File name Function All_test.ino Integrated control: quadruped gait, mecanum kinematics, and Wi-Fi web control All_test2.ino Integrated control v2 with non-blocking reconstruction wheel_wireless_success.ino Wireless mecanum-wheel control test squat_stand_success.ino Squat and stand action test step_simulation_save.ino Servo teaching replay and EEPROM storage walk2.0.ino Diagonal trot gait v2.0 zidongquanxiangzhanshi.ino Automatic omnidirectional demonstration with sensor feedback imu_distance_test.ino IMU and laser-distance fusion test bar_test.ino-bar_test3.ino Bar and balance tests step_simulation.ino Basic stepping simulation DuiCe_simulation.ino Opposite-side gait simulation right_simulation.ino Right-side gait simulation Code organization note The complete source code is available from the team. The files listed above are preserved because they document the main development path: early wireless wheel-control tests, squat/stand validation, servo teaching replay, diagonal trot iteration, sensor-fusion tests, and the final integrated automatic demonstration. Keeping these intermediate files made it easier to compare versions, isolate regressions, and return to a known working state after a failed experiment.
18 / 18
