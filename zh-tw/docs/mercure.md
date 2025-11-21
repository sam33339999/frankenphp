# 即時功能

FrankenPHP 內建了 [Mercure](https://mercure.rocks) Hub！
Mercure 允許您將即時事件推送到所有連接的裝置：它們將立即接收 JavaScript 事件。

這是 WebSocket 的便利替代方案，使用簡單且所有現代網頁瀏覽器都原生支援！

![Mercure](mercure-hub.png)

## 啟用 Mercure

Mercure 支援預設為停用。
以下是同時啟用 FrankenPHP 和 Mercure Hub 的最小 `Caddyfile` 範例：

```caddyfile
# 要回應的主機名稱
localhost

mercure {
    # 用於簽署發佈者 JWT 令牌的密鑰
    publisher_jwt !ChangeThisMercureHubJWTSecretKey!
    # 允許匿名訂閱者（無 JWT）
    anonymous
}

root public/
php_server
```

> [!TIP]
>
> [Docker 映像檔](docker.md)提供的[範例 `Caddyfile`](https://github.com/php/frankenphp/blob/main/caddy/frankenphp/Caddyfile)
> 已經包含了一個帶有便利環境變數的註解 Mercure 配置來配置它。
>
> 取消註解 `/etc/frankenphp/Caddyfile` 中的 Mercure 部分以啟用它。

## 訂閱更新

預設情況下，Mercure Hub 可在 FrankenPHP 伺服器的 `/.well-known/mercure` 路徑上使用。
要訂閱更新，請使用原生的 [`EventSource`](https://developer.mozilla.org/docs/Web/API/EventSource) JavaScript 類別：

```html
<!-- public/index.html -->
<!doctype html>
<title>Mercure Example</title>
<script>
  const eventSource = new EventSource("/.well-known/mercure?topic=my-topic");
  eventSource.onmessage = function (event) {
    console.log("New message:", event.data);
  };
</script>
```

## 發布更新

### 使用 `mercure_publish()`

FrankenPHP 提供了一個便利的 `mercure_publish()` 函式來向內建的 Mercure Hub 發布更新：

```php
<?php
// public/publish.php

$updateID = mercure_publish('my-topic',  json_encode(['key' => 'value']));

// 寫入 FrankenPHP 的日誌
error_log("update $updateID published", 4);
```

完整的函式簽章是：

```php
/**
 * @param string|string[] $topics
 */
function mercure_publish(string|array $topics, string $data = '', bool $private = false, ?string $id = null, ?string $type = null, ?int $retry = null): string {}
```

### 使用 `file_get_contents()`

要向連接的訂閱者發送更新，請使用 `topic` 和 `data` 參數向 Mercure Hub 發送經過身分驗證的 POST 請求：

```php
<?php
// public/publish.php

const JWT = 'eyJhbGciOiJIUzI1NiJ9.eyJtZXJjdXJlIjp7InB1Ymxpc2giOlsiKiJdfX0.PXwpfIGng6KObfZlcOXvcnWCJOWTFLtswGI5DZuWSK4';

$updateID = file_get_contents('https://localhost/.well-known/mercure', context: stream_context_create(['http' => [
    'method'  => 'POST',
    'header'  => "Content-type: application/x-www-form-urlencoded\r\nAuthorization: Bearer " . JWT,
    'content' => http_build_query([
        'topic' => 'my-topic',
        'data' => json_encode(['key' => 'value']),
    ]),
]]));

// 寫入 FrankenPHP 的日誌
error_log("update $updateID published", 4);
```

在 `Caddyfile` 中作為 `mercure.publisher_jwt` 選項參數傳遞的金鑰必須用於簽署 `Authorization` 標頭中使用的 JWT 令牌。

JWT 必須包含一個 `mercure` 宣告，其中包含您想要發布的主題的 `publish` 權限。
請參閱[關於授權的 Mercure 文件](https://mercure.rocks/spec#publishers)。

要產生您自己的令牌，您可以使用[此 jwt.io 連結](https://www.jwt.io/#token=eyJhbGciOiJIUzI1NiJ9.eyJtZXJjdXJlIjp7InB1Ymxpc2giOlsiKiJdfX0.PXwpfIGng6KObfZlcOXvcnWCJOWTFLtswGI5DZuWSK4)，
但對於生產應用程式，建議使用受信任的 [JWT 函式庫](https://www.jwt.io/libraries?programming_language=php)動態產生的短期令牌。

### 使用 Symfony Mercure

或者，您可以使用 [Symfony Mercure 元件](https://symfony.com/components/Mercure)，一個獨立的 PHP 函式庫。

此函式庫處理 JWT 產生、更新發布以及訂閱者基於 Cookie 的授權。

首先，使用 Composer 安裝函式庫：

```console
composer require symfony/mercure lcobucci/jwt
```

然後，您可以像這樣使用它：

```php
<?php
// public/publish.php

require __DIR__ . '/../vendor/autoload.php';

const JWT_SECRET = '!ChangeThisMercureHubJWTSecretKey!'; // 必須與 Caddyfile 中的 mercure.publisher_jwt 相同

// 設定 JWT 令牌提供者
$jwFactory = new \Symfony\Component\Mercure\Jwt\LcobucciFactory(JWT_SECRET);
$provider = new \Symfony\Component\Mercure\Jwt\FactoryTokenProvider($jwFactory, publish: ['*']);

$hub = new \Symfony\Component\Mercure\Hub('https://localhost/.well-known/mercure', $provider);
// 序列化更新，並將其發送到 Hub，Hub 會將其廣播給用戶端
$updateID = $hub->publish(new \Symfony\Component\Mercure\Update('my-topic', json_encode(['key' => 'value'])));

// 寫入 FrankenPHP 的日誌
error_log("update $updateID published", 4);
```

Mercure 也原生支援：

- [Laravel](laravel.md#mercure-support)
- [Symfony](https://symfony.com/doc/current/mercure.html)
- [API Platform](https://api-platform.com/docs/core/mercure/)
