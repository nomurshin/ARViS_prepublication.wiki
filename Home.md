# Welcome to the ARViS wiki!

The goal of this Wiki is to help advance and disseminate automated injection technology to the neuroscience community. While the automated injection platform described here is not an off-the-shelf commercial solution, we have made efforts to make it as easy as possible for any neuroscience lab to build, use, and modify the platform.

The ARViS is designed to perform multiple injections onto the cortex of mice and non-human primates, but it can also be utilized for other animals and other regions in the brain. Some feature highlights are listed below.

# Feature Highlights
- ~50 μm accuracy
- \>100 sequential injections
- 20 sec traveling time per site
- Flexible setting of injection regions
- 7 x 14 mm wide-field imaging

# How to Build and Use the ARViS

The ARViS platform consists of:
1. The automated injection device
2. ARViS scripts

We've provided an overview below to help you navigate each part of the platform, along with essential links to get you started:

## 1. Getting familiar with the automated injection device
- Visit the [Part List](https://github.com/nomurshin/ARViS_prepublication/wiki/Part-List) page to understand what the ARViS is built from. It requires some custom components. This repository provides everything you need to replicate these custom components including CAD data, so you can build it using a 3D printer.
- Visit the [Assembly Guide](https://github.com/nomurshin/ARViS_prepublication/wiki/Assembly-Guide) to understand how to assemble an automated injection device.

## 2. Getting familiar with the ARViS scripts
- Visit the [workflow](https://github.com/nomurshin/ARViS_prepublication/wiki/Workflow) page to understand how to use it.
- Visit the main scripts listed below to get familiar with each procedure.
  * [main.m](https://github.com/nomurshin/ARViS_prepublication/wiki/main.m)
  * [TCPCalibration.m](https://github.com/nomurshin/ARViS_prepublication/wiki/TCPCalibration.m)
  * [ScanSurface.m](https://github.com/nomurshin/ARViS_prepublication/wiki/ScanSurface.m)
  * [IntegrateSurface.m](https://github.com/nomurshin/ARViS_prepublication/wiki/IntegrateSurface.m)
- Visit the [ARViS GitHub repository](https://github.com/nomurshin/ARViS_prepublication).
