## Fetch an agnostic list of all available apps

Method: `GET`  
Route: `/apps`

---

Returns an array of app ids

```
[
    "contacts",
    "twofactor_totp",
    "customgroups"
]
```

## Fetch information about a specific app

Method: `GET`  
Route: `/app/{appid}`

Return an object containing information about an app.  
In this case its the **contacts app**, wich is **not installed**.

```
{
    "id": "contacts",
    "type": "app",
    "name": "Contacts",
    "categories": ["collaboration"],
    "description": "The new and improved app for your Contacts.",
    "screenshots": [{
        "url": "https://storage.marketplace.owncloud.com/screenshots/contacts-58fdc39c4826a"
    }, {
        "url": "https://storage.marketplace.owncloud.com/screenshots/contacts-58ff7e8c6e73d"
    }],
    "marketplace": "https://marketplace.owncloud.com/apps/contacts",
    "downloads": 0,
    "rating": {
        "1": 0,
        "2": 0,
        "3": 0,
        "4": 0,
        "5": 1,
        "mean": 5
    },
    "downloadable": true,
    "publisher": {
        "name": "ownCloud",
        "url": "https://marketplace.owncloud.com/publisher/owncloud"
    },
    "installed": false,
    "updateInfo": false,
    "platformMin": "9.0.0",
    "platformMax": "10.0.9999",
    "version": "1.5.2",
    "download": "https://marketplace.owncloud.com/api/v1/apps/contacts/1.5.2",
    "license": "GNU Affero General Public License",
    "created": "2017-04-25T00:00:00+00:00",
    "canInstall": true,
    "missingDependencies": []
}
```

Return fewer (different) infos if that app is installed


```
{
    "…": "…",
    "installed": true,
    "uninstallable": true,
    "updateInfo": false,
    "version": "1.5.2",
    "download": "https://marketplace.owncloud.com/api/v1/apps/contacts/1.5.2",
    "license": "GNU Affero General Public License",
    "created": "2017-04-25T00:00:00+00:00",
}
```

## Installing, Updating and removing

Method: `POST`  
Route: `/app/{appid}/install`  
Route: `/app/{appid}/update`  
Route: `/app/{appid}/uninstall`

Return an object containing information about an app.  
In this case its the **contacts app**, wich is **not installed**.

Return a message with corresponding **2xx response** for successfull installation.  
Return **4xx** and **5xx** for failing installations alongside their corresponsing messages.

```
{
    message: "App contacts installed successfully"
}
```