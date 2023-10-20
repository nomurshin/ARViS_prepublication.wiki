Here, we describe the step-by-step workflow of ARViS. For further details about each step, refer to the [main scripts page](https://github.com/nomurshin/ARViS_prepublication/wiki/main.m).

1. **Open [`main.m`](https://github.com/nomurshin/ARViS_prepublication/wiki/main.m) script on MATLAB**  
   The execution procedure for each step is described in this script, along with the actual injection operation. Follow the comments to execute each section of the script sequentially on MATLAB.
   
2. **Device initialization**  
   Turn on the Hexapod and establish the connection to your computer by running the Device Initialization section in the [`main.m`](https://github.com/nomurshin/ARViS_prepublication/wiki/main.m) script.

3. **Pipette preparation**  
   Fill the glass pipette with mineral oil and attach it to the injector.

4. **Calibration of cameras (Only for the first-time use)**  
   Execute [`CameraInit.m`](https://github.com/nomurshin/ARViS_prepublication/wiki/Other-Scripts-and-Functions#camerainitm) to measure the internal parameters of the naïve camera.

5. **Tool center point calibration**  
   Execute [`TCPCalibration.m`](https://github.com/nomurshin/ARViS_prepublication/wiki/TCPCalibration.m) to achieve precise rotational movement. This step involves:
   - Estimation of the external parameters of the camera
   - TCP calibration algorithm
   - Compensation for mechanical error of the device

6. **Craniotomy of the mouse**  
   Remove the skull of the mouse while performing the TCP calibration.

7. **Experimental preparation**  
   Move the mouse under the device and load the virus solution.

8. **Scanning the surface of the brain**  
   Execute [`ScanSurface.m`](https://github.com/nomurshin/ARViS_prepublication/wiki/ScanSurface.m) to measure the 3D structure of the brain using a laser distance sensor and capture images of the vessel pattern.

9. **Vessel Segmentation**  
   Execute [SA-UNet](https://github.com/clguo/SA-UNet).

10. **Stitching**  
   Execute [Autostitch](http://matthewalunbrown.com/autostitch/autostitch.html) to obtain a large panorama image of the brain surface.

11. **Integration of the surface data**  
   Execute [`IntegrateSurface.m`](https://github.com/nomurshin/ARViS_prepublication/wiki/IntegrateSurface.m) to gather the 3D structure information and surface vessel pattern.

12. **Injection planning**  
   Define the range of the injection using an interactive GUI. To open the interactive window, return to [`main.m`](https://github.com/nomurshin/ARViS_prepublication/wiki/main.m) and execute the “Injection planning” section. After defining the area, the software will automatically calculate the number, coordinates, and insertion angle of the injection sites.

13. **Automated injection**

14. **Implanting glass cranial window**  
