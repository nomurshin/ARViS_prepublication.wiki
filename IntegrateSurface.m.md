`IntegrateSurface.m` is a script that integrates the results from SA-UNet and computes the mapping between a post-stitch vascular segmentation image and 3D stereoscopic data. It involves careful calculation and mapping processes to ensure that the visual data from images and the quantitative data from 3D stereoscopic measurements are accurately aligned and integrated.

# Usage
Just run this script!
> [!IMPORTANT]
> Before running this script, ensure you've executed Autostitch.exe and the stitch image of all images is located in  `images/{date of execution}/masks` directory. By default, this script expects the stitched result to be named `pano.jpg`.

# Input

- SA-UNet Results:
  - Segmented vascular patterns obtained from the SA-UNet saved under `images/{date of execution}/masks` directory.

- 3D Stereoscopic Data:
  - Data obtained from the brain surface scanning process.

- Vascular Segmentation Image:
  - Stitched image (`pano.jpg`) obtained from previous steps.

# Output
- F2S: Function object to convert the coordinates on the stitched image to those on 3D surface point clouds. 
```
Points3D = F2S(PointsOnImage)
```
-	S2F: Function object to convert the coordinates on 3D surface point clouds to those on the stitched image. 
```
PointsOnImage = S2F(Points3D)
```

# Detailed Explanation

## Import Results from SA-UNet
   - The script begins by importing the results from the SA-UNet, with these containing segmented vascular patterns vital for subsequent steps.

## Mapping Post-Stitch Vascular Image to 3D Stereoscopic Data
   For the "image acquisition points" (refer to [ScanSurface.m](https://github.com/nomurshin/ARViS_prepublication/wiki/ScanSurface.m#4-capture-vascular-patterns-on-the-brain-surface) for more details)  taken when photographing the brain's surface with a camera, there are two distinct representations: in 3D data form and on the stitched image. The objective is to establish a conversion between these two representations.

1. Virtually adjust the 3D data by rotating it to align with the camera's perspective.
2. Project the image acquisition points onto the YZ plane, translating them to their appearance on the camera's focal plane.
3. Apply a local weighted average transformation—a kind of linear geometric transformation—to minimize the distance between the transformed image acquisition points and their corresponding points on the stitched image.
4. Calculate the cumulative distance between the corresponding coordinate pairs as an error metric.
5. Continuously refine the geometric transformation parameters of the 3D data used in step 1 to reduce the error and iterate through steps 1 to 4.
