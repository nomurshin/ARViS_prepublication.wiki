# Introduction
This Wiki outlines the steps necessary for assembling ARViS. The project's CAD data, custom parts, and commercially available parts list are stored in the [ARVIS for publication.f3z](https://github.com/nomurshin/ARViS_prepublication/blob/main/CAD/ARVIS%20for%20publication.f3z), [custom parts directory](https://github.com/nomurshin/ARViS_prepublication/tree/main/CAD/custom%20parts
), and [Parts List.xls](https://github.com/nomurshin/ARViS_prepublication/blob/main/CAD/Parts%20List.xls) files respectively.

# Prerequisites
- Install Fusion360 and download the "ARVIS for publication.f3z" file.
- Manufacture the custom parts located in the /CAD/custom parts directory using machining processes. All custom parts are made from standard grade aluminum material (A5052). Utilization of Rapid prototyping services like [Protolabs](https://www.protolabs.com/) is suitable. Standard precision is sufficient.
- Acquire components like cameras and lenses. The parts available from Thorlabs are listed in the "partslist_thorlabs.xls" file.

# Assembly Instructions
![](https://github.com/nomurshin/ARViS_prepublication/blob/main/docs/img/ARViS%20full%20components.png)
## Step 1: Verify the CAD Model
- Open Fusion360 and import the "ARVIS for publication v4.f3z" file. Review the CAD model to understand the structure of each component and assembly.

## Step 2: Assemble Base Assembly
- Referencing the CAD model, assemble the Base Assembly ("ARViS Base").

## Step 3: Assemble Actuator Assembly
- Referencing the CAD model, assemble the Actuator Assembly ("ARViS Actuator"). Pay attention to the orientation of the Hexapod; ensure that the X direction faces the gravitational direction. This is useful to bring the center of gravity of the hexapod closer to the center, enhancing accuracy.

## Step 4: Assemble Injector Assembly
- Referencing the CAD model, assemble the Injector Assembly ("ARViS Injector").
- Attach the high-resolution color camera for brain surface imaging (acA4024-29uc) in combination with a wide-field macro lens (InfiniStix 0.5X, 94mm WD Video Lens).

## Step 5: Assemble Needle Cam Assembly
- Referencing the CAD model, assemble the Needle Cam Assembly ("ARViS Needle cam").
- Attach the color camera for needle tip imaging (scA1440-220uc) in combination with a macro lens (InfiniStix 1.0X, 94mm WD Video Lens).

## Step 6: Adjust Camera Position
- Install a glass needle similar to the one used for injection in the Nanoject. Using the linear stage (MTS50/M) holding the Nanoject, adjust so that the tip of the glass needle is at the same height as the field of view of the Needle Cam. Fine-tune so that the Needle Cam focuses on the tip of the glass needle.
- Also fine-tune the position of the camera on the injector assembly side so that the focus is on the tip of the glass needle.
- Adjust the height of the laser distance sensor so that the measurement point is approximately at the same height as the tip of the injection needle.

## Step 7: Assemble Pivot Cam Assembly
- Referencing the CAD model, assemble the Pivot Cam Assembly ("ARViS Pivot cam").
- Install two monochrome cameras (scA1440-220um) for pivot point identification in combination with macro lenses (1X, 40mm WD CompactTL™ Telecentric Lens). Set up the focal planes of the two cameras so that they are nearly diagonal with the tip of the glass needle at the center.

## Options
- If you wish to easily move the location of ARViS, please also manufacture the Carrier Assembly found in the CAD.
- When performing injections targeting NHP, there may be a need to move the Injector Assembly further from the Hexapod to secure more space below the injector. In such cases, insert a spacer (Ø25 mm; length 50mm, RS50/M, Thorlabs) between the Rotary Stage (RBB150A/M) and the L-bracket (AB90B/M).