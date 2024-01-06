The `ScanSurface.m` script is devised to scan the three-dimensional surface of the skull-removed brain using a laser distance sensor, and it ensures accurate data acquisition for injection planning. The brain surface is scanned, and images are captured with adjusted camera height for optimal focus. Vascular patterns are segmented using a convolutional neural network (SA-UNet), and comprehensive registration and measurement processes are executed to facilitate accurate and safe injections.

# Usage

## Section 1: Register Laser and Pipette Tip Coordinates
```
%% Registration Step 1. Register Laser and Pipette Tip Coordinates 
Device.KEN('zero');
...
```
- Manually move the pipette tip to the center of the hole of the reference rod.
- Execute this section to register the pipette tip coordinates and laser examined point.
> [!IMPORTANT]
> Before moving on to the next section, retract the pipette tip using the linear actuator to not disturb the following steps.

## Section 2: Measure Brain Surface with Laser
```
%% Registration Step2. Measure Brain Surface with Laser 
Device.KEN('zero');
...
```
- Manually move the laser point to the surface just below the bregma.
- Execute this section to scan the brain surface.

## Section 3: Interpolate Brain Surface
```
%% MARMOSET VER. Interpolate Brain Surface
[xData, yData, zData] = prepareSurfaceData( surf_L(:,2), surf_L(:,3), surf_L(:,1) );
...

%% MOUSE VER. Interpolate Brain Surface:
if max(size(gcp)) == 0 % parallel pool needed
    parpool % create the parallel pool
end
...
```
- We employed distinct strategies for marmosets and mice to handle outliers and develop a 3D interpolation model.
  - MOUSE: Execute `MOUSE VER.` section.
  - MARMOSET: Execute `MARMOSET VER.` Section.

## Section 4: Capture Vascular Patterns on the Brain Surface
```
%% Capture Vascular Patterns on the Brain Surface
Device.KEN('BREGMA_L');
...
```
- Execute this section to capture the surface vessel pattern.
- It utilizes the developed 3D model to capture images maintaining a constant distance between the brain surface and the camera.
> [!IMPORTANT]
> Before moving on to the next section, the pipette tip should be returned to the original position.

## Section 5: Crop Image Data for SA-UNet
```
%% Crop Image Data for SA-UNet
vidimage = getsnapshot(vid);
...
```
- Just execute this section to crop images to specified dimensions suitable for the input to SA-UNet.

# User Input

**- Pipette Tip Coordinates**
  - Visual guiding of the pipette points on the reference rod.

**- Bregma Position**
  - Visual guiding of the laser to the surface point below the Bregma.

# Output

**- Brain Surface Data**
  - A finely scanned and measured 3D representation of the brain surface.

**- Vascular Pattern Images**
  - Captured images of the brain surface vascular patterns.

**- Cropped Image Data**
  - Cropped images suitable for SA U-Net, stored in `images/{Date of execution}/u-net` directory.


# Detailed Explanation

## Section 1: Register Laser and Pipette Tip Coordinates
- A hollow metal rod is used as a reference point. First, the glass pipette tip is manually moved to the central position of the metal rod, and its coordinates are recorded. Subsequently, upon executing this section, the robot automatically moves the laser's measurement point near the reference point and initiates a protocol to search for the central position of the metal rod. By aligning the coordinates of the glass pipette tip when it's positioned at the reference point with the coordinates of the reference point measured by the laser, a coordinate transformation between the glass pipette tip and the laser's measurement point is obtained.

## Section 2: Measure Brain Surface with Laser
- Users should record the vascular pattern below the Bregma during craniotomy, since the laser point should be guided below the Bregma manually. Although this step is essential for correlating the AP-ML coordinate in mice with the 3D structure data recorded by the laser, it does not impact the accuracy of injection. Thus, if a precise AP-ML specification is not required, approximation is acceptable. Afterward, since the pipette could obstruct the subsequent steps, it is moved upward using an electric actuator.
- A region of ±5 mm × ±4.5 mm (AP axis×ML axis) centered on the Bregma is scanned. The measured points are distributed in 0.2 mm spacing along the AP axis and 0.13 mm along the ML axis. 

## Section 3: Interpolate Brain Surface
- The system uses different strategies for marmosets and mice when interpolating the brain surface. For marmosets, it estimates the parameters of a quadratic surface using robust least squares and utilizes the `scatteredInterpolant`  function. For mice, it fits 3D template data from the Allen Mouse Brain Atlas CCFv3 to laser-measured data using an Affine transformation.

### For Marmosets
1. From the data measured by the laser, the parameters ($`P_{ij} `$) of the quadratic surface defined by the equation below are estimated using robust least squares:
$`Z = P_{00} + P_{10}X + P_{01}Y + P_{11}XY + P_{20}X^2 + P_{02}Y^2 + P_{21}X^2Y + P_{12}XY^2 + P_{22}X^2Y^2`$
2. The difference between the X-coordinate (DP coordinate) corresponding to the measured Y (inverse of AP axis) and Z (ML axis) coordinates and the X-coordinate predicted from the estimated surface is calculated for each measured point. 
3. The top 1% and bottom 1% of the distribution are removed as outliers. 
4. A three-dimensional interpolation model of the remaining measurement data is computed using the `scatteredInterpolant` function.

### For Mice
1. The 3D template data from the Allen Mouse Brain Atlas CCFv3 is fitted to the 3D data measured by the laser using an Affine transformation, including rotation, translation, and anisotropic scaling. 
2. The difference between the X-coordinate (DP coordinate) corresponding to the measured YZ coordinates (AP-ML plane coordinates) and the X-coordinate predicted from the estimated surface is calculated for each measured point. 
3. Steps 1 and 2 are repeated to estimate the affine transformation parameters that minimize the DP error. 
4. The three-dimensional interpolation model is computed based on the transformed 3D template data using the `scatteredInterpolant` function.

## Section 4: Capture Vascular Patterns on the Brain Surface
- Utilizing the 3D interpolation model developed in the previous step, photos are captured while maintaining a constant distance between the brain surface and the camera. Image acquisition points are predefined where:

 ![CameraCapturePos_YZ](https://github.com/nomurshin/ARViS_prepublication/assets/84898097/9886ab1e-0148-439a-bda0-505123f374cc)

- The Y-axis corresponds to the ML (Medio-Lateral) axis.
- The Z-axis inversely corresponds to the AP (Anterior-Posterior) axis in mice.
- The coordinates and data acquisition points can be modified by altering the `initgrid_for_mice.mat` file.
- The size of the captured image is $`4024\times3036`$ pixels ($`14.88\times11.24\,mm`$). 

## Section 5: Crop Image Data for SA U-Net
- After capturing the vascular patterns on the brain surface, the script prepares the images for processing via the SA U-Net. The pipette is returned to its starting position, and a photo of its tip is taken to identify its coordinates within the image. Images from section 5 are then cropped into a square centered on this point: $`1024\times1024`$ pixels for mice and $`1536\times1536`$ pixels for marmosets. This ensures that the center of each image aligns with the 3D stereo data coordinate from the time of capture.

- These cropped images, stored in the 'u-net' directory, have a field of view of $`3.8\times3.8\,mm`$ for mice and  $`5.7\times5.7\,mm`$ for marmosets. With their optimized dimensions and resolution, they are primed for detailed blood vessel segmentation through the SA U-Net using the neural network.

- Examples of the obtained original image frame and the cropped image are shown here.

![InjectionCameraFrame](https://github.com/nomurshin/ARViS_prepublication/assets/84898097/f98cfc5b-1806-4be8-b4dd-f8b707e2d366)

- Open Circles: Scheduled image acquisition points.
- Dashed Square: Indicating the field of view of the image captured at the position of a specified point (a red-filled circle) by the vertically positioned camera. $`4024\times3036`$ pixels ($`14.88\times11.24\,mm`$)
- Blue Triangle: The center of the view when the image is captured at the red circle.
- Solid Frame: Depicting the field of view of the cropped image. $`1024\times1024`$ pixels ($`3.8\times3.8\,mm`$)
- Gray Shade: Illustrating the field of view following the stitching of all captured images.
