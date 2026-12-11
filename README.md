# 🖥️ New server — пошаговая настройка чистого сервера (Ubuntu 24.04 LTS)

[![OS](https://img.shields.io/badge/OS-Ubuntu%2024.04%20LTS-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Docker](https://img.shields.io/badge/Docker-optional-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![CrowdSec](https://img.shields.io/badge/CrowdSec-supported-5B2C83?logo=linux&logoColor=white)](https://www.crowdsec.net/)
[![Fail2ban](https://img.shields.io/badge/Fail2ban-supported-333333?logo=linux&logoColor=white)](https://www.fail2ban.org/)
[![NGINX%20%2F%20Caddy](https://img.shields.io/badge/NGINX%20%2F%20Caddy-VPN%20frontend-009639?logo=nginx&logoColor=white)](https://nginx.org/)
[![Remnawave%20%2F%20Xray](https://img.shields.io/badge/Remnawave%20%2F%20Xray-VPN%20node-2EA44F?logo=linux&logoColor=white)](https://github.com/remnawave)

Копипаст-гайд: **что делать на только что купленном VPS**, по порядку, команда за командой.
Собрано из опыта реального парка VPN-нод (основной источник — раздел `Server_Security` и `wiki`
репозитория [r00t-man/MZT](https://github.com/r00t-man/MZT)), плюс то, чего там не было, но ставить
стоит (Docker CE из официального репозитория, logrotate-гигиена, лимит nofile под VPN-нагрузку).

Типовой сценарий использования сервера — **VPN-нода Remnawave** (Xray в Docker), но нода ставится
не всегда: поэтому Docker выделен в отдельный факультативный шаг, который «помешает редко, а
пригодится часто». Всё остальное — базовая безопасность — обязательно на **любом** сервере.

## Содержание

- [Карта шагов](#-карта-шагов)
- [0. Разведка](#0-первое-подключение-и-разведка)
- [1. Обновления](#1-обновление-системы--автообновления-безопасности)
- [2. Пакеты](#2-пакеты-администрирование-и-диагностика)
- [3. Отдельный sudo-пользователь](#3-отдельный-sudo-пользователь)
- [4. SSH](#4-ssh--ключи-отказ-от-пароля-смена-порта)
- [5. Fail2ban или CrowdSec](#5-защита-сервера-fail2ban-или-crowdsec)
- [6. Firewall](#6-firewall-nftables)
- [7. sudo/CVE](#7-sudo--проверить-cve-2025-32463)
- [8. sysctl и BBR](#8-sysctl-базовая-гигиена--bbr)
- [9. Время и DNS](#9-время-и-dns)
- [10. Swap](#10-swap-если-ram--2-гб-и-свопа-нет)
- [11. Лимиты файлов](#11-лимиты-файловых-дескрипторов-под-vpndockerнагрузку)
- [12. Docker](#12-docker-engine-опционально-но-рекомендуется)
- [13. Скрипты](#13-полезные-скрипты-из-mzt-по-желанию)
- [14. Мониторинг](#14-мониторинг-по-желанию)
- [15. Remnawave-нода](#15-remnawave-нода-если-этот-сервер--vpn-нода)
- [16. Финальная проверка](#16-финальная-проверка)

Главные разделы ниже можно сворачивать и раскрывать. Ссылки оглавления ведут к заголовкам
внутри соответствующего блока.

![Схема порядка развёртывания сервера](assets/deployment-flow.png)

Схема показывает порядок зависимостей: сначала сохраняем доступ по SSH, затем firewall и защиту,
и только после этого подключаем VPN-стек.

> [!IMPORTANT]
> Целевая ОС — **Ubuntu 24.04 LTS**. Это важно: в 24.04 OpenSSH перешёл на **socket-activation**
> (`ssh.socket`), и старые инструкции по смене SSH-порта из интернета на ней **приводят к потере
> доступа**. Шаг 4 разбирает это подробно — не пропускайте.

## 📋 Карта шагов

| # | Шаг | Обязательный? |
|---|-----|---------------|
| 0 | Первое подключение, разведка сервера | ✅ |
| 1 | Обновление системы + автообновления безопасности | ✅ |
| 2 | Пакеты для администрирования и диагностики | ✅ |
| 3 | Отдельный sudo-пользователь | ✅ |
| 4 | SSH: ключи, отключение пароля, смена порта (грабли 24.04!) | ✅ |
| 5 | Защита: **Fail2ban или CrowdSec** | ✅ выбрать один основной вариант |
| 6 | Firewall nftables + open-list портов | ✅ |
| 7 | sudo — проверка CVE-2025-32463 | ✅ |
| 8 | sysctl: базовая гигиена + BBR/fq | ✅ |
| 9 | Время (UTC) и DNS (DoT) | ✅ |
| 10 | Swap (если RAM ≤ 2 ГБ) | ✅ |
| 11 | ulimits / лимиты файловых дескрипторов | ✅ |
| 12 | Docker Engine + compose plugin | 🔶 опционально, но рекомендуется |
| 13 | Полезные скрипты: MOTD, audit-history, dockermon, Ultra Clean | 🔶 по желанию |
| 14 | Мониторинг: node_exporter / Beszel | 🔶 по желанию |
| 15 | Remnawave-нода (если этот сервер — нода) | 🔶 если нужен VPN |
| 16 | Финальная проверка + чек-лист | ✅ |

Полезные переменные — задайте один раз в начале каждой сессии, дальше блоки можно копировать целиком:

```bash
SSH_PORT=22132          # ваш будущий нестандартный SSH-порт (конвенция: 22 + последний октет IP)
SERVER_IP="203.0.113.132"
USERNAME="admin"        # ваш sudo-пользователь
```

---

## 0. Первое подключение и разведка

Зашли как root (пароль дал хостер) — сразу смотрим, что за машина:

```bash
cat /etc/os-release && uname -r
nproc && free -h && df -h /
ip -br a
swapon --show            # пусто = свопа нет
systemctl list-units --failed
```

Если у провайдера есть **внешний firewall в панели** (Aeza, Hetzner Cloud, Oracle…) — убедитесь,
что он разрешит ваш будущий SSH-порт, иначе шаг 4 отрежет доступ на уровне хостера.

> [!TIP]
> Все долгие установки (apt, компиляция, docker build) запускайте внутри `tmux`/`screen` или через
> transient systemd-юнит, чтобы обрыв SSH не прервал процесс:
> ```bash
> systemd-run --unit=install-job --collect -- /path/to/script.sh
> journalctl -u install-job -f
> ```

---


## 1. Обновление системы + автообновления безопасности

```bash
apt update && apt full-upgrade -y && apt autoremove -y && apt autoclean -y
reboot
```

После перезагрузки:

```bash
cat /etc/os-release
uname -r
```

Автообновления безопасности (ставьте сразу — на серверах без постоянного присмотра это главный
защитный механизм):

```bash
apt install -y unattended-upgrades needrestart
dpkg-reconfigure -plow unattended-upgrades
```

Проверка, что реально включено:

```bash
systemctl status apt-daily-upgrade.timer apt-daily.timer
unattended-upgrade --dry-run --debug 2>&1 | tail   # подробный разбор — см. заметки MZT по unattended-upgrades
```

> [!NOTE]
> В Ubuntu 24.04 `needrestart` в связке с unattended-upgrades умеет сам перезапускать сервисы после
> обновления библиотек; автоперезагрузку лучше оставить ручной (см. статью
> `wiki/unattended-upgrades.md` в MZT — там полный разбор расписаний и окон).

---


## 2. Пакеты: администрирование и диагностика

```bash
apt install -y \
  curl wget ca-certificates gnupg lsb-release \
  git nano mc vim htop tmux screen jq unzip \
  lsof dos2unix \
  openssl rsync socat \
  dnsutils mtr-tiny ncdu whois \
  logrotate cron \
  nftables
```

| Пакет | Зачем |
|---|---|
| `curl`/`wget` | скачивание установочных скриптов |
| `ca-certificates`/`gnupg`/`lsb-release` | подключение сторонних apt-репозиториев по HTTPS/GPG (нужны для Docker CE в шаге 12) |
| `git` | клонирование репозиториев |
| `nano`/`mc`/`vim` | редакторы + файловый менеджер |
| `htop` | мониторинг процессов/нагрузки |
| `tmux`/`screen` | не терять сессию при обрыве SSH |
| `jq` | разбор JSON — любые API (панели, боты, балансировка remna) |
| `lsof` | какой процесс держит порт/файл |
| `dos2unix` | чинит CRLF в скриптах, скопированных из Windows/браузера |
| `openssl` | ручная работа с сертификатами/TLS-хендшейком |
| `rsync` | синхронизация файлов между серверами |
| `socat` | проброс/отладка сетевых соединений |
| `dnsutils`/`mtr-tiny`/`whois` | диагностика DNS и сети |
| `ncdu` | «кто съел диск» |
| `logrotate` | ротация логов (в т.ч. будущих логов remnanode — см. шаг 15) |
| `fail2ban` | установить только если выбран Fail2ban; при выборе CrowdSec не обязателен |
| `nftables` | firewall и базовая диагностика сетевых правил — шаг 6 |

Опционально, если планируете тестировать канал до загрузки трафиком (каскадный VPN между двумя
серверами): `iperf3`.

---


## 3. Отдельный sudo-пользователь

Не работайте на сервере постоянно под `root`:

```bash
adduser $USERNAME
usermod -aG sudo $USERNAME
id $USERNAME
```

Проверка:

```bash
su - $USERNAME
sudo -v
```

Дальше все действия — от этого пользователя (или осознанно от root, если так привычнее для нод).

---


## 4. SSH — ключи, отказ от пароля, смена порта

> [!CAUTION]
> Самый опасный шаг. Не закрывайте текущую сессию, пока новый вход не проверен из **отдельного**
> окна. Если у провайдера есть VNC/консоль восстановления — знайте заранее, как в неё зайти.

### 4.1 Ключ

На своём ПК (если ключа ещё нет): `ssh-keygen -t ed25519 -C "my-server"`. Приватный ключ никогда
не попадает на сервер. На сервере (под нужным пользователем) кладём **публичный**:

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
cat >> ~/.ssh/authorized_keys <<'EOF'
ssh-ed25519 AAAA... ваш_публичный_ключ
EOF
chmod 600 ~/.ssh/authorized_keys
```

Из другого окна проверяем, что ключ принят (пока порт 22 и пароль ещё работают):

```bash
ssh -o PreferredAuthentications=publickey $USERNAME@$SERVER_IP
```

### 4.2 Каталог privilege separation (обязательно до проверки конфига)

```bash
mkdir -p /run/sshd && chmod 0755 /run/sshd
```

Без него `sshd -t` падает с `Missing privilege separation directory: /run/sshd`, а вместе с ним
падает `ExecStartPre` юнита ssh — сервис не стартует вообще.

### 4.3 Конфиг sshd — только drop-in, не сам `sshd_config`

Имя `00-a-…` — чтобы файл сортировался **раньше** `50-cloud-init.conf`: у sshd действует правило
«**первая** встреченная директива побеждает», и cloud-init с `PasswordAuthentication yes` иначе
перебьёт ваши настройки.

```bash
cat > /etc/ssh/sshd_config.d/00-a-hardening.conf <<EOF
Port ${SSH_PORT}
Port 22
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
X11Forwarding no
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
EOF

sshd -t && echo "=== config OK ==="
```

Вторая строка `Port 22` — временная страховка на время перехода. **Если `sshd -t` вывел любую
ошибку — остановитесь и почините файл, не делайте restart.**

> [!WARNING]
> Раскомментируйте/пропишите `Port ${SSH_PORT}` **числом** (переменная в heredoc подставится, если
> задавали её в этой же сессии). Убедитесь, что в файле именно число, а не слово `SSH_PORT`.

### 4.4 Применить порт — ОДИН из двух вариантов

В Ubuntu 24.04 слушающим сокетом SSH по умолчанию управляет **не sshd, а systemd** (`ssh.socket`).
Просто `systemctl restart ssh` новый порт **не подхватывает**.

**Вариант A — отключить socket-activation (надёжно везде):**

```bash
systemctl disable --now ssh.socket
systemctl unmask ssh.service 2>/dev/null || true
systemctl enable --now ssh.service
systemctl restart ssh.service
```

**Вариант B — оставить socket-activation (дефолт 24.04.1+):** работает, если в системе есть
генератор `sshd-socket-generator`, который при `daemon-reload` сам читает `Port` из `sshd_config.d/`
и настраивает dual-stack сокет:

```bash
test -x /usr/lib/systemd/system-generators/sshd-socket-generator \
  && { systemctl daemon-reload && systemctl restart ssh.socket; echo "socket-activation: OK"; } \
  || echo "!!! генератора НЕТ — используйте Вариант A"
```

> [!CAUTION]
> **Никогда не создавайте и не редактируйте `/etc/systemd/system/ssh.socket.d/*` вручную.** Голый
> `ListenStream=<порт>` под унаследованную `BindIPv6Only=ipv6-only` поднимает только IPv6-сокет;
> `ss -tlnp` это не показывает, а снаружи — `Connection refused`. Реальный инцидент закончился
> переустановкой ОС.

### 4.5 Проверка (до закрытия первой сессии!)

```bash
sshd -T | grep -E '^(port|passwordauthentication|permitrootlogin|pubkeyauthentication) '
ss -tlnp | grep -E ":($SSH_PORT|22)\b"
systemctl is-active ssh.service
```

Ожидаем: оба порта, `passwordauthentication no`, сервис `active`. Затем из **нового** окна:

```bash
ssh -p $SSH_PORT $USERNAME@$SERVER_IP
```

Зашло по ключу — первая сессия ещё жива, пароль уже отключён. Теперь можно открыть новый порт в
firewall (шаг 6) и убрать страховку:

```bash
sed -i '/^Port 22$/d' /etc/ssh/sshd_config.d/00-a-hardening.conf
sshd -t && systemctl restart ssh.service      # вариант A
# или:  sshd -t && systemctl daemon-reload && systemctl restart ssh.socket   # вариант B
```

---


## 5. Защита сервера: Fail2ban **или** CrowdSec

Выберите **один основной механизм блокировки**. Не включайте одновременно полноценные правила
Fail2ban и CrowdSec firewall bouncer без необходимости: оба могут создавать независимые блокировки,
усложнять диагностику и случайно заблокировать панель, jump-хост или соседние ноды.

| Вариант | Как работает | Плюсы | Минусы |
|---|---|---|---|
| **Fail2ban** | Локально читает логи и запускает jail/action для конкретных сервисов | Простая модель, минимум компонентов, отлично подходит для SSH на одной ноде | Нет общего decision-пула между серверами, правила и whitelist надо поддерживать вручную, HTTP-защита требует самостоятельных фильтров |
| **CrowdSec** | Security Engine анализирует логи, а bouncer применяет решения на firewall или веб-слое | Единый LAPI для нескольких нод, готовые коллекции сценариев, обмен решениями, отдельные firewall и NGINX/WAF bouncer | Сложнее в эксплуатации, нужен контроль регистрации машин и LAPI-доступа, ошибочный ban/whitelist затрагивает больше серверов |

### Как выбрать

- Один небольшой сервер только с SSH — обычно достаточно Fail2ban.
- Парк VPN-нод, CDN, NGINX и общий список доверенных адресов — выбирайте CrowdSec.
- Веб-сайт с NGINX: firewall bouncer защищает IP-уровень, но не заменяет HTTP/WAF bouncer.
- Remnawave/Xray без публичного веб-приложения: firewall bouncer обычно достаточен; не ставьте
  NGINX bouncer в XHTTP location без проверки конфигурации.
- Telegram/MTProxy или специальный relay: не применяйте агрессивные HTTP-правила и rate-limit к
  VPN-портам; защищайте SSH и административные интерфейсы отдельно.

### 5.1 Fail2ban: локальная защита одной ноды

Если выбран Fail2ban, установите его отдельно (в базовый набор выше он намеренно не включён):

```bash
apt update && apt install -y fail2ban
```

### 5.1.1 Базовый jail `sshd` (+ `recidive`)

```bash
cat > /etc/fail2ban/jail.local <<EOF
[DEFAULT]
ignoreip = 127.0.0.1/8 ::1

[sshd]
enabled  = true
port     = $SSH_PORT
filter   = sshd
backend  = systemd
findtime = 600
maxretry = 3
bantime  = 1h
action   = nftables[name=SSH, port=$SSH_PORT, protocol=tcp]

[recidive]
enabled  = true
filter   = recidive
logpath  = /var/log/fail2ban.log
findtime = 86400
maxretry = 3
bantime  = -1
action   = nftables[name=RECIDIVE, port=$SSH_PORT, protocol=tcp]
EOF

grep -E 'port|action' /etc/fail2ban/jail.local    # убедиться, что везде ЧИСЛА, не SSH_PORT

systemctl enable --now fail2ban
fail2ban-client status sshd
```

> [!CAUTION]
> В `action` — **явный номер порта**, а не алиас `port=ssh`: алиас резолвится через `/etc/services`
> в жёсткий 22, и бан молча не срабатывает (так «работали» правила на 9 из 14 нод реального парка).
> После смены порта не забудьте обновить `jail.local` и `systemctl restart fail2ban`.

Быстрая проверка, что бан применяется (правило создаётся лениво, при первом бане):

```bash
fail2ban-client set sshd banip 203.0.113.1
nft list ruleset | grep -A3 'set addr-set-sshd'   # должен быть ВАШ порт
fail2ban-client set sshd unbanip 203.0.113.1
```

### 5.1.2 Ловушка `portscan` — бан сканеров редких портов

Кто постучался в FTP/RDP/СУБД — на VPN-сервере таких портов нет в принципе → бан по всем портам
на сутки. Три файла:

`/etc/nftables-portscan.conf`:

```nft
#!/usr/sbin/nft -f
table inet portscan
delete table inet portscan

table inet portscan {
    chain input {
        type filter hook input priority filter - 5; policy accept;
        iifname "lo" return
        tcp dport { 21, 23, 25, 110, 143, 445, 1433, 1434, 3306, 3389,
                    5432, 5900, 5901, 6379, 7001, 8081, 8888, 9200,
                    11211, 27017 } ct state new limit rate 4/minute \
                    log prefix "PORTSCAN: " drop
    }
}
```

`/etc/systemd/system/nft-portscan-trap.service`:

```ini
[Unit]
Description=Load portscan trap nftables rules
After=network.target fail2ban.service
Wants=network.target

[Service]
Type=oneshot
ExecStart=/usr/sbin/nft -f /etc/nftables-portscan.conf
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

`/etc/fail2ban/filter.d/portscan.conf`:

```ini
[Definition]
failregex = ^.*PORTSCAN: .*SRC=<HOST> .*$
ignoreregex =
```

`/etc/fail2ban/jail.d/portscan.conf`:

```ini
[portscan]
enabled = true
filter = portscan
backend = systemd
journalmatch = _TRANSPORT=kernel
findtime = 3600
maxretry = 1
bantime = 86400
banaction = %(banaction_allports)s
```

Применение:

```bash
systemctl daemon-reload
systemctl enable --now nft-portscan-trap.service
systemctl restart fail2ban
fail2ban-client status          # sshd, recidive, portscan
```

> [!WARNING]
> Перед включением сверьте список trap-портов с реальными слушающими:
> `ss -tlnp | grep -E ':(21|23|25|110|143|445|1433|1434|3306|3389|5432|5900|5901|6379|7001|8081|8888|9200|11211|27017)\b'`
> Порт 8080 в список **не** включать — на нём легитимно живут панели/боты/XHTTP-инбаунды.
> `banaction = %(banaction_allports)s` — именно banaction (шаблона `action_allports` нет, fail2ban упадёт).
> `backend = systemd` обязателен: минимальные образы Ubuntu идут без rsyslog, journald-лог ядра — единственный источник.

### 5.2 CrowdSec: локальный режим без центральной панели

CrowdSec состоит из двух частей:

1. **Security Engine** читает логи, запускает парсеры/сценарии и создаёт решения.
2. **Remediation component (bouncer)** применяет решения. Сам движок без bouncer IP не блокирует.

Для одной ноды с локальным LAPI:

Название firewall-bouncer зависит от репозитория и типа firewall. Перед установкой проверьте
доступные варианты и выберите **один**:

```bash
apt-cache search crowdsec-firewall-bouncer
```

> [!IMPORTANT]
> В примере ниже используется вариант для **iptables-nft**. Для чистого **nftables** замените его
> на пакет `crowdsec-firewall-bouncer-nftables`, если именно такое имя есть в подключённом
> репозитории.

```bash
apt update
apt install -y crowdsec crowdsec-firewall-bouncer-iptables

# Базовые коллекции; добавляйте nginx только если NGINX реально пишет access/error logs.
cscli hub update
cscli collections install crowdsecurity/linux crowdsecurity/sshd
cscli collections install crowdsecurity/nginx

# Для iptables-nft используйте iptables-bouncer; для чистого nftables выберите
# пакет crowdsec-firewall-bouncer-nftables вместо -iptables.
systemctl enable --now crowdsec crowdsec-firewall-bouncer
cscli lapi status
cscli bouncers list
cscli metrics
```

Обычно локальный LAPI слушает только `127.0.0.1:8080`. Если этот порт занят Xray, панелью или
другим сервисом, выберите свободный localhost-порт, например `127.0.0.1:18080`, и синхронно
обновите:

- `listen_uri` в `/etc/crowdsec/config.yaml`;
- `url` в `/etc/crowdsec/local_api_credentials.yaml`;
- `api_url` в `/etc/crowdsec/bouncers/crowdsec-firewall-bouncer.yaml`.

После изменения:

```bash
crowdsec -c /etc/crowdsec/config.yaml -t -error
systemctl restart crowdsec crowdsec-firewall-bouncer
curl -fsS http://127.0.0.1:18080/health || curl -fsS http://127.0.0.1:8080/health
```

Не открывайте LAPI наружу без TLS и ограничения источников. Публичный порт CrowdSec должен быть
закрыт firewall; публичными остаются только реальные VPN/web-порты.

#### Логи и acquisition

Для SSH используется journald или `/var/log/auth.log`; для NGINX укажите только существующие логи:

```yaml
# /etc/crowdsec/acquis.d/nginx.yaml
filenames:
  - /var/log/nginx/*.log
labels:
  type: nginx
source: file
```

Проверка источников:

```bash
cscli explain --log "$(tail -n 1 /var/log/auth.log)" -f- 2>/dev/null || true
cscli metrics
journalctl -u crowdsec -n 50 --no-pager
```

#### Whitelist администраторов

Добавляйте только подтверждённые адреса панели, jump-хостов и серверов. В публичной документации
используйте примеры, например `192.168.1.2/32` для панели и `192.168.1.101/32`,
`192.168.1.102/32` для нод. Не добавляйте широкие сети «на всякий случай».

```yaml
# /etc/crowdsec/parsers/s02-enrich/honest-whitelist.yaml
name: local/honest-whitelist
description: Trusted administration and fleet addresses
whitelist:
  reason: trusted fleet
  ip:
    - 192.168.1.2
    - 192.168.1.101
    - 192.168.1.102
```

После изменения парсеров:

```bash
crowdsec -c /etc/crowdsec/config.yaml -t -error
systemctl restart crowdsec
```

### 5.2.1 CrowdSec с центральным LAPI

Схема для небольшого парка:

```text
192.168.1.2  — управляющий сервер: центральный CrowdSec LAPI + решения и bouncer
      ↑ TLS/allow-list, только management-сеть
192.168.1.101 — агент ноды
192.168.1.102 — агент ноды
192.168.1.103 — агент ноды

```mermaid
flowchart TB
    LAPI[Центральный CrowdSec LAPI\n192.168.1.2]
    N1[Нода 101\nengine + firewall bouncer]
    N2[Нода 102\nengine + firewall bouncer]
    N3[Нода 103\nengine + firewall bouncer]
    N1 -->|TLS / решения| LAPI
    N2 -->|TLS / решения| LAPI
    N3 -->|TLS / решения| LAPI
    LAPI --> W[Whitelist и decisions]
```

В локальном режиме каждая нода оставляет LAPI на localhost и не требует центрального узла.
```

Центральный сервер не обязан быть VPN-нодой. На нём установите CrowdSec и firewall bouncer,
создайте доверенную сеть/allow-list и включите LAPI на адресе, доступном только нодам. Для
публичной или межпровайдерской сети используйте TLS; не передавайте LAPI по открытому HTTP.

На центральном LAPI:

```bash
apt install -y crowdsec crowdsec-firewall-bouncer-iptables
systemctl enable --now crowdsec
cscli bouncers add panel-firewall-bouncer
cscli machines list
```

На каждой ноде зарегистрируйте отдельную машину. Имена должны быть уникальными:

```bash
# Выполняется на 192.168.1.101; URL — пример центрального LAPI.
cscli lapi register --url https://192.168.1.2:8080 --machine node-101
```

Команда выдаст credentials-файл или данные для `/etc/crowdsec/local_api_credentials.yaml`.
На центральном сервере подтвердите новую машину:

```bash
cscli machines list
cscli machines validate node-101
```

Повторите для `node-102`, `node-103` и каждой следующей ноды. Затем на агенте:

```bash
systemctl enable --now crowdsec
cscli lapi status
```

На каждом firewall-бouncer создайте **отдельный** API key на центральном LAPI:

```bash
# На LAPI-сервере
cscli bouncers add node-101-firewall
```

Скопируйте ключ только в конфигурацию соответствующей ноды и проверьте:

```bash
systemctl enable --now crowdsec-firewall-bouncer
cscli bouncers list
journalctl -u crowdsec-firewall-bouncer -n 50 --no-pager
```

Правила сетевого доступа для центрального режима:

- LAPI-порт разрешён только с IP нод `192.168.1.101/32`, `192.168.1.102/32`, `192.168.1.103/32`;
- SSH-порт панели разрешён только с админских адресов;
- node_exporter `9100` разрешён только с Prometheus;
- клиентские VPN-порты не должны использоваться для LAPI;
- API keys, machine credentials и TLS private keys не публикуются и не коммитятся.

Автоматическая регистрация допустима только при строгом `allowed_ranges` и длинном токене. Для
небольшого постоянного парка безопаснее ручная регистрация и ручная валидация каждой машины.

### 5.2.1a Локальная веб-панель CrowdSec (опционально)

Официальный CrowdSec Security Engine не требует локальной веб-панели. Для облачного управления есть
официальная CrowdSec Console: [app.crowdsec.net](https://app.crowdsec.net/). Старый локальный
вариант на базе `cscli dashboard`/Metabase не следует считать актуальным для новых установок:
в современных версиях этот компонент удалён.

Если нужна именно self-hosted вебка для просмотра нескольких LAPI, можно использовать сторонний
проект [TheDuffman85/crowdsec-web-ui](https://github.com/TheDuffman85/crowdsec-web-ui). Удобнее
размещать его на отдельном управляющем сервере, а не на пользовательской VPN-ноде:

```text
управляющий сервер
  ├─ CrowdSec Web UI
  └─ LAPI каждой ноды (отдельная machine credential)
       ├─ VPN-нода 1
       ├─ VPN-нода 2
       └─ CDN/relay-нода
```

Практические правила:

- публикуйте LAPI только по TLS либо по закрытому allow-list; не открывайте административный
  порт всему интернету;
- для каждой ноды создавайте отдельную machine credential, не переиспользуйте пароль другой ноды;
- ограничьте firewall доступ к LAPI IP-адресом управляющего сервера;
- удаляйте из конфигурации UI выведенные серверы и старые IP, иначе панель будет долго ждать
  таймауты и показывать часть нод как «недоступно»;
- при переносе LAPI сохраняйте резервную копию `config.yaml`, credential-файлов и systemd
  drop-in, затем проверяйте `systemctl status`, `curl` к health endpoint и журналы bootstrap;
- UI — это наблюдение и администрирование CrowdSec, а не замена engine, LAPI или firewall
  bouncer на самих нодах.

Минимальная проверка после развёртывания:

```bash
systemctl is-active crowdsec-web-ui
curl -fsS http://127.0.0.1:8093/api/health
journalctl -u crowdsec-web-ui -n 50 --no-pager
```

Если LAPI работает на нестандартном порту (например, `18080`), одинаково укажите его в
конфигурации CrowdSec, credential-файле/клиенте, firewall и настройке web UI. Для HTTP-заглушки
и административных страниц можно добавить отдельный NGINX rate-limit, но не применять его к
XHTTP, CDN, stream relay или каскадным VPN-соединениям.

### 5.2.2 NGINX и Caddy на VPN-ноде: внешний frontend отдельно от Xray

Для XHTTP/VLESS не ставьте NGINX и Caddy «вслепую» поверх уже работающего сервиса. На одном
адресе и порту должен быть один владелец сокета:

```text
клиент → 443/TLS → NGINX или Caddy → локальный Xray/remnanode → 127.0.0.1:8443
                                      (XHTTP path)
```

```mermaid
flowchart LR
    C[Клиент] -->|TLS :443| F{Один frontend}
    F -->|NGINX| X[Xray / remnanode]
    F -->|Caddy| X
    X -->|локальный XHTTP| I[Inbound :8443]
    F --> D[Обычная HTTPS-заглушка]
```

Один адрес и порт обслуживает только один frontend; выбор NGINX или Caddy зависит от роли ноды.
Практические варианты:

- **NGINX frontend** — внешний TLS, decoy-сайт и отдельный `location` для XHTTP; подходит для
  CDN/origin, split-маршрутизации и точного контроля buffering/timeouts.
- **Caddy frontend** — удобный decoy/TLS для прямой ноды, если именно он уже владеет 80/443.
- **Прямой Xray/Reality** — NGINX может вообще не использоваться; не считайте inactive NGINX
  ошибкой, если host-профиль работает через `rw-core` или Caddy.

Пример безопасной NGINX-схемы для условных `vpn.example.test` и локального inbound `8443`.
Это фрагмент полного `/etc/nginx/nginx.conf`: если конфигурация подключается через
`sites-enabled`, переносите только `http`-содержимое и `server`, а блок `events` не дублируйте.

```nginx
events { worker_connections 8192; }

http {
    limit_req_zone  $binary_remote_addr zone=decoy_req:10m rate=10r/s;
    limit_conn_zone $binary_remote_addr zone=decoy_conn:10m;

    server {
        listen 443 ssl;
        server_name vpn.example.test;
        ssl_certificate     /etc/letsencrypt/live/vpn.example.test/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/vpn.example.test/privkey.pem;

        # Ограничения только для обычной заглушки.
        location / {
            limit_req zone=decoy_req burst=30 nodelay;
            limit_conn decoy_conn 20;
            root /var/www/vpn.example.test;
        }

        # XHTTP: без rate-limit, buffering и cache.
        location ^~ /api/v1/sync/ {
            proxy_pass http://127.0.0.1:8443;
            proxy_http_version 1.1;
            proxy_buffering off;
            proxy_request_buffering off;
            proxy_cache off;
            client_max_body_size 0;
            proxy_read_timeout 3600s;
            proxy_send_timeout 3600s;
        }
    }
}
```

Критические ограничения:

- `limit_req`/`limit_conn` нельзя добавлять в XHTTP location, CDN path, cascade path или общий
  SNI/stream relay: долгие соединения начнут получать 503, EOF и ошибки TLS.
- Не публикуйте локальный inbound `8443`, CrowdSec LAPI и control port remnanode; наружу нужен
  только реально используемый frontend и нужный VPN-порт.
- `worker_connections 8192` без systemd `LimitNOFILE` недостаточен. Для NGINX задайте soft/hard
  nofile не ниже `200000` и проверьте `systemctl show nginx -p LimitNOFILE -p LimitNOFILESoft`.
- После любого изменения: `nginx -t`, reload/restart, HTTPS-заглушка, TLS handshake и отдельный
  XHTTP-тест. Не ограничивайтесь проверкой только `curl /`.

Если NGINX должен заменить Caddy, сначала зафиксируйте Caddy-конфигурацию и освободите 80/443;
если Caddy остаётся frontend, не запускайте NGINX на тех же портах. Для CDN проверяйте также
внешний DNS/SNI и origin-маршрут, а не только локальный `nginx -t`.

### 5.2.3 CrowdSec для NGINX: firewall bouncer и WAF — разные уровни

Firewall bouncer блокирует IP на сетевом уровне и подходит для SSH, Xray-портов и других
инфраструктурных сервисов. Он не анализирует HTTP так глубоко, как WAF.

Для отдельного публичного веб-приложения на NGINX можно добавить `crowdsec-nginx-bouncer` и
AppSec/WAF. Это не нужно автоматически устанавливать на XHTTP location VPN-ноды: сначала отделите
decoy/web location от VPN-проксирования, проверьте buffering/timeouts и только потом применяйте
WAF к веб-части.

```bash
# Только для NGINX, который действительно обслуживает веб-приложение.
apt install -y crowdsec-nginx-bouncer
systemctl restart nginx
nginx -t
```

Проверка должна включать `nginx -t`, HTTP-заглушку, VPN/XHTTP handshake и логи обоих bouncer’ов.

### 5.2.4 Проверка и аварийный откат CrowdSec

```bash
systemctl is-active crowdsec crowdsec-firewall-bouncer
cscli lapi status
cscli metrics
cscli decisions list
iptables -S CROWDSEC_CHAIN 2>/dev/null || nft list ruleset | grep -i crowdsec
ss -lntp | grep -E ':8080|:18080|:6060'
```

Если после изменения LAPI или whitelist агент уходит в restart-loop, сначала проверьте URL в
трёх файлах, machine credentials и доступность порта с ноды. Для аварийного возврата восстановите
сохранённые конфиги, проверьте `crowdsec -t -error` и перезапустите сервисы. Не удаляйте firewall
таблицы вручную во время работающего bouncer: это может оставить stale-правила или нарушить Docker.

> [!WARNING]
> В центральной схеме ошибка whitelist или ложный decision распространяется на большее число
> серверов. Перед включением новых сценариев оставьте доступ панели/jump-хостов в резервном окне и
> протестируйте восстановление через VNC/консоль провайдера.

---


## 6. Firewall (nftables)

> [!IMPORTANT]
> Главный факт продакшена: на ноде **нет единого «файла файрвола»**. `nft list ruleset` покажет
> несколько независимых таблиц от разных владельцев: `inet f2b-table` (fail2ban), `inet portscan`
> (наша ловушка), `ip nat`/`ip filter` (**Docker через iptables-nft — никогда не трогать**),
> `ip remnanode`/`ip6 remnanode6` (сам контейнер Xray — тоже не трогать). Свои правила — своя
> таблица, свой oneshot-юнит; штатный `nftables.service` остаётся disabled.

Сначала выпишите **реальные** слушающие порты — allow-list строится по факту, а не по примеру из
гайда:

```bash
ss -tulpn
```

Для чистой ноды обычно достаточно SSH + 443/tcp + 443/udp (для VPN-инбаундов добавите свои).
`/etc/nftables-fw.conf`:

```nft
#!/usr/sbin/nft -f
table inet fw
delete table inet fw

table inet fw {
    chain input {
        type filter hook input priority 0; policy drop;

        iif lo accept
        ct state established,related accept
        ct state invalid drop

        ip6 nexthdr icmpv6 accept
        ip protocol icmp accept          # НЕ блокировать ICMP — ломает мониторинг доступности

        tcp dport { 22132, 80, 443 } accept   # ← ваш SSH-порт числом + то, что реально слушаете
        udp dport { 443 } accept              # VPN-порты (Hysteria2/WireGuard/XHTTP-over-QUIC)
    }
    chain forward { type filter hook forward priority 0; policy drop; }
    chain output  { type filter hook output priority 0; policy accept; }
}
```

`/etc/systemd/system/nft-fw.service`:

```ini
[Unit]
Description=Custom nftables firewall
After=network-pre.target
Before=fail2ban.service

[Service]
Type=oneshot
ExecStart=/usr/sbin/nft -f /etc/nftables-fw.conf
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now nft-fw.service
nft list tables
```

> [!CAUTION]
> 1. **Откройте новый SSH-порт в allow-list ДО применения** `policy drop` — и сначала проверьте его
>    в отдельном окне, чем чинить недоступность через консоль хостера.
> 2. Если у провайдера внешний firewall — продублируйте правила и там.
> 3. После включения Docker (шаг 12) **перепроверьте проброс портов контейнеров** (`curl` на
>    опубликованный порт извне): forward-политика `drop` может мешать NAT-трафику Docker. Если
>    отвалилось — не подгоняйте правила Docker, а добавьте в свою цепочку `forward` разрешение
>    для `docker0`/bridge-сетей или снимите drop с forward (для VPN-ноды без маршрутизации
>    клиентов форвард обычно не нужен вовсе).
> 4. Если ставите `node_exporter` (шаг 14) — порт 9100 наружу не открывать, закрывать allow-list
>    по IP Prometheus (разбор — в MZT, раздел «Firewall»).

---


## 7. sudo — проверить CVE-2025-32463

```bash
apt-get changelog sudo | grep -B15 'CVE-2025-32463' | grep -E '^sudo \('
apt-cache policy sudo
```

Если версия в changelog **≤** установленной/candidate — патч уже есть (на актуальной 24.04 из
`noble-security` он давно бэкпортирован), делать ничего не нужно. `sudo --version` смотреть
бессмысленно — Debian/Ubuntu не меняют видимый апстрим-номер при бэкпорте.

Если патча вдруг нет — компиляция из исходников возможна, но помнит: `make install` кладёт бинарь
в `/usr/local/bin/sudo`, перекрывающий apt-версию, и **будущие CVE перестанут закрываться через
apt** (полный разбор — MZT, раздел «sudo — CVE-2025-32463»).

---


## 8. sysctl: базовая гигиена + BBR

### 8.1 Гигиена (обязательно)

```bash
cat > /etc/sysctl.d/98-hygiene.conf <<'EOF'
net.ipv4.tcp_syncookies = 1
net.ipv4.conf.all.rp_filter = 2
net.ipv4.conf.default.rp_filter = 2
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.icmp_ignore_bogus_error_responses = 1
EOF
sysctl --system
```

`rp_filter = 2` (loose), а не strict: на Xray-ноде разницы нет, а при WireGuard-каскаде со
статическим routing strict-режим молча роняет асимметричные пакеты.

### 8.2 BBR + fq — профиль под объём RAM (для VPN-трафика)

```bash
modprobe tcp_bbr
echo tcp_bbr > /etc/modules-load.d/bbr.conf
free -h   # сначала смотрим объём RAM — профиль подбирается под него
```

Small (~1 ГБ RAM, большинство бюджетных VPS):

```ini
cat > /etc/sysctl.d/99-vpn-tuning.conf << 'EOF'
# VPN tuning — VPS ~1 ГБ RAM

net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr

net.core.rmem_max = 8388608
net.core.wmem_max = 8388608
net.ipv4.tcp_rmem = 4096 131072 8388608
net.ipv4.tcp_wmem = 4096 131072 8388608
net.ipv4.tcp_mem  = 131072 262144 393216

net.ipv4.tcp_fastopen = 3
net.ipv4.tcp_keepalive_time = 120
net.ipv4.tcp_keepalive_intvl = 30
net.ipv4.tcp_keepalive_probes = 5
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_tw_reuse = 1

net.core.somaxconn = 4096
net.core.netdev_max_backlog = 4096
net.ipv4.tcp_max_syn_backlog = 4096
EOF

sysctl --system
sysctl net.ipv4.tcp_congestion_control net.core.default_qdisc
```

Medium (~2 ГБ) — буферы `16777216`, `tcp_mem = 262144 524288 786432`. Не копировать «VPN sysctl»
на несколько гигабайт на VPS с 1 ГБ — это прямой путь к OOM.

```bash
cat > /etc/sysctl.d/99-vpn-tuning.conf << 'EOF'
# VPN tuning — VPS ~2 ГБ RAM

net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr

net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 262144 16777216
net.ipv4.tcp_wmem = 4096 262144 16777216
net.ipv4.tcp_mem  = 262144 524288 786432

net.ipv4.tcp_fastopen = 3
net.ipv4.tcp_keepalive_time = 120
net.ipv4.tcp_keepalive_intvl = 30
net.ipv4.tcp_keepalive_probes = 5
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_tw_reuse = 1

net.core.somaxconn = 4096
net.core.netdev_max_backlog = 4096
net.ipv4.tcp_max_syn_backlog = 4096
EOF

sysctl --system
sysctl net.ipv4.tcp_congestion_control net.core.default_qdisc
```

> [!CAUTION]
> Если на этом сервере будет **MTProxy/Telegram-прокси** — BBR + большие буферы ломают
> MTProto-хендшейк за DPI. Для такой ноды добавить переопределение, которое грузится последним по
> алфавиту — `/etc/sysctl.d/99-zz-mtproxy.conf`:
> ```ini
> net.core.default_qdisc = fq_codel
> net.ipv4.tcp_congestion_control = cubic
> ```

Чего **не** трогать: `icmp_echo_ignore_all` (ломает мониторинг, от атак не защищает), массовое
отключение IPv6 через GRUB (может сломать провижининг хостера), `tcp_window_scaling/sack/timestamps`
(уже включены 15 лет).

---


## 9. Время и DNS

```bash
timedatectl
timedatectl set-timezone UTC
resolvectl query github.com
```

Точное время критично для TLS. Шифрование исходящего DNS сервера (DoT) — drop-in
`systemd-resolved`, без удаления системных файлов:

`/etc/systemd/resolved.conf.d/10-dot.conf`:

```ini
[Resolve]
DNS=1.1.1.1#one.one.one.one 1.0.0.1#one.one.one.one
FallbackDNS=9.9.9.9#dns.quad9.net
DNSOverTLS=yes
DNSSEC=no
```

```bash
systemctl restart systemd-resolved
resolvectl status    # "encrypted transport: yes"
```

> [!NOTE]
> Для российских серверов альтернатива — Яндекс DNS DoT (`77.88.8.8#ycdn.ru` / `77.88.8.1#ycdn.ru`)
> или готовый скрипт `ya-dns-dot.sh` из MZT. Если DHCP/cloud-init перебивает конфиг — добавить в
> netplan `dhcp4-overrides: {use-dns: false}` и `network: {config: disabled}` в
> `/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg` (не удаляя существующие файлы).

---


## 10. Swap (если RAM ≤ 2 ГБ и свопа нет)

```bash
free -h
```

Если swap = 0:

```bash
fallocate -l 1G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
swapon --show
```

> [!NOTE]
> На некоторых образах Ubuntu 24.04 уже крутится **zram** (`swapon --show` покажет `/dev/zram0`) —
> это нормально, zram и swapfile могут жить вместе. Полная диагностика «почему своп не меняется» —
> в MZT, статья «Базовые команды Ubuntu 24 для подготовки VPN-ноды», раздел 7.2.

---


## 11. Лимиты файловых дескрипторов (под VPN/Docker-нагрузку)

Дефолтный `nofile` мал для сотен одновременных клиентов; в стеке Remnawave лимиты задаются и в
compose (`ulimits.nofile: 1048576`), но на хосте их стоит поднять глобально:

```bash
cat >> /etc/security/limits.d/99-nofile.conf <<'EOF'
* soft nofile 1048576
* hard nofile 1048576
root soft nofile 1048576
root hard nofile 1048576
EOF

# для сервисов, запускаемых systemd (например dockerd):
mkdir -p /etc/systemd/system/docker.service.d
cat > /etc/systemd/system/docker.service.d/limits.conf <<'EOF'
[Service]
LimitNOFILE=1048576
EOF
systemctl daemon-reload
```

Проверка после ребута/рестарта сервиса: `ulimit -n`, `systemctl show docker -p LimitNOFILE`.

---


## 12. Docker Engine (опционально, но рекомендуется)

Даже если Remnawave-нода здесь не планируется, Docker удобно иметь сразу (боты, мониторинг,
разовые задачи). Ставим **Docker CE из официального репозитория**, а не `docker.io` из universe:
свежее версии, предсказуемые апгрейды, тот же подход, что в скриптах MZT (`get.docker.com`).

```bash
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
chmod a+r /etc/apt/keyrings/docker.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" \
  > /etc/apt/sources.list.d/docker.list

apt update
apt install -y docker-ce docker-ce-cli containerd.io \
               docker-buildx-plugin docker-compose-plugin

systemctl enable --now docker
docker --version && docker compose version
docker run --rm hello-world
```

Доступ без sudo (если работаете под `$USERNAME`):

```bash
usermod -aG docker $USERNAME
newgrp docker   # или перезайти по SSH
```

Ротация логов контейнеров (json-логи растут бесконтрольно — на нагруженных нодах гоняйте и
`Ultra_Clean_VPS.sh` из MZT):

```bash
cat > /etc/docker/daemon.json <<'EOF'
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
EOF
systemctl restart docker
```

> [!WARNING]
> Docker пишет свои NAT-правила через `iptables-nft` в таблицы `ip nat`/`ip filter` — не удаляйте
> пакет `iptables` и не переключайте `update-alternatives` на legacy-версию: сломаете проброс
> портов контейнеров и совместимость с nftables-правилами fail2ban. После включения Docker
> перепроверьте firewall из шага 6 (пункт 3 caution).

---


## 13. Полезные скрипты из MZT (по желанию)

Установка одной командой, все лежат в [r00t-man/MZT/files](https://github.com/r00t-man/MZT/tree/main/files):

| Скрипт | Что делает | Команда |
|---|---|---|
| 🖥️ MOTD | красивая сводка сервера при входе по SSH | `bash <(curl -Ls https://raw.githubusercontent.com/r00t-man/MZT/main/files/server-stat-modt.sh)` |
| 🔎 Audit History | логирование всех команд (auditd + bash-hook + IP SSH) | `bash <(curl -fsSL https://raw.githubusercontent.com/r00t-man/MZT/refs/heads/main/files/audit-history.sh)` |
| 🐳 Dockermon | интерактивное меню управления Docker | `bash <(curl -Ls https://raw.githubusercontent.com/r00t-man/MZT/main/files/dockermon.sh)` |
| 🧹 Ultra Clean VPS | глубокая очистка (APT/journald/nginx/Docker-логи, 1–8 ГБ места) | `bash <(curl -Ls https://raw.githubusercontent.com/r00t-man/MZT/main/files/Ultra_Clean_VPS.sh)` |

Рекомендую на новом сервере сразу: **MOTD** и **Audit History**; Dockermon — если ставили Docker;
Ultra Clean — держать в памяти как средство «разъесть диск» позже.

---


## 14. Мониторинг (по желанию)

**Вариант 1 — лёгкий Beszel** (Hub + Agent через Docker, минимум усилий): конспект — в MZT,
статья «Мониторинг Beszel — быстрый старт».

**Вариант 2 — Prometheus + node_exporter** (если есть центральный сервер мониторинга):

```bash
bash <(curl -Ls https://raw.githubusercontent.com/r00t-man/MZT/main/files/install_node_exporter_agent.sh)
```

> [!CAUTION]
> `node_exporter` слушает **9100 для кого угодно в интернете** и отдаёт CPU/RAM/диски/список ФС.
> Наружу в firewall его не открывать — закрывать allow-list по IP скрейпера (готовая таблица
> `exporter_guard` — в MZT, раздел «Firewall»). И не забыть: после смены SSH-порта обновить
> таргеты внешнего мониторинга (blackbox_ssh и т.п.) — они статичны и сами не синхронизируются.

---


## 15. Remnawave-нода (если этот сервер — VPN-нода)

Полный деплой стека (панель + бот + кабинет + nginx) — большая отдельная тема, см. MZT:
[`Remnawave/VPN-help-remna-full.md`](https://github.com/r00t-man/MZT/blob/main/Remnawave/VPN-help-remna-full.md).
Здесь — только специфичные для **новой ноды** пункты:

1. Docker уже готов (шаг 12). Каталоги:

```bash
mkdir -p /opt/remnanode /var/log/remnanode && chmod 755 /var/log/remnanode
```

2. `/opt/remnanode/docker-compose.yml` (стандартная нода; `NODE_PORT` — API-порт агента ноды,
   `SECRET_KEY` — из панели; логи монтируем сразу — они нужны TrafGuard и отладке):

```yaml
services:
  remnanode:
    container_name: remnanode
    hostname: remnanode
    image: remnawave/node:latest
    network_mode: host
    restart: always
    cap_add:
      - NET_ADMIN
    ulimits:
      nofile:
        soft: 1048576
        hard: 1048576
    environment:
      - NODE_PORT=2222
      - SECRET_KEY="..."
    volumes:
      - /var/log/remnanode:/var/log/remnanode
```

```bash
cd /opt/remnanode && docker compose up -d
docker logs --tail=100 remnanode
```

Связь объектов в панели лучше проверять как цепочку, а не только по наличию host:

```mermaid
flowchart LR
    H[Host / нода] --> P[Config profile]
    P --> I[Inbound UUID]
    I --> S[Squad]
    S --> U[Подписка пользователя]
    U --> C[Клиент: плитка и handshake]
```

Если разорвана любая связь, сервер может быть online в панели, но плитка не появится у пользователя.

3. В панели Remna добавить ноду (IP, порт `NODE_PORT`, секрет). Инбаунды (VLESS/REALITY/XHTTP/
   Hysteria2) создавать в панели; **каждый новый порт инбаунда — в allow-list firewall шага 6**.
4. Логирование Xray — добавить в JSON-профиль ноды:

```json
"log": {
  "error": "/var/log/remnanode/error.log",
  "access": "/var/log/remnanode/access.log",
  "loglevel": "warning"
}
```

5. Ротация логов ноды:

```bash
cat > /etc/logrotate.d/remnanode <<'EOF'
/var/log/remnanode/*.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
EOF
logrotate -d /etc/logrotate.d/remnanode
```

6. Дальше по задаче: WARP для ноды (`files/warp-remnanode.sh`), TrafGuard/mobile443-filter
   (`Remnawave/Install TaffGuard nftables.md`), обновление панели и нод
   (`Remnawave/Remnawave — обновление панели и нод.md`) — всё в MZT.

### Практические грабли и обязательные проверки

Это короткий список проблем, которые чаще всего выглядят как «сервер online, но VPN не работает»:

- **SSH и перезагрузка.** Не закрывайте первую рабочую сессию, пока вход по новому порту и ключу
  не проверен из второй. При ошибке `sshd -t`, порта, firewall или socket activation используйте
  VNC/консоль провайдера. Сначала сохраните конфигурацию, затем меняйте один слой за раз.
- **Порядок drop-in важен.** `sshd_config.d/*.conf` читается по имени; конфликтующие директивы
  из раннего файла могут победить поздний. После изменений проверяйте итог через `sshd -T`, а не
  только содержимое отдельного файла.
- **DNS и TLS проверяются снаружи.** `nginx -t`, `systemctl active` и локальный `curl` не доказывают,
  что домен указывает на правильный origin. Проверяйте A/AAAA, SNI, сертификат и handshake с
  внешнего клиента; после переноса IP обновляйте мониторинг и записи CDN.
- **Один владелец 80/443.** NGINX и Caddy нельзя запускать на одних сокетах. Неактивный NGINX
  сам по себе не ошибка, если порты обслуживает Caddy, Xray или `rw-core`.
- **`Too many open files`.** Одного `worker_connections` мало: задайте `LimitNOFILE` в systemd
  для NGINX и соответствующие soft/hard `nofile` для Docker/remnanode. Проверьте фактическое
  значение через `systemctl show`, а не только файл конфигурации.
- **CrowdSec не блокирует сам по себе.** Нужны рабочие acquisition, коллекции, LAPI и bouncer.
  Не путайте firewall bouncer с NGINX/WAF bouncer. При занятом `8080` переносите LAPI на localhost
  вроде `18080` одновременно в конфиге CrowdSec, local credentials и bouncer.
- **Loopback и LAPI.** Если firewall настроен с политикой DROP, разрешение loopback должно идти
  до блокирующих правил; иначе CrowdSec может потерять связь с собственным LAPI.
- **Rate-limit только для заглушки.** `limit_req` и `limit_conn` допустимы на обычном сайте,
  но не в XHTTP, CDN, каскадном path или stream relay. Иначе появляются `503`, `EOF` и TLS
  handshake errors на длинных VPN-соединениях.
- **Firewall строится по фактическим портам.** Сначала `ss -tulpn`, затем allow-list. Не открывайте
  наружу локальные inbounds, LAPI, control-порты и `node_exporter`; не удаляйте вслепую таблицы
  Docker, remnanode или bouncer.
- **BBR не универсален.** Для обычной VPN-ноды он может быть полезен, но для MTProxy/TG-прокси
  и некоторых relay-профилей оставляйте проверенный `cubic/fq_codel`. Не копируйте профиль для
  большой RAM на маленький сервер.
- **Память и логи.** На нодах с RAM до 2 ГБ проверьте swap. Для remnanode заранее задайте ротацию
  логов и лимиты Docker JSON-логов, иначе диск заканчивается незаметно.
- **Remnawave — это несколько связей.** Созданный host ещё не гарантирует плитку: нужны корректные
  профиль, inbound UUID, связь host → inbound → squad и сохранение существующих inbound в сквадах.
  После изменения проверьте обычного и вручную созданного пользователя, декодированную подписку,
  видимость плитки и реальный handshake в клиенте.
- **Ошибки API не лечатся повторным созданием.** Если панель вернула ошибку профиля/конфигурации
  после частичного создания ноды, сначала найдите остаток, сделайте backup и исправьте вложенные
  `configProfile`/`activeInbounds` через штатное API. Повторный create может оставить дубликаты.
- **Бэкап и откат обязательны.** Перед изменением DNS, сквадов, профилей, NGINX, CrowdSec и
  firewall сохраняйте конфиги и текущий JSON/API-ответ. После каждого изменения делайте обратную
  проверку: SSH, HTTPS-заглушка, прямой VPN, XHTTP и каскад — раздельно.

---


## 16. Финальная проверка

```bash
ip -br a
ip r
ss -tulpen
sudo systemctl --failed
sudo journalctl -p err -b --no-pager

sshd -T | grep -E '^(port|passwordauthentication|permitrootlogin) '
if systemctl is-active --quiet fail2ban; then fail2ban-client status; fi
if systemctl is-active --quiet crowdsec; then cscli lapi status; cscli metrics; fi
nft list tables
docker info --format '{{.ServerVersion}}' 2>/dev/null
sysctl net.ipv4.tcp_congestion_control net.core.default_qdisc
swapon --show
```

### ✅ Чек-лист

- [ ] Система обновлена, `unattended-upgrades` включён.
- [ ] Поставлены пакеты администрирования/диагностики.
- [ ] Создан sudo-пользователь, root-логин по паролю больше не используется.
- [ ] SSH: только ключи (`sshd -T | grep passwordauthentication` → `no`), вход по ключу проверен
      из новой сессии с другой машины, порт сменён корректным для 24.04 способом (A или B),
      страховочный `Port 22` убран.
- [ ] Выбран и проверен один основной механизм защиты: Fail2ban (jails/portscan) или CrowdSec
      (engine/LAPI/bouncer); оба включены только осознанно.
- [ ] Firewall nftables: allow-list построен по реальным `ss -tulpn`, новый SSH-порт открыт,
      ICMP не заблокирован, таблицы Docker/fail2ban/remnanode не тронуты.
- [ ] CrowdSec LAPI не опубликован наружу; machine/bouncer credentials валидны, allow-list
      панели, jump-хостов и нод проверен.
- [ ] `sudo` проверен на CVE-2025-32463 (changelog, не `--version`).
- [ ] sysctl: гигиена применена; BBR/fq по профилю RAM (или cubic для MTProxy-ноды).
- [ ] Время UTC, DNS шифруется (DoT) или осознанно нет.
- [ ] Swap есть (если RAM ≤ 2 ГБ).
- [ ] `nofile` поднят глобально и для dockerd.
- [ ] Docker CE + compose установлены (или осознанно не нужны); json-логи контейнеров ограничены.
- [ ] Мониторинг/MOTD/audit подключены (по желанию) — таргеты мониторинга учитывают новый SSH-порт.
- [ ] (Для ноды) remnanode поднята, добавлена в панель, логи пишутся и ротируются, порты инбаундов
      открыты в firewall.
- [ ] (Для NGINX/Caddy) 80/443 имеет одного владельца, nofile проверен, а rate-limit применяется
      только к заглушке; XHTTP/CDN/каскад проверены отдельным TLS-тестом.

---

*Собрано на основе [r00t-man/MZT](https://github.com/r00t-man/MZT) (разделы `Server_Security`,
`wiki`, `Remnawave`, `files`). Добавлено сверх MZT: установка Docker CE из официального репозитория
(MZT использовал `docker.io`/`get.docker.com` только внутри скриптов), лимиты `nofile`, ротация
Docker-логов, `needrestart`, явная привязка порядка «SSH-порт → firewall → выбранный механизм
защиты → мониторинг».*

