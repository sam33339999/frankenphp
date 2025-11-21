# 指標

當啟用 [Caddy 指標](https://caddyserver.com/docs/metrics)時，FrankenPHP 會公開以下指標：

- `frankenphp_total_threads`：PHP 執行緒的總數。
- `frankenphp_busy_threads`：目前正在處理請求的 PHP 執行緒數量（執行中的工作者始終消耗一個執行緒）。
- `frankenphp_queue_depth`：一般排隊請求的數量
- `frankenphp_total_workers{worker="[worker_name]"}`：工作者的總數。
- `frankenphp_busy_workers{worker="[worker_name]"}`：目前正在處理請求的工作者數量。
- `frankenphp_worker_request_time{worker="[worker_name]"}`：所有工作者處理請求所花費的時間。
- `frankenphp_worker_request_count{worker="[worker_name]"}`：所有工作者處理的請求數量。
- `frankenphp_ready_workers{worker="[worker_name]"}`：至少呼叫過一次 `frankenphp_handle_request` 的工作者數量。
- `frankenphp_worker_crashes{worker="[worker_name]"}`：工作者意外終止的次數。
- `frankenphp_worker_restarts{worker="[worker_name]"}`：工作者被刻意重新啟動的次數。
- `frankenphp_worker_queue_depth{worker="[worker_name]"}`：排隊請求的數量。

對於工作者指標，`[worker_name]` 佔位符會被 Caddyfile 中的工作者名稱替換，否則將使用工作檔案的絕對路徑。
