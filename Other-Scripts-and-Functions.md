# OptimLocate.m
**Function Signature**
```
function target_new = OptimLocate(results, boundary, targetlen, distlimit, F2S)
```
**Description**

`OptimLocate` is a MATLAB function crafted to identify optimal injection site positions within a predefined boundary while maintaining a specified distance between the sites. Influenced by Lloyd's algorithm (Lloyd, 1982), it employs geometric and clustering approaches to ascertain the optimal locations of the injection sites, ensuring they adhere to specified conditions, such as a user-defined distance from other sites and vessels.

**Parameters**
- results: A structure, obtained from ‘CulcVesselDistMat.m’, that contains various results and parameters related to distances and non-vessel surfaces.
- boundary: A N x 2 matrix defining the boundary within which the injection sites are to be placed.
- targetlen: A user-defined distance (in mm) meant to be maintained between the injection sites.
- distlimit: Specifies a threshold distance (in mm). Pixels with a vessel distance less than distlimit are excluded from being potential injection sites to ensure a "safety margin" from vessels.
- F2S: Function object to convert the coordinates on the stitched image to those on 3D surface point clouds.

**Detailed Workflow of Algorithm**

1. Area Calculation:
   - The area A of the injection range is calculated, focusing on Y, Z coordinates and using the `convhull` function.
```
Boundary = [[0.4,2.9];[2.5,3.5];[2.5,-0.6];[1.3,-2.3];[0.3,-2.4];[1.5,4.0]]; % Sample data (units: mm)
[~,A] = convhull(Boundary)
> A = 11.66
```
2. Area per Injection Site:
   - The area per injection site B is calculated according to a user-defined distance x (in mm). A hexagonal arrangement is employed to achieve a planar closest-packing configuration, which ensures that the injection sites are uniformly distributed across the area while maintaining the specified distance between them. The hexagonal (or honeycomb) pattern is widely recognized as the most efficient packing arrangement in two-dimensional space, providing the highest density and uniformity of points, which is crucial for achieving optimal and uniform injection site placement.

$`B=\frac{\sqrt3\times x^2}{2}\ \cdots\ (17)`$
```
x = 0.4; % Sample data (units: mm)
B = sqrt(3)*x^2/2;
> B = 0.1386
```
3. Initial Number of Injection Sites $`\left(N_0\right)`$:
   - $N_0$ is determined by $N_e$, which is the value of the total area A divided by the area per site B rounded to the nearest integer, to which is added a value of 10.
```
Ne = round(A/B);
> Ne = 84
N0 = Ne+10;
> N0 = 94
```

4. Iterative Refinement:
   - Loop until conditions are satisfied:
     - Relaxation Phase: Pixels in the region with at least a safety margin distance away from vessels are gathered into N clusters using a kmeans++ algorithm. Then, the nearest coordinates from each centroid of the cluster will be the injection sites.
     - Reduction Phase: Determine the responsible region for each injection site $S_i$ by considering the pixels closest to it. The boundary of the responsible region is called the Voronoi boundary. The areas of each Voronoi region are calculated, and then the mean value of them is obtained. If the mean is less than the expected value B, reduce the smallest two and add one new injection site, then return to the Relaxation Phase.

5. Final Placement:
   - The loop results in the final positioning of the injection sites.

**Additional Notes**
- The `results` parameter is obtained from [`CulcVesselDistMat.m`](#culcvesseldistmatm), which might involve computations related to vessel distances and non-vessel surfaces, and it is vital to understand its structure and contents for effective utilization in [`OptimLocate`](#optimlocatem).
- To calculate the area of the Voronoi regions for each injection site, we used the `VoronoiLimit` function (Jakob Sievers, 2022) obtained from MATLAB Central File Exchange.

**Example Usage**
```
target_new = OptimLocate(results, boundary, targetlen, distlimit, F2S);
```

**References**

[1] Jakob Sievers (2022). VoronoiLimit(varargin) 
[https://www.mathworks.com/matlabcentral/fileexchange/34428-voronoilimit-varargin](https://www.mathworks.com/matlabcentral/fileexchange/34428-voronoilimit-varargin), 
MATLAB Central File Exchange. Retrieved April 5, 2022.

[2] Lloyd, Stuart P. (1982), "Least squares quantization in PCM", IEEE Transactions on Information Theory, 28 (2): 129–137, doi:[10.1109/TIT.1982.1056489](https://doi.org/10.1109%2FTIT.1982.1056489)

# DeviceInit.m
**Function Signature**

```
function C887 = DeviceInit(connection, comPort, baudRate, ip, port)
```

**Description**

`DeviceInit.m` is a MATLAB function designed to initialize and establish a connection to a robotic device, utilizing the PI MATLAB Driver GCS2. This script ensures the availability and proper path setup of the driver, connects to the C887 controller via user-defined or default connection settings, and performs initial configurations and referencing of the device's stage. 

**Detailed Workflow**

1. **Parameter Handling**:
   - Accepts user inputs for connection type and settings and assigns default values if parameters are not provided.
   - Ensures a valid connection type is specified (RS232 or TCPIP) and sets related Boolean flags.

2. **Loading the PI_MATLAB_Driver_GCS2**:
   - Checks the system type and verifies whether the PI MATLAB Driver GCS2 is available.
   - Adds the path of the driver to the MATLAB path or prompts the user to install it if not found.

3. **Connecting to the C887**:
   - Establishes a connection to the C887 controller using either RS232 or TCPIP based on the user input or default settings.
   - Verifies the successful establishment of the connection.

4. **Configuration and Referencing**:
   - References the stage and waits until the referencing process completes before proceeding.

**Parameters**

- connection: (Optional) A string specifying the type of connection ('RS232' or 'TCPIP'). Default: 'TCPIP'.
- comPort: (Optional) An integer defining the COM port for RS232 connection. Default: 1.
- baudRate: (Optional) An integer setting the baud rate for RS232 connection. Default: 115200.
- ip: (Optional) A string specifying the IP address for TCPIP connection. Default: '192.168.0.100'.
- port: (Optional) An integer specifying the port for TCPIP connection. Default: 50000.

**Return**

- `C887`: An object representing the connected C887 controller, which can be utilized for subsequent operations involving the robotic device.

**Usage**

```
C887 = DeviceInit(connection, comPort, baudRate, ip, port);
```


**Additional Notes**

- Ensure the PI MATLAB Driver GCS2 is installed and correctly pathed in the script.
- Modifications to this script and "DeviceWrapper.m" may be necessary for different robotic devices or specific use-cases.
- Ensure that connection parameters, especially IP addresses and ports, are verified and correct for your setup when not using default settings.

**Example Usage**

```
% Initialize device and establish a TCPIP connection with default settings
C887 = DeviceInit();

% Initialize device and establish an RS232 connection with specific settings
C887 = DeviceInit('RS232', 2, 9600);
```

# DeviceWrapper.m

```
device = DeviceWrapper(deviceInstance);
```

`DeviceWrapper.m` is a MATLAB class designed to simplify the interaction with and control of a robotic device, encapsulating the details of the robot device and providing a streamlined interface for users. This abstraction facilitates easy switching between different devices, minimizing code adjustments. The class encapsulates an instance of the robot device (defined in "DeviceInit.m") and exposes various methods for common tasks like moving the device, setting/querying positions, setting limits, and awaiting motion completion.

**Properties**
- `device`: An instance of the robotic device to be wrapped and controlled using this class.

**Methods**

- **Constructor**
  - `DeviceWrapper(deviceInstance)`: Initializes a new instance of `DeviceWrapper` using the provided `deviceInstance`.
  
- **Movement Methods**
  - `MOV(axes, values)`: Set an absolute target position for the given axis/axes.
  - `MVR(axes, values)`: Move the given axis/axes relative to the last commanded target position.
  - `SST(axes, values)`: Set the distance ("step size") for motions of the given axis/axes triggered by a manual control unit.
  
- **Limit Methods**
  - `PLM(axes, values)`: Limit the high end of the axis/axes travel range in closed-loop operation ("soft limit").
  - `NLM(axes, values)`: Limit the low end of the axis/axes travel range in closed-loop operation ("soft limit").

- **Query Methods**
  - `qPOS(axes)`: Retrieve the current position of the specified axis/axes.
  - `qSPI(PPCoordinate)`: Retrieve the pivot point coordinates.
  - `qVMO(AxisID, position)`: Check whether the motion platform of the hexapod can approach a specified position.
  - `qDRR(number1, number2, value)`: Retrieve the last recorded data.
  - `qSST(axis)`: Retrieve the distance ("step size") for motions of the given axis triggered by a manual control unit.

- **Data Recorder Methods**
  - `DRC(number, axes, value)`: Determine the data source to be used and the type of data to be recorded for the data recorder table given.

- **Coordinate System Methods**
  - `KEN(name)`: Activate the specified coordinate system.
  - `KSF(name)`: Define a KSF type operating coordinate system at the current position of the hexapod's motion platform.

- **Velocity and Delay Methods**
  - `VLS(value)`: Set the velocity for the motion platform of the hexapod.
  - `RTR(value)`: Set the record table rate for data recording operations.
  - `DEL(delay)`: Delay for a specified duration in milliseconds.
  - `DIO(number1, number2)`: Switch the specified digital output line(s) to the specified state(s).

- **Pivot Point Methods**
  - `SPI(PPCoordinate, position)`: Move the pivot point out of the origin of the coordinate system.

- **Wait Method**
  - `WAIT()`: Pause execution until the device has finished moving and is on target, returning the final position of all axes.

**Usage**
```
device = DeviceWrapper(deviceInstance);
device.MOV('x y', [2,3]);
position = device.WAIT();
```

**Additional Notes**
- The purpose of `DeviceWrapper` is to allow users to interface with robotic devices in a simplified and consistent manner without needing to manage the specific details and commands of the device directly.
- To use different robotic devices or adapt to specific use-cases, modifications may be necessary.
- Ensure that the methods and their parameters align with the capabilities and requirements of the robotic device being used.
- Always utilize `WAIT()` or equivalent synchronization after move commands (`MOV`, `MVR`, etc.) to ensure that subsequent operations are performed after motion completion.

# CameraInit.m

This script, `CameraInit.m`, facilitates the calibration of cameras by utilizing a robot to methodically move a pipette in a predefined grid pattern while capturing images. This calibration is crucial for accurately mapping the absolute coordinate system to the camera frame, ensuring precise mapping between real-world robot coordinates and image coordinates. The script initializes the robotic device, manages two cameras, captures images while adjusting the robot's position to focus on the pipette tip, and performs camera calibration by correlating robot movements with captured image points.

**Usage**

1. **Device and Camera Setup:**
```
%% Device and Camera setup
% Execute this section to establish the connection to the device,
% create camera objects, and start capturing video to focus on the pipette
% tip manually.
C887 = DeviceInit();
Device = DeviceWrapper(C887);
...
```
Just execute this section to initialize the robotic device and set up the cameras.
> [!IMPORTANT]
> Before running the script, make sure the robotic device is correctly configured and initialized.	

2. **Camera Calibration:**
```
%% Move needle as grid pattern for camera calibration
% Change "cam" variable to "cam2" if you want to calibrate the other
% camera.
cam_for_calb = cam;
...
```
Just execute this section to maneuver the pipette in a grid pattern and perform the camera calibration.

**User Input**

- **Manual Adjustment:**
  - Manually adjust and observe the camera views during initial positioning to ensure the pipette tip is visible and well-focused in the captured images.
  - Ensure that the robotic device moves within safe and permissible limits during calibration to avoid hardware damage or inaccurate calibrations.

**Output**

- **Camera Parameters:**
  - Estimated camera parameters, which include the mapping between image points and world points, intrinsic camera parameters, and lens distortion parameters, are saved in a MATLAB `.mat` file.
  - Visualization of the reprojection errors and extrinsic parameters of the camera for validation and analysis.

**Detailed Explanation**

1. **Device and Camera Setup:**
	The robotic device is initialized and set to a predefined position using `DeviceInit()` and `DeviceWrapper`. Simultaneously, two cameras are initialized and set to capture images continuously. 
	You need to manually observe and adjust the camera views to ensure the pipette tip is visible and focused in the captured images.


2. **Grid Pattern Movement for Calibration:**
	The pipette, controlled by the robot, moves in a predefined grid pattern. Images captured during this movement are used to identify pipette tip positions in the image coordinates.

3. **Camera Parameter Estimation:**
	A correspondence between the real-world points (robot coordinates) and image points (captured pipette tip positions) is established. Intrinsic parameters of the camera are saved as mat file.
	Intrinsic Parameters: These are calculated by correlating grid coordinates, obtained by moving the pipette tip at 0.2 mm intervals using the robot, with the pipette tip positions recorded in the camera images. This is performed using the “estimateCameraParameters” function in Matlab's Computer Vision Toolbox.
	The internal parameters of the camera are estimated at the time of first use and reused thereafter, since they are unique to each camera and are basically invariant in daily use. 


# CulcVesselDistMat.m

The `CulcVesselDistMat` function is designed to compute the distance matrices and relevant positional data regarding the proximity of non-vascular areas to the nearest vascular structures within specified regions of a binary mask. Leveraging image processing, computational geometry, and coordinate transformation functionalities, it effectively handles the spatial analysis of vascular and non-vascular regions in the context of an injection area, facilitating strategic planning for injection procedures.

**Usage**

```
results = CulcVesselDistMat(mask_p, boundary, F2S)
```

**Parameters**

- `mask_p`: Binary image mask representing the presence (1) or absence (0) of vascular structures in the image.
- `boundary`: A N x 2 matrix defining the boundary within which the injection sites are to be placed.
- `F2S`: Function object to convert the coordinates on the stitched image to those on 3D surface point clouds.

**Output**

- `results`: A structure array containing the following fields:
    - `distw_l`: Distance matrix representing the proximity of non-vascular pixels to the nearest vascular structure for the left region.
    - `distw_r`: Distance matrix representing the proximity of non-vascular pixels to the nearest vascular structure for the right region.
    - `NonVesselOnSurf_l`: Coordinates of non-vascular pixels in the left region, transformed to surface coordinates.
    - `NonVesselOnSurf_r`: Coordinates of non-vascular pixels in the right region, transformed to surface coordinates.

**Detailed Explanation**

1. **Boundary and Region Segregation:**
   - The boundary coordinates segregate the regions of interest into left (`boundary_l`) and right (`boundary_r`) and are utilized in convex hull computations (`k_l`, `k_r`) to define polygonal regions.

2. **Vascular and Non-Vascular Point Identification:**
   - Identify coordinates of vascular (`VesselOnFig`) and non-vascular (`NonVesselOnFig`) points on the image using the provided binary mask (`mask_p`). These points are further subdivided into left and right regions using polygonal boundary constraints.

3. **Coordinate Transformations:**
   - Vascular and non-vascular points are transformed from figure coordinates to surface coordinates using the defined `F2S` function, resulting in `VesselOnSurf_l`, `VesselOnSurf_r`, `NonVesselOnSurf_l`, and `NonVesselOnSurf_r`.

4. **Nearest Neighbor Distance Computation:**
   - Employ GPU-accelerated nearest-neighbor search (`dsearchn`) to compute the distance (`distw_l`, `distw_r`) from each non-vascular point to the nearest vascular point in the left and right regions, respectively.

**Additional Notes**

- The function employs GPU computation (`gpuArray`, `dsearchn`, `gather`) for efficient nearest-neighbor distance calculations. Ensure suitable GPU resources are available and configured in MATLAB. Please refer to the [official documentation](https://jp.mathworks.com/help/parallel-computing/run-matlab-functions-on-a-gpu.html?lang=en) for further information.
