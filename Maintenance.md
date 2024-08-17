You can use Maintenance to block users from using your Launcher.

You can use the `Maintenance` class to block users from using your Launcher. It is recommended to use this class to check for maintenance and block the Launcher at the start of the application.

You need to block the Launcher by yourself if the maintenance is enabled.

> [!WARNING]
> Bootstraps requires an [EML AdminTool](https://github.com/Electron-Minecraft-Launcher/EML-AdminTool-v2/) website to work.

```js
const { Maintenance } = require("eml-lib");

maintenance();

async function maintenance() {
  const maintenance = new Maintenance(
    "https://admintool.electron-minecraft-launcher.com"
  );

  let isMaintenance;

  try {
    isMaintenance = await maintenance.getMaintenance();
  } catch (error) {
    console.error(error);
  }
}
```

## `Maintenance` constructor

| Parameter | Type     | Description                            | Required? |
| --------- | -------- | -------------------------------------- | --------- |
| `url`     | `string` | The URL of your EML AdminTool website. | Yes       |

## `Maintenance.getMaintenance()` method

Get the current Maintenance status from the EML AdminTool.

**Returns:** `Promise<false>` - No maintenance • `Promise<Maintenance>` The [maintenance](https://github.com/Electron-Minecraft-Launcher/EML-Lib-v2/blob/main/types/maintenance.d.ts) information if maintenance is enabled.

**Throws:** `FETCH_ERROR` - If the request to the EML AdminTool website fails.
