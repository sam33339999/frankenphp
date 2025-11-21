# 使用 FrankenPHP 工作者

啟動您的應用程式一次並將其保留在記憶體中。
FrankenPHP 將在幾毫秒內處理傳入的請求。

## 啟動工作腳本

### Docker

將 `FRANKENPHP_CONFIG` 環境變數的值設定為 `worker /path/to/your/worker/script.php`：

```console
docker run \
    -e FRANKENPHP_CONFIG="worker /app/path/to/your/worker/script.php" \
    -v $PWD:/app \
    -p 80:80 -p 443:443 -p 443:443/udp \
    dunglas/frankenphp
```

### 獨立執行檔

使用 `php-server` 指令的 `--worker` 選項，使用工作者提供目前目錄的內容：

```console
frankenphp php-server --worker /path/to/your/worker/script.php
```

如果您的 PHP 應用程式[嵌入在執行檔中](embed.md)，您可以在應用程式的根目錄中新增自訂的 `Caddyfile`。
它將自動使用。

也可以使用 `--watch` 選項[在檔案變更時重新啟動工作者](config.md#watching-for-file-changes)。
以下指令將在 `/path/to/your/app/` 目錄或子目錄中以 `.php` 結尾的任何檔案被修改時觸發重新啟動：

```console
frankenphp php-server --worker /path/to/your/worker/script.php --watch="/path/to/your/app/**/*.php"
```

## Symfony Runtime

FrankenPHP 的工作模式由 [Symfony Runtime 元件](https://symfony.com/doc/current/components/runtime.html)支援。
要在工作者中啟動任何 Symfony 應用程式，請安裝 [PHP Runtime](https://github.com/php-runtime/runtime) 的 FrankenPHP 套件：

```console
composer require runtime/frankenphp-symfony
```

透過定義 `APP_RUNTIME` 環境變數以使用 FrankenPHP Symfony Runtime 來啟動您的應用程式伺服器：

```console
docker run \
    -e FRANKENPHP_CONFIG="worker ./public/index.php" \
    -e APP_RUNTIME=Runtime\\FrankenPhpSymfony\\Runtime \
    -v $PWD:/app \
    -p 80:80 -p 443:443 -p 443:443/udp \
    dunglas/frankenphp
```

## Laravel Octane

請參閱[專門文件](laravel.md#laravel-octane)。

## 自訂應用程式

以下範例展示如何在不依賴第三方函式庫的情況下建立自己的工作腳本：

```php
<?php
// public/index.php

// 當用戶端連線中斷時防止工作腳本終止
ignore_user_abort(true);

// 啟動您的應用程式
require __DIR__.'/vendor/autoload.php';

$myApp = new \App\Kernel();
$myApp->boot();

// 處理程式在迴圈外以獲得更好的效能（做更少的工作）
$handler = static function () use ($myApp) {
    try {
        // 當收到請求時呼叫，
        // 超全域變數、php://input 等會重設
        echo $myApp->handle($_GET, $_POST, $_COOKIE, $_FILES, $_SERVER);
    } catch (\Throwable $exception) {
        // `set_exception_handler` 只在工作腳本結束時呼叫，
        // 這可能不是您所期望的，所以在此捕獲並處理例外
        (new \MyCustomExceptionHandler)->handleException($exception);
    }
};

$maxRequests = (int)($_SERVER['MAX_REQUESTS'] ?? 0);
for ($nbRequests = 0; !$maxRequests || $nbRequests < $maxRequests; ++$nbRequests) {
    $keepRunning = \frankenphp_handle_request($handler);

    // 在傳送 HTTP 回應後做一些事情
    $myApp->terminate();

    // 呼叫垃圾收集器以減少在頁面產生過程中觸發它的機會
    gc_collect_cycles();

    if (!$keepRunning) break;
}

// 清理
$myApp->shutdown();
```

然後，啟動您的應用程式並使用 `FRANKENPHP_CONFIG` 環境變數配置您的工作者：

```console
docker run \
    -e FRANKENPHP_CONFIG="worker ./public/index.php" \
    -v $PWD:/app \
    -p 80:80 -p 443:443 -p 443:443/udp \
    dunglas/frankenphp
```

預設情況下，每個 CPU 啟動 2 個工作者。
您也可以配置要啟動的工作者數量：

```console
docker run \
    -e FRANKENPHP_CONFIG="worker ./public/index.php 42" \
    -v $PWD:/app \
    -p 80:80 -p 443:443 -p 443:443/udp \
    dunglas/frankenphp
```

### 在處理一定數量的請求後重新啟動工作者

由於 PHP 最初並非為長時間執行的程序設計，仍然有許多函式庫和舊程式碼會洩漏記憶體。
在工作模式下使用此類程式碼的解決方法是在處理一定數量的請求後重新啟動工作腳本：

前面的工作片段允許透過設定名為 `MAX_REQUESTS` 的環境變數來配置要處理的最大請求數量。

### 手動重新啟動工作者

雖然可以[在檔案變更時](config.md#watching-for-file-changes)重新啟動工作者，但也可以透過 [Caddy 管理 API](https://caddyserver.com/docs/api) 優雅地重新啟動所有工作者。如果在您的
[Caddyfile](config.md#caddyfile-config) 中啟用了管理，您可以像這樣使用簡單的 POST 請求 ping 重新啟動端點：

```console
curl -X POST http://localhost:2019/frankenphp/workers/restart
```

### 工作者失敗

如果工作腳本因非零退出代碼而崩潰，FrankenPHP 將使用指數退避策略重新啟動它。
如果工作腳本執行時間超過上次退避 \* 2，
它將不會懲罰工作腳本並再次重新啟動它。
但是，如果工作腳本在短時間內繼續因非零退出代碼失敗
（例如，腳本中有拼寫錯誤），FrankenPHP 將因錯誤而崩潰：`too many consecutive failures`。

可以在您的 [Caddyfile](config.md#caddyfile-config) 中使用 `max_consecutive_failures` 選項配置連續失敗的次數：

```caddyfile
frankenphp {
    worker {
        # ...
        max_consecutive_failures 10
    }
}
```

## 超全域變數行為

[PHP 超全域變數](https://www.php.net/manual/en/language.variables.superglobals.php)（`$_SERVER`、`$_ENV`、`$_GET`...）
行為如下：

- 在第一次呼叫 `frankenphp_handle_request()` 之前，超全域變數包含綁定到工作腳本本身的值
- 在呼叫 `frankenphp_handle_request()` 期間和之後，超全域變數包含從處理的 HTTP 請求產生的值，每次呼叫 `frankenphp_handle_request()` 都會變更超全域變數的值

要在回呼內存取工作腳本的超全域變數，您必須複製它們並將副本匯入到回呼的範圍中：

```php
<?php
// 在第一次呼叫 frankenphp_handle_request() 之前複製工作者的 $_SERVER 超全域變數
$workerServer = $_SERVER;

$handler = static function () use ($workerServer) {
    var_dump($_SERVER); // 與請求綁定的 $_SERVER
    var_dump($workerServer); // 工作腳本的 $_SERVER
};

// ...
```
