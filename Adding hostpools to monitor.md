## Automatically adding hostpools

As of [v2022.01.03](https://github.com/Smalls1652/SmallsOnline.AVD.ResourceManager/releases/tag/v2022.01.03) hostpools are automatically added every 30 minutes. Hostpools are automatically added based off what the _user-assigned managed identity_ has access to. For more info on configuring the permissions, [[view the "Assigning permissions" docs|Assigning permissions]].

### Assign tag to hostpool

> **⚠️ Note:**
> 
> As of `v2022.02.02`, you **must** apply a tag to the hostpool resource you want to be automatically added and must have followed the previous steps for assigning the permissions. Prior versions do not require this step.

To enable ResourceManager to automatically monitor a hostpool, you need to add a resource tag on the hostpool object in Azure. This what you need to add:

| **Name** | **Value** |
| --- | --- |
| **AVDResourceManagerEnabled** | `true` |

If you want to remove it from being monitored, you can either remove the tag entirely or you can modify the tag to this:

| **Name** | **Value** |
| --- | --- |
| **AVDResourceManagerEnabled** | `false` |

## Manually adding hostpools

### Getting the resource ID of the hostpool

1. In the Azure portal, navigate to the hostpool resource.
2. When the pane for the hostpool is loaded, click the **Properties** link on the left-hand side of the pane.
3. Copy the text in the textbox labled **Resource ID**.
    - You can click the copy button on the far-right side of the textbox to quickly copy it.

### Adding an entry to the database

1. In the Azure portal, navigate to the _Azure CosmosDB_ resource that was created for this deployment.
2. When the pane for the hostpool is loaded, click the **Data Explorer** link on the left-hand side of the pane.
3. Once the **Data Explorer** has loaded, expand **avd-resource-manager**, then expand **monitored-hosts**, and then click **Items**.
4. At the top of the page, click the **New Item** button.
5. A new document should show up to the right-hand side of the window.
6. Copy the sample, [found below](#json-sample), and replace the contents of the document in the Azure portal with it.
7. Change the value of the `hostPoolResourceId` property with the **Resource ID** of the hostpool.
8. Click the **Save** button at the top of the window.

Whenever the Functions app executes next, it will start evaluating that hostpool.

### JSON Sample

```json
{
    "partitionKey": "avd-hostpool-items",
    "hostPoolResourceId": ""
}
```
