---
type: fixed
---
Docmost services marked unhealthy when the image does not include curl ([#12900](https://github.com/coollabsio/coolify/issues/12900))

- The healthcheck uses the bundled Node.js runtime to request the application instead of requiring curl
