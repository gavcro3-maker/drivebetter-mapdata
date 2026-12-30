# DriveBetter WA road data

Road data tiles for the DriveBetter app, rebuilt every week by an automated job. Each file in `t1/<y>/<x>.json` covers a square about 2 km across in Western Australia. `meta.json` says when the data was built and from which sources.

**This data is not for navigation or for checking what the legal speed limit is.** The only enforceable speed limit is the one on the road sign.

## Sources and licences

- **Roads, speed limits, signs, lights and crossings:** © OpenStreetMap contributors. Available under the Open Database Licence (ODbL): https://www.openstreetmap.org/copyright. These tiles are a derived database and are shared under the same licence.
- **School zones and speed zones:** Main Roads Western Australia, Legal Speed Zones, used under the Creative Commons Attribution 4.0 licence (https://creativecommons.org/licenses/by/4.0/). The Commissioner of Main Roads is the creator and owner of the data and Licenced Material, which is accessed pursuant to a Creative Commons (Attribution) Licence, which has a disclaimer of warranties and limitation of liability. It has been adapted: cut into tiles, and sign texts turned into limits and hours. This part is not covered by the ODbL line above. Main Roads WA notes that the data may not match current signed limits and is not maintained for navigation apps.
- **`sources/`:** gzipped copies of the Main Roads Western Australia school zone and legal speed limit downloads as received, or read back from these tiles (same CC BY 4.0 licence and credit as above), with `index.json` saying when each was read from Main Roads WA. The weekly job uses them only if Main Roads WA's servers don't answer; the DriveBetter app leaves out Main Roads WA data more than 28 days old.
