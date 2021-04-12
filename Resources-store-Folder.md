## Supported files

* [lang].(html|md) (e.g. de.html) for Description
* [lang]_manual.(html|md) (e.g. de_manual.html) for Install Instruction
* [lang]_features.txt (e.g. de_features.txt) for Features (max. 15)
* [lang]_highlights.txt (e.g. de_highlights.txt) for Highlights (max. 5)
* [lang]_faq.md (e.g. de_faq.md) for FAQ Questions. [Example File](https://github.com/FriendsOfShopware/FroshPluginUploader/blob/077a290a0678d62a40fa47b10475b0ca9a2755f0/tests/fixtures/plugins/Shopware5Plugin/Resources/store/en_faq.md)
* icon.png for Plugin Icon (128x128px)
* images/*.(png|jpg|jpeg) will be used for images. The First image will be used as a preview image.
* [store.json](#a-full-example-of-storejson)

## A full example of store.json

[Checkout following page for values](https://github.com/FriendsOfShopware/FroshPluginUploader/wiki/Data-for-store.json)

Optional: `responsive`, `tags`, `videos`, `images`
```json
{
    "storeAvailabilities": [
        "International",
        "German"
    ],
    "standardLocale": "en_GB",
    "localizations": [
        "en_GB",
        "de_DE"
    ],
    "categories": [
        "Versand",
        "ConversionOptimierung"
    ],
    "productType": "extension",
    "responsive": true,
    "tags": {
        "en": [
            "test"
        ],
        "de": [
            "test"
        ]
    },
    "videos": {
        "en": [
            "https://youtu.be/upjjOH02C2g"
        ],
        "de": [
            "https://youtu.be/upjjOH02C2g"
        ]
    },
    "images": {
        "nice_english_image.jpg": {
            "priority": 0,
            "de": {
                "activated": false,
                "preview": false
            },
            "en": {
                "activated": true,
                "preview": true
            }
        },
        "nice_german_image.jpg": {
            "priority": 0,
            "de": {
                "activated": true,
                "preview": true
            },
            "en": {
                "activated": false,
                "preview": false
            }
        }
    }
}
```