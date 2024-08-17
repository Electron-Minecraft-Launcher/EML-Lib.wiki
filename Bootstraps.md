You can use Bootstraps to update users' Launchers. It is recommended to use this class to check for updates and update the Launcher at the start of the application.

> [!WARNING]
> Bootstraps requires an [EML AdminTool](https://github.com/Electron-Minecraft-Launcher/EML-AdminTool-v2/) website to work.

```js
const { Bootstraps } = require("eml-lib");

bootstraps();

async function bootstraps() {
  const bootstraps = new Bootstraps(
    "https://admintool.electron-minecraft-launcher.com"
  );

  try {
    await bootstraps.checkDownloadAndRun();
  } catch (error) {
    console.error(error);
  }
}
```

## `Bootstraps` constructor

| Parameter | Type     | Description                            | Required? |
| --------- | -------- | -------------------------------------- | --------- |
| `url`     | `string` | The URL of your EML AdminTool website. | Yes       |

## `Bootstraps.checkDownloadAndRun()` method

Check for updates, download and run the Bootstrap if an update is available. This method is a combination of [`Bootstraps.checkForUpdate()`](#bootstrapscheckforupdate-method), [`Bootstraps.download()`](#bootstrapsdownload-method) and [`Bootstraps.runUpdate()`](#bootstrapsrunupdate-method).

It allows you to check for updates, download and run the Bootstrap with a single function call, without having to call each function separately. However, this method will not return any value and give you no control over the process. If you need more control, you should use the other methods.

**Throws:** `FETCH_ERROR` - If the request to the EML AdminTool website fails. • `EXEC_ERROR` - If the Bootstrap execution fails. • `DOWNLOAD_ERROR` - If an error occurs while downloading the Bootstrap.

**Emits:** `download_progress` - The Bootstrap is downloading. • `download_error` - Error while downloading the Bootstrap. • `download_end` - The Bootstrap is downloaded.

## `Bootstraps.checkForUpdate()` method

Check for updates of your Launcher. This method will return the version of the latest Bootstrap, but it will not download it.

| Parameter        | Type     | Description                           | Required? |
| ---------------- | -------- | ------------------------------------- | --------- |
| `currentVersion` | `string` | The current version of your Launcher. | Yes       |

**Returns:** `Promise<null>` - No update is available • `Promise<Bootstraps>` - The [bootstraps](https://github.com/Electron-Minecraft-Launcher/EML-Lib-v2/blob/main/types/bootstraps.d.ts) files information and version if an update is available.

**Throws:** `FETCH_ERROR` - If the request to the EML AdminTool website fails.

## `Bootstraps.download()` method

Download the latest Bootstrap from the EML AdminTool. The downloaded Bootstrap will be saved in the temp folder. The function will return the path to the downloaded Bootstrap. This method does not check for update or runs the update, it will always download the latest version.

| Parameter    | Type         | Description                                                        | Required? |
| ------------ | ------------ | ------------------------------------------------------------------ | --------- |
| `bootstraps` | `Bootstraps` | The `Bootstraps` object returned by `Bootstraps.checkForUpdate()`. | Yes       |

**Returns:** `Promise<string>` - The path to the downloaded Bootstrap.

**Throws:** `FETCH_ERROR` - If the request to download the Bootstrap fails. • `DOWNLOAD_ERROR` - If an error occurs while downloading the Bootstrap.

**Emits:** `download_progress` - The Bootstrap is downloading. • `download_error` - Error while downloading the Bootstrap. • `download_end` - The Bootstrap is downloaded.

## `Bootstraps.runUpdate()` method

Run the downloaded Bootstrap. This method will execute the downloaded Bootstrap. This method does not check for update or download the Bootstrap, it will always run the file at the given path. If the file does not exist or is not executable, an error will be thrown. This method automatically close the Launcher after the Bootstrap is executed.

| Parameter       | Type     | Description                                                                | Required? |
| --------------- | -------- | -------------------------------------------------------------------------- | --------- |
| `bootstrapPath` | `string` | The path to the downloaded Bootstrap (returned by `Bootstraps.download()`) | Yes       |

**Throws:** `EXEC_ERROR` - If the Bootstrap execution fails.
