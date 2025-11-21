# Laravel

## Docker

使用 FrankenPHP 提供 [Laravel](https://laravel.com) 網頁應用程式就像將專案掛載到官方 Docker 映像檔的 `/app` 目錄一樣簡單。

從您的 Laravel 應用程式的主目錄執行此指令：

```console
docker run -p 80:80 -p 443:443 -p 443:443/udp -v $PWD:/app dunglas/frankenphp
```

開始使用！

## 本地安裝

或者，您可以從本地機器使用 FrankenPHP 執行 Laravel 專案：

1. [下載與您的系統對應的執行檔](../#standalone-binary)
2. 將以下配置新增到 Laravel 專案根目錄中名為 `Caddyfile` 的檔案：

   ```caddyfile
   {
   	frankenphp
   }

   # 您的伺服器的網域名稱
   localhost {
   	# 將 webroot 設定為 public/ 目錄
   	root public/
   	# 啟用壓縮（選用）
   	encode zstd br gzip
   	# 從 public/ 目錄執行 PHP 檔案並提供資源
   	php_server {
   		try_files {path} index.php
   	}
   }
   ```

3. 從 Laravel 專案的根目錄啟動 FrankenPHP：`frankenphp run`

## Laravel Octane

可以透過 Composer 套件管理器安裝 Octane：

```console
composer require laravel/octane
```

安裝 Octane 後，您可以執行 `octane:install` Artisan 指令，該指令會將 Octane 的配置檔案安裝到您的應用程式中：

```console
php artisan octane:install --server=frankenphp
```

可以透過 `octane:frankenphp` Artisan 指令啟動 Octane 伺服器。

```console
php artisan octane:frankenphp
```

`octane:frankenphp` 指令可以接受以下選項：

- `--host`：伺服器應綁定的 IP 位址（預設：`127.0.0.1`）
- `--port`：伺服器應可用的埠（預設：`8000`）
- `--admin-port`：管理伺服器應可用的埠（預設：`2019`）
- `--workers`：應可用於處理請求的工作者數量（預設：`auto`）
- `--max-requests`：重新載入伺服器之前要處理的請求數量（預設：`500`）
- `--caddyfile`：FrankenPHP `Caddyfile` 檔案的路徑（預設：[Laravel Octane 中的存根 `Caddyfile`](https://github.com/laravel/octane/blob/2.x/src/Commands/stubs/Caddyfile)）
- `--https`：啟用 HTTPS、HTTP/2 和 HTTP/3，並自動產生和更新憑證
- `--http-redirect`：啟用 HTTP 到 HTTPS 重新導向（僅在傳遞 --https 時啟用）
- `--watch`：修改應用程式時自動重新載入伺服器
- `--poll`：在監視時使用檔案系統輪詢，以便透過網路監視檔案
- `--log-level`：使用原生 Caddy 記錄器記錄指定日誌層級或更高層級的訊息

> [!TIP]
> 要取得結構化的 JSON 日誌（在使用日誌分析解決方案時很有用），請明確傳遞 `--log-level` 選項。

另請參閱[如何在 Octane 中使用 Mercure](#mercure-support)。

在[官方文件](https://laravel.com/docs/octane)中了解更多關於 Laravel Octane 的資訊。

## Laravel 應用程式作為獨立執行檔

使用 [FrankenPHP 的應用程式嵌入功能](embed.md)，可以將 Laravel
應用程式作為獨立執行檔分發。

按照以下步驟將您的 Laravel 應用程式打包為 Linux 的獨立執行檔：

1. 在您的應用程式儲存庫中建立一個名為 `static-build.Dockerfile` 的檔案：

   ```dockerfile
   FROM --platform=linux/amd64 dunglas/frankenphp:static-builder-gnu
   # 如果您打算在 musl-libc 系統上執行執行檔，請改用 static-builder-musl

   # 複製您的應用程式
   WORKDIR /go/src/app/dist/app
   COPY . .

   # 移除測試和其他不需要的檔案以節省空間
   # 或者，將這些檔案新增到 .dockerignore 檔案
   RUN rm -Rf tests/

   # 複製 .env 檔案
   RUN cp .env.example .env
   # 變更 APP_ENV 和 APP_DEBUG 為生產就緒
   RUN sed -i'' -e 's/^APP_ENV=.*/APP_ENV=production/' -e 's/^APP_DEBUG=.*/APP_DEBUG=false/' .env

   # 如果需要，對您的 .env 檔案進行其他變更

   # 安裝相依項目
   RUN composer install --ignore-platform-reqs --no-dev -a

   # 建置靜態執行檔
   WORKDIR /go/src/app/
   RUN EMBED=dist/app/ ./build-static.sh
   ```

   > [!CAUTION]
   >
   > 某些 `.dockerignore` 檔案
   > 會忽略 `vendor/` 目錄和 `.env` 檔案。請務必在建置之前調整或移除 `.dockerignore` 檔案。

2. 建置：

   ```console
   docker build -t static-laravel-app -f static-build.Dockerfile .
   ```

3. 提取執行檔：

   ```console
   docker cp $(docker create --name static-laravel-app-tmp static-laravel-app):/go/src/app/dist/frankenphp-linux-x86_64 frankenphp ; docker rm static-laravel-app-tmp
   ```

4. 填充快取：

   ```console
   frankenphp php-cli artisan optimize
   ```

5. 執行資料庫遷移（如果有）：

   ```console
   frankenphp php-cli artisan migrate
   ```

6. 產生應用程式的密鑰：

   ```console
   frankenphp php-cli artisan key:generate
   ```

7. 啟動伺服器：

   ```console
   frankenphp php-server
   ```

您的應用程式現在已準備就緒！

在[應用程式嵌入](embed.md)文件中了解更多關於可用選項以及如何為其他作業系統建置執行檔的資訊。

### 變更儲存路徑

預設情況下，Laravel 將上傳的檔案、快取、日誌等儲存在應用程式的 `storage/` 目錄中。
這不適合嵌入式應用程式，因為每個新版本都會提取到不同的臨時目錄中。

設定 `LARAVEL_STORAGE_PATH` 環境變數（例如，在您的 `.env` 檔案中）或呼叫 `Illuminate\Foundation\Application::useStoragePath()` 方法以使用臨時目錄之外的目錄。

### Mercure 支援

[Mercure](https://mercure.rocks) 是為 Laravel 應用程式新增即時功能的好方法。
FrankenPHP 包含[開箱即用的 Mercure 支援](mercure.md)。

如果您不使用 [Octane](#laravel-octane)，請參閱 [Mercure 文件條目](mercure.md)。

如果您使用 Octane，可以透過將以下行新增到您的 `config/octane.php` 檔案來啟用 Mercure 支援：

```php
// ...

return [
    // ...

    'mercure' => [
        'anonymous' => true,
        'publisher_jwt' => '!ChangeThisMercureHubJWTSecretKey!',
        'subscriber_jwt' => '!ChangeThisMercureHubJWTSecretKey!',
    ],
];
```

您可以在此陣列中使用 [Mercure 支援的所有指令](https://mercure.rocks/docs/hub/config#directives)。

要發布和訂閱更新，我們建議使用 [Laravel Mercure Broadcaster](https://github.com/mvanduijker/laravel-mercure-broadcaster) 函式庫。
或者，請參閱 [Mercure 文件](mercure.md)以使用純 PHP 和 JavaScript 執行此操作。

### 使用獨立執行檔執行 Octane

甚至可以將 Laravel Octane 應用程式打包為獨立執行檔！

要執行此操作，請[正確安裝 Octane](#laravel-octane)，並按照[上一節](#laravel-apps-as-standalone-binaries)中描述的步驟操作。

然後，要透過 Octane 在工作模式下啟動 FrankenPHP，請執行：

```console
PATH="$PWD:$PATH" frankenphp php-cli artisan octane:frankenphp
```

> [!CAUTION]
>
> 為了使指令正常工作，獨立執行檔**必須**命名為 `frankenphp`，
> 因為 Octane 需要路徑中可用的名為 `frankenphp` 的程式。
