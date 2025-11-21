# 從原始碼編譯

本文件說明如何建立一個會將 PHP 作為動態函式庫載入的 FrankenPHP 執行檔。
這是建議的方法。

或者，也可以建立[完全和大部分靜態的建置](static.md)。

## 安裝 PHP

FrankenPHP 相容 PHP 8.2 及更高版本。

### 使用 Homebrew（Linux 和 Mac）

安裝與 FrankenPHP 相容的 libphp 版本的最簡單方法是使用 [Homebrew PHP](https://github.com/shivammathur/homebrew-php) 提供的 ZTS 套件。

首先，如果尚未完成，請安裝 [Homebrew](https://brew.sh)。

然後，安裝 PHP 的 ZTS 變體、Brotli（選用，用於壓縮支援）和 watcher（選用，用於檔案變更偵測）：

```console
brew install shivammathur/php/php-zts brotli watcher
brew link --overwrite --force shivammathur/php/php-zts
```

### 透過編譯 PHP

或者，您可以按照以下步驟使用 FrankenPHP 所需的選項從原始碼編譯 PHP。

首先，[取得 PHP 原始碼](https://www.php.net/downloads.php)並解壓縮：

```console
tar xf php-*
cd php-*/
```

然後，使用您平台所需的選項執行 `configure` 腳本。
以下 `./configure` 旗標是必需的，但您可以新增其他旗標，例如編譯擴充功能或其他功能。

#### Linux

```console
./configure \
    --enable-embed \
    --enable-zts \
    --disable-zend-signals \
    --enable-zend-max-execution-timers
```

#### Mac

使用 [Homebrew](https://brew.sh/) 套件管理器安裝必需和選用的相依項目：

```console
brew install libiconv bison brotli re2c pkg-config watcher
echo 'export PATH="/opt/homebrew/opt/bison/bin:$PATH"' >> ~/.zshrc
```

然後執行 configure 腳本：

```console
./configure \
    --enable-embed \
    --enable-zts \
    --disable-zend-signals \
    --with-iconv=/opt/homebrew/opt/libiconv/
```

#### 編譯 PHP

最後，編譯並安裝 PHP：

```console
make -j"$(getconf _NPROCESSORS_ONLN)"
sudo make install
```

## 安裝選用相依項目

某些 FrankenPHP 功能依賴於必須安裝的選用系統相依項目。
或者，可以透過將建置標籤傳遞給 Go 編譯器來停用這些功能。

| 功能                     | 相依項目                                                                                                       | 停用的建置標籤 |
| ------------------------ | -------------------------------------------------------------------------------------------------------------- | -------------- |
| Brotli 壓縮              | [Brotli](https://github.com/google/brotli)                                                                     | nobrotli       |
| 檔案變更時重新啟動工作者 | [Watcher C](https://github.com/e-dant/watcher/tree/release/watcher-c)                                          | nowatcher      |
| [Mercure](mercure.md)    | [Mercure Go 函式庫](https://pkg.go.dev/github.com/dunglas/mercure)（自動安裝，AGPL 授權）                      | nomercure      |

## 編譯 Go 應用程式

您現在可以建置最終的執行檔。

### 使用 xcaddy

建議的方法是使用 [xcaddy](https://github.com/caddyserver/xcaddy) 來編譯 FrankenPHP。
`xcaddy` 還可以輕鬆新增[自訂 Caddy 模組](https://caddyserver.com/docs/modules/)和 FrankenPHP 擴充功能：

```console
CGO_ENABLED=1 \
XCADDY_GO_BUILD_FLAGS="-ldflags='-w -s' -tags=nobadger,nomysql,nopgx" \
CGO_CFLAGS=$(php-config --includes) \
CGO_LDFLAGS="$(php-config --ldflags) $(php-config --libs)" \
xcaddy build \
    --output frankenphp \
    --with github.com/dunglas/frankenphp/caddy \
    --with github.com/dunglas/mercure/caddy \
    --with github.com/dunglas/vulcain/caddy
    # 在此新增額外的 Caddy 模組和 FrankenPHP 擴充功能
```

> [!TIP]
>
> 如果您使用的是 musl libc（Alpine Linux 上的預設值）和 Symfony，
> 您可能需要增加預設堆疊大小。
> 否則，您可能會遇到類似 `PHP Fatal error: Maximum call stack size of 83360 bytes reached during compilation. Try splitting expression` 的錯誤
>
> 要這樣做，請將 `XCADDY_GO_BUILD_FLAGS` 環境變數更改為類似
> `XCADDY_GO_BUILD_FLAGS=$'-ldflags "-w -s -extldflags \'-Wl,-z,stack-size=0x80000\'"'`
> （根據您的應用程式需求更改堆疊大小值）。

### 不使用 xcaddy

或者，可以透過直接使用 `go` 指令來編譯 FrankenPHP，而不需要 `xcaddy`：

```console
curl -L https://github.com/php/frankenphp/archive/refs/heads/main.tar.gz | tar xz
cd frankenphp-main/caddy/frankenphp
CGO_CFLAGS=$(php-config --includes) CGO_LDFLAGS="$(php-config --ldflags) $(php-config --libs)" go build -tags=nobadger,nomysql,nopgx
```
