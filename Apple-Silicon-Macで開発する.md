docker-compose.override.ymlを次のように作成する
```yaml
version: "3"

services:
  envoy:
    image: envoyproxy/envoy:v1.16.1

  mysql:
    platform: linux/amd64

```