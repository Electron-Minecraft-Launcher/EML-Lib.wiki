You can use News to get the news from your EML AdminTool website and display them in your Launcher.

> [!WARNING]
> Bootstraps requires an [EML AdminTool](https://github.com/Electron-Minecraft-Launcher/EML-AdminTool-v2/) website to work.

```js
const { News } = require('eml-lib')

news()

async function news() {
  const news = new News('https://admintool.electron-minecraft-launcher.com')

  let newsList

  try {
    newsList = await news.getNews()
  } catch (error) {
    console.error(error)
  }
}
```

## `News` constructor

| Parameter | Type     | Description                            | Required? |
| --------- | -------- | -------------------------------------- | --------- |
| `url`     | `string` | The URL of your EML AdminTool website. | Yes       |

## `News.getNews()` method

Get all the news from the EML AdminTool.

**Returns:** `Promise<News[]>` - The [news](https://github.com/Electron-Minecraft-Launcher/EML-Lib-v2/blob/main/types/news.d.ts).

**Throws:** `FETCH_ERROR` - If the request to the EML AdminTool website fails.

## `News.getCategories()` method

Get all the News categories from the EML AdminTool.

**Returns:** `Promise<NewsCategory[]>` - The [news categories](https://github.com/Electron-Minecraft-Launcher/EML-Lib-v2/blob/main/types/news.d.ts).

**Throws:** `FETCH_ERROR` - If the request to the EML AdminTool website fails.

## ~~`News.getNewsByCategory()`~~ method

> [!WARNING]
> This method is currently deprecated, and returns an empty array. 
> The EML AdminTool API (`v2.0.0-beta.3`) does not support `News.getNewsByCategory()` anymore, but may be used in the future. Please use `News.getNews().filter(...)` instead.

Get the News of a specific category.

| Parameter    | Type     | Description                                               | Required? |
| ------------ | -------- | --------------------------------------------------------- | --------- |
| `categoryId` | `number` | The ID of the category (got from `News.getCategories()`). | Yes       |

**Returns:** `Promise<News[]>` - The [news](https://github.com/Electron-Minecraft-Launcher/EML-Lib-v2/blob/main/types/news.d.ts) (empty array if the category does not exist).

**Throws:** `FETCH_ERROR` - If the request to the EML AdminTool website fails.
