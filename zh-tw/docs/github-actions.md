# 使用 GitHub Actions

此儲存庫會在每個已批准的 Pull Request 或在您自己的 fork 上（設定後）建置並部署 Docker 映像檔到 [Docker Hub](https://hub.docker.com/r/dunglas/frankenphp)。

## 設定 GitHub Actions

在儲存庫設定中，在 secrets 底下，新增以下 secret：

- `REGISTRY_LOGIN_SERVER`：要使用的 Docker 登錄檔（例如 `docker.io`）。
- `REGISTRY_USERNAME`：用於登入登錄檔的使用者名稱（例如 `dunglas`）。
- `REGISTRY_PASSWORD`：用於登入登錄檔的密碼（例如存取金鑰）。
- `IMAGE_NAME`：映像檔的名稱（例如 `dunglas/frankenphp`）。

## 建置並推送映像檔

1. 建立 Pull Request 或推送到您的 fork。
2. GitHub Actions 會建置映像檔並執行任何測試。
3. 如果建置成功，映像檔將使用 `pr-x`（其中 `x` 是 PR 編號）作為標籤推送到登錄檔。

## 部署映像檔

1. 一旦 Pull Request 合併，GitHub Actions 會再次執行測試並建置新映像檔。
2. 如果建置成功，Docker 登錄檔中的 `main` 標籤將會更新。

## 發行版本

1. 在儲存庫中建立新標籤。
2. GitHub Actions 會建置映像檔並執行任何測試。
3. 如果建置成功，映像檔將使用標籤名稱作為標籤推送到登錄檔（例如將建立 `v1.2.3` 和 `v1.2`）。
4. `latest` 標籤也會更新。
