This image type allows creating new TeamCity cloud build agents by using docker images on top of Azure Container Instances. It supports both Windows and Linux image types.

![Container Image](https://plugins.jetbrains.com/files/9260/screenshot_17977.png)

You could use any docker images which are based on [jetbrains/teamcity-agent](https://hub.docker.com/r/jetbrains/teamcity-agent/) or [jetbrains/minimal-agent](https://hub.docker.com/r/jetbrains/teamcity-minimal-agent/) docker images.

**Hint**: specify Azure storage account to use Azure Files to store TeamCity build agent plugins and tools. It will significantly improve startup time of cloud build agent after the first run.

**Notes**:

1. Azure container instances are available in the few Azure regions with some limitations. See [details there](https://docs.microsoft.com/en-us/azure/container-instances/container-instances-quotas#region-availability).

2. Azure Files is available only for Standard storage accounts and could be used only for [Linux containers](https://docs.microsoft.com/en-us/azure/container-instances/container-instances-quotas). You could leave your feedback about ACI in the [following forum](https://aka.ms/aci/feedback).

3. Azure windows container instances are not supported, while TeamCity requires Virtual Network to work with Agents, and Virtual Networks aren't supported by Azure for Windows images. See [details here](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-virtual-network-concepts#other-limitations).