Starting with Signal K server version 1.41.0 (in beta when writing this) the recommended Node.js version is 16. [16 is the active LTS](https://nodejs.org/en/about/releases/) (Long Term Support) version in Jan 2022, with End of Life set at 2024-04-30. Node 10 is past its end of life and won't receive any (security) updates.

While the server proper still works as of 1/2022 with Node 10 we recommend updating to Node 16. Node version update requires reinstalling the server and the plugins that have dependencies with native extensions need to be reinstalled to be compatible with a newer Node major version.

### Plugin details

- Node-RED: starting with v2.12.0 uses Node-RED v2 that is no longer supported on Node 10

### How to update Node under Raspberry OS

TBD - please help!