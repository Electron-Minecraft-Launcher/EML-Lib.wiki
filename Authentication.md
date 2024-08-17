You can authenticate users with different methods in your Launcher. You can use `MicrosoftAuth` to authenticate users with Microsoft, `AzAuth` to authenticate users with Azuriom, and `CrackAuth` to authenticate users with a crack account.

> [!WARNING]
> Mojang accounts are no longer supported by Minecraft. You must now use a Microsoft account.

# Microsoft authentication

> [!WARNING]
> Microsoft authentication **requires** Electron! Please install Electron with `npm i electron`.

```js
const { MicrosoftAuth } = require("eml-lib");
const { app, BrowserWindow } = require("electron");

app.whenReady().then(auth);

async function auth() {
  // Create a simple window for demo.
  const mainWindow = new BrowserWindow();

  const auth = new MicrosoftAuth(mainWindow);

  let account;

  try {
    account = await auth.auth();
  } catch (error) {
    console.error(error);
  }
}
```

## `MicrosoftAuth` constructor

| Parameter  | Type                                         | Description                                                                                 | Required?                           |
| ---------- | -------------------------------------------- | ------------------------------------------------------------------------------------------- | ----------------------------------- |
| `window`   | `Electron.CrossProcessExports.BrowserWindow` | Your Electron application's main window (to create a child window for the Microsoft login). | Yes                                 |
| `clientId` | `string`                                     | Your Microsoft application's client ID.                                                     | No (default is Minecraft client ID) |

## `MicrosoftAuth.auth()` method

Authenticate a user with Microsoft. This method will open a child window to login.

**Returns:** `Promise<Account>` - The [account](https://github.com/Electron-Minecraft-Launcher/EML-Lib-v2/blob/main/types/account.d.ts) information.

**Throws:** `AUTH_ERROR` - If the authentication fails.

## `MicrosoftAuth.refresh()` method

Refresh a user with Microsoft. This method will renew the user's token.

| Parameter | Type      | Description                  | Required? |
| --------- | --------- | ---------------------------- | --------- |
| `user`    | `Account` | The user account to refresh. | Yes       |

**Returns:** `Promise<Account>` - The refreshed [account](https://github.com/Electron-Minecraft-Launcher/EML-Lib-v2/blob/main/types/account.d.ts) information.

**Throws:** `AUTH_ERROR` - If the refresh fails.

# Azuriom authentication

If you have a website running [Azuriom](https://azuriom.com/), you can authenticate players with their account on your website, using AzAuth. To use AzAuth, you need to enable _Auth API_ in your Azuriom website settings.

> [!WARNING]
> You must check the user's access token from your Minecraft server to ensure that the user is authenticated. See `verify` endpoint in the [Azuriom documentation](https://azuriom.com/docs/api-auth#v%C3%A9rification).

```js
const { AzAuth } = require("eml-lib");

auth();

async function auth() {
  const auth = new EMLLib.AzAuth("https://my-azuriom-website.com");

  let account;

  try {
    account = await auth.auth("GoldFrite", "MyPassword123");
  } catch (error) {
    if (error.code === "TWOFA_CODE_REQUIRED") {
      try {
        account = await auth.auth("GoldFrite", "MyPassword123", "123456");
      } catch (error) {
        console.error(error);
      }
    }
    console.error(error);
  }
}
```

## `AzAuth` constructor

| Parameter | Type     | Description                      | Required? |
| --------- | -------- | -------------------------------- | --------- |
| `url`     | `string` | The URL of your Azuriom website. | Yes       |

## `AzAuth.auth()` method

Authenticate a user with Azuriom.

| Parameter   | Type     | Description                         | Required? |
| ----------- | -------- | ----------------------------------- | --------- |
| `username`  | `string` | The username or email of the user.  | Yes       |
| `password`  | `string` | The password of the user.           | Yes       |
| `twoFACode` | `string` | The two-factor authentication code. | No        |

**Returns:** `Promise<Account>` - The [account](https://github.com/Electron-Minecraft-Launcher/EML-Lib-v2/blob/main/types/account.d.ts) information.

**Throws:** `TWOFA_CODE_REQUIRED` - If the two-factor authentication code is required. • `AUTH_ERROR` - If the authentication fails.

## `AzAuth.verify()` method

Verify a user with Azuriom.

| Parameter | Type      | Description                 | Required? |
| --------- | --------- | --------------------------- | --------- |
| `user`    | `Account` | The user account to verify. | Yes       |

**Returns:** `Promise<Account>` - The [account](https://github.com/Electron-Minecraft-Launcher/EML-Lib-v2/blob/main/types/account.d.ts) information.

**Throws:** `AUTH_ERROR` - If the verification fails.

## `AzAuth.logout()` method

Logout a user from Azuriom.

| Parameter | Type      | Description                 | Required? |
| --------- | --------- | --------------------------- | --------- |
| `user`    | `Account` | The user account to logout. | Yes       |

# Crack authentication

> [!CAUTION]
> This authentication method is **not secure** and **not legal**. Please use crack authentication for tests and development purpose only.

```js
const { CrackAuth } = require("eml-lib");

let account = new CrackAuth().auth("GoldFrite");
```

## `CrackAuth.auth()` method

Authenticate a user with a crack account.

| Parameter  | Type     | Description               | Required? |
| ---------- | -------- | ------------------------- | --------- |
| `username` | `string` | The username of the user. | Yes       |

**Returns:** `Account` - The [account](https://github.com/Electron-Minecraft-Launcher/EML-Lib-v2/blob/main/types/account.d.ts) information.

**Throws:** `AUTH_ERROR` - If the username is invalid.
