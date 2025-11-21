# 高效提供大型靜態檔案（`X-Sendfile`/`X-Accel-Redirect`）

通常，靜態檔案可以直接由網頁伺服器提供，
但有時在傳送它們之前需要執行一些 PHP 程式碼：
存取控制、統計、自訂 HTTP 標頭...

不幸的是，與直接使用網頁伺服器相比，使用 PHP 提供大型靜態檔案效率不高（記憶體超載、效能降低...）。

FrankenPHP 讓您在執行自訂 PHP 程式碼**之後**將靜態檔案的傳送委派給網頁伺服器。

為此，您的 PHP 應用程式只需定義一個包含要提供的檔案路徑的自訂 HTTP 標頭。FrankenPHP 會處理其餘部分。

此功能在 Apache 中稱為 **`X-Sendfile`**，在 NGINX 中稱為 **`X-Accel-Redirect`**。

在以下範例中，我們假設專案的文件根目錄是 `public/` 目錄。
我們想要使用 PHP 來提供儲存在 `public/` 目錄之外的檔案，
從名為 `private-files/` 的目錄。

## 配置

首先，將以下配置新增到您的 `Caddyfile` 以啟用此功能：

```patch
	root public/
	# ...

+	# Symfony、Laravel 和其他使用 Symfony HttpFoundation 元件的專案所需
+	request_header X-Sendfile-Type x-accel-redirect
+	request_header X-Accel-Mapping ../private-files=/private-files
+
+	intercept {
+		@accel header X-Accel-Redirect *
+		handle_response @accel {
+			root private-files/
+			rewrite * {resp.header.X-Accel-Redirect}
+			method * GET
+
+			# 移除 PHP 設定的 X-Accel-Redirect 標頭以提高安全性
+			header -X-Accel-Redirect
+
+			file_server
+		}
+	}

	php_server
```

## 純 PHP

將相對檔案路徑（從 `private-files/`）設定為 `X-Accel-Redirect` 標頭的值：

```php
header('X-Accel-Redirect: file.txt');
```

## 使用 Symfony HttpFoundation 元件的專案（Symfony、Laravel、Drupal...）

Symfony HttpFoundation [原生支援此功能](https://symfony.com/doc/current/components/http_foundation.html#serving-files)。
它將自動確定 `X-Accel-Redirect` 標頭的正確值並將其新增到回應中。

```php
use Symfony\Component\HttpFoundation\BinaryFileResponse;

BinaryFileResponse::trustXSendfileTypeHeader();
$response = new BinaryFileResponse(__DIR__.'/../private-files/file.txt');

// ...
```
