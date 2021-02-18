# What is an MFD

In this document I will be talking about every piece of User Interface that is configured with arma 3's `class MFD` in a cfgVehicles class.

This is a fairly unknown system, and it's fairly daunting, so I will be offering some examples in this picture of what is done with MFDs, and how it works.

![](https://i.imgur.com/SumQTRK.png)

In the above image everything with a red square around it is made with MFD technology. What this means is that it can be edited without access to the model or model.cfg.

## What might not be an MFD

Because MFDs are config defined, we can edit and redefine MFDs of vanilla vehicles, but not everything on a vanilla vehicle that looks like an MFD is actually defined with MFD technology.

![](https://i.imgur.com/61Le2BY.png)

In the above image, all red squares are defined with MFD technology, while the blue squares are actually animated textures on the vehicle. This means we cannot edit the blue squares with MFD technology.

Sometimes an MFD can be rendered over non-MFD technology so that we can edit them anyways, depending on whether the right mempoints are available to do so.