# 建立自訂 Docker 映像檔

[FrankenPHP Docker 映像檔](https://hub.docker.com/r/dunglas/frankenphp)基於[官方 PHP 映像檔](https://hub.docker.com/_/php/)。
提供適用於主流架構的 Debian 和 Alpine Linux 變體。
建議使用 Debian 變體。

提供 PHP 8.2、8.3、8.4 和 8.5 的變體。

標籤遵循以下模式：`dunglas/frankenphp:<frankenphp-version>-php<php-version>-<os>`

- `<frankenphp-version>` 和 `<php-version>` 分別是 FrankenPHP 和 PHP 的版本號，從主要版本（例如 `1`）、次要版本（例如 `1.2`）到修補版本（例如 `1.2.3`）。
- `<os>` 可以是 `trixie`（適用於 Debian Trixie）、`bookworm`（適用於 Debian Bookworm）或 `alpine`（適用於最新穩定版本的 Alpine）。

[瀏覽標籤](https://hub.docker.com/r/dunglas/frankenphp/tags)。

## 如何使用映像檔

在您的專案中建立一個 `Dockerfile`：

```dockerfile
FROM dunglas/frankenphp

COPY . /app/public
```

然後，執行以下指令來建置和執行 Docker 映像檔：

```console
docker build -t my-php-app .
docker run -it --rm --name my-running-app my-php-app
```

## 如何調整配置

為了方便起見，映像檔中提供了[預設的 `Caddyfile`](https://github.com/php/frankenphp/blob/main/caddy/frankenphp/Caddyfile)，
其中包含有用的環境變數。

## 如何安裝更多 PHP 擴充功能

基礎映像檔中提供了 [`docker-php-extension-installer`](https://github.com/mlocati/docker-php-extension-installer) 腳本。
新增額外的 PHP 擴充功能非常簡單：

```dockerfile
FROM dunglas/frankenphp

# 在此新增額外的擴充功能：
RUN install-php-extensions \
	pdo_mysql \
	gd \
	intl \
	zip \
	opcache
```

## 如何安裝更多 Caddy 模組

FrankenPHP 建立在 Caddy 之上，所有 [Caddy 模組](https://caddyserver.com/docs/modules/)都可以與 FrankenPHP 一起使用。

安裝自訂 Caddy 模組的最簡單方法是使用 [xcaddy](https://github.com/caddyserver/xcaddy)：

```dockerfile
FROM dunglas/frankenphp:builder AS builder

# 在建置映像檔中複製 xcaddy
COPY --from=caddy:builder /usr/bin/xcaddy /usr/bin/xcaddy

# 必須啟用 CGO 才能建置 FrankenPHP
RUN CGO_ENABLED=1 \
    XCADDY_SETCAP=1 \
    XCADDY_GO_BUILD_FLAGS="-ldflags='-w -s' -tags=nobadger,nomysql,nopgx" \
    CGO_CFLAGS=$(php-config --includes) \
    CGO_LDFLAGS="$(php-config --ldflags) $(php-config --libs)" \
    xcaddy build \
        --output /usr/local/bin/frankenphp \
        --with github.com/dunglas/frankenphp=./ \
        --with github.com/dunglas/frankenphp/caddy=./caddy/ \
        --with github.com/dunglas/caddy-cbrotli \
        # Mercure 和 Vulcain 包含在官方建置中，但您可以隨意移除它們
        --with github.com/dunglas/mercure/caddy \
        --with github.com/dunglas/vulcain/caddy
        # 在此新增額外的 Caddy 模組

FROM dunglas/frankenphp AS runner

# 用包含您自訂模組的執行檔替換官方執行檔
COPY --from=builder /usr/local/bin/frankenphp /usr/local/bin/frankenphp
```

FrankenPHP 提供的 `builder` 映像檔包含 `libphp` 的編譯版本。
[建置映像檔](https://hub.docker.com/r/dunglas/frankenphp/tags?name=builder)適用於所有版本的 FrankenPHP 和 PHP，包括 Debian 和 Alpine。

> [!TIP]
>
> 如果您使用的是 Alpine Linux 和 Symfony，
> 您可能需要[增加預設堆疊大小](compile.md#using-xcaddy)。

## 預設啟用工作模式

設定 `FRANKENPHP_CONFIG` 環境變數以使用工作腳本啟動 FrankenPHP：

```dockerfile
FROM dunglas/frankenphp

# ...

ENV FRANKENPHP_CONFIG="worker ./public/index.php"
```

## 在開發中使用 Volume

要使用 FrankenPHP 輕鬆開發，請將包含應用程式原始碼的主機目錄掛載為 Docker 容器中的 volume：

```console
docker run -v $PWD:/app/public -p 80:80 -p 443:443 -p 443:443/udp --tty my-php-app
```

> [!TIP]
>
> `--tty` 選項允許擁有漂亮的人類可讀日誌，而不是 JSON 日誌。

使用 Docker Compose：

```yaml
# compose.yaml

services:
  php:
    image: dunglas/frankenphp
    # 如果您想使用自訂 Dockerfile，請取消註解以下行
    #build: .
    # 如果您想在生產環境中執行此操作，請取消註解以下行
    # restart: always
    ports:
      - "80:80" # HTTP
      - "443:443" # HTTPS
      - "443:443/udp" # HTTP/3
    volumes:
      - ./:/app/public
      - caddy_data:/data
      - caddy_config:/config
    # 在生產環境中註解以下行，它允許在開發中擁有漂亮的人類可讀日誌
    tty: true

# Caddy 憑證和配置所需的 Volume
volumes:
  caddy_data:
  caddy_config:
```

## 以非 Root 使用者身分執行

FrankenPHP 可以在 Docker 中以非 root 使用者身分執行。

以下是執行此操作的範例 `Dockerfile`：

```dockerfile
FROM dunglas/frankenphp

ARG USER=appuser

RUN \
	# 對於基於 alpine 的發行版，使用 "adduser -D ${USER}"
	useradd ${USER}; \
	# 新增額外的功能以綁定到埠 80 和 443
	setcap CAP_NET_BIND_SERVICE=+eip /usr/local/bin/frankenphp; \
	# 授予對 /config/caddy 和 /data/caddy 的寫入權限
	chown -R ${USER}:${USER} /config/caddy /data/caddy

USER ${USER}
```

### 在沒有功能的情況下執行

即使在無根執行時，FrankenPHP 也需要 `CAP_NET_BIND_SERVICE` 功能才能將
網頁伺服器綁定到特權埠（80 和 443）。

如果您在非特權埠（1024 及以上）上公開 FrankenPHP，則可以以非 root 使用者身分執行
網頁伺服器，而無需任何功能：

```dockerfile
FROM dunglas/frankenphp

ARG USER=appuser

RUN \
	# 對於基於 alpine 的發行版，使用 "adduser -D ${USER}"
	useradd ${USER}; \
	# 移除預設功能
	setcap -r /usr/local/bin/frankenphp; \
	# 授予對 /config/caddy 和 /data/caddy 的寫入權限
	chown -R ${USER}:${USER} /config/caddy /data/caddy

USER ${USER}
```

接下來，設定 `SERVER_NAME` 環境變數以使用非特權埠。
範例：`:8000`

## 更新

Docker 映像檔建置於：

- 標記新版本時
- 如果有新版本的官方 PHP 映像檔可用，每天 UTC 時間上午 4 點

## 開發版本

開發版本可在 [`dunglas/frankenphp-dev`](https://hub.docker.com/repository/docker/dunglas/frankenphp-dev) Docker 儲存庫中取得。
每次推送 commit 到 GitHub 儲存庫的 main 分支時，都會觸發新的建置。

`latest*` 標籤指向 `main` 分支的頭部。
也提供 `sha-<git-commit-hash>` 形式的標籤。
