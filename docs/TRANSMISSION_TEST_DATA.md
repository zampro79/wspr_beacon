# Transmission test — data provenance and limitations

The 20 m test shown on the project page contains 26 reception reports for IW2NNV
on 19 October 2026 from 08:44 to 10:32 UTC. The original WSPRnet table showed
26 reports; a query of the WSPR.live `wspr.rx` database for the same transmitter,
band and interval returned 26 records. The original image was transcribed
separately and compared by time, frequency, SNR, drift, receiving callsign,
receiving locator, distance and azimuth: all 26 matched. Transmitter callsign,
locator, reported power and mode were also checked. A manual transcription can
contain reading errors, and this comparison does not establish the full duration
of the test or independently validate the underlying observations.

WSPR.live records power as 10 dBm; the original table displayed the equivalent
0.01 W (10 mW). This is the declared value encoded in the WSPR message, not a
measurement of radiated or conducted power. Distances and azimuths in the table
are reported values; SNR and drift are reception reports. None of these values
certifies RF power, frequency accuracy, spectral purity or system performance.

## Map and positional accuracy

The map was created from the public-domain Natural Earth 1:110m land dataset,
version 4.1.0, and reception report locator fields. Markers represent the centres
of the reported six-character Maidenhead locator cells, not measured station
positions. Lines are calculated short great-circle paths between those centres;
they do not prove the physical propagation path. Several reports from the same
station and locator share a marker. There are 15 distinct receiving callsigns in
these 26 records.

- Original reports: [WSPRnet](https://www.wsprnet.org/), as confirmed by the
  project author.
- Database access and field definitions: [WSPR.live](https://wspr.live/), query
  of `wspr.rx` for `tx_sign='IW2NNV'`, `band=14` and the interval above.
- Basemap: [Natural Earth 1:110m land](https://naturalearth.s3.amazonaws.com/110m_physical/ne_110m_land.zip),
  archive SHA-256 `1926c621afd6ac67c3f36639bb1236134a48d82226dc675d3e3df53d02d2a3de`.
- WSPR.live JSON response SHA-256:
  `981623389a90da502d6ee9e9e22b00f71b9d4f4971e162b87e4f2b049d58e825`.

## Conditions of use

[WSPR.live](https://wspr.live/) states that its service may be used for personal
research and projects whose results are freely accessible, and excludes
commercial or profit-oriented use. The project author has confirmed this project
is non-commercial and freely accessible. These service terms are not a general
license to redistribute original WSPRnet data. The applicable rights and terms
for the underlying WSPRnet reports have not been established and require review
before publication or redistribution.

[Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/) places its
map data in the public domain and does not require attribution; the project
credits it nonetheless. WSPRnet reports, WSPR.live service terms and Natural
Earth data are third-party material with their own applicable conditions; they
are not represented as covered by the project's source-code license.
