# 貢獻指南

## 編譯 PHP

### 使用 Docker（Linux）

建立開發用 Docker 映像檔：

```console
docker build -t frankenphp-dev -f dev.Dockerfile .
docker run --cap-add=SYS_PTRACE --security-opt seccomp=unconfined -p 8080:8080 -p 443:443 -p 443:443/udp -v $PWD:/go/src/app -it frankenphp-dev
```

此映像檔包含常用的開發工具（Go、GDB、Valgrind、Neovim...），並使用以下 PHP 設定位置：

- php.ini：`/etc/frankenphp/php.ini` 預設提供開發預設設定的 php.ini 檔案。
- 額外配置檔案：`/etc/frankenphp/php.d/*.ini`
- PHP 擴充功能：`/usr/lib/frankenphp/modules/`

如果您的 Docker 版本低於 23.0，由於 dockerignore [模式問題](https://github.com/moby/moby/pull/42676)，建置將會失敗。請將目錄新增至 `.dockerignore`。

```patch
 !testdata/*.php
 !testdata/*.txt
+!caddy
+!internal
```

### 不使用 Docker（Linux 和 macOS）

[按照說明從原始碼編譯](https://frankenphp.dev/docs/compile/)，並傳遞 `--debug` 配置旗標。

## 執行測試套件

```console
go test -tags watcher -race -v ./...
```

## Caddy 模組

使用 FrankenPHP Caddy 模組建置 Caddy：

```console
cd caddy/frankenphp/
go build -tags watcher,brotli,nobadger,nomysql,nopgx
cd ../../
```

執行帶有 FrankenPHP Caddy 模組的 Caddy：

```console
cd testdata/
../caddy/frankenphp/frankenphp run
```

伺服器監聽於 `127.0.0.1:80`：

> [!NOTE]
> 如果您使用 Docker，您需要綁定容器的 80 埠或從容器內部執行

```console
curl -vk http://127.0.0.1/phpinfo.php
```

## 最小測試伺服器

建置最小測試伺服器：

```console
cd internal/testserver/
go build
cd ../../
```

執行測試伺服器：

```console
cd testdata/
../internal/testserver/testserver
```

伺服器監聽於 `127.0.0.1:8080`：

```console
curl -v http://127.0.0.1:8080/phpinfo.php
```

## 在本地建置 Docker 映像檔

列印 bake 計劃：

```console
docker buildx bake -f docker-bake.hcl --print
```

在本地為 amd64 建置 FrankenPHP 映像檔：

```console
docker buildx bake -f docker-bake.hcl --pull --load --set "*.platform=linux/amd64"
```

在本地為 arm64 建置 FrankenPHP 映像檔：

```console
docker buildx bake -f docker-bake.hcl --pull --load --set "*.platform=linux/arm64"
```

從頭開始為 arm64 和 amd64 建置 FrankenPHP 映像檔並推送至 Docker Hub：

```console
docker buildx bake -f docker-bake.hcl --pull --no-cache --push
```

## 使用靜態建置除錯分段錯誤

1. 從 GitHub 下載 FrankenPHP 的除錯版本執行檔，或建立包含除錯符號的自訂靜態建置：

   ```console
   docker buildx bake \
       --load \
       --set static-builder.args.DEBUG_SYMBOLS=1 \
       --set "static-builder.platform=linux/amd64" \
       static-builder
   docker cp $(docker create --name static-builder-musl dunglas/frankenphp:static-builder-musl):/go/src/app/dist/frankenphp-linux-$(uname -m) frankenphp
   ```

2. 用除錯版本的 FrankenPHP 執行檔替換您目前版本的 `frankenphp`
3. 照常啟動 FrankenPHP（或者，您可以直接使用 GDB 啟動 FrankenPHP：`gdb --args frankenphp run`）
4. 使用 GDB 附加到程序：

   ```console
   gdb -p `pidof frankenphp`
   ```

5. 如有必要，在 GDB shell 中輸入 `continue`
6. 讓 FrankenPHP 發生崩潰
7. 在 GDB shell 中輸入 `bt`
8. 複製輸出

## 在 GitHub Actions 中除錯分段錯誤

1. 開啟 `.github/workflows/tests.yml`
2. 啟用 PHP 除錯符號

   ```patch
       - uses: shivammathur/setup-php@v2
         # ...
         env:
           phpts: ts
   +       debug: true
   ```

3. 啟用 `tmate` 以連接到容器

   ```patch
       - name: Set CGO flags
         run: echo "CGO_CFLAGS=$(php-config --includes)" >> "$GITHUB_ENV"
   +   - run: |
   +       sudo apt install gdb
   +       mkdir -p /home/runner/.config/gdb/
   +       printf "set auto-load safe-path /\nhandle SIG34 nostop noprint pass" > /home/runner/.config/gdb/gdbinit
   +   - uses: mxschmitt/action-tmate@v3
   ```

4. 連接到容器
5. 開啟 `frankenphp.go`
6. 啟用 `cgosymbolizer`

   ```patch
   -	//_ "github.com/ianlancetaylor/cgosymbolizer"
   +	_ "github.com/ianlancetaylor/cgosymbolizer"
   ```

7. 下載模組：`go get`
8. 在容器中，您可以使用 GDB 等工具：

   ```console
   go test -tags watcher -c -ldflags=-w
   gdb --args frankenphp.test -test.run ^MyTest$
   ```

9. 當錯誤修復後，請還原所有這些變更

## 其他開發資源

- [uWSGI 中的 PHP 嵌入](https://github.com/unbit/uwsgi/blob/master/plugins/php/php_plugin.c)
- [NGINX Unit 中的 PHP 嵌入](https://github.com/nginx/unit/blob/master/src/nxt_php_sapi.c)
- [在 Go 中嵌入 PHP（go-php）](https://github.com/deuill/go-php)
- [在 Go 中嵌入 PHP（GoEmPHP）](https://github.com/mikespook/goemphp)
- [在 C++ 中嵌入 PHP](https://gist.github.com/paresy/3cbd4c6a469511ac7479aa0e7c42fea7)
- [Extending and Embedding PHP by Sara Golemon](https://books.google.fr/books?id=zMbGvK17_tYC&pg=PA254&lpg=PA254#v=onepage&q&f=false)
- [What the heck is TSRMLS_CC, anyway?](http://blog.golemon.com/2006/06/what-heck-is-tsrmlscc-anyway.html)
- [SDL bindings](https://pkg.go.dev/github.com/veandco/go-sdl2@v0.4.21/sdl#Main)

## Docker 相關資源

- [Bake 檔案定義](https://docs.docker.com/build/customize/bake/file-definition/)
- [`docker buildx build`](https://docs.docker.com/engine/reference/commandline/buildx_build/)

## 實用指令

```console
apk add strace util-linux gdb
strace -e 'trace=!futex,epoll_ctl,epoll_pwait,tgkill,rt_sigreturn' -p 1
```

## 翻譯文件

要將文件和網站翻譯成新語言，請按照以下步驟操作：

1. 在此儲存庫的 `docs/` 目錄中建立一個以該語言的 2 字元 ISO 代碼命名的新目錄
2. 將 `docs/` 目錄根目錄中的所有 `.md` 檔案複製到新目錄中（始終使用英文版本作為翻譯來源，因為它始終是最新的）
3. 將根目錄中的 `README.md` 和 `CONTRIBUTING.md` 檔案複製到新目錄
4. 翻譯檔案內容，但不要更改檔案名稱，也不要翻譯以 `> [!` 開頭的字串（這是 GitHub 的特殊標記）
5. 建立一個包含翻譯的 Pull Request
6. 在[網站儲存庫](https://github.com/dunglas/frankenphp-website/tree/main)中，複製並翻譯 `content/`、`data/` 和 `i18n/` 目錄中的翻譯檔案
7. 翻譯建立的 YAML 檔案中的值
8. 在網站儲存庫上開啟一個 Pull Request
