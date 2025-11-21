# 已知問題

## 不支援的 PHP 擴充功能

已知以下擴充功能與 FrankenPHP 不相容：

| 名稱                                                                                                          | 原因          | 替代方案                                                                                                               |
| ------------------------------------------------------------------------------------------------------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------- |
| [imap](https://www.php.net/manual/en/imap.installation.php)                                                   | 不是執行緒安全 | [javanile/php-imap2](https://github.com/javanile/php-imap2)、[webklex/php-imap](https://github.com/Webklex/php-imap) |
| [newrelic](https://docs.newrelic.com/docs/apm/agents/php-agent/getting-started/introduction-new-relic-php/) | 不是執行緒安全 | -                                                                                                                      |

## 有問題的 PHP 擴充功能

以下擴充功能在與 FrankenPHP 一起使用時有已知的錯誤和意外行為：

| 名稱                                                            | 問題                                                                                                                                                                                                |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [ext-openssl](https://www.php.net/manual/en/book.openssl.php)  | 使用 musl libc 時，OpenSSL 擴充功能在高負載下可能會崩潰。使用更常見的 GNU libc 時不會發生此問題。此錯誤正在[由 PHP 追蹤](https://github.com/php/php-src/issues/13648)。 |

## get_browser

[get_browser()](https://www.php.net/manual/en/function.get-browser.php) 函式在一段時間後似乎表現不佳。解決方法是快取（例如使用 [APCu](https://www.php.net/manual/en/book.apcu.php)）每個 User Agent 的結果，因為它們是靜態的。

## 獨立執行檔和基於 Alpine 的 Docker 映像檔

完全執行檔和基於 Alpine 的 Docker 映像檔（`dunglas/frankenphp:*-alpine`）使用 [musl libc](https://musl.libc.org/) 而不是 [glibc 及其同類](https://www.etalabs.net/compare_libcs.html)，以保持較小的執行檔大小。
這可能會導致一些相容性問題。
特別是，glob 旗標 `GLOB_BRACE` [不可用](https://www.php.net/manual/en/function.glob.php)

如果遇到問題，建議使用靜態執行檔的 GNU 變體和基於 Debian 的 Docker 映像檔。

## 在 Docker 中使用 `https://127.0.0.1`

預設情況下，FrankenPHP 會為 `localhost` 生成 TLS 憑證。
這是本地開發最簡單且建議的選項。

如果您真的想使用 `127.0.0.1` 作為主機，可以透過將伺服器名稱設定為 `127.0.0.1` 來配置它為其生成憑證。

不幸的是，由於 [Docker 的網路系統](https://docs.docker.com/network/)，在使用 Docker 時這還不夠。
您會收到類似 `curl: (35) LibreSSL/3.3.6: error:1404B438:SSL routines:ST_CONNECT:tlsv1 alert internal error` 的 TLS 錯誤。

如果您使用的是 Linux，解決方案是使用[主機網路驅動程式](https://docs.docker.com/network/network-tutorial-host/)：

```console
docker run \
    -e SERVER_NAME="127.0.0.1" \
    -v $PWD:/app/public \
    --network host \
    dunglas/frankenphp
```

Mac 和 Windows 不支援主機網路驅動程式。在這些平台上，您必須猜測容器的 IP 位址並將其包含在伺服器名稱中。

執行 `docker network inspect bridge` 並查看 `Containers` 鍵以識別 `IPv4Address` 鍵下最後目前分配的 IP 位址，並將其加一。如果沒有容器正在執行，第一個分配的 IP 位址通常是 `172.17.0.2`。

然後，將其包含在 `SERVER_NAME` 環境變數中：

```console
docker run \
    -e SERVER_NAME="127.0.0.1, 172.17.0.3" \
    -v $PWD:/app/public \
    -p 80:80 -p 443:443 -p 443:443/udp \
    dunglas/frankenphp
```

> [!CAUTION]
>
> 務必將 `172.17.0.3` 替換為將分配給您的容器的 IP。

您現在應該能夠從主機存取 `https://127.0.0.1`。

如果不是這種情況，請在除錯模式下啟動 FrankenPHP 以嘗試找出問題：

```console
docker run \
    -e CADDY_GLOBAL_OPTIONS="debug" \
    -e SERVER_NAME="127.0.0.1" \
    -v $PWD:/app/public \
    -p 80:80 -p 443:443 -p 443:443/udp \
    dunglas/frankenphp
```

## Composer 腳本引用 `@php`

[Composer 腳本](https://getcomposer.org/doc/articles/scripts.md)可能想要為某些任務執行 PHP 執行檔，例如在 [Laravel 專案](laravel.md)中執行 `@php artisan package:discover --ansi`。這[目前會失敗](https://github.com/php/frankenphp/issues/483#issuecomment-1899890915)，原因有兩個：

- Composer 不知道如何呼叫 FrankenPHP 執行檔；
- Composer 可能會在指令中使用 `-d` 旗標新增 PHP 設定，FrankenPHP 尚不支援此旗標。

作為解決方法，我們可以在 `/usr/local/bin/php` 中建立一個 shell 腳本，該腳本會去除不支援的參數，然後呼叫 FrankenPHP：

```bash
#!/usr/bin/env bash
args=("$@")
index=0
for i in "$@"
do
    if [ "$i" == "-d" ]; then
        unset 'args[$index]'
        unset 'args[$index+1]'
    fi
    index=$((index+1))
done

/usr/local/bin/frankenphp php-cli ${args[@]}
```

然後將環境變數 `PHP_BINARY` 設定為我們的 `php` 腳本的路徑並執行 Composer：

```console
export PHP_BINARY=/usr/local/bin/php
composer install
```

## 靜態執行檔的 TLS/SSL 問題疑難排解

使用靜態執行檔時，您可能會遇到以下與 TLS 相關的錯誤，例如使用 STARTTLS 傳送電子郵件時：

```text
Unable to connect with STARTTLS: stream_socket_enable_crypto(): SSL operation failed with code 5. OpenSSL Error messages:
error:80000002:system library::No such file or directory
error:80000002:system library::No such file or directory
error:80000002:system library::No such file or directory
error:0A000086:SSL routines::certificate verify failed
```

由於靜態執行檔不會捆綁 TLS 憑證，您需要將 OpenSSL 指向您本地的 CA 憑證安裝。

檢查 [`openssl_get_cert_locations()`](https://www.php.net/manual/en/function.openssl-get-cert-locations.php) 的輸出，
以查找必須安裝 CA 憑證的位置並將它們儲存在該位置。

> [!WARNING]
>
> Web 和 CLI 環境可能有不同的設定。
> 務必在適當的環境中執行 `openssl_get_cert_locations()`。

[從 Mozilla 提取的 CA 憑證可以在 cURL 網站上下載](https://curl.se/docs/caextract.html)。

或者，許多發行版（包括 Debian、Ubuntu 和 Alpine）提供名為 `ca-certificates` 的套件，其中包含這些憑證。

也可以使用 `SSL_CERT_FILE` 和 `SSL_CERT_DIR` 來提示 OpenSSL 在哪裡尋找 CA 憑證：

```console
# 設定 TLS 憑證環境變數
export SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
export SSL_CERT_DIR=/etc/ssl/certs
```
