# 建立靜態建置

除了使用 PHP 函式庫的本地安裝，
還可以感謝出色的 [static-php-cli 專案](https://github.com/crazywhalecc/static-php-cli)（儘管名稱如此，該專案支援所有 SAPI，不僅僅是 CLI）建立 FrankenPHP 的靜態或大部分靜態的建置。

使用此方法，單一、可攜帶的執行檔將包含 PHP 直譯器、Caddy 網頁伺服器和 FrankenPHP！

完全靜態的原生執行檔根本不需要相依項目，甚至可以在 [`scratch` Docker 映像檔](https://docs.docker.com/build/building/base-images/#create-a-minimal-base-image-using-scratch)上執行。
然而，它們無法載入動態 PHP 擴充功能（如 Xdebug），並且由於使用 musl libc 而有一些限制。

大部分靜態執行檔只需要 `glibc` 並且可以載入動態擴充功能。

在可能的情況下，我們建議使用基於 glibc 的大部分靜態建置。

FrankenPHP 也支援[將 PHP 應用程式嵌入到靜態執行檔中](embed.md)。

## Linux

我們提供 Docker 映像檔來建置靜態 Linux 執行檔：

### 基於 musl 的完全靜態建置

對於在任何 Linux 發行版上執行且無相依項目但不支援動態載入擴充功能的完全靜態執行檔：

```console
docker buildx bake --load static-builder-musl
docker cp $(docker create --name static-builder-musl dunglas/frankenphp:static-builder-musl):/go/src/app/dist/frankenphp-linux-$(uname -m) frankenphp ; docker rm static-builder-musl
```

為了在大量並行情況下獲得更好的效能，請考慮使用 [mimalloc](https://github.com/microsoft/mimalloc) 分配器。

```console
docker buildx bake --load --set static-builder-musl.args.MIMALLOC=1 static-builder-musl
```

### 基於 glibc 的大部分靜態建置（支援動態擴充功能）

對於支援動態載入 PHP 擴充功能同時仍將選定的擴充功能靜態編譯的執行檔：

```console
docker buildx bake --load static-builder-gnu
docker cp $(docker create --name static-builder-gnu dunglas/frankenphp:static-builder-gnu):/go/src/app/dist/frankenphp-linux-$(uname -m) frankenphp ; docker rm static-builder-gnu
```

此執行檔支援所有 glibc 2.17 及更高版本，但不能在基於 musl 的系統（如 Alpine Linux）上執行。

生成的大部分靜態（除了 `glibc`）執行檔名為 `frankenphp`，並在目前目錄中可用。

如果您想在沒有 Docker 的情況下建置靜態執行檔，請查看 macOS 說明，它們也適用於 Linux。

### 自訂擴充功能

預設情況下，會編譯最常用的 PHP 擴充功能。

要減小執行檔的大小並減少攻擊面，您可以使用 `PHP_EXTENSIONS` Docker ARG 選擇要建置的擴充功能清單。

例如，執行以下指令僅建置 `opcache` 擴充功能：

```console
docker buildx bake --load --set static-builder-musl.args.PHP_EXTENSIONS=opcache,pdo_sqlite static-builder-musl
# ...
```

要新增函式庫以啟用您已啟用的擴充功能的額外功能，您可以傳遞 `PHP_EXTENSION_LIBS` Docker ARG：

```console
docker buildx bake \
  --load \
  --set static-builder-musl.args.PHP_EXTENSIONS=gd \
  --set static-builder-musl.args.PHP_EXTENSION_LIBS=libjpeg,libwebp \
  static-builder-musl
```

### 額外的 Caddy 模組

要新增額外的 Caddy 模組或將其他參數傳遞給 [xcaddy](https://github.com/caddyserver/xcaddy)，請使用 `XCADDY_ARGS` Docker ARG：

```console
docker buildx bake \
  --load \
  --set static-builder-musl.args.XCADDY_ARGS="--with github.com/darkweak/souin/plugins/caddy --with github.com/dunglas/caddy-cbrotli --with github.com/dunglas/mercure/caddy --with github.com/dunglas/vulcain/caddy" \
  static-builder-musl
```

在此範例中，我們為 Caddy 新增了 [Souin](https://souin.io) HTTP 快取模組以及 [cbrotli](https://github.com/dunglas/caddy-cbrotli)、[Mercure](https://mercure.rocks) 和 [Vulcain](https://vulcain.rocks) 模組。

> [!TIP]
>
> 如果 `XCADDY_ARGS` 為空或未設定，預設會包含 cbrotli、Mercure 和 Vulcain 模組。
> 如果您自訂 `XCADDY_ARGS` 的值，則必須明確包含它們（如果您希望包含它們）。

另請參閱如何[自訂建置](#customizing-the-build)

### GitHub Token

如果您達到 GitHub API 速率限制，請在名為 `GITHUB_TOKEN` 的環境變數中設定 GitHub Personal Access Token：

```console
GITHUB_TOKEN="xxx" docker --load buildx bake static-builder-musl
# ...
```

## macOS

執行以下腳本為 macOS 建立靜態執行檔（您必須安裝 [Homebrew](https://brew.sh/)）：

```console
git clone https://github.com/php/frankenphp
cd frankenphp
./build-static.sh
```

注意：此腳本也適用於 Linux（可能也適用於其他 Unix），並由我們提供的 Docker 映像檔內部使用。

## 自訂建置

以下環境變數可以傳遞給 `docker build` 和 `build-static.sh`
腳本以自訂靜態建置：

- `FRANKENPHP_VERSION`：要使用的 FrankenPHP 版本
- `PHP_VERSION`：要使用的 PHP 版本
- `PHP_EXTENSIONS`：要建置的 PHP 擴充功能（[支援的擴充功能清單](https://static-php.dev/en/guide/extensions.html)）
- `PHP_EXTENSION_LIBS`：要建置的額外函式庫，為擴充功能新增功能
- `XCADDY_ARGS`：要傳遞給 [xcaddy](https://github.com/caddyserver/xcaddy) 的參數，例如新增額外的 Caddy 模組
- `EMBED`：要嵌入到執行檔中的 PHP 應用程式的路徑
- `CLEAN`：設定時，libphp 及其所有相依項目將從頭開始建置（無快取）
- `NO_COMPRESS`：不使用 UPX 壓縮生成的執行檔
- `DEBUG_SYMBOLS`：設定時，不會剝離除錯符號，並將其新增到執行檔中
- `MIMALLOC`：（實驗性，僅 Linux）用 [mimalloc](https://github.com/microsoft/mimalloc) 取代 musl 的 mallocng 以提升效能。我們僅建議將此用於 musl 目標建置，對於 glibc，建議停用此選項並在執行執行檔時改用 [`LD_PRELOAD`](https://microsoft.github.io/mimalloc/overrides.html)。
- `RELEASE`：（僅限維護者）設定時，生成的執行檔將上傳到 GitHub

## 擴充功能

使用基於 glibc 或 macOS 的執行檔，您可以動態載入 PHP 擴充功能。然而，這些擴充功能必須使用 ZTS 支援編譯。
由於大多數套件管理器目前不提供其擴充功能的 ZTS 版本，您必須自己編譯它們。

為此，您可以建置並執行 `static-builder-gnu` Docker 容器，遠端連接到它，並使用 `./configure --with-php-config=/go/src/app/dist/static-php-cli/buildroot/bin/php-config` 編譯擴充功能。

[Xdebug 擴充功能](https://xdebug.org)的範例步驟：

```console
docker build -t gnu-ext -f static-builder-gnu.Dockerfile --build-arg FRANKENPHP_VERSION=1.0 .
docker create --name static-builder-gnu -it gnu-ext /bin/sh
docker start static-builder-gnu
docker exec -it static-builder-gnu /bin/sh
cd /go/src/app/dist/static-php-cli/buildroot/bin
git clone https://github.com/xdebug/xdebug.git && cd xdebug
source scl_source enable devtoolset-10
../phpize
./configure --with-php-config=/go/src/app/dist/static-php-cli/buildroot/bin/php-config
make
exit
docker cp static-builder-gnu:/go/src/app/dist/static-php-cli/buildroot/bin/xdebug/modules/xdebug.so xdebug-zts.so
docker cp static-builder-gnu:/go/src/app/dist/frankenphp-linux-$(uname -m) ./frankenphp
docker stop static-builder-gnu
docker rm static-builder-gnu
docker rmi gnu-ext
```

這將在目前目錄中建立 `frankenphp` 和 `xdebug-zts.so`。
如果您將 `xdebug-zts.so` 移至擴充功能目錄，將 `zend_extension=xdebug-zts.so` 新增到 php.ini 並執行 FrankenPHP，它將載入 Xdebug。
