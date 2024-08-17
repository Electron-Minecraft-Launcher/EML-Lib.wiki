You can use Background to get the background from your EML AdminTool website and display it in your Launcher.

> [!WARNING]
> Bootstraps requires an [EML AdminTool](https://github.com/Electron-Minecraft-Launcher/EML-AdminTool-v2/) website to work.

```js
const { Background } = require("eml-lib");

background();

async function background() {
  const background = new Background(
    "https://admintool.electron-minecraft-launcher.com"
  );

  let currentBackground;

  try {
    currentBackground = await background.getBackground();
  } catch (error) {
    console.error(error);
  }
}
```

## `Background` constructor

| Parameter | Type     | Description                            | Required? |
| --------- | -------- | -------------------------------------- | --------- |
| `url`     | `string` | The URL of your EML AdminTool website. | Yes       |

## `Maintenance.getBackground()` method

Get the current Background from the EML AdminTool.

**Returns:** `Promise<null>` - No background (you should include in your Launcher a default background) • `Promise<Background>` - The [background](https://github.com/Electron-Minecraft-Launcher/EML-Lib-v2/blob/main/types/background.d.ts) information a background is set.

**Throws:** `FETCH_ERROR` - If the request to the EML AdminTool website fails.
