The following page contains configurations details of Azure Resource Manager cloud profiles.

# Credentials

The plugins supports the following types of credentials:

* [Managed Service Identity](https://docs.microsoft.com/en-us/azure/active-directory/managed-service-identity/overview)
* [Service Principal](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-create-service-principal-portal)

# Cloud Images

## Deployment Types

It is possible to use the following deployment types:

* **Specific resource group** - managed deployment, which allows to deploy cloud build agent into specific Azure resource group. In this case specified credentials should provide the **Contributor** role for this resource group.
* **New resource group** - managed deployment, which allows to create a dedicated resource group per each cloud build agent. In this case credentials should provide the **Contributor** role for entire subscription.
* **Use existing virtual machine** - unmanaged type (**not recommended**), which allows to start/stop a virtual machine machine with **one build agent** on-demand. Note that you need to manually [configure it](https://github.com/JetBrains/teamcity-azure-agent#teamcity-starts-virtual-machine-instance-but-agent-is-unauthorized) to use automatic authorization.

## Image Types

The plugin supports the following types of images for managed deployments:
* [Container](Container-Image) - allows creating new cloud build agents by using docker containers on top of Azure Container Instances.
* [Image](Managed-Image) - allows creating new cloud build agents by using managed VM Images.
* [Template](Template-Image) - allows creating new cloud build agents by using custom Azure Resource Manager templates.
* [VHD](VHD-Image) - allows creating new cloud build agents by using generalized VHD images to start VMs.