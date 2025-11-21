# 配置

FrankenPHP、Caddy 以及 [Mercure](mercure.md) 和 [Vulcain](https://vulcain.rocks) 模組可以使用 [Caddy 支援的格式](https://caddyserver.com/docs/getting-started#your-first-config)進行配置。

最常見的格式是 `Caddyfile`，這是一種簡單、易於閱讀的文字格式。
預設情況下，FrankenPHP 會在目前目錄中尋找 `Caddyfile`。
您可以使用 `-c` 或 `--config` 選項指定自訂路徑。

以下是提供 PHP 應用程式的最小 `Caddyfile`：

```caddyfile
# 要回應的主機名稱
localhost

# 選用，提供檔案的目錄，否則預設為目前目錄
#root public/
php_server
```

[FrankenPHP 儲存庫](https://github.com/php/frankenphp/blob/main/caddy/frankenphp/Caddyfile)中提供了一個更進階的 `Caddyfile`，啟用了更多功能並提供了便利的環境變數，
Docker 映像檔也包含此檔案。

PHP 本身可以[使用 `php.ini` 檔案](https://www.php.net/manual/en/configuration.file.php)進行配置。

根據您的安裝方法，FrankenPHP 和 PHP 直譯器將在下面描述的位置尋找配置檔案。

## Docker

FrankenPHP：

- `/etc/frankenphp/Caddyfile`：主要配置檔案
- `/etc/frankenphp/caddy.d/*.caddy`：自動載入的額外配置檔案

PHP：

- `php.ini`：`/usr/local/etc/php/php.ini`（預設不提供 `php.ini`）
- 額外配置檔案：`/usr/local/etc/php/conf.d/*.ini`
- PHP 擴充功能：`/usr/local/lib/php/extensions/no-debug-zts-<YYYYMMDD>/`
- 您應該複製 PHP 專案提供的官方範本：

```dockerfile
FROM dunglas/frankenphp

# 生產環境：
RUN cp $PHP_INI_DIR/php.ini-production $PHP_INI_DIR/php.ini

# 或開發環境：
RUN cp $PHP_INI_DIR/php.ini-development $PHP_INI_DIR/php.ini
```

## RPM 和 Debian 套件

FrankenPHP：

- `/etc/frankenphp/Caddyfile`：主要配置檔案
- `/etc/frankenphp/caddy.d/*.caddy`：自動載入的額外配置檔案

PHP：

- `php.ini`：`/etc/frankenphp/php.ini`（預設提供具有生產預設設定的 `php.ini` 檔案）
- 額外配置檔案：`/etc/frankenphp/php.d/*.ini`
- PHP 擴充功能：`/usr/lib/frankenphp/modules/`

## 靜態執行檔

FrankenPHP：

- 在目前工作目錄中：`Caddyfile`

PHP：

- `php.ini`：執行 `frankenphp run` 或 `frankenphp php-server` 的目錄，然後是 `/etc/frankenphp/php.ini`
- 額外配置檔案：`/etc/frankenphp/php.d/*.ini`
- PHP 擴充功能：無法載入，將它們打包到執行檔本身中
- 複製 [PHP 原始碼](https://github.com/php/php-src/)中提供的 `php.ini-production` 或 `php.ini-development` 之一。

## Caddyfile 配置

`php_server` 或 `php` [HTTP 指令](https://caddyserver.com/docs/caddyfile/concepts#directives)可以在站台區塊中使用，以提供您的 PHP 應用程式。

最小範例：

```caddyfile
localhost {
	# 啟用壓縮（選用）
	encode zstd br gzip
	# 在目前目錄中執行 PHP 檔案並提供資源
	php_server
}
```

您也可以使用[全域選項](https://caddyserver.com/docs/caddyfile/concepts#global-options) `frankenphp` 明確配置 FrankenPHP：

```caddyfile
{
	frankenphp {
		num_threads <num_threads> # 設定要啟動的 PHP 執行緒數量。預設：可用 CPU 數量的 2 倍。
		max_threads <num_threads> # 限制在執行時可以啟動的額外 PHP 執行緒數量。預設：num_threads。可以設定為 'auto'。
		max_wait_time <duration> # 設定請求在逾時之前可以等待空閒 PHP 執行緒的最長時間。預設：停用。
		php_ini <key> <value> # 設定 php.ini 指令。可以多次使用以設定多個指令。
		worker {
			file <path> # 設定工作腳本的路徑。
			num <num> # 設定要啟動的 PHP 執行緒數量，預設為可用 CPU 數量的 2 倍。
			env <key> <value> # 將額外的環境變數設定為給定的值。可以多次指定以設定多個環境變數。
			watch <path> # 設定要監視檔案變更的路徑。可以多次指定以監視多個路徑。
			name <name> # 設定工作者的名稱，用於日誌和指標。預設：工作檔案的絕對路徑
			max_consecutive_failures <num> # 設定工作者被視為不健康之前的最大連續失敗次數，-1 表示工作者將始終重新啟動。預設：6。
		}
	}
}

# ...
```

或者，您可以使用 `worker` 選項的單行簡短形式：

```caddyfile
{
	frankenphp {
		worker <file> <num>
	}
}

# ...
```

如果您在同一伺服器上提供多個應用程式，您也可以定義多個工作者：

```caddyfile
app.example.com {
    root /path/to/app/public
	php_server {
		root /path/to/app/public # 允許更好的快取
		worker index.php <num>
	}
}

other.example.com {
    root /path/to/other/public
	php_server {
		root /path/to/other/public
		worker index.php <num>
	}
}

# ...
```

使用 `php_server` 指令通常就是您所需要的，
但如果您需要完全控制，可以使用較低階的 `php` 指令。
`php` 指令將所有輸入傳遞給 PHP，而不是先檢查它是否為 PHP 檔案。
在[效能頁面](performance.md#try_files)中閱讀更多相關資訊。

使用 `php_server` 指令等同於以下配置：

```caddyfile
route {
	# 為目錄請求新增結尾斜線
	@canonicalPath {
		file {path}/index.php
		not path */
	}
	redir @canonicalPath {path}/ 308
	# 如果請求的檔案不存在，嘗試索引檔案
	@indexFiles file {
		try_files {path} {path}/index.php index.php
		split_path .php
	}
	rewrite @indexFiles {http.matchers.file.relative}
	# FrankenPHP!
	@phpFiles path *.php
	php @phpFiles
	file_server
}
```

`php_server` 和 `php` 指令具有以下選項：

```caddyfile
php_server [<matcher>] {
	root <directory> # 將站台的根資料夾設定為。預設：`root` 指令。
	split_path <delim...> # 設定用於將 URI 拆分為兩部分的子字串。第一個符合的子字串將用於將「路徑資訊」與路徑分開。第一部分將加上符合的子字串後綴，並將被假定為實際資源（CGI 腳本）名稱。第二部分將設定為 PATH_INFO 供腳本使用。預設：`.php`
	resolve_root_symlink false # 停用透過評估符號連結（如果存在）將 `root` 目錄解析為其實際值（預設啟用）。
	env <key> <value> # 將額外的環境變數設定為給定的值。可以多次指定以設定多個環境變數。
	file_server off # 停用內建的 file_server 指令。
	worker { # 建立特定於此伺服器的工作者。可以多次指定以建立多個工作者。
		file <path> # 設定工作腳本的路徑，可以是相對於 php_server 根目錄的路徑
		num <num> # 設定要啟動的 PHP 執行緒數量，預設為可用 CPU 數量的 2 倍
		name <name> # 設定工作者的名稱，用於日誌和指標。預設：工作檔案的絕對路徑。在 php_server 區塊中定義時始終以 m# 開頭。
		watch <path> # 設定要監視檔案變更的路徑。可以多次指定以監視多個路徑。
		env <key> <value> # 將額外的環境變數設定為給定的值。可以多次指定以設定多個環境變數。此工作者的環境變數也繼承自 php_server 父級，但可以在此處覆寫。
		match <path> # 將工作者符合到路徑模式。覆寫 try_files，只能在 php_server 指令中使用。
	}
	worker <other_file> <num> # 也可以像全域 frankenphp 區塊中一樣使用簡短形式。
}
```

### 監視檔案變更

由於工作者只啟動您的應用程式一次並將其保留在記憶體中，因此對 PHP 檔案的任何變更不會立即反映出來。

工作者可以透過 `watch` 指令在檔案變更時重新啟動。
這對於開發環境很有用。

```caddyfile
{
	frankenphp {
		worker {
			file  /path/to/app/public/worker.php
			watch
		}
	}
}
```

如果未指定 `watch` 目錄，它將回退為 `./**/*.{php,yaml,yml,twig,env}`，
這會監視執行 FrankenPHP 程序的目錄和子目錄中的所有 `.php`、`.yaml`、`.yml`、`.twig` 和 `.env` 檔案。您也可以透過
[shell 檔名模式](https://pkg.go.dev/path/filepath#Match)指定一個或多個目錄：

```caddyfile
{
	frankenphp {
		worker {
			file  /path/to/app/public/worker.php
			watch /path/to/app # 監視 /path/to/app 的所有子目錄中的所有檔案
			watch /path/to/app/*.php # 監視 /path/to/app 中以 .php 結尾的檔案
			watch /path/to/app/**/*.php # 監視 /path/to/app 和子目錄中的 PHP 檔案
			watch /path/to/app/**/*.{php,twig} # 監視 /path/to/app 和子目錄中的 PHP 和 Twig 檔案
		}
	}
}
```

- `**` 模式表示遞迴監視
- 目錄也可以是相對的（相對於啟動 FrankenPHP 程序的位置）
- 如果您定義了多個工作者，當檔案變更時，所有工作者都會重新啟動
- 請注意監視在執行時建立的檔案（如日誌），因為它們可能會導致不必要的工作者重新啟動。

檔案監視器基於 [e-dant/watcher](https://github.com/e-dant/watcher)。

## 將工作者符合到路徑

在傳統的 PHP 應用程式中，腳本總是放置在公開目錄中。
工作腳本也是如此，它們被視為任何其他 PHP 腳本。
如果您想將工作腳本放在公開目錄之外，可以透過 `match` 指令來實現。

`match` 指令是 `try_files` 的最佳化替代方案，僅在 `php_server` 和 `php` 內部可用。
以下範例將始終在公開目錄中提供檔案（如果存在），
否則將請求轉發給符合路徑模式的工作者。

```caddyfile
{
	frankenphp {
		php_server {
			worker {
				file /path/to/worker.php # 檔案可以在公開路徑之外
				match /api/* # 所有以 /api/ 開頭的請求將由此工作者處理
			}
		}
	}
}
```

## 環境變數

以下環境變數可用於在 `Caddyfile` 中注入 Caddy 指令，而無需修改它：

- `SERVER_NAME`：變更[要監聽的位址](https://caddyserver.com/docs/caddyfile/concepts#addresses)，提供的主機名稱也將用於生成的 TLS 憑證
- `SERVER_ROOT`：變更站台的根目錄，預設為 `public/`
- `CADDY_GLOBAL_OPTIONS`：注入[全域選項](https://caddyserver.com/docs/caddyfile/options)
- `FRANKENPHP_CONFIG`：在 `frankenphp` 指令下注入配置

與 FPM 和 CLI SAPI 一樣，環境變數預設會在 `$_SERVER` 超全域變數中公開。

[`variables_order` PHP 指令](https://www.php.net/manual/en/ini.core.php#ini.variables-order)的 `S` 值始終等同於 `ES`，無論 `E` 在此指令中的其他位置如何放置。

## PHP 配置

要載入[額外的 PHP 配置檔案](https://www.php.net/manual/en/configuration.file.php#configuration.file.scan)，
可以使用 `PHP_INI_SCAN_DIR` 環境變數。
設定後，PHP 將載入給定目錄中所有副檔名為 `.ini` 的檔案。

您也可以在 `Caddyfile` 中使用 `php_ini` 指令變更 PHP 配置：

```caddyfile
{
    frankenphp {
        php_ini memory_limit 256M

        # 或

        php_ini {
            memory_limit 256M
            max_execution_time 15
        }
    }
}
```

### 停用 HTTPS

預設情況下，FrankenPHP 會自動為所有主機名稱（包括 `localhost`）啟用 HTTPS。
如果您想停用 HTTPS（例如在開發環境中），可以將 `SERVER_NAME` 環境變數設定為 `http://` 或 `:80`：

或者，您可以使用 [Caddy 文件](https://caddyserver.com/docs/automatic-https#activation)中描述的所有其他方法。

如果您想使用 HTTPS 搭配 `127.0.0.1` IP 位址而不是 `localhost` 主機名稱，請閱讀[已知問題](known-issues.md#using-https127001-with-docker)部分。

### 全雙工（HTTP/1）

使用 HTTP/1.x 時，可能需要啟用全雙工模式，以允許在讀取整個主體之前寫入回應。（例如：[Mercure](mercure.md)、WebSocket、伺服器發送事件等）

這是一個需要新增到 `Caddyfile` 中全域選項的選用配置：

```caddyfile
{
  servers {
    enable_full_duplex
  }
}
```

> [!CAUTION]
>
> 啟用此選項可能會導致不支援全雙工的舊 HTTP/1.x 用戶端死鎖。
> 這也可以使用 `CADDY_GLOBAL_OPTIONS` 環境配置來配置：

```sh
CADDY_GLOBAL_OPTIONS="servers {
  enable_full_duplex
}"
```

您可以在 [Caddy 文件](https://caddyserver.com/docs/caddyfile/options#enable-full-duplex)中找到有關此設定的更多資訊。

## 啟用除錯模式

使用 Docker 映像檔時，將 `CADDY_GLOBAL_OPTIONS` 環境變數設定為 `debug` 以啟用除錯模式：

```console
docker run -v $PWD:/app/public \
    -e CADDY_GLOBAL_OPTIONS=debug \
    -p 80:80 -p 443:443 -p 443:443/udp \
    dunglas/frankenphp
```
