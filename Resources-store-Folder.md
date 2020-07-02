## Supported files

* [lang].(html|md) (e.g de.html) for Description
* [lang]_manual.(html|md) (e.g de_manual.html) for Install Instruction
* [lang]_features.txt (e.g de_features.txt) for Features
* [lang]_highlights.txt (e.g de_highlights.txt) for Highlights
* icon.png for Plugin Icon (128x128px)
* images/*.(png|jpg|jpeg) will be used for Images. First image will be used as preview image.
* store.json

## A full example of store.json

[Checkout following page for values](https://github.com/FriendsOfShopware/FroshPluginUploader/wiki/Data-for-store.json)

```json
{
"storeAvailabilities": ["German", "International"],
"standardLocale": "en_GB",
"localizations": ["en_GB"],
"categories": ["Versand"],
"productType": "extension",
"responsive": true,
"tags": {
   "en": [
      "test"
   ]
},
"videos": {
   "en": [
      "https://youtu.be/in1MLLQsCNI"
   ]
}
}
```