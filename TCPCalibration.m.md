`TCPCalibration.m` calibrates the Tool Center Point (TCP) in a robotic system, essential for precise rotational control. It detects pipette tip movements from video and aligns them with a specified pivot point.

# Usage
## Section 1: Set up for cameras
```
%% Set up for cameras: Just execute this section.

%%%%%%%% Create the webcam object %%%%%%%%
% Please check if the parameters are correct
% for the camera in your environment.

cam = videoinput('gentl', 2, 'Mono8');
cam2 = videoinput('gentl',3,'Mono8');
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
...
```
-	**Execute this section** to initiate the camera object and commence capturing.
-	Ensure the pipette tip is sharply in focus in both cameras here.
## Section 2: Camera calibration
```
%% Camera calibration
% Estimate the rotation and translation between the two cameras so that 
% we can Estimate camera coordinates {C} from the pixel coordinates of two images.
...
```
-	**Execute this section** to estimate the rotation and translation between the two cameras. This step enables the estimation of 3D positioning derived from the pixel coordinates within the two images.
## Section 3: TCP calibration
```
%% TCP calibration
Device.MOV('x y z u v w',[Opos;0;0;0]);
...
```
-	**Just execute this section**. It computes the pipette tip’s position and compensates for mechanical errors originating from the device.

# User Input

While the script doesn’t require explicit input through function arguments, it interfaces with several hardware components. Below is a guide on how the script interacts with the hardware and any configurations that might be necessary before execution.
-	Camera objects: Ensure the parameters are correctly set to create camera objects. The parameters depend on your environment and cameras.

```
cam = videoinput('gentl', 2, 'Mono8');
cam2 = videoinput('gentl',3,'Mono8');
```
-	Device object: Ensure the device object to communicate with the robotic device is correctly created. It can be created using the commands below:

```
C887 = DeviceInit();
Device = DeviceWrapper(C887);
```

# Output

-	The coordinate of the pivot point that minimizes the pipette tip shift with rotation.
-	3D interpolation object to estimate the mechanical error with angles of rotation.

# Detailed Explanation

## Introduction

Ensuring pinpoint accuracy in robotic systems, especially those deploying pipette-like tools, relies profoundly on accurate calibration of the Tool Center Point (TCP). A precise alignment between the pipette tip and a specific pivot point becomes imperative, forming the core of the TCP calibration challenge. This meticulous alignment becomes particularly crucial when performing interventions that demand precision at the micron level, where the smallest misalignment can result in notable effects.

This documentation seeks to shed light on the theoretical frameworks that govern the TCP calibration problem, unraveling the intricacies and challenges inherent in traditional approaches and their limitations. Subsequently, we introduce the TCPCalibration.m script, presenting it as a solution designed to automate and refine the calibration process, thus mitigating the highlighted challenges.

## Background

### Traditional Approaches to TCP Calibration

Traditionally, TCP calibration relied heavily on manual methods. This approach involved positioning the pipette tip at various angles to align with a designated mark, a process usually validated through visual inspection. While straightforward, this method is labor-intensive and often lacks the desired precision, especially for tasks requiring micron-level accuracy. 

The challenges of manual alignment and the intricacies of visual inspection have underscored the need for more advanced methodologies. This is particularly evident when working with delicate, hand-made tools like the crystal pipette, which demands exceptional precision in alignment and calibration. Recognizing these challenges, researchers like Zhang et al.[1](#Reference) have ventured into developing innovative solutions, such as the binocular vision-based method.

### Binocular Vision-Based Approach for TCP Calibration

Zhang et al.[1](#Reference) introduced a binocular vision-based approach to tackle the TCP calibration challenge. We have implemented their method in the subsequent sections:
- [Inference of 3D Coordinate of the Pipette Tip with the Binocular System](#inference-of-3d-coordinate-of-the-pipette-tip-with-the-binocular-system)
- [Camera Calibration](#camera-calibration)
- [Transformation of the 3D Pipette Tip Coordinate to the Effector Coordinate System](#transformation-of-the-3d-pipette-tip-coordinate-to-the-effector-coordinate-system)

Additionally, given that our system requires significantly higher accuracy compared to their experimental setup, we had to address certain mechanical errors not covered in their research. These are elaborated upon in the [Compensation of Errors in TCP Calibration](#compensation-of-errors-in-tcp-calibration) section.


## Inference of 3D Coordinate of the Pipette Tip with the Binocular System

### Objective
We introduce several coordinate systems:
- The camera coordinate system {C}, where the 3D coordinate of the pipette tip is given by:

$`\mathbf{P}_{{Pipette}}^C = \begin{bmatrix} X & Y & Z & 1 \end{bmatrix}^T\cdots (1)`$

- The pixel coordinate systems {L} and {R} for Camera L and Camera R, respectively. In these systems, the projected coordinates of the pipette tip are:

$`\mathbf{P}_{{Pipette}}^L = \begin{bmatrix} x^L & y^L & 1 \end{bmatrix}^T\cdots (2)`$

and 

$`\mathbf{P}_{{Pipette}}^R = \begin{bmatrix} x^R & y^R & 1 \end{bmatrix}^T.\cdots (3)`$

Our objective is to estimate the camera matrices $`C^L`$ and $`C^R`$ that project the 3D coordinate of the pipette tip into the 2D coordinates of the pipette tip captured by Camera L and Camera R

![アセット 6](https://github.com/nomurshin/ARViS_prepublication/assets/84898097/8c433621-d600-470c-9b91-1a6a3459208b)

### Formulation
The position of the pipette tip in frame {C} is transformed into 2D coordinates viewed from Camera L and Camera R as follows,

$`w^L \mathbf{P}_{{Pipette}}^L = \mathbf{C}^L \cdot \mathbf{P}_{{Pipette}}^C = \begin{bmatrix} a_x^L & 0 & c_x^L \\ 0 & a_y^L & c_y^L \\ 0 & 0 & 1 \end{bmatrix} \cdot \begin{bmatrix} \mathbf{I} | \mathbf{0} \end{bmatrix} \cdot \mathbf{P}_{{Pipette}}^C \cdots (4)`$

$`w^R \mathbf{P}_{{Pipette}}^R = \mathbf{C}^R \cdot \mathbf{P}_{{Pipette}}^C = \begin{bmatrix} a_x^R & 0 & c_x^R \\ 0 & a_y^R & c_y^R \\ 0 & 0 & 1 \end{bmatrix} \cdot \begin{bmatrix} \mathbf{R} | \mathbf{t} \end{bmatrix} \cdot \mathbf{P}_{{Pipette}}^C \cdots (5)`$

where 

$`a_x = m_x f \cdots (6)`$

$`a_y = m_y f \cdots (7)`$

Here, $`a_x`$, $`a_y`$ represent the scales in the x and y directions (pixel/mm), $`f`$ represents the focal length of the camera (mm), and $`(c_x, c_y)`$ represent the optical center in the images (pixel). Those parameters are called intrinsic parameters of the camera. R is a $`(3 \times 3)`$ rotation matrix from the frame {C} to Camera R, and t is a $`(3 \times 1)`$ translation vector from the frame {C} to Camera R. These rotation and translation are called extrinsic parameters of the camera. w is a scaling coefficient.

Note that Camera L doesn’t need translation neither rotation to project to the origin of frame {C} since it is the coordinate of Camera L itself, so extrinsic parameters are expressed as [I|0], where I is an identity matrix.

## Camera Calibration
Camera calibration involves estimating both intrinsic parameters (unique to each camera and generally invariant) and extrinsic parameters (estimated every time the pipette is replaced due to potential changes in position and angles to focus on the pipette tip).

- **Intrinsic Parameters**: These are calculated by correlating grid coordinates, obtained by moving the pipette tip at 0.2 mm intervals using the robot, with the pipette tip positions on the camera images. This is performed using the `estimateCameraParameters` function in Matlab's Computer Vision Toolbox.
The intrinsic parameters of the camera are estimated at the time of first use and reused thereafter, since they are unique to each camera and basically invariant in daily use. Execute `CameraInit.m` script to calibrate the intrinsic parameters.

- **Extrinsic Parameters**: The pipette tip is moved randomly, and two pixel-coordinates of the pipette tip are obtained for the i-th movement: one viewed from Camera L $`\mathbf{P}_{{Pipette}\text{(i)}}^{L}`$ and the other from Camera R $`\mathbf{P}_{{Pipette}\text{(i)}}^{R}`$. Based on these pair of coordinates, the essential matrix E is estimated using the `estimateEssentialMatrix` function, satisfying the constraint:
$`\begin{pmatrix}
\mathbf{P}_{{Pipette}\text{(i)}}^{L}\\
1
\end{pmatrix}^T \cdot \mathbf{E} \cdot 
\begin{pmatrix}
\mathbf{P}_{{Pipette}\text{(i)}}^{R}\\
1
\end{pmatrix} = 0\quad(i = 0,1,2,\dots,n) \cdots (8)`$

Next, the `relativeCameraPose` function calculates the relative rotation and translation from Camera L to Camera R from the essential matrix.


## Transformation of the 3D Pipette Tip Coordinate to the Effector Coordinate System

After determining the 3D coordinates of the pipette tip in the camera system coordinates {C}, the transformation vector from the pipette tip to the effector coordinate (the stage of the hexapod) is calculated. 
Here, we sum up the existing coordinate systems and introduce some additional ones to formulate the calculation.

- {B}: the base or absolute coordinate system of the robot.
- {E}: the coordinate system relative to the stage of the hexapod, centered at the pivot point (the effector of the robot). 
- {C}: the camera coordinate system estimated by the binocular system.
- {L}: the pixel coordinate system captured by the camera L.
- {R}: the pixel coordinate system captured by the camera R.

![アセット 7](https://github.com/nomurshin/ARViS_prepublication/assets/84898097/7147554e-002a-48a2-a5fd-530b8a2475d7)

Importantly, the pivot point (the origin of the effector coordinate) can be set different coordinate, so if the exact coordinate of the pipette tip is revealed, accurate rotation around the tip would be achieved. Therefore, the objective here is like below. 

### Objective

The goal of this section is to estimate $`\mathbf{P}_{Pipette}^E`$, the vector from the origin of coordinate {E} to the pipette tip, which is invariant while the coordinate {E} is fixed to the stage.

### Formulation

By moving the pipette within the camera's frame, we estimate $`\mathbf{P}_{Pipette}^B`$ from the relationship between the motion recorded by the robot for the _i_-th time and the motion estimated from the camera for the _i_-th time.
$`\mathbf{P}_{Pipette}^B`$ is expressed in two different ways. The first one is, 

$`\mathbf{P}_{Pipette}^B = \mathbf{R}_{E(i)}^B \cdot \mathbf{P}_{Pipette}^E + \mathbf{t}_{E(i)}^B \quad(i = 0,1,2,\dots,n) \cdots (9)`$

where $`\mathbf{P}_{Pipette}^B`$ and $`\mathbf{P}_{Pipette}^E`$ are $`3\times1`$ vectors in this section, and $`\mathbf{t}_{E(i)}^B`$ and $`\mathbf{R}_{E(i)}^B`$ are the translation and rotation of the effector in the frame {B} after _i_-th movement.

![アセット 8](https://github.com/nomurshin/ARViS_prepublication/assets/84898097/e4562e3b-71e3-4b1c-8ae0-e082eb55fbc8)
![アセット 9](https://github.com/nomurshin/ARViS_prepublication/assets/84898097/345b3264-d6b4-43d7-ab61-b6853bd97dbd)

 $`\mathbf{P}_{Pipette}^E`$ is the only unknown variable to calculate $`\mathbf{P}_{Pipette}^B`$ in equation (9), so we aimed to calculate $`\mathbf{P}_{Pipette}^E`$ below. The latter expression using the camera system coordinate {C} is,

$`\mathbf{P}_{Pipette}^B = \mathbf{R}_C^B \cdot \mathbf{P}_{Pipette(i)}^C + \mathbf{t}_C^B \quad(i = 0,1,2,\dots,n) \cdots (10)`$

where $`\mathbf{R}_C^B`$ and $`\mathbf{t}_C^B`$ are the rotation and translation of the camera system in the frame {B} respectively, which are unknown here. $`\mathbf{P}_{Pipette(i)}^C`$ is the position of the pipette tip in frame {C} after _i_-th movement. By solving Equations (9) and (10) simultaneously, the following equation is obtained:

$`\mathbf{R}_C^B \cdot \mathbf{P}_\text{Pipette(i)}^C + \mathbf{t}_{C}^B = \mathbf{R}_{Ei}^B \cdot \mathbf{P}_{Pipette}^E + \mathbf{t}_{Ei}^B \quad(i = 0,1,2,\dots,n). \cdots (11)`$

It is impossible to obtain $`\mathbf{P}_{Pipette}^E`$ directly, but by subtracting equation (11) when $`i=0`$ from the equation (11) after _i_-th movement while keeping a fixed rotation of the end effector, equation (12) can be obtained, since $`\mathbf{R}_E^B`$: the rotation of the effector in frame {B}, $`\mathbf{R}_C^B`$, $`\mathbf{t}_C^B`$, and $`\mathbf{P}_{Pipette}^E`$ are constant.

$`\mathbf{R}_C^B \cdot (\mathbf{P}_\text{Pipette(i)}^C - \mathbf{P}_\text{Pipette(0)}^C) = \mathbf{t}_{E(i)}^B - \mathbf{t}_{E(0)}^B \quad(i = 0,1,2,\dots,n) \cdots (12) `$

Here, we can obtain $`\mathbf{R}_C^B`$ using singular value decomposition (SVD).
Next, by subtracting equation (11) when $`i=0`$ from the equation (11) after _i_-th movement with rotation, a following equation is obtained and $`\mathbf{P}_{Pipette}^E`$ can be calculated using SVD.

$`(\mathbf{R}_{E(i)}^B - \mathbf{R}_{E(0)}^B) \cdot \mathbf{P}_{Pipette}^E = \mathbf{R}_C^B \cdot (\mathbf{P}_{Pipette(i)}^C - \mathbf{P}_{Pipette(0)}^C) - (\mathbf{t}_{E(i)}^B - \mathbf{t}_{E(0)}^B) \quad(i = 0,1,2,\dots,n). \cdots (13)`$



## Compensation of Errors in TCP Calibration

Ensuring accuracy in the Tool Center Point (TCP) calibration and associated processes requires meticulous error compensation. In this research, two key approaches were utilized to minimize errors and enhance precision during pipette navigation and positioning.

### Compensation of Error in camera calibration

Ensuring accuracy in positioning requires addressing errors derived from pipette detection on captured images and camera calibration, affecting the estimation of $`\mathbf{R}_C^B`$ in equation (11). The M-estimator Sample Consensus (MSAC) Algorithm was implemented to navigate through these errors, following a five-step process:

- Step 1 **Random Sampling**: Nine samples were chosen from all measured samples (200), considering the stability of the estimation, as at least three pairs of translation vectors are necessary to determine $`\mathbf{R}_C^B`$.
- Step 2 **Estimation**: $`\hat{\mathbf{R}}_C^B`$ is estimated using the samples obtained from the previous step.
- Step 3 **Translation Vector Calculation**: The translation vector $`\hat{\mathbf{t}}_E^B`$ of the effector is estimated using $`\hat{\mathbf{R}}_C^B`$ and $`\mathbf{P}_{Pipette}^C`$.
- Step 4 **Cost Function Evaluation**: The cost function 

$`C=\sum_{i}{\rho(e_i^2)} \cdots (14)`$

where 

$`e^2=((\hat{\mathbf{t}}_{E(i)}^B-\hat{\mathbf{t}}_{E(0)}^B)-(\mathbf{t}_{E(i)}^B-\mathbf{t}_{E(0)}^B))^2 \cdots (15)`$

and $`\rho`$ is defined as:

$`\rho(e^2) = 
\begin{cases} 
e^2 & \text{if } e^2 < T^2 \\
T^2 & \text{if } e^2 \geq T^2 
\end{cases} \cdots (16)`$

with a threshold ($`T=0.015`$) is evaluated.
  
- Step 5 **Iteration and Adoption**: Steps (i) to (iv) are repeated, adopting($`\hat{\mathbf{R}_C^B}`$) that minimizes the cost function (14).

### Compensation of Error with Rotation

Addressing the deformation of the device due to its weight is pivotal, especially when we are using commercially available robots. The dislocation, invariant within the possible range of the position while injecting, led to the expression of the stage translation as:

$`\mathbf{t}_{E(i)}^B = \mathbf{t}_{E(i)}^B + \Delta \mathbf{t}(\mathbf{R}_{E(i)}^B), \cdots (17)`$

where 

$`\Delta\mathbf{t}(\mathbf{I})=\begin{pmatrix}0 & 0 & 0\end{pmatrix}^T \cdots (18)`$

Considering these effects, equation (13) becomes unsolvable due to the additional unknown terms, $`\Delta\mathbf{t}(\mathbf{R}_{E(i)}^B)`$ and $`\Delta\mathbf{t}(\mathbf{R}_{E(0)}^B)`$. Multiple estimations were conducted using 10 different effector positions to understand the likely distribution of $`\hat{\mathbf{P}}_{Pipette}^B`$, which we found to vary within a cube with each side measuring about 0.8 mm. 

A detailed, iterative grid searching and measurement procedure was employed to precisely align the pipette tip with the pivot point and minimize the shift during rotation, which involved creating a grid of points within a cube, moving the effector, rotating the stage, measuring pipette dislocation, calculating squared error, and iteratively narrowing down the search grid. This procedure was conducted over four cycles, narrowing down the possible volume to a cube measuring 0.16 mm on each side.

Further efforts to reduce error included measuring $`\Delta\mathbf{t}(\mathbf{R}_E^B)=\left(t_x,t_y,t_z\right)^T`$ using a grid-based approach for both the V and W-axes and calculating regression models to estimate $`\Delta \mathbf{t}(\mathbf{R}_{E(i)}^B)`$ from V and W angles, which minimized the maximum error of the pipette tip due to the rotation to less than 30μm.

### Reference
[1] Zhang, L., Li, C., Fan, Y., Zhang, X. & Zhao, J. Physician-Friendly Tool Center Point Calibration Method for Robot-Assisted Puncture Surgery. _Sensors_ **21**, 366 (2021).