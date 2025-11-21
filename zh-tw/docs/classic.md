# 使用經典模式

無需任何額外配置，FrankenPHP 即可在經典模式下運作。在此模式下，FrankenPHP 的運作方式就像傳統的 PHP 伺服器，直接提供 PHP 檔案。這使其成為 PHP-FPM 或 Apache with mod_php 的無縫替代方案。

與 Caddy 類似，FrankenPHP 接受無限數量的連線，並使用[固定數量的執行緒](config.md#caddyfile-config)來提供服務。接受和排隊的連線數量僅受可用系統資源的限制。
PHP 執行緒池以固定數量的執行緒運作，這些執行緒在啟動時初始化，類似於 PHP-FPM 的靜態模式。也可以讓執行緒[在執行時自動擴展](performance.md#max_threads)，類似於 PHP-FPM 的動態模式。

排隊的連線將無限期等待，直到有 PHP 執行緒可用來提供服務。為避免這種情況，您可以在 FrankenPHP 的全域配置中使用 max_wait_time [配置](config.md#caddyfile-config)，以限制請求在被拒絕之前可以等待空閒 PHP 執行緒的時間。
此外，您還可以在 Caddy 中設定合理的[寫入逾時](https://caddyserver.com/docs/caddyfile/options#timeouts)。

每個 Caddy 實例只會啟動一個 FrankenPHP 執行緒池，該執行緒池將在所有 `php_server` 區塊之間共享。
