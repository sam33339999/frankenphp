# 效能

預設情況下，FrankenPHP 嘗試在效能和易用性之間提供良好的折衷。
然而，透過適當的配置可以大幅提升效能。

## 執行緒和工作者數量

預設情況下，FrankenPHP 啟動的執行緒和工作者（在工作模式下）數量是可用 CPU 數量的 2 倍。

適當的值在很大程度上取決於您的應用程式如何編寫、它的功能以及您的硬體。
我們強烈建議變更這些值。為了最佳的系統穩定性，建議 `num_threads` x `memory_limit` < `available_memory`。

要找到正確的值，最好執行模擬真實流量的負載測試。
[k6](https://k6.io) 和 [Gatling](https://gatling.io) 是很好的工具。

要配置執行緒數量，請使用 `php_server` 和 `php` 指令的 `num_threads` 選項。
要變更工作者數量，請使用 `frankenphp` 指令的 `worker` 部分的 `num` 選項。

### `max_threads`

雖然確切了解您的流量情況總是更好，但實際應用程式往往更
不可預測。`max_threads` [配置](config.md#caddyfile-config)允許 FrankenPHP 在執行時自動產生額外的執行緒，最多達到指定的限制。
`max_threads` 可以幫助您找出需要多少執行緒來處理流量，並可以使伺服器對延遲峰值更具彈性。
如果設定為 `auto`，限制將根據 `php.ini` 中的 `memory_limit` 估計。如果無法這樣做，
`auto` 將預設為 2x `num_threads`。請記住，`auto` 可能會嚴重低估所需的執行緒數量。
`max_threads` 類似於 PHP FPM 的 [pm.max_children](https://www.php.net/manual/en/install.fpm.configuration.php#pm.max-children)。主要區別在於 FrankenPHP 使用執行緒而不是
程序，並根據需要自動在不同的工作腳本和「經典模式」之間委派它們。

## 工作模式

啟用[工作模式](worker.md)可以顯著提升效能，
但您的應用程式必須適應此模式：
您需要建立一個工作腳本並確保應用程式不會洩漏記憶體。

## 不要使用 musl

官方 Docker 映像檔的 Alpine Linux 變體和我們提供的預設執行檔使用 [musl libc](https://musl.libc.org)。

PHP 在使用這個替代 C 函式庫而不是傳統的 GNU 函式庫時已知[較慢](https://gitlab.alpinelinux.org/alpine/aports/-/issues/14381)，
特別是在以 ZTS 模式（執行緒安全）編譯時，這是 FrankenPHP 所需的。在大量執行緒環境中，差異可能很顯著。

此外，[某些錯誤只在使用 musl 時發生](https://github.com/php/php-src/issues?q=sort%3Aupdated-desc+is%3Aissue+is%3Aopen+label%3ABug+musl)。

在生產環境中，我們建議使用與 glibc 連結的 FrankenPHP，並使用適當的最佳化層級編譯。

這可以透過使用 Debian Docker 映像檔、使用我們維護者的 [.deb](https://debs.henderkes.com) 或 [.rpm](https://rpms.henderkes.com) 套件，或透過[從原始碼編譯 FrankenPHP](compile.md) 來實現。

## Go 執行時配置

FrankenPHP 使用 Go 編寫。

一般來說，Go 執行時不需要任何特殊配置，但在某些情況下，
特定配置可以提升效能。

您可能想要將 `GODEBUG` 環境變數設定為 `cgocheck=0`（這是 FrankenPHP Docker 映像檔中的預設值）。

如果您在容器（Docker、Kubernetes、LXC...）中執行 FrankenPHP 並限制容器的可用記憶體，
請將 `GOMEMLIMIT` 環境變數設定為可用的記憶體量。

有關更多詳細資訊，[Go 文件專門討論此主題的頁面](https://pkg.go.dev/runtime#hdr-Environment_Variables)是充分利用執行時的必讀內容。

## `file_server`

預設情況下，`php_server` 指令會自動設定一個檔案伺服器來
提供儲存在根目錄中的靜態檔案（資源）。

此功能很方便，但有成本。
要停用它，請使用以下配置：

```caddyfile
php_server {
    file_server off
}
```

## `try_files`

除了靜態檔案和 PHP 檔案，`php_server` 還會嘗試提供應用程式的索引
和目錄索引檔案（`/path/` -> `/path/index.php`）。如果您不需要目錄索引，
您可以透過明確定義 `try_files` 來停用它們，如下所示：

```caddyfile
php_server {
    try_files {path} index.php
    root /root/to/your/app # 在此明確新增 root 允許更好的快取
}
```

這可以顯著減少不必要的檔案操作數量。

另一種 0 個不必要檔案系統操作的方法是改用 `php` 指令，並透過路徑將
檔案與 PHP 分開。如果您的整個應用程式由一個入口檔案提供服務，此方法效果很好。
以下是提供 `/assets` 資料夾後面的靜態檔案的範例[配置](config.md#caddyfile-config)：

```caddyfile
route {
    @assets {
        path /assets/*
    }

    # /assets 後面的所有內容由檔案伺服器處理
    file_server @assets {
        root /root/to/your/app
    }

    # 不在 /assets 中的所有內容由您的索引或工作 PHP 檔案處理
    rewrite index.php
    php {
        root /root/to/your/app # 在此明確新增 root 允許更好的快取
    }
}
```

## 佔位符

您可以在 `root` 和 `env` 指令中使用[佔位符](https://caddyserver.com/docs/conventions#placeholders)。
然而，這會阻止快取這些值，並帶來顯著的效能成本。

如果可能，請避免在這些指令中使用佔位符。

## `resolve_root_symlink`

預設情況下，如果文件根目錄是符號連結，FrankenPHP 會自動解析它（這對於 PHP 正常工作是必要的）。
如果文件根目錄不是符號連結，您可以停用此功能。

```caddyfile
php_server {
    resolve_root_symlink false
}
```

如果 `root` 指令包含[佔位符](https://caddyserver.com/docs/conventions#placeholders)，這將提升效能。
在其他情況下，增益將微不足道。

## 日誌

日誌記錄顯然非常有用，但根據定義，
它需要 I/O 操作和記憶體分配，這會大大降低效能。
確保您正確[設定日誌層級](https://caddyserver.com/docs/caddyfile/options#log)，
並且只記錄必要的內容。

## PHP 效能

FrankenPHP 使用官方 PHP 直譯器。
所有常用的 PHP 相關效能最佳化都適用於 FrankenPHP。

特別是：

- 檢查 [OPcache](https://www.php.net/manual/en/book.opcache.php) 是否已安裝、啟用並正確配置
- 啟用 [Composer 自動載入器最佳化](https://getcomposer.org/doc/articles/autoloader-optimization.md)
- 確保 `realpath` 快取對於您的應用程式需求足夠大
- 使用[預載入](https://www.php.net/manual/en/opcache.preloading.php)

有關更多詳細資訊，請閱讀[專門的 Symfony 文件條目](https://symfony.com/doc/current/performance.html)
（即使您不使用 Symfony，大多數提示也很有用）。

## 分割執行緒池

應用程式與慢速外部服務互動是很常見的，例如
在高負載下往往不可靠或始終需要 10 秒以上才能回應的 API。
在這種情況下，分割執行緒池以擁有專用的「慢速」池可能是有益的。
這可以防止慢速端點消耗所有伺服器資源/執行緒，並
限制對慢速端點的請求並行數，類似於
連接池。

```caddyfile
{
    frankenphp {
        max_threads 100 # 所有工作者共享最多 100 個執行緒
    }
}

example.com {
    php_server {
        root /app/public # 您應用程式的根目錄
        worker index.php {
            match /slow-endpoint/* # 路徑為 /slow-endpoint/* 的所有請求由此執行緒池處理
            num 10 # 符合 /slow-endpoint/* 的請求最少 10 個執行緒
        }
        worker index.php {
            match * # 所有其他請求分別處理
            num 20 # 其他請求最少 20 個執行緒，即使慢速端點開始掛起
        }
    }
}
```

一般來說，透過使用相關機制（如訊息佇列）以非同步方式處理非常慢的端點也是明智的。
