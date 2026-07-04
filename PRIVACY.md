# Privacy Policy — whoop-pi

_Last updated: 2026-07-04_

**whoop-pi** is a personal, non-commercial, hobby application. It is operated by a single
individual (its developer) to access and analyze **their own** WHOOP data. It has no other
users and collects no data from anyone else.

## What data is accessed

When authorized through WHOOP's OAuth flow, the app reads the developer's own WHOOP data via
the official WHOOP API: recovery, physiological cycles (strain), sleep, workouts, basic profile,
and body-measurement records. It also reads sensor data directly from the developer's own WHOOP
strap over Bluetooth.

## How data is used and stored

- All data is stored **locally**, on hardware the developer owns (a personal computer and a
  Raspberry Pi), in a local database.
- OAuth access/refresh tokens are stored locally in the developer's home directory with file
  permissions restricted to the owner.
- Data is used **only** for the developer's own personal analysis.

## What is *not* done

- No data is sold, rented, or shared with any third party.
- No data is transmitted to any server operated by the app or its developer.
- No analytics, advertising, or tracking of any kind.
- No data belonging to any other person is accessed.

## Data retention and deletion

The developer controls all stored data and may delete the local database and cached tokens at
any time. Access can be revoked at any time from the WHOOP account's connected-apps settings.

## Contact

Questions can be raised via this repository's issue tracker:
<https://github.com/emilianpoints/whoop-pi-privacy/issues>
