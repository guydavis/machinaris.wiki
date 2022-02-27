Each blockchain's fullnode participates in multiple peer connections.  Machinaris will optionally geolocate your peer connections if you enable this feature.

# Geolocation Map

![Map](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/geolocation.png)

## Map Settings

To enable the mapping of peer connections, click the Settings button (gear icon) on the top-right of the Connections page in the Machinaris WebUI.  Then enter your own access credentials for Maxmind (required) and Mapbox (optional).

![Settings](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/geolocation_settings.png)

### Maxmind

A [free account with Maxmind](https://www.maxmind.com/en/geolite2/signup) is **required** as they provide the geolocation service that maps IP addresses to locations, including latitude and longitude.

### Mapbox

A [free account with Mapbox](https://account.mapbox.com/auth/signup/) is **optional** if you would prefer the better-looking map tiles they offer.  If no Mapbox account is provided, then OpenStreetMap is used by default.