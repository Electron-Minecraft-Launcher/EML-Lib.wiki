Mojang accounts are no longer supported by Minecraft. You must now use a Microsoft account.

# Microsoft authentication

> [!WARNING]
> Microsoft authentication **requires** Electron! Please install Electron with `npm i electron`.

```js
const { MicrosoftAuth } = require('eml-lib')

app.whenReady().then(auth)

async function auth() {
  // Create a simple window for demo.
  const mainWindow = new BrowserWindow()

  const auth = new MicrosoftAuth(mainWindow)

  let account

  try {
    account = await auth.auth()
  } catch (error) {
    console.error(error)
  }
}
```

# Azuriom authentication

If you have a website running [Azuriom](https://azuriom.com/), you can authenticate players with their account on your website, using AzAuth.

```js
const { AzAuth } = require('eml-lib')
```

# Crack authentication

> [!CAUTION]
> This authentication method is **not secure** and **not legal**. Please use crack authentication for tests and development purpose only.

```js
const { CrackAuth } = require('eml-lib')
```
