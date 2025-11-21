# FrankenPHP：現代化的 PHP 應用伺服器

<h1 align="center"><a href="https://frankenphp.dev"><img src="frankenphp.png" alt="FrankenPHP" width="600"></a></h1>

FrankenPHP 是一個建立在 [Caddy](https://caddyserver.com/) 網頁伺服器之上的現代化 PHP 應用伺服器。

FrankenPHP 透過其強大的功能為您的 PHP 應用程式帶來超能力：[_Early Hints_](https://frankenphp.dev/docs/early-hints/)、[工作模式](https://frankenphp.dev/docs/worker/)、[即時功能](https://frankenphp.dev/docs/mercure/)、自動 HTTPS、HTTP/2 和 HTTP/3 支援...

FrankenPHP 可與任何 PHP 應用程式配合使用，並透過官方整合的工作模式，讓您的 Laravel 和 Symfony 專案執行速度更快。

FrankenPHP 也可以作為獨立的 Go 函式庫，使用 `net/http` 將 PHP 嵌入到任何應用程式中。

[**了解更多**請造訪 _frankenphp.dev_](https://frankenphp.dev) 以及這份投影片：

<a href="https://dunglas.dev/2022/10/frankenphp-the-modern-php-app-server-written-in-go/"><img src="https://dunglas.dev/wp-content/uploads/2022/10/frankenphp.png" alt="Slides" width="600"></a>

## 快速開始

在 Windows 上，請使用 [WSL](https://learn.microsoft.com/windows/wsl/) 來執行 FrankenPHP。

### 安裝腳本

您可以將以下指令複製到終端機中，自動安裝適合您平台的版本：

```console
curl https://frankenphp.dev/install.sh | sh
mv frankenphp /usr/local/bin/
```

### 獨立執行檔

我們提供適用於 Linux 和 macOS 的靜態 FrankenPHP 執行檔，用於開發目的，內含 [PHP 8.4](https://www.php.net/releases/8.4/en.php) 以及大多數常用的 PHP 擴充功能。

[下載 FrankenPHP](https://github.com/php/frankenphp/releases)

### rpm 套件

我們的維護者為所有使用 `dnf` 的系統提供 rpm 套件。要安裝，請執行：

```console
sudo dnf install https://rpm.henderkes.com/static-php-1-0.noarch.rpm
sudo dnf module enable php-zts:static-8.4 # 8.2-8.5 可用
sudo dnf install frankenphp
# 安裝擴充功能：
sudo dnf install php-zts-xdebug
# 如果擴充功能預設不可用，請使用 pie 安裝
sudo dnf install php-zts-devel
sudo pie install asgrim/example-pie-extension --with-php-config=php-config-zts
```

### deb 套件

我們的維護者為所有使用 `apt` 的系統提供 deb 套件。要安裝，請執行：

```console
sudo curl -fsSL https://key.henderkes.com/static-php.gpg -o /usr/share/keyrings/static-php.gpg && \
echo "deb [signed-by=/usr/share/keyrings/static-php.gpg] https://deb.henderkes.com/ stable main" | sudo tee /etc/apt/sources.list.d/static-php.list && \
sudo apt update
sudo apt install frankenphp
# 安裝擴充功能：
sudo apt install php-zts-xdebug
# 如果擴充功能預設不可用，請使用 pie 安裝
sudo apt install php-zts-devel
sudo pie install asgrim/example-pie-extension --with-php-config=php-config-zts
```

### 使用方式

要提供目前目錄的內容，請執行：

```console
frankenphp php-server
```

您也可以使用以下指令執行命令列腳本：

```console
frankenphp php-cli /path/to/your/script.php
```

### Homebrew

FrankenPHP 也可以透過 [Homebrew](https://brew.sh) 套件安裝，適用於 macOS 和 Linux。

要安裝：

```console
brew install dunglas/frankenphp/frankenphp
```

要提供目前目錄的內容，請執行：

```console
frankenphp php-server
```

如果您需要擴充功能，需要使用 [pie](https://github.com/php/pie) 來安裝。

### Docker

或者，您也可以使用 [Docker 映像檔](https://frankenphp.dev/docs/docker/)：

```console
docker run -v .:/app/public \
    -p 80:80 -p 443:443 -p 443:443/udp \
    dunglas/frankenphp
```

前往 `https://localhost`，開始使用！

> [!TIP]
>
> 請勿嘗試使用 `https://127.0.0.1`。請使用 `https://localhost` 並接受自簽憑證。
> 使用 [`SERVER_NAME` 環境變數](docs/config.md#environment-variables) 來變更要使用的網域。

## 文件

- [經典模式](https://frankenphp.dev/docs/classic/)
- [工作模式](https://frankenphp.dev/docs/worker/)
- [Early Hints 支援（103 HTTP 狀態碼）](https://frankenphp.dev/docs/early-hints/)
- [即時功能](https://frankenphp.dev/docs/mercure/)
- [高效提供大型靜態檔案](https://frankenphp.dev/docs/x-sendfile/)
- [配置](https://frankenphp.dev/docs/config/)
- [使用 Go 編寫 PHP 擴充功能](https://frankenphp.dev/docs/extensions/)
- [Docker 映像檔](https://frankenphp.dev/docs/docker/)
- [部署到生產環境](https://frankenphp.dev/docs/production/)
- [效能最佳化](https://frankenphp.dev/docs/performance/)
- [建立**獨立**、可自行執行的 PHP 應用程式](https://frankenphp.dev/docs/embed/)
- [建立靜態執行檔](https://frankenphp.dev/docs/static/)
- [從原始碼編譯](https://frankenphp.dev/docs/compile/)
- [監控 FrankenPHP](https://frankenphp.dev/docs/metrics/)
- [Laravel 整合](https://frankenphp.dev/docs/laravel/)
- [已知問題](https://frankenphp.dev/docs/known-issues/)
- [示範應用程式（Symfony）和效能測試](https://github.com/dunglas/frankenphp-demo)
- [Go 函式庫文件](https://pkg.go.dev/github.com/dunglas/frankenphp)
- [貢獻與除錯](https://frankenphp.dev/docs/contributing/)

## 範例與專案範本

- [Symfony](https://github.com/dunglas/symfony-docker)
- [API Platform](https://api-platform.com/docs/symfony)
- [Laravel](https://frankenphp.dev/docs/laravel/)
- [Sulu](https://sulu.io/blog/running-sulu-with-frankenphp)
- [WordPress](https://github.com/StephenMiracle/frankenwp)
- [Drupal](https://github.com/dunglas/frankenphp-drupal)
- [Joomla](https://github.com/alexandreelise/frankenphp-joomla)
- [TYPO3](https://github.com/ochorocho/franken-typo3)
- [Magento2](https://github.com/ekino/frankenphp-magento2)
