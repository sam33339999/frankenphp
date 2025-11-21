# PHP 應用程式作為獨立執行檔

FrankenPHP 具有將 PHP 應用程式的原始碼和資源嵌入到靜態、自包含執行檔中的能力。

透過這項功能，PHP 應用程式可以作為獨立執行檔分發，其中包含應用程式本身、PHP 直譯器和 Caddy（一個生產級的網頁伺服器）。

在 [Kévin 在 SymfonyCon 2023 的演講](https://dunglas.dev/2023/12/php-and-symfony-apps-as-standalone-binaries/)中了解更多關於此功能的資訊。

對於嵌入 Laravel 應用程式，[請閱讀此特定文件條目](laravel.md#laravel-apps-as-standalone-binaries)。

## 準備您的應用程式

在建立自包含執行檔之前，請確保您的應用程式已準備好嵌入。

例如，您可能想要：

- 安裝應用程式的生產相依項目
- 傾印自動載入器
- 啟用應用程式的生產模式（如果有）
- 刪除不需要的檔案，例如 `.git` 或測試，以減少最終執行檔的大小

例如，對於 Symfony 應用程式，您可以使用以下指令：

```console
# 匯出專案以擺脫 .git/ 等
mkdir $TMPDIR/my-prepared-app
git archive HEAD | tar -x -C $TMPDIR/my-prepared-app
cd $TMPDIR/my-prepared-app

# 設定適當的環境變數
echo APP_ENV=prod > .env.local
echo APP_DEBUG=0 >> .env.local

# 移除測試和其他不需要的檔案以節省空間
# 或者，在您的 .gitattributes 檔案中使用 export-ignore 屬性新增這些檔案
rm -Rf tests/

# 安裝相依項目
composer install --ignore-platform-reqs --no-dev -a

# 最佳化 .env
composer dump-env prod
```

### 自訂配置

要自訂[配置](config.md)，您可以將 `Caddyfile` 以及 `php.ini` 檔案放在
要嵌入的應用程式的主目錄中（在前面的範例中為 `$TMPDIR/my-prepared-app`）。

## 建立 Linux 執行檔

建立 Linux 執行檔的最簡單方法是使用我們提供的基於 Docker 的建置器。

1. 在您的應用程式儲存庫中建立一個名為 `static-build.Dockerfile` 的檔案：

   ```dockerfile
   FROM --platform=linux/amd64 dunglas/frankenphp:static-builder-gnu
   # 如果您打算在 musl-libc 系統上執行執行檔，請改用 static-builder-musl

   # 複製您的應用程式
   WORKDIR /go/src/app/dist/app
   COPY . .

   # 建置靜態執行檔
   WORKDIR /go/src/app/
   RUN EMBED=dist/app/ ./build-static.sh
   ```

   > [!CAUTION]
   >
   > 某些 `.dockerignore` 檔案（例如預設的 [Symfony Docker `.dockerignore`](https://github.com/dunglas/symfony-docker/blob/main/.dockerignore)）
   > 會忽略 `vendor/` 目錄和 `.env` 檔案。請務必在建置之前調整或移除 `.dockerignore` 檔案。

2. 建置：

   ```console
   docker build -t static-app -f static-build.Dockerfile .
   ```

3. 提取執行檔：

   ```console
   docker cp $(docker create --name static-app-tmp static-app):/go/src/app/dist/frankenphp-linux-x86_64 my-app ; docker rm static-app-tmp
   ```

生成的執行檔是目前目錄中名為 `my-app` 的檔案。

## 為其他作業系統建立執行檔

如果您不想使用 Docker，或想建立 macOS 執行檔，請使用我們提供的 shell 腳本：

```console
git clone https://github.com/php/frankenphp
cd frankenphp
EMBED=/path/to/your/app ./build-static.sh
```

生成的執行檔是 `dist/` 目錄中名為 `frankenphp-<os>-<arch>` 的檔案。

## 使用執行檔

就是這樣！`my-app` 檔案（或其他作業系統上的 `dist/frankenphp-<os>-<arch>`）包含您的自包含應用程式！

要啟動網頁應用程式，請執行：

```console
./my-app php-server
```

如果您的應用程式包含[工作腳本](worker.md)，請使用類似以下內容啟動工作者：

```console
./my-app php-server --worker public/index.php
```

要啟用 HTTPS（會自動建立 Let's Encrypt 憑證）、HTTP/2 和 HTTP/3，請指定要使用的網域名稱：

```console
./my-app php-server --domain localhost
```

您也可以執行嵌入在執行檔中的 PHP CLI 腳本：

```console
./my-app php-cli bin/console
```

## PHP 擴充功能

預設情況下，腳本將建置您專案的 `composer.json` 檔案所需的擴充功能（如果有）。
如果 `composer.json` 檔案不存在，則會建置預設擴充功能，如[靜態建置條目](static.md)中所述。

要自訂擴充功能，請使用 `PHP_EXTENSIONS` 環境變數。

## 自訂建置

[閱讀靜態建置文件](static.md)以了解如何自訂執行檔（擴充功能、PHP 版本...）。

## 分發執行檔

在 Linux 上，建立的執行檔使用 [UPX](https://upx.github.io) 進行壓縮。

在 Mac 上，要在傳送檔案之前減小檔案大小，您可以壓縮它。
我們建議使用 `xz`。
