You can check your server's status to display it in your Launcher.

You can use the `ServerStatus` class to check your server's status.

```js
const { ServerStatus } = require("eml-lib");

serverStatus();

async function serverStatus() {
  const serverStatus = new ServerStatus("play.myserver.com");

  let status;

  try {
    status = await serverStatus.getStatus();
  } catch (error) {
    console.error(error);
  }
}
```

## `ServerStatus` constructor

| Parameter  | Type                                 | Description                                                                                                                                                  | Required?                                                                                                                                                                                    |
| ---------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ip`       | `string`                             | The IP of your Minecraft server.                                                                                                                             | Yes                                                                                                                                                                                          |
| `port`     | `number`                             | The port of your Minecraft server.                                                                                                                           | No (default is `25565`)                                                                                                                                                                      |
| `protocol` | `"modern"` or `"1.6"` or `"1.4-1.5"` | The Minecraft protocol (eg. `"modern"` for 13w41a/1.7 and above, `"1.6"` for from 13w16a/1.6 to 13w39b/1.6.4, and `"1.4-1.5"` for from 12w32a/1.4 to 1.5.2). | Yes for Minecraft 1.6.4 and bellow (default is `"modern"`)                                                                                                                                   |
| `pvn`      | `number`                             | The Minecraft protocol version number (eg. `754` for 1.16.4).                                                                                                | No (default is `-1`) but it is recommended to use it for better compatibility. You can find the protocol version of your Minecraft version [here](https://wiki.vg/Protocol_version_numbers). |
| `timeout`  | `number`                             | The timeout in seconds.                                                                                                                                      | No (default is `5`)                                                                                                                                                                          |

## `ServerStatus.getStatus()` method

Get the status of your Minecraft server.

**Returns:** `Promise<ServerStatus>` The [server's status](https://github.com/Electron-Minecraft-Launcher/EML-Lib-v2/blob/main/types/status.d.ts) information.

**Throws:** `NET_ERROR` - If the request to the Minecraft server fails.
