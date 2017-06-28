# Reworking the Market API to stay future proof and improve the user experience.

## Current state

Currently, there are two routes for listing apps and bundles available.

`…/api/apps` returns all available apps/themes and their respective details in a single list.

:green_heart: PROS:
- Only one http request is necessary to get all the data.

:broken_heart: CONS:
- Loading all the data at once is pricy timewise and currently takes around 5 seconds wich blocks the UI.
- Long loading times will increase with the amout of apps provided.
- Updating information about a singe app requires fetching the whole bunch again, thusly resetting all other apps into the loadings state wich, in turn, blocks the whole UI.

The same goes for `…/api/bundles` since the bundle also contains all detail data for the apps it contains and falls into the same trap as apps.

## Proposal

I overhauled the apps and bundles API in the following two pages to minimse loading times and allow for future features such as lazy loading, and fast app views.

- https://github.com/owncloud/market/wiki/Handling-Apps
- https://github.com/owncloud/market/wiki/Handling-Bundles