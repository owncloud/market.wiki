## Fetch an agnostic list of all available bundles

Method: `GET`  
Route: `/bundles`

---

Returns an array of bundle ids

```
[
    "enterprise_apps",
    "humble_bundle",
    "top10_games"
]
```

## Fetch information about a specific bundle

Method: `GET`  
Route: `/bundle/{appid}`

Return an object containing information about an bundle and its apps.  
In this case its **enterprise_apps**.

```
{
    "id": "enterprise_apps",
    "title": "ownCloud Enterprise Edition Apps",
    "description": "This application bundle comprises all extensions that are available with the ownCloud Enterprise Edition and installs them with just one click.",
    "marketplace": "https://marketplace.owncloud.com/bundles/enterprise_apps",
    "downloadable": true,
    "rating": {
        "1": 0,
        "2": 0,
        "3": 0,
        "4": 0,
        "5": 0,
        "mean": 0
    },
    "publisher": {
        "name": "ownCloud",
        "url": "https://marketplace.owncloud.com/publishers/owncloud"
    },
    "products": [
        "files_ldap_home",
        "firewall",
        "objectstore"
    ]
}
```