# For Devs/Modpack Makers

## Custom Recipes (Modpack)

You can find your Recipes in mcfolder/config/sockets_recipes

Example: How to add a **Toaster Recipe**:
1. Open toaster_recipes.json
2. [Make the Content Human Readable](https://jsonformatter.org/json-pretty-print) by pasting toaster_recipes.json's content into the Left Text Field. After that click "Make Pretty"
3. Copy from Left Formatted Side and Paste again into toaster_recipes.json -> Now you are able to read this better.
4. It Should Look Like: 

```json
[
  {
    "in": {
      "item": "minecraft:bread",
      "count": 1,
      "nbt": "{}"
    },
    "out": {
      "item": "sockets:toasted_bread",
      "count": 1,
      "nbt": "{}"
    }
  }
]
```

5. Add a comma(,) after the last closing curly brace and paste this below: 
```json
{
    "in": {
      "item": "customnamespace:customitem1",
      "count": 1,
      "nbt": "{}"
    },
    "out": {
      "item": "customnamespace:customitem1",
      "count": 1,
      "nbt": "{}"
    }
  }
```

6. You can change the in and out item to your custom namespace and id.


