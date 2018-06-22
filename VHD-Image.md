This image type allows creating new TeamCity cloud build agents by using VHD images to start a new Azure VMs.

![Image](https://plugins.jetbrains.com/files/9260/screenshot_17979.png)

While starting TeamCity will allocated VHD disk for the cloud build agents in the `vhds` containers of storage account where was placed source VHD image.

To use VHD image type you need to create a new [Linux](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/) or [Windows](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/) VM with VHD disk, install required build tools and [TeamCity build agent](https://confluence.jetbrains.com/display/TCDL/Setting+up+and+Running+Additional+Build+Agents) on it. Then follow instructions to generalize and capture VHD from it for [Linux](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/capture-image) and [Windows](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/sa-copy-generalized) machines.

**Hint**: after installing TeamCity build agent, set `serverUrl` pointing to your TeamCity server URL in [buildagent.properties](https://confluence.jetbrains.com/display/TCDL/Build+Agent+Configuration) file, start and let TeamCity build agent to update it's distribution and the list of tools and plugins. It will improve initial agent startup time.

**Hint**: enabling `Reuse allocated virtual machines` will improve startup time since cloud build agent will be deployed once and it's VM will be reused during subsequent runs.

You could use the following instructions to capture managed images:
* [Windows VM](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/capture-image-resource)
* [Linux VM](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/capture-image)