# Introduction
This Wiki outlines the steps necessary for assembling ARViS. The project's CAD data, custom parts, and commercially available parts list are stored in the "ARVIS for publication v4.f3z", custom parts directory, and "partslist_thorlabs.xls" files respectively.

# Prerequisites
- Install Fusion360 and download the "ARVIS for publication v4.f3z" file.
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

## Step 5: Assemble Needle Cam Assembly
- Referencing the CAD model, assemble the Needle Cam Assembly ("ARViS Needle cam").

## Step 6: Adjust Camera Position
- Install a glass needle similar to the one used for injection in the Nanoject. Using the linear stage (MTS50/M) holding the Nanoject, adjust so that the tip of the glass needle is at the same height as the field of view of the Needle Cam. Fine-tune so that the Needle Cam focuses on the tip of the glass needle.
- Also fine-tune the position of the camera on the injector assembly side so that the focus is on the tip of the glass needle.
- Adjust the height of the laser distance sensor so that the measurement point is approximately at the same height as the tip of the injection needle.

## Options
- If you wish to easily move the location of ARViS, please also manufacture the Carrier Assembly found in the CAD.
- When performing injections targeting NHP, there may be a need to move the Injector Assembly further from the Hexapod to secure more space below the injector. In such cases, insert a spacer (Ø25 mm; length 50mm, RS50/M, Thorlabs) between the Rotary Stage (RBB150A/M) and the L-bracket (AB90B/M).