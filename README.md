# New shop

Existing and new stores by seller and beat for Delhi NCR, with a GPS button that shows the stores nearest to you and opens navigation in Google Maps.

## What it does

- **Find stores near me** uses the phone's GPS and lists stores nearest first, within 1, 2, 5 or 10 km.
- **Seller and Beat** show a beat's existing stores and its new stores, by visit day and in visiting order.
- **Navigate** opens Google Maps directions. **Call** appears where a phone number is on file.
- **Show** limits the list to new, High priority or existing stores.

## Data

Edit these files on GitHub to change what the app shows.

| File | Rows | Contents |
|---|---|---|
| `data/existing-stores.csv` | 1,262 | Name, address, phone, channel, seller, beat, map point |
| `data/new-stores.csv` | 4,844 | Name (first 4 letters), type, priority, address, seller, beat, visit day, stop, map point |

In `existing-stores.csv`, `location` says where the map point came from:

- `recorded`: from the outlet file (576 stores)
- `estimated`: worked out from distances to nearby stores (341 stores)
- blank: no map point (345 stores). These appear under their beat but not in the GPS search. Add `lat` and `lon` to include them.

43 new stores are more than 5 km from every existing beat, so they have no seller or beat yet.

## Where it runs

Live at https://newshop.srv2313559.hstgr.cloud on the Hostinger server, behind a password. Projects there: `new-shop` serves the site, and `new-shop-frontdoor` added its address to the shared web server.

The live site is a copy taken when it was deployed. Changes on GitHub do not appear there until the `new-shop` project is deployed again with a fresh download link.

To run it on a computer, serve the folder and open http://localhost:8000:

```
python3 -m http.server 8000
```

The data includes store phone numbers, so keep this repository private and the site behind its password.

## Libraries

[Leaflet](https://leafletjs.com) 1.9.4, included in `vendor/leaflet`. Map images come from OpenStreetMap and need internet.
