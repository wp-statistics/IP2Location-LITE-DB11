# IP2Location LITE DB11 (MMDB)

A free copy of the IP2Location LITE DB11 city database in MMDB format, updated automatically on the 1st and 15th of each month and served by the jsDelivr CDN. It uses the GeoLite2-City MMDB layout, so MaxMind readers can open it.

This site uses the [IP2Location LITE database](https://lite.ip2location.com) for [IP geolocation](https://www.ip2location.com).

## Download

```
https://cdn.jsdelivr.net/npm/ip2location-lite-db11/ip2location-lite-db11.mmdb.gz
```

| Property | Value |
|----------|-------|
| Update frequency | 1st and 15th of each month |
| Format | MMDB, gzip compressed |
| License | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Source | [IP2Location LITE](https://lite.ip2location.com) |
| npm | [ip2location-lite-db11](https://www.npmjs.com/package/ip2location-lite-db11) |

Last updated: 2026-12-23

## Look up an IP

This database is also available on [geo.wp-statistics.com](https://geo.wp-statistics.com) with `db=ip2location`:

```bash
curl "https://geo.wp-statistics.com/api/lookup?ip=1.2.3.4&db=ip2location"
```

## License and credit

The database is copyright IP2Location and is released under CC BY-SA 4.0. If you use it, keep the credit above and the license file `LICENSE-IP2LOCATION.txt` included in the package. Shared with the permission of IP2Location.

This repository only mirrors the file. The scripts here are by VeronaLabs.
