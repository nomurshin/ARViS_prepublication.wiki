The `main.m` script provides a systematic procedure to facilitate automated injections using a robotic device. The script encompasses several vital steps: initializing the device, managing data I/O, planning the injection procedure (including site selection, placement, and order determination), and controlling the injector. Safety, optimization, and manual intervention (if needed) are incorporated within the steps to ensure precise and reliable injections.

# Usage

The execution procedure for each step is described in this script. Just follow these comments to execute each section of the script sequentially in MATLAB. If you're uncertain about executing sections in MATLAB, please refer to the [official documentation](https://jp.mathworks.com/help/matlab/matlab_prog/create-and-run-sections.html?lang=en).

## Section 1: Device Initialization and Data I/O Process
```
%% Device Initialization and Data I/O Process
C887 = DeviceInit();
Device = DeviceWrapper(C887);
...
```
- Just execute this section to connect to and initialize the robotic device.
- Subsequently, necessary parameters and data are imported, and directories for saving results are established.
> [!NOTE]
> **Please be sure to turn on the device before executing this section**. When the connection to the device is not established for some reason, it raises the error message: `Connection to the device is not established.`

## Section 2: Execution of Other Scripts
- Follow the comments in the script and run other scripts sequentially (e.g., [`TCPCalibration.m`](https://github.com/nomurshin/ARViS_prepublication/wiki/TCPCalibration.m), [`ScanSurface.m`](https://github.com/nomurshin/ARViS_prepublication/wiki/ScanSurface.m), and [`IntegrateSurface.m`](https://github.com/nomurshin/ARViS_prepublication/wiki/IntegrateSurface.m)).
> [!IMPORTANT]
> All the scripts above should be executed in the same workspace as `main.m`.

## Section 3: Injection Planning
This section is separated into three parts:

**A. Define the arrangement parameters and adjust the injection site area.**
```
%% Injection Planning Part A
% In this step, the system automatically selects injection sites where the risk of bleeding is minimized.
% The normal surface vectors are computed to insert the needle vertically to the surface.
% This orientation preserves the main vessels, as they are oriented perpendicular to the surface.

%%%%%%%%% Parameters for injection planning %%%%%%%%%%%%%%

targetlen = 0.4; % Distance between injection sites(mm)
distlimit = 0.065; % Safe margin from the vessels(mm)

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
...
```
   - In the initial section, you will define two parameters: the distance between injection sites and the safety margin from the vessels. 
   - After that, execute this section to launch an interactive figure, allowing you to adjust the region for multiple injections by dragging and dropping the boundary vertices.

**B. Arrange the injection sites.**
```
%% Injection Planning Part B
% Calculate the distance between vessels and non-vessels.
result = CulcVesselDistMat(mask_p,boundary,F2S);
...
```
   - Just execute this section to arrange optimal placement of injection sites.
   - After calculation, it launches an interactive figure to validate and manually modify the arrangement.

**C. Calculate the insertion angles and ordering.**
```
%% Injection Planning Part C
% Renumbering injection sites,and save estimated surface & injection sites.
...
```
   - Just execute this section to determine the order and angle of the injections.

## Section 4: Injector Control
```
%% Injection !!Change NANOJECT to INJECT mode!! 
% Execution step
% In this step, the parameters for the needle insertion are adjusted.
% The parameters include the speed and depth of insertion, which are defined through Nanoject III.
% The time required to change the position and angle of the injection is only about 20 seconds.

%%%%%Parameters for injection%%%%%%%
injdepth = 0.3;
vol = 30;
rate = 5;
delay = 5;
repeat = 1;
startId = 1;
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
...
```
- Before executing, ensure you've done the following:
  - Checked and set the parameters for injection
  - Switched Nanoject to the **INJECT** mode.
- Execute the section to start automated injection.
> [!NOTE]
> A cancel button is displayed, allowing for the interruption of movement as needed.

# User Input

## Injection Planning
- Distance between injection sites
- (Optional) Safety margins from vessels
- (Optional) Coordinates for the injection area.
  
## Injector Control
- Volume, rate, and depth of the injection.

# Detailed Explanation

## 1: Device Initialization
- [`DeviceInit`](https://github.com/nomurshin/ARViS_prepublication/wiki/Other-Scripts-and-Functions#deviceinitm): Establishes a connection between MATLAB and the robot (default is Hexapod, but customizable). Then, it initializes the device movement.
- [`DeviceWrapper`](https://github.com/nomurshin/ARViS_prepublication/wiki/Other-Scripts-and-Functions#devicewrapperm): Generates an instance of the device to enable control and interaction via various methods.
> [!NOTE]
> When you want to use another device than the Hexapod, please edit ‘DeviceInit.m’ and ‘DeviceWrapper.m’.

## 2. Data I/O Process
- Manages data importation and establishes directories for saving results.
- It generates several directories including:
  - `images/{Date of execution}/u_net` for saving the input images of SA-UNet.
  - `images/{Date of execution}/masks` for saving the output result of SA-UNet.

## 3. Injection Planning
- Manual Setting: You need to define two parameters: the distance between injection sites and the safety margin from the vessels. After that, define injection areas by manipulating vertexes of the boundary on a MATLAB figure.
- Placement of Injection Sites: Utilizing [`OptimLocate.m`](https://github.com/nomurshin/ARViS_prepublication/wiki/Other-Scripts-and-Functions#omtimlocatem), optimally place injection sites while respecting safety margins from blood vessels.
- Arrangement Verification: Using an interactive figure, ensure the arrangement of injection sites is accurate and adjust manually if necessary.
- Determining Injection Order: Determine the sequence of sub-optimal injections, prioritizing central sites and incrementally including peripheral sites.
- Angle Calculation: Calculate vectors perpendicular to the surface at injection sites.

## 4. Injector Control
To enhance your understanding of our protocol, we've provided a detailed step-by-step guide to the injection process.

1. Wait at 3 mm above the brain surface just below the Bregma (we refer to it as the Bregma point). The current coordinate system is called the BREGMA system, where the origin is at the Bregma point and the direction of the axes is the same as the base frame. 
2. Move to 0.2 mm above the pipette insertion point (speed: 20 mm/s) 
3. Optional: Determine if the pipette tip is at a blood vessel 

* A) If half of the 8x8 pixels around the pipette tip are determined to be blood vessel, initiate evasion action. 

* B) Conduct a similar determination in three directions (excluding the negative Y-axis direction overlapping with the pipette image) and move to 1 mm above that point. 

* C) Move to 0.2 mm above the pipette insertion point and repeat the loop from A) until the insertion becomes possible. 

* D) If it is determined that insertion is possible, exit the loop and proceed. 

* E) After three repetitions, stop and request manual movement from the User. 

4. Change speed of the pipette movement to 5 mm/s, its angles perpendicular to the surface, and move to the surface of the brain. After that, set a new coordinate system INJ. This aligns the perpendicular line to the brain surface with the X-axis of the device, and X-axis movement commands correspond directly to depth specifications. 
5. Injection

* A) Mouse: From 0.3 mm above the insertion point, temporarily insert to a depth of 0.6-0.8 mm at a speed of 6 mm/s to puncture the dura mater. Then, move to the target position at a speed of 0.1 mm/s and remain stationary for a time specified in the parameters (15-30 s; for backflow prevention). Perform the injection.

* B) Marmoset: Move to the target position at a speed of 0.1 mm/s. Remain stationary for a time specified in the parameters (5-10 s), then perform the injection. 

6. Move to 0.2 mm above the insertion point (speed: 0.1 mm/s) 
7. Move to 1 mm above the insertion point (speed: 20 mm/s) 
8. Change the coordinate system from INJ to BREGMA.
9. Move to 4 mm above the insertion point and reset the angle to the initial position. 
10. Repeat steps 2 - 10 until all injections are completed or the process is canceled by the user.
