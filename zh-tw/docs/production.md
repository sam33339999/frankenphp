# 部署到生產環境

在本教學中，我們將學習如何使用 Docker Compose 在單一伺服器上部署 PHP 應用程式。

如果您使用 Symfony，建議閱讀 Symfony Docker 專案的「[部署到生產環境](https://github.com/dunglas/symfony-docker/blob/main/docs/production.md)」文件條目（它使用 FrankenPHP）。

如果您使用 API Platform（它也使用 FrankenPHP），請參考[框架的部署文件](https://api-platform.com/docs/deployment/)。

## 準備您的應用程式

首先，在 PHP 專案的根目錄中建立一個 `Dockerfile`：

```dockerfile
FROM dunglas/frankenphp

# 請務必將 "your-domain-name.example.com" 替換為您的網域名稱
ENV SERVER_NAME=your-domain-name.example.com
# 如果您想停用 HTTPS，請改用此值：
#ENV SERVER_NAME=:80

# 如果您的專案不使用 "public" 目錄作為網頁根目錄，您可以在此設定：
# ENV SERVER_ROOT=web/

# 啟用 PHP 生產設定
RUN mv "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini"

# 將專案的 PHP 檔案複製到 public 目錄
COPY . /app/public
# 如果您使用 Symfony 或 Laravel，需要改為複製整個專案：
#COPY . /app
```

請參考「[建立自訂 Docker 映像檔](docker.md)」以取得更多詳細資訊和選項，
並了解如何自訂配置、安裝 PHP 擴充功能和 Caddy 模組。

如果您的專案使用 Composer，
請務必將其包含在 Docker 映像檔中並安裝相依項目。

然後，新增一個 `compose.yaml` 檔案：

```yaml
services:
  php:
    image: dunglas/frankenphp
    restart: always
    ports:
      - "80:80" # HTTP
      - "443:443" # HTTPS
      - "443:443/udp" # HTTP/3
    volumes:
      - caddy_data:/data
      - caddy_config:/config

# Caddy 憑證和配置所需的 Volume
volumes:
  caddy_data:
  caddy_config:
```

> [!NOTE]
>
> 前面的範例適用於生產用途。
> 在開發中，您可能想要使用 volume、不同的 PHP 配置和不同的 `SERVER_NAME` 環境變數值。
>
> 請查看 [Symfony Docker](https://github.com/dunglas/symfony-docker) 專案
> （它使用 FrankenPHP），以取得使用多階段映像檔、
> Composer、額外 PHP 擴充功能等的更進階範例。

最後，如果您使用 Git，請提交這些檔案並推送。

## 準備伺服器

要在生產環境中部署應用程式，您需要一台伺服器。
在本教學中，我們將使用 DigitalOcean 提供的虛擬機器，但任何 Linux 伺服器都可以使用。
如果您已經有安裝了 Docker 的 Linux 伺服器，可以直接跳到[下一節](#configuring-a-domain-name)。

否則，使用[此聯盟連結](https://m.do.co/c/5d8aabe3ab80)取得 $200 的免費額度，建立帳戶，然後點擊「Create a Droplet」。
然後，在「Choose an image」部分下點擊「Marketplace」標籤，搜尋名為「Docker」的應用程式。
這將佈建一台已安裝最新版本 Docker 和 Docker Compose 的 Ubuntu 伺服器！

對於測試目的，最便宜的方案就足夠了。
對於實際生產使用，您可能需要選擇「general purpose」部分中的方案以符合您的需求。

![在 DigitalOcean 上使用 Docker 部署 FrankenPHP](digitalocean-droplet.png)

您可以保留其他設定的預設值，或根據需要調整它們。
不要忘記新增您的 SSH 金鑰或建立密碼，然後按「Finalize and create」按鈕。

然後，等待幾秒鐘，直到您的 Droplet 佈建完成。
當您的 Droplet 準備就緒時，使用 SSH 連接：

```console
ssh root@<droplet-ip>
```

## 配置網域名稱

在大多數情況下，您會想要將網域名稱與您的網站關聯。
如果您還沒有網域名稱，您需要透過註冊商購買一個。

然後為您的網域名稱建立一個指向伺服器 IP 位址的 `A` 類型 DNS 記錄：

```dns
your-domain-name.example.com.  IN  A     207.154.233.113
```

使用 DigitalOcean Domains 服務的範例（「Networking」>「Domains」）：

![在 DigitalOcean 上配置 DNS](digitalocean-dns.png)

> [!NOTE]
>
> Let's Encrypt（FrankenPHP 預設使用的服務，用於自動產生 TLS 憑證）不支援使用裸 IP 位址。使用網域名稱對於使用 Let's Encrypt 是必須的。

## 部署

使用 `git clone`、`scp` 或任何其他適合您需求的工具將專案複製到伺服器上。
如果您使用 GitHub，您可能想要使用[部署金鑰](https://docs.github.com/en/free-pro-team@latest/developers/overview/managing-deploy-keys#deploy-keys)。
部署金鑰也[受 GitLab 支援](https://docs.gitlab.com/ee/user/project/deploy_keys/)。

使用 Git 的範例：

```console
git clone git@github.com:<username>/<project-name>.git
```

進入包含您專案的目錄（`<project-name>`），並在生產模式下啟動應用程式：

```console
docker compose up --wait
```

您的伺服器已啟動並執行，HTTPS 憑證已為您自動產生。
前往 `https://your-domain-name.example.com` 開始使用！

> [!CAUTION]
>
> Docker 可能有快取層，請確保每次部署時都有正確的建置，或使用 `--no-cache` 選項重新建置專案以避免快取問題。

## 在多個節點上部署

如果您想在機器叢集上部署應用程式，可以使用 [Docker Swarm](https://docs.docker.com/engine/swarm/stack-deploy/)，
它與提供的 Compose 檔案相容。
要部署到 Kubernetes，請查看 [API Platform 提供的 Helm chart](https://api-platform.com/docs/deployment/kubernetes/)，它使用 FrankenPHP。
