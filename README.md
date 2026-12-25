# acme_cert.sh —— SSL 证书自动化管理脚本

基于 [acme.sh](https://github.com/acmesh-official/acme.sh) 的 Let's Encrypt 证书申请 / 安装 / 自动续期工具。

- **多 DNS 服务商**：Cloudflare、阿里云、DNSPod、腾讯云、华为云、Route 53 等 14 家 + 手动模式
- **首次运行向导**：除了 API 凭据，还会引导填写邮箱、证书目录、续期命令和域名组
- **交互 / 非交互双模式**：手工运维直接跑，CI 用 `-y` + 参数跑
- **签发结果可预期**：默认不强制重签（不烧 Let's Encrypt 限额），支持 `--staging` 测试环境
- **配置集中持久化**：一个 600 权限的 `config.conf`，域名组按行记录、自动去重
- **1.x 配置自动迁移**：老的 `token.cfg` / `email.cfg` / `configdir.cfg` / `domains.cfg` 无需手动搬

---

## 快速开始

```bash
curl -fsSL https://acme.kuwi.net | bash
```

> 脚本会下载到当前目录，之后再来（续期、加域名组、换 CA）直接跑本地文件即可，不必再走网络：

```bash
./acme_cert.sh
```

### 备用
```bash
curl -fsSL https://gitee.com/kuwinet/acme-cf-cert/raw/main/install.sh | bash
```
```bash
curl -fsSL https://raw.githubusercontent.com/KuwiNet/acme-cf-cert/main/install.sh | bash
```

首次运行会依次询问（输入凭据时不回显）：

1. **DNS 服务商**（编号选择，默认 Cloudflare）
2. **服务商凭据**（如 Cloudflare 的 `CF_Token`，只问必填项，可选项可留空）
3. **管理员邮箱**（Let's Encrypt 到期提醒用，任意有效邮箱）
4. **证书保存目录**（默认 `/root/cert`，非 root 用户默认 `$HOME/cert`）
5. **证书更新后执行的命令**（如 `nginx -s reload`，可留空）
6. **域名组**（第一个为主域名，可再填其他域名 / 通配符）

之后每次运行会直接复用配置，只让你选择要处理的域名组。

---

## 支持的服务商

`-p/--provider` 取值、对应 acme.sh 的 dnsapi 脚本、以及需要填写的凭据变量：

| `--provider` | 服务商 | acme.sh dnsapi | 必填凭据 | 可选凭据 |
|---|---|---|---|---|
| `cloudflare` | Cloudflare | `dns_cf` | `CF_Token` | `CF_Account_ID` `CF_Zone_ID` |
| `aliyun` | 阿里云 DNS | `dns_ali` | `Ali_Key` `Ali_Secret` | - |
| `dnspod` | DNSPod（dnspod.cn） | `dns_dp` | `DP_Id` `DP_Key` | - |
| `tencent` | 腾讯云 DNSPod（API3） | `dns_tencent` | `Tencent_SecretId` `Tencent_SecretKey` | - |
| `huaweicloud` | 华为云 DNS | `dns_huaweicloud` | `HUAWEICLOUD_Username` `HUAWEICLOUD_Password` | `HUAWEICLOUD_DomainName` `HUAWEICLOUD_Region` |
| `aws` | AWS Route 53 | `dns_aws` | `AWS_ACCESS_KEY_ID` `AWS_SECRET_ACCESS_KEY` | `AWS_DNS_SLOWRATE` |
| `digitalocean` | DigitalOcean | `dns_dgon` | `DO_API_KEY` | - |
| `vultr` | Vultr | `dns_vultr` | `VULTR_API_KEY` | - |
| `linode` | Linode / Akamai | `dns_linode_v4` | `LINODE_V4_API_KEY` | - |
| `godaddy` | GoDaddy | `dns_gd` | `GD_Key` `GD_Secret` | - |
| `namecheap` | Namecheap | `dns_namecheap` | `NAMECHEAP_USERNAME` `NAMECHEAP_API_KEY` | `NAMECHEAP_SOURCEIP` |
| `namesilo` | NameSilo | `dns_namesilo` | `Namesilo_Key` | - |
| `cloudns` | ClouDNS | `dns_cloudns` | `CLOUDNS_AUTH_ID` `CLOUDNS_AUTH_PASSWORD` | `CLOUDNS_SUB_AUTH_ID` |
| `porkbun` | Porkbun | `dns_porkbun` | `PORKBUN_API_KEY` `PORKBUN_SECRET_API_KEY` | - |
| `manual` | 手动 DNS（任意服务商/自建 DNS） | 手工验证 | - | - |

### 多个服务商并存

凭据是**按服务商分别保存**的，同一个配置文件里可以同时存好几家的凭据；域名组可以各自指定服务商，互不影响。

```bash
# 组 1 用 Cloudflare
./acme_cert.sh -p cloudflare --cred CF_Token=xxx -d "example.com,*.example.com" -e me@x.com -y
# 组 2 用阿里云（CF 的凭据不会被清掉）
./acme_cert.sh -p aliyun --cred Ali_Key=xxx --cred Ali_Secret=yyy -d "shop.com" -e me@x.com -y
# 之后改绑第 1 组
./acme_cert.sh --bind 1 -p dnspod --cred DP_Id=xxx --cred DP_Key=yyy
```

- `-d` 和 `-p` 一起用：把新建的域名组绑到该服务商；只用 `-d`，该组沿用**默认服务商**。
- `--bind N -p NAME`：改绑已有组（`N` 就是 `--list` 里的编号，也可以直接写域名）。此模式下 `-p` 只表示目标服务商，**不改默认服务商**。
- `--renew` 会逐组按各自的服务商续期；`--list` 表格里每个组都带服务商列。
- 自动续期的凭据由 acme.sh 存在各自证书目录里，混用服务商不影响 acme.sh 的定时任务；`manual` 组例外，仍需人工重签。
- 想一次性清掉所有服务商凭据用 `--clean-auth`。

### 自建服务商（不内置也能用）

acme.sh 自带 200+ 家 dnsapi（名字见 [dnsapi 目录](https://github.com/acmesh-official/acme.sh/tree/master/dnsapi)），脚本没内置的可以运行时注册，不用改代码：

```bash
# 注册：名称默认取 dns_ 后面的部分（这里叫 myprov）
./acme_cert.sh --dnsapi dns_myprov --cred MY_API_KEY=xxx --cred-optional MY_REGION

# 之后就和内置服务商一样用
./acme_cert.sh -p myprov -d "example.com,*.example.com"
```

- `--cred KEY=VALUE`：必填变量，值同时写入配置（可重复）
- `--cred-optional KEY[=VALUE]`：可选变量，只登记变量名即可
- `--add-provider NAME --label "显示名"`：自定义名称/显示名（`--dnsapi` 可省，但首次注册必须给）
- `--providers` 查看全部（自建的会带 `*`），`--remove-provider NAME` 移除
- 自建服务商的 dnsapi 脚本要自己放进 `~/.acme.sh/dnsapi/`（`--update-acme` 不会装上它）

---

## 命令

| 命令 | 说明 |
|---|---|
| `./acme_cert.sh` | 交互式申请证书（首次运行自动进入配置向导） |
| `./acme_cert.sh --issue` | 申请 / 安装证书（默认命令） |
| `./acme_cert.sh --list` | 查看配置、域名组、已装证书到期时间 |
| `./acme_cert.sh --status` | 同 `--list`，并显示 acme.sh 内部证书清单与下次续期时间 |
| `./acme_cert.sh --renew` | 续期所有域名组（默认只续快到期的，`-f` 强制） |
| `./acme_cert.sh --config` | 重新进入配置向导（改服务商/凭据/邮箱/目录/密钥/CA） |
| `./acme_cert.sh --check` | 环境自检（依赖、acme.sh、dnsapi、配置、证书到期） |
| `./acme_cert.sh --update-acme` | 升级 acme.sh 客户端 |
| `./acme_cert.sh --update` | 更新本脚本（Gitee 镜像优先、GitHub raw 回退，校验后覆盖并留 `.bak`） |
| `./acme_cert.sh --clean` | 交互式清理配置 |
| `./acme_cert.sh --clean-all` | 清除全部配置（加 `-y` 不再确认） |
| `./acme_cert.sh --clean-auth` | 仅清除 DNS 凭据（`--clean-token` 为兼容别名） |
| `./acme_cert.sh --clean-domains` | 仅清除域名组 |
| `./acme_cert.sh --clean-email` | 仅清除邮箱 |
| `./acme_cert.sh --clean-certdir` | 仅清除证书目录设置 |
| `./acme_cert.sh --help` / `-h` | 帮助 |
| `./acme_cert.sh --providers` | 列出内置 + 自建的 DNS 服务商及其凭据变量 |
| `./acme_cert.sh --add-provider NAME --dnsapi dns_xxx` | 注册自建服务商（凭据用 `--cred` 一起给） |
| `./acme_cert.sh --remove-provider NAME` | 移除自建服务商 |
| `./acme_cert.sh --bind N -p NAME` | 把第 N 个域名组绑定到该服务商（不改默认服务商） |
| `./acme_cert.sh --version` / `-V` | 版本号 |

## 参数

| 参数 | 说明 |
|---|---|
| `-d, --domain LIST` | 域名组，逗号或空格分隔，**第一个为主域名**；例 `-d "example.com,*.example.com"` |
| `-p, --provider NAME` | DNS 服务商，见上表 |
| `-e, --email ADDR` | 管理员邮箱 |
| `-o, --cert-dir DIR` | 证书输出目录 |
| `-k, --keylength LEN` | `ec-384`（默认）/ `2048` / `3072` / `4096` / `8192` / `ec-521`；`ec-256` 已被 acme.sh 弃用，仅配合 `-f` 可用 |
| `-c, --reload-cmd CMD` | 证书更新后执行的命令，如 `"nginx -s reload"` |
| `--ca NAME` | `letsencrypt`（默认）/ `zerossl` / `sslcom` / `google` |
| `-s, --staging` | 用 Let's Encrypt 测试环境（不占限额、证书不受信任，仅本次生效、不写入配置） |
| `-f, --force` | 强制重新签发（**会消耗限额**，慎用） |
| `-y, --yes` | 非交互：全部取参数/已存配置，缺项直接报错退出 |
| `--cred KEY=VALUE` | 指定凭据，可重复；值里含 `=` 也没问题 |
| `--dnsapi dns_xxx` | 注册自建服务商（等价 `--add-provider`，名称取 `dns_` 之后的部分） |
| `--label NAME` | 自建服务商的显示名 |
| `--cred-optional KEY[=VALUE]` | 自建服务商的可选变量，可重复 |
| `--bind N` | 域名组编号（`--list` 里的 #）或域名，配合 `-p` 改绑 |
| `--no-update-check` | 跳过脚本版本检查 |
| `--dry-run` | 只打印将执行的 acme.sh 命令，不实际执行（不写配置、不装 cron） |

---

## 常用示例

```bash
# Cloudflare 通配符证书（凭据从参数传入，首次运行同时落盘）
./acme_cert.sh -p cloudflare -d "example.com,*.example.com" \
    --cred CF_Token=xxxxxxxx -e me@example.com -o /root/cert -y

# 阿里云 DNS（两个凭据）
./acme_cert.sh -p aliyun -d "example.com,*.example.com" \
    --cred Ali_Key=LTAIxxxx --cred Ali_Secret=xxxx -e me@example.com -y

# 腾讯云 DNSPod
./acme_cert.sh -p tencent -d "example.com" \
    --cred Tencent_SecretId=xxx --cred Tencent_SecretKey=xxx -e me@example.com -y

# CI / 环境变量方式（凭据不落在命令行历史里）
CF_Token=xxxx ./acme_cert.sh -p cloudflare -d "example.com" -e me@example.com -y

# 新服务商先跑测试环境，确认流程通了再正式签
./acme_cert.sh -p dnspod --cred DP_Id=xxx --cred DP_Key=xxx -d "test.example.com" -s -y

# 证书更新后自动 reload nginx
./acme_cert.sh -d "example.com" -c "nginx -t && nginx -s reload" -y

# 只看看会执行什么
./acme_cert.sh -d "example.com" --dry-run -y
```

---

## 配置文件与证书目录

| 路径 | 内容 |
|---|---|
| `~/.acme_cert/config.conf` | 服务商、凭据、邮箱、证书目录、密钥类型、CA、reload 命令（权限 `600`，目录 `700`） |
| `~/.acme_cert/domains.conf` | 每行一个域名组，主域名在前；绑定了服务商的写成 `服务商\|域名组`，不带前缀的沿用默认服务商 |
| `~/.acme_cert/providers.conf` | 自建服务商注册表（名称/显示名/dnsapi/变量名，权限 `600`） |
| `~/.acme_cert/.update_check` | 版本检查缓存（24 小时内不再联网） |

- 配置目录可用环境变量 `ACME_CERT_CONF_DIR` 覆盖（例如装到 `/etc/acme_cert`）。
- 凭据只在申请 / 续期时通过环境变量传给 acme.sh，不会出现在命令行参数或进程列表里。
- 生成目录结构：

```
/root/cert/
├── example.com/                 # 主域名命名的目录
│   ├── cert.pem                 # 域名证书
│   ├── key.pem                  # 私钥（600）
│   ├── ca.pem                   # 中间 CA 链
│   └── fullchain.pem            # 证书 + CA 链（Nginx/Apache 推荐）
└── wildcard.example.com/       # 主域名为 *.example.com 时
```

多域名（SAN）组统一安装在「主域名」对应目录下；`*.example.com` 会自动补上基础域名 `example.com`（可拒绝）。

## 自动续期

- 签发后自动添加 acme.sh 计划任务（每日检查，到期前 30 天左右自动续期）。
- 续期成功后 acme.sh 会按 `--reloadcmd`（即 `-c/--reload-cmd` 保存的命令）自动重载服务，并重新写回上面四个 pem 文件。
- 想手动触发：`./acme_cert.sh --renew`（默认只处理该续期的，加 `-f` 强制）。
- `manual` 模式无法自动续期，到期需人工重新签发。

## 从 1.x 升级

直接替换脚本即可。首次运行会检测 `~/cert/config/` 下的旧配置（`token.cfg`、`email.cfg`、`configdir.cfg`、`domains.cfg`），
自动迁移成 `~/.acme_cert/config.conf` + `domains.conf`，旧目录保留不删。

> 注意：1.x 的证书目录规则是 `<证书目录>/<主域名去掉 *.>`，2.0 改为 `<证书目录>/wildcard.example.com`。
> 迁移后重跑一次 `./acme_cert.sh`（选原域名组）会把证书落到新目录，旧目录可自行清理。

---

## 常见问题

**1. 申请失败，提示 403 / 权限不足？**
Token 权限不够。Cloudflare 需要 `Zone.DNS:Edit`；阿里云 RAM 用户需要 `AliyunDNSFullAccess`；Route 53 需要 `route53:ChangeResourceRecordSets`。

**2. 提示 `Domains not changed` / `Skipping`？**
证书还没到续期时间，属于正常跳过（脚本按成功处理）。确实要立刻重签再加 `-f`。

**3. 反复失败会不会被封？**
Let's Encrypt 对同一域名组有「每周 5 张重复证书」限制。调试请用 `-s`（测试环境），它不占正式限额。

**4. 通配符 `*.example.com` 一定要加 `example.com` 吗？**
通配符只覆盖一级子域，不带 `example.com` 本身。脚本默认会自动补上基础域名，也可以选择不加。

**5. 想换服务商 / 换凭据？**
`./acme_cert.sh --config`，或重新用 `-p` + `--cred` 跑一次。切换服务商时会自动清理其它服务商的旧凭据。

**6. 提示 `当前不是以文件方式运行或文件不可写`？**
用上面的 `install.sh` 引导安装不会遇到这个问题：它会先把 `acme_cert.sh` 存盘再执行，`--update` 正常可用。只有把正文直接管道执行（`curl ... acme_cert.sh | bash`）才会没有可写文件。

**7. 想看最终执行的 acme.sh 命令？**
加 `--dry-run`；或直接查看 `acme.sh` 自己的日志：`~/.acme.sh/acme.sh.log`。

---

## License

与上游 acme.sh 一致，仅供自用与学习参考。
