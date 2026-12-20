# Гайд Демо 2027 — МДК 01.02 (Debian 13 / PNETLab)

> **Формат:** работаем через `nano` с краткими пояснениями (для понимания и запоминания).  
> **Скоростная версия без теории (Ctrl+C → Ctrl+V):** смотри файл [`demo2027.md`](demo2027.md).

---

## 0. Развёртывание стенда и подготовка (НА ВСЕХ УСТРОЙСТВАХ)

**Схема в PNETLab (все ВМ — Debian 13, 1 CPU, 1024 RAM):**
* `Net`: cloud_nat
* `ISP`: 3 Ethernet (`e0` → Net, `e1` → HQ-RTR, `e2` → BR-RTR)
* `HQ-RTR`: 4 Ethernet (`e0` → ISP, `e1` → HQ-SRV, `e2` → HQ-CLI, `e3` → резерв VLAN 999)
* `BR-RTR`: 2 Ethernet (`e0` → ISP, `e1` → BR-FW)
* `BR-FW`: 2 Ethernet (`e0` → BR-RTR, `e1` → BR-SRV)
* `HQ-SRV`, `HQ-CLI`, `BR-SRV`: по 1 Ethernet

**Вход:** `root` / `Test123`.

**Зачем отключать CD-ROM:** Debian по умолчанию пытается ставить пакеты с установочного диска (`.iso`), которого уже нет. Отключаем его, чтобы `apt` качал пакеты из интернета.

```bash
nano /etc/apt/sources.list
```
Поставь `#` в самом начале первой строки (`#deb cdrom:...`). Сохрани: `Ctrl+X`, `y`, `Enter`. Затем обнови списки пакетов:
```bash
apt update
```
*(Если нет интернета на этапе подготовки, пропиши `nameserver 8.8.8.8` в `nano /etc/resolv.conf`.)*

---

## МОДУЛЬ 1. НАСТРОЙКА СЕТЕВОЙ ИНФРАСТРУКТУРЫ

### 1.1. Полные доменные имена (FQDN)
**Зачем:** каждое устройство в корпоративной сети должно иметь уникальное полное доменное имя. `exec bash` сразу обновляет приглашение в терминале без перезагрузки.

```bash
# ISP
hostnamectl set-hostname isp.au-team.irpo; exec bash
```
```bash
# HQ-RTR
hostnamectl set-hostname hq-rtr.au-team.irpo; exec bash
```
```bash
# HQ-SRV
hostnamectl set-hostname hq-srv.au-team.irpo; exec bash
```
```bash
# HQ-CLI
hostnamectl set-hostname hq-cli.au-team.irpo; exec bash
```
```bash
# BR-RTR
hostnamectl set-hostname br-rtr.au-team.irpo; exec bash
```
```bash
# BR-FW
hostnamectl set-hostname br-fw.au-team.irpo; exec bash
```
```bash
# BR-SRV
hostnamectl set-hostname br-srv.au-team.irpo; exec bash
```

### 1.2. Таблица IP-адресации
| Устройство | Интерфейс и IP-адрес | Шлюз | Назначение |
| :--- | :--- | :--- | :--- |
| **ISP** | `ens3` (DHCP), `ens4` (`172.16.1.1/28`), `ens5` (`172.16.2.1/28`) | DHCP | Интернет / стыки с офисами |
| **HQ-RTR** | `ens3` (`172.16.1.2/28`), `vlan100` (`192.168.100.1/27`), `vlan200` (`192.168.200.1/28`), `vlan999` (`192.168.99.1/29`) | `172.16.1.1` | Роутер HQ (маски /27 ≤ 32, /28 ≤ 16, /29 ≤ 8) |
| **HQ-SRV** | `ens3` (`192.168.100.2/27`) | `192.168.100.1` | Сервер HQ (VLAN 100) |
| **HQ-CLI** | `ens3` (временно `192.168.200.2/28`, затем DHCP → `192.168.200.5/28`) | `192.168.200.1` | Клиент HQ (VLAN 200) |
| **BR-RTR** | `ens3` (`172.16.2.2/28`), `ens4` (`172.16.10.1/30`) | `172.16.2.1` | Роутер BR (маска /30 — минимальная) |
| **BR-FW** | `ens3` (`172.16.10.2/30`), `ens4` (`172.16.20.1/28`) | `172.16.10.1` | Межсетевой экран филиала |
| **BR-SRV** | `ens3` (`172.16.20.2/28`) | `172.16.20.1` | Сервер BR |

### 1.3. Форвардинг и динамический NAT (ISP, HQ-RTR, BR-RTR, BR-FW)
**Зачем:**
* `net.ipv4.ip_forward=1` разрешает Linux пересылать пакеты между своими сетевыми интерфейсами (без него маршрутизатор не работает).
* `nftables` с правилом `masquerade` подменяет локальные IP на адрес внешнего интерфейса (выход в интернет), а `meta l4proto { gre, ipip, ospf } counter return` защищает туннель и OSPF от NAT.

**Выполнить на ISP, HQ-RTR, BR-RTR и BR-FW:**
```bash
nano /etc/sysctl.d/sysctl.conf
```
Вставить:
```text
net.ipv4.ip_forward=1
```
Применить:
```bash
sysctl --system
```
Открыть конфиг межсетевого экрана:
```bash
nano /etc/nftables.conf
```
Привести к виду:
```text
#!/usr/sbin/nft -f

flush ruleset

table ip nat {
    chain postrouting {
        type nat hook postrouting priority 100; policy accept;
        meta l4proto { gre, ipip, ospf } counter return
        masquerade
    }
}

table inet filter {
    chain input {
        type filter hook input priority filter;
    }
    chain forward {
        type filter hook forward priority filter;
    }
    chain output {
        type filter hook output priority filter;
    }
}
```

### 1.4. Настройка сети (`/etc/network/interfaces`)
**Теория:** `auto` включает интерфейс при старте; `iface ... inet dhcp/static` задаёт режим; `gateway` — адрес шлюза; `post-up` запускает команду сразу после поднятия сети (применяет `nftables`).

Открываем на каждом узле:
```bash
nano /etc/network/interfaces
```

**ISP:**
```text
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet dhcp

auto ens4
iface ens4 inet static
address 172.16.1.1/28

auto ens5
iface ens5 inet static
address 172.16.2.1/28

post-up nft -f /etc/nftables.conf || true
```

**HQ-RTR (временно до настройки VLAN):**
```text
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 172.16.1.2/28
gateway 172.16.1.1

auto ens4
iface ens4 inet static
address 192.168.100.1/27

auto ens5
iface ens5 inet static
address 192.168.200.1/28

auto ens6
iface ens6 inet static
address 192.168.99.1/29

post-up nft -f /etc/nftables.conf || true
```

**HQ-SRV:**
```text
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 192.168.100.2/27
gateway 192.168.100.1
```

**HQ-CLI (временно статика до DHCP):**
```text
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 192.168.200.2/28
gateway 192.168.200.1
```

**BR-RTR:**
```text
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 172.16.2.2/28
gateway 172.16.2.1

auto ens4
iface ens4 inet static
address 172.16.10.1/30

post-up nft -f /etc/nftables.conf || true
```

**BR-FW:**
```text
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 172.16.10.2/30
gateway 172.16.10.1

auto ens4
iface ens4 inet static
address 172.16.20.1/28

post-up nft -f /etc/nftables.conf || true
```

**BR-SRV:**
```text
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 172.16.20.2/28
gateway 172.16.20.1
```

**Применить и проверить на каждом узле:**
```bash
systemctl restart networking
ip -br a
ping -c 3 8.8.8.8
```
*(Если адреса слетают: `systemctl restart NetworkManager && systemctl restart networking` или `reboot`.)*

### 1.5. Локальные учётные записи и беспарольный `sudo`
**Зачем:** работа под `root` небезопасна; создаём админских пользователей с повышением прав без пароля (`NOPASSWD:ALL`). Если ошибся — удали через `userdel <имя>` и `rm -r /home/<имя>`.

**На HQ-RTR и BR-RTR** (пароль `P@ssw0rd`, остальные поля — Enter):
```bash
adduser net_admin
usermod -aG sudo net_admin
visudo
```
Добавить в конец файла:
```text
net_admin ALL=(ALL:ALL) NOPASSWD:ALL
```

**На HQ-SRV и BR-SRV** (UID `2027`, пароль `P@ssw0rd`):
```bash
adduser --uid 2027 sshuser
usermod -aG sudo sshuser
visudo
```
Добавить в конец файла:
```text
sshuser ALL=(ALL:ALL) NOPASSWD:ALL
```

**Проверка:** `su - sshuser` → `sudo -i` (пароль не должен запрашиваться).

### 1.6. Коммутация VLAN на HQ-RTR (Open vSwitch)
**Зачем:** разделяем трафик серверов (VLAN 100), клиентов (VLAN 200) и управления (VLAN 999) на уровне L2 с помощью виртуального коммутатора `hq-sw` и внутренних L3-интерфейсов (`type=internal`).

```bash
# На HQ-RTR
apt install -y openvswitch-switch openssh-server
ovs-vsctl add-br hq-sw
ovs-vsctl add-port hq-sw ens4 tag=100
ovs-vsctl add-port hq-sw ens5 tag=200
ovs-vsctl add-port hq-sw ens6 tag=999
ovs-vsctl add-port hq-sw vlan100 tag=100 -- set interface vlan100 type=internal
ovs-vsctl add-port hq-sw vlan200 tag=200 -- set interface vlan200 type=internal
ovs-vsctl add-port hq-sw vlan999 tag=999 -- set interface vlan999 type=internal
```
Меняем физические интерфейсы `ens4/5/6` на `vlan100/200/999`:
```bash
nano /etc/network/interfaces
```
```text
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens3
iface ens3 inet static
address 172.16.1.2/28
gateway 172.16.1.1

auto vlan100
iface vlan100 inet static
address 192.168.100.1/27

auto vlan200
iface vlan200 inet static
address 192.168.200.1/28

auto vlan999
iface vlan999 inet static
address 192.168.99.1/29

post-up nft -f /etc/nftables.conf || true
post-up ip link set hq-sw up || true
```
Обязательно перезагружаем HQ-RTR, чтобы IP не задвоились на `ens4/5/6`:
```bash
reboot
```
Проверка после перезагрузки: `ip -br a`, `ping -c 3 192.168.100.2`, а с HQ-SRV: `ssh net_admin@192.168.99.1`.

### 1.7. Безопасный SSH (HQ-SRV и BR-SRV)
**Зачем:** переносим SSH со стандартного порта 22 на `2027`, пускаем только `sshuser`, ограничиваем до 2 попыток и выводим предупреждающий баннер. В Debian 13 отключаем `ssh.socket`, иначе порт `2027` проигнорируется.

```bash
# Выполнить на HQ-SRV и BR-SRV
apt update && apt install -y openssh-server
nano /etc/ssh/sshd_config
```
Раскомментировать / добавить вверху файла:
```text
Port 2027
AllowUsers sshuser
MaxAuthTries 2
Banner /etc/ssh_banner
```
Создать баннер:
```bash
nano /etc/ssh_banner
```
```text
**************************
* Authorized access only *
**************************
```
Применить и проверить порт 2027:
```bash
systemctl disable --now ssh.socket 2>/dev/null || true
systemctl enable --now ssh.service
systemctl restart ssh
ss -tlnp | grep 2027
```
Проверка с HQ-CLI: `ssh sshuser@192.168.100.2 -p 2027`.

### 1.8. GRE-туннель (HQ-RTR и BR-RTR)
**Зачем:** GRE инкапсулирует локальные пакеты и OSPF поверх сети провайдера (ISP), соединяя два офиса в единую сеть `10.10.10.0/30`. TTL=64 предотвращает зацикливание пакетов.

Запускаем на **HQ-RTR** и **BR-RTR**:
```bash
nmtui
```
*Редактировать подключение* → *Добавить* → *Туннель IP*:
* **HQ-RTR:** Имя профиля `gre`, Устройство `tun1`, Режим `GRE`, Родительский `ens3`, Локальный `172.16.1.2`, Удалённый `172.16.2.2`, IPv4 (Вручную): `10.10.10.1/30`.
* **BR-RTR:** Имя профиля `gre`, Устройство `tun1`, Режим `GRE`, Родительский `ens3`, Локальный `172.16.2.2`, Удалённый `172.16.1.2`, IPv4 (Вручную): `10.10.10.2/30`.

На **обоих** роутерах добавляем в конец `nano /etc/network/interfaces`:
```text
post-up ip link set tun1 up || true
```
Фиксируем TTL и перезапускаем сеть:
```bash
nmcli connection modify gre ip-tunnel.ttl 64
systemctl restart networking
```
Проверка: с HQ-RTR `ping -c 3 10.10.10.2`, с BR-RTR `ping -c 3 10.10.10.1`.

### 1.9. Динамическая маршрутизация OSPF — FRR (HQ-RTR, BR-RTR, BR-FW)
**Зачем:** OSPF (протокол состояния канала) автоматически обменивается маршрутами между офисами HQ и BR через туннель `tun1`. Пароль `P@ssw0rd` защищается хешем MD5.

**На всех трёх устройствах (HQ-RTR, BR-RTR, BR-FW):**
```bash
apt install -y frr
nano /etc/frr/daemons
```
Изменить `ospfd=no` на `ospfd=yes`. Затем:
```bash
systemctl enable --now frr
systemctl restart frr
vtysh
```

**Внутри `vtysh` на HQ-RTR:**
```text
conf t
int tun1
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
router ospf
 router-id 1.1.1.1
 area 0 authentication message-digest
 network 10.10.10.0/30 area 0
 network 192.168.100.0/27 area 0
 network 192.168.200.0/28 area 0
 network 192.168.99.0/29 area 0
 exit
exit
wr
exit
```

**Внутри `vtysh` на BR-RTR:**
```text
conf t
int tun1
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
int ens4
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
router ospf
 router-id 2.2.2.2
 area 0 authentication message-digest
 network 10.10.10.0/30 area 0
 network 172.16.10.0/30 area 0
 exit
exit
wr
exit
```

**Внутри `vtysh` на BR-FW:**
```text
conf t
int ens3
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
router ospf
 router-id 3.3.3.3
 area 0 authentication message-digest
 network 172.16.10.0/30 area 0
 network 172.16.20.0/28 area 0
 exit
exit
wr
exit
```

Перезагружаем все три устройства (`reboot`) и проверяем соседство (должен быть статус `Full`):
```bash
vtysh -c "show ip ospf neighbor"
```
*(Если OSPF не поднялся: `systemctl restart NetworkManager && sleep 3 && systemctl restart frr`.)*

### 1.10. DHCP-сервер (HQ-RTR) и клиент (HQ-CLI)
**Зачем:** автоматическая выдача IP, шлюза и DNS для HQ-CLI с резервацией постоянного адреса `192.168.200.5` по `dhcp-client-identifier`.

**На HQ-RTR:**
```bash
apt install -y isc-dhcp-server
nano /etc/default/isc-dhcp-server
```
Прописать: `INTERFACESv4="vlan200"`.

Открыть конфиг DHCP:
```bash
nano /etc/dhcp/dhcpd.conf
```
Задать домен/DNS, раскомментировать `authoritative;` и добавить в конец:
```text
option domain-name "au-team.irpo";
option domain-name-servers 192.168.100.2;
authoritative;

subnet 192.168.200.0 netmask 255.255.255.240 {
  range 192.168.200.2 192.168.200.14;
  option routers 192.168.200.1;
}

host hq-cli {
  option dhcp-client-identifier "hq-cli";
  fixed-address 192.168.200.5;
}
```
Перезапустить: `systemctl restart isc-dhcp-server`.

**На HQ-CLI:**
```bash
apt install -y isc-dhcp-client
nano /etc/network/interfaces
```
Заменить статику на:
```text
auto ens3
iface ens3 inet dhcp
```
Задать идентификатор клиента:
```bash
nano /etc/dhcp/dhclient.conf
```
Добавить строку:
```text
send dhcp-client-identifier "hq-cli";
```
Перезапустить сеть: `systemctl restart networking` (если получит 2 IP — удали проводное подключение в `nmtui`).

### 1.11. DNS-сервер `dnsmasq` (HQ-SRV)
**Зачем:** сопоставляет имена узлов и IP-адреса (A и PTR записи), пересылает внешние запросы на `8.8.8.8`, а SRV-запросы Active Directory — на контроллер домена `BR-SRV` (`172.16.20.2`).

```bash
# На HQ-SRV
apt install -y dnsmasq
nano /etc/dnsmasq.conf
```
Вставить:
```text
interface=ens3
domain=au-team.irpo
server=8.8.8.8
listen-address=192.168.100.2
no-resolv
no-hosts
server=/au-team.irpo/172.16.20.2

address=/hq-rtr.au-team.irpo/192.168.100.1
address=/hq-srv.au-team.irpo/192.168.100.2
address=/hq-cli.au-team.irpo/192.168.200.5
address=/br-rtr.au-team.irpo/172.16.10.1
address=/br-fw.au-team.irpo/172.16.20.1
address=/br-srv.au-team.irpo/172.16.20.2
address=/docker.au-team.irpo/172.16.2.1
address=/web.au-team.irpo/172.16.1.1

ptr-record=2.100.168.192.in-addr.arpa,hq-srv.au-team.irpo
ptr-record=2.20.16.172.in-addr.arpa,br-srv.au-team.irpo
```
На **HQ-SRV** в `nano /etc/resolv.conf` поставить `nameserver 127.0.0.1` и перезапустить:
```bash
systemctl restart dnsmasq
```
На **HQ-RTR, HQ-CLI, BR-RTR, BR-FW, BR-SRV** в `nano /etc/resolv.conf` указать:
```text
nameserver 192.168.100.2
```
Проверка: `ping -c 2 hq-srv.au-team.irpo`.

### 1.12. Часовой пояс (НА ВСЕХ УСТРОЙСТВАХ)
```bash
timedatectl set-timezone Asia/Krasnoyarsk
timedatectl
```

---

## МОДУЛЬ 2. ОРГАНИЗАЦИЯ СЕТЕВОГО АДМИНИСТРИРОВАНИЯ

### 2.1. Контроллер домена Samba AD DC (BR-SRV) и ввод HQ-CLI
**Зачем:** централизованное управление пользователями, паролями и правами через Active Directory. Пакет `samba-ad-provision` обязателен в Debian 13 (содержит схему AD). Перед развёртыванием отключаем конфликтующие юниты `smbd/nmbd/winbind` и очищаем фаервол, чтобы трафик до `BR-SRV` не отбивался.

> Перед стартом убедись, что на **BR-SRV** в `/etc/resolv.conf` стоит `nameserver 192.168.100.2`, а пинг с `HQ-CLI` до `172.16.20.2` проходит без потерь.

**На BR-SRV:**
```bash
nft flush ruleset 2>/dev/null || true
DEBIAN_FRONTEND=noninteractive apt install -y samba smbclient winbind libnss-winbind krb5-user net-tools samba-ad-provision

systemctl disable --now smbd nmbd winbind samba-ad-dc 2>/dev/null || true
rm -f /etc/samba/smb.conf

samba-tool domain provision --use-rfc2307 --realm=AU-TEAM.IRPO --domain=AU-TEAM --server-role=dc --dns-backend=SAMBA_INTERNAL --option="dns forwarder = 192.168.100.2" --adminpass='P@ssw0rd'

cp -f /var/lib/samba/private/krb5.conf /etc/krb5.conf
systemctl unmask samba-ad-dc 2>/dev/null || true
systemctl enable --now samba-ad-dc
```

Политика паролей (мин. 8 символов, блокировка после 5 попыток, сброс счётчика через 30 мин), создание группы `hq` и 5 пользователей:
```bash
samba-tool domain passwordsettings set --min-pwd-length=8 --account-lockout-threshold=5 --account-lockout-duration=0 --reset-account-lockout-after=30
samba-tool group add hq
for i in 1 2 3 4 5; do
  samba-tool user create hquser$i 'P@ssw0rd'
  samba-tool group addmembers hq hquser$i
done
samba-tool group listmembers hq
```

**На HQ-CLI** *(в `/etc/resolv.conf` должен быть `nameserver 192.168.100.2`)*:
```bash
DEBIAN_FRONTEND=noninteractive apt install -y realmd sssd sssd-tools libnss-sss libpam-sss adcli packagekit krb5-user samba-common
echo 'P@ssw0rd' | realm join -U administrator au-team.irpo
pam-auth-update --enable mkhomedir
realm permit --all
echo '%hq@au-team.irpo ALL=(ALL) /usr/bin/cat, /usr/bin/grep, /usr/bin/id' > /etc/sudoers.d/hq-users
chmod 440 /etc/sudoers.d/hq-users
realm list
```
Проверка на HQ-CLI: `su - hquser1@au-team.irpo` → внутри выполнить `sudo id` (пароль `P@ssw0rd`).

### 2.2. Служба сетевого времени Chrony
**Зачем:** синхронизация часов всех узлов (критично для Kerberos и логов). ISP раздаёт время со стратумом 5.

Устанавливаем `apt install -y chrony` на **ISP, HQ-SRV, HQ-CLI, BR-RTR, BR-SRV**. Везде открываем `nano /etc/chrony/chrony.conf`, комментируем `#pool ...` и добавляем в конец:
* **ISP:**
  ```text
  server ntp1.vniiftri.ru iburst prefer minstratum 5
  local stratum 5
  allow 0.0.0.0/0
  ```
* **HQ-SRV и HQ-CLI:** `server 172.16.1.1 iburst`
* **BR-RTR и BR-SRV:** `server 172.16.2.1 iburst`

Везде перезапускаем и проверяем (`^*` означает активную синхронизацию):
```bash
systemctl restart chronyd
chronyc sources
```

### 2.3. Ansible (BR-SRV)
**Зачем:** централизованное управление и автоматизация без агентов по SSH.

Предварительно на **HQ-CLI** и **BR-FW**:
```bash
apt install -y openssh-server
adduser --disabled-password --gecos "" sshuser
echo 'sshuser:P@ssw0rd' | chpasswd
usermod -aG sudo sshuser
echo 'sshuser ALL=(ALL:ALL) NOPASSWD:ALL' > /etc/sudoers.d/sshuser
chmod 440 /etc/sudoers.d/sshuser
```
На **BR-RTR**: `apt install -y openssh-server`.

**На BR-SRV:**
```bash
apt install -y ansible sshpass
mkdir -p /etc/ansible
cat << 'EOF' > /etc/ansible/ansible.cfg
[defaults]
host_key_checking=False
EOF

cat << 'EOF' > /etc/ansible/hosts
[all]
hq-rtr ansible_host=192.168.100.1 ansible_user=net_admin ansible_password=P@ssw0rd
hq-srv ansible_host=192.168.100.2 ansible_user=sshuser ansible_password=P@ssw0rd ansible_port=2027
hq-cli ansible_host=192.168.200.5 ansible_user=sshuser ansible_password=P@ssw0rd
br-rtr ansible_host=172.16.10.1 ansible_user=net_admin ansible_password=P@ssw0rd
br-fw ansible_host=172.16.10.2 ansible_user=sshuser ansible_password=P@ssw0rd

[all:vars]
ansible_python_interpreter=/usr/bin/python3.13
ansible_become_password=P@ssw0rd
EOF

ansible all -m ping
```
Проверка: все 5 хостов отвечают `"ping": "pong"`.

### 2.4. Веб-приложение в Docker (BR-SRV)
**Зачем:** запуск изолированного стека (сайт + MariaDB) из готовых локальных образов на порту 8080. Образ `Additional.iso` монтируем и копируем прямо в терминале (без Xarchiver).

```bash
# На BR-SRV
apt install -y docker.io docker-compose
wget [http://192.168.227.92:8081/Additional.iso](http://192.168.227.92:8081/Additional.iso) -O /root/Additional.iso
mkdir -p /mnt/iso /root/Additional /root/testapp
mount -o loop /root/Additional.iso /mnt/iso
cp -r /mnt/iso/. /root/Additional/
umount /mnt/iso

docker image load -i /root/Additional/docker/site_latest.tar
docker image load -i /root/Additional/docker/mariadb_latest.tar
cp /root/Additional/compose.yaml /root/testapp/
cd /root/testapp && docker compose up -d
docker ps
```
Проверка с HQ-CLI в браузере: `http://172.16.20.2:8080`.

### 2.5. Веб-приложение Apache + MariaDB + PHP (HQ-SRV)
**Зачем:** классический LAMP-стек (Apache отдаёт PHP-страницу, MariaDB хранит таблицу сотрудников).

```bash
# На HQ-SRV
apt install -y apache2 mariadb-server mariadb-client php8.4 php8.4-mysqli
wget [http://192.168.227.92:8081/Additional.iso](http://192.168.227.92:8081/Additional.iso) -O /root/Additional.iso
mkdir -p /mnt/iso /root/Additional
mount -o loop /root/Additional.iso /mnt/iso
cp -r /mnt/iso/. /root/Additional/
umount /mnt/iso

cp /root/Additional/web/dump.sql /tmp/
mysql -u root -e "CREATE DATABASE IF NOT EXISTS webdb; CREATE USER IF NOT EXISTS 'web'@'localhost' IDENTIFIED BY 'P@ssw0rd'; GRANT ALL PRIVILEGES ON webdb.* TO 'web'@'localhost'; FLUSH PRIVILEGES;"
mysql -u root webdb < /tmp/dump.sql

mkdir -p /var/www/html
cp /root/Additional/web/index.php /root/Additional/web/logo.png /var/www/html/
rm -f /var/www/html/index.html
sed -i 's/\$servername = .*/\$servername = "localhost";/' /var/www/html/index.php
sed -i 's/\$username = .*/\$username = "web";/' /var/www/html/index.php
sed -i 's/\$password = .*/\$password = "P@ssw0rd";/' /var/www/html/index.php
sed -i 's/\$dbname = .*/\$dbname = "webdb";/' /var/www/html/index.php

chown -R www-data:www-data /var/www/html
chmod -R 755 /var/www/html
systemctl enable --now apache2 && systemctl restart apache2
```
Проверка с HQ-CLI: `http://192.168.100.2/`.

### 2.6. Статический проброс портов DNAT (HQ-RTR и BR-RTR)
**Зачем:** открываем доступ извне (со стороны ISP) к внутренним веб-приложениям (порт 8080) и SSH серверов (порт 2027).

**На HQ-RTR:**
```bash
cat << 'EOF' > /etc/nftables.conf
#!/usr/sbin/nft -f

flush ruleset

table ip nat {
    chain prerouting {
        type nat hook prerouting priority 0; policy accept;
        iifname "ens3" tcp dport 8080 dnat to 192.168.100.2:80
        iifname "ens3" tcp dport 2027 dnat to 192.168.100.2:2027
    }
    chain postrouting {
        type nat hook postrouting priority 100; policy accept;
        meta l4proto { gre, ipip, ospf } counter return
        masquerade
    }
}

table inet filter {
    chain input { type filter hook input priority filter; }
    chain forward { type filter hook forward priority filter; }
    chain output { type filter hook output priority filter; }
}
EOF
nft -f /etc/nftables.conf && systemctl restart nftables
```

**На BR-RTR:**
```bash
cat << 'EOF' > /etc/nftables.conf
#!/usr/sbin/nft -f

flush ruleset

table ip nat {
    chain prerouting {
        type nat hook prerouting priority 0; policy accept;
        iifname "ens3" tcp dport 8080 dnat to 172.16.20.2:8080
        iifname "ens3" tcp dport 2027 dnat to 172.16.20.2:2027
    }
    chain postrouting {
        type nat hook postrouting priority 100; policy accept;
        meta l4proto { gre, ipip, ospf } counter return
        masquerade
    }
}

table inet filter {
    chain input { type filter hook input priority filter; }
    chain forward { type filter hook forward priority filter; }
    chain output { type filter hook output priority filter; }
}
EOF
nft -f /etc/nftables.conf && systemctl restart nftables
```
Проверка с ISP: `ssh sshuser@172.16.1.2 -p 2027` и `ssh sshuser@172.16.2.2 -p 2027`; в браузере `http://172.16.1.2:8080` и `http://172.16.2.2:8080`.

### 2.7. Яндекс Браузер (HQ-CLI)
Скачать `Yandex.deb` в `/root`:
```bash
apt install -y /root/Yandex.deb
yandex-browser-stable --no-sandbox
```

---

## МОДУЛЬ 3. ЭКСПЛУАТАЦИЯ ОБЪЕКТОВ СЕТЕВОЙ ИНФРАСТРУКТУРЫ

### 3.1. Импорт пользователей в домен (BR-SRV)
> Скрипт импортирует ~500 пользователей и работает 5–10 минут — не прерывай его, пока идёт импорт, делай пункты `3.2–3.7` на ISP и HQ-SRV.

```bash
cd /root/Additional
bash import.sh
samba-tool user list | head -n 20
```
Проверка на HQ-CLI: `su - egoff@au-team.irpo`.

### 3.2. Обратный прокси Nginx и Web-аутентификация (ISP)
**Зачем:** единая точка входа по доменным именам (`web.au-team.irpo` и `docker.au-team.irpo`) + защита входа логином `WEB` / `P@ssw0rd`. Сразу раскомментируем `server_names_hash_bucket_size 64;` и готовим SSH + папку `/etc/nginx/ssl` для следующего пункта.

```bash
# На ISP
apt install -y nginx apache2-utils openssh-server
mkdir -p /etc/nginx/ssl
echo "PermitRootLogin yes" > /etc/ssh/sshd_config.d/99-root.conf
systemctl restart ssh

htpasswd -bc /etc/nginx/.htpasswd WEB P@ssw0rd
sed -i 's/# server_names_hash_bucket_size 64;/server_names_hash_bucket_size 64;/' /etc/nginx/nginx.conf

cat << 'EOF' > /etc/nginx/sites-available/proxy
server {
    listen 80;
    server_name web.au-team.irpo;
    auth_basic "Restricted Access";
    auth_basic_user_file /etc/nginx/.htpasswd;
    location / {
        proxy_pass [http://172.16.1.2:8080](http://172.16.1.2:8080);
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
server {
    listen 80;
    server_name docker.au-team.irpo;
    location / {
        proxy_pass [http://172.16.2.2:8080](http://172.16.2.2:8080);
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
EOF

ln -sf /etc/nginx/sites-available/proxy /etc/nginx/sites-enabled/proxy
nginx -t && systemctl restart nginx
```
Проверка на HQ-CLI: `http://web.au-team.irpo` (`WEB` / `P@ssw0rd`) и `http://docker.au-team.irpo`.

### 3.3. Центр сертификации (HQ-SRV) и перевод прокси на HTTPS (ISP)
**Зачем:** шифруем трафик сайтов по HTTPS с помощью собственного CA (сертификаты на 30 дней с SAN) и добавляем корневой сертификат `ca.crt` в доверенные на HQ-CLI.

**На HQ-SRV:**
```bash
mkdir -p /root/ca && cd /root/ca
openssl req -x509 -newkey rsa:2048 -keyout ca.key -out ca.crt -days 30 -nodes -subj "/CN=au-team.irpo"
openssl req -newkey rsa:2048 -keyout web.key -out web.csr -nodes -subj "/CN=web.au-team.irpo" -addext "subjectAltName=DNS:web.au-team.irpo"
openssl x509 -req -in web.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out web.crt -days 30 -sha256 -copy_extensions copy
openssl req -newkey rsa:2048 -keyout docker.key -out docker.csr -nodes -subj "/CN=docker.au-team.irpo" -addext "subjectAltName=DNS:docker.au-team.irpo"
openssl x509 -req -in docker.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out docker.crt -days 30 -sha256 -copy_extensions copy

scp /root/ca/*.crt /root/ca/*.key root@172.16.1.1:/etc/nginx/ssl/
scp /root/ca/ca.crt sshuser@192.168.200.5:/tmp/
```
*(Пароль `root@172.16.1.1` — `Test123`, пароль `sshuser@192.168.200.5` — `P@ssw0rd`.)*

**На ISP** *(перевод прокси на порт 443)*:
```bash
cat << 'EOF' > /etc/nginx/sites-available/proxy
server {
    listen 443 ssl;
    server_name web.au-team.irpo;
    ssl_certificate /etc/nginx/ssl/web.crt;
    ssl_certificate_key /etc/nginx/ssl/web.key;
    auth_basic "Restricted Access";
    auth_basic_user_file /etc/nginx/.htpasswd;
    location / {
        proxy_pass [http://172.16.1.2:8080](http://172.16.1.2:8080);
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
server {
    listen 443 ssl;
    server_name docker.au-team.irpo;
    ssl_certificate /etc/nginx/ssl/docker.crt;
    ssl_certificate_key /etc/nginx/ssl/docker.key;
    location / {
        proxy_pass [http://172.16.2.2:8080](http://172.16.2.2:8080);
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Accept-Encoding "";
        sub_filter '[http://docker.au-team.irpo](http://docker.au-team.irpo)' '[https://docker.au-team.irpo](https://docker.au-team.irpo)';
        sub_filter_once off;
    }
}
EOF
nginx -t && systemctl restart nginx
```

**На HQ-CLI:** в Яндекс Браузере открыть `browser://settings/certificates` → *Локальные сертификаты* → *Установленные вами* → *Импорт* в *Доверенные* (`/tmp/ca.crt`), полностью перезапустить браузер и проверить `https://web.au-team.irpo` и `https://docker.au-team.irpo`.

### 3.4. Мониторинг `atop` (HQ-SRV)
**Зачем:** непрерывная запись нагрузки CPU/RAM/диска/сети каждые 7 минут (420 сек).
```bash
apt install -y atop
sed -i 's/^LOGINTERVAL=.*/LOGINTERVAL=420/' /etc/default/atop
systemctl enable --now atop && systemctl restart atop
systemctl is-active atop && grep LOGINTERVAL /etc/default/atop
```

### 3.5. Принт-сервер CUPS (HQ-SRV и HQ-CLI)
**На HQ-SRV:**
```bash
apt install -y cups printer-driver-cups-pdf
sed -i 's/^Listen localhost:631/Listen 0.0.0.0:631/' /etc/cups/cupsd.conf
systemctl enable --now cups && systemctl restart cups
cupsctl --remote-any --share-printers
lpstat -p -d
```
**На HQ-CLI:**
```bash
apt install -y cups-client
lpadmin -p PDF -E -v ipp://192.168.100.2:631/printers/PDF
lpadmin -d PDF
lpstat -d
```

### 3.6. Инвентаризация машин через Ansible (BR-SRV)
```bash
mkdir -p /etc/ansible/PC-INFO
cp /root/Additional/playbook/get_hostname_address.yml /etc/ansible/
ansible-playbook -i /etc/ansible/hosts /etc/ansible/get_hostname_address.yml
ls -l /etc/ansible/PC-INFO/ && cat /etc/ansible/PC-INFO/*.yml
```

### 3.7. Защита SSH через `fail2ban` (HQ-SRV)
**Зачем:** бан IP на 1 минуту после 3 неверных паролей на порту 2027. В Debian 13 обязательны `backend = systemd` и `banaction = nftables-multiport`.
```bash
apt install -y fail2ban
cat << 'EOF' > /etc/fail2ban/jail.local
[sshd]
enabled = true
port = 2027
backend = systemd
banaction = nftables-multiport
maxretry = 3
bantime = 1m
EOF
systemctl enable --now fail2ban && systemctl restart fail2ban
fail2ban-client status sshd
```

### 3.8. Резервное копирование UrBackup (HQ-SRV и HQ-CLI)
**Зачем:** аналог «Кибер Бэкап» — сервер управления на HQ-SRV, узел хранения `/backup` на HQ-CLI (примонтирован через SSHFS).

**На HQ-CLI:**
```bash
mkdir -p /backup && chmod 777 /backup
```
**На HQ-SRV** *(при запросе пути указать `/backup`)*:
```bash
wget [https://hndl.urbackup.org/Server/latest/urbackup-server_amd64.deb](https://hndl.urbackup.org/Server/latest/urbackup-server_amd64.deb) -O /tmp/urbackup-server.deb
apt install -y /tmp/urbackup-server.deb sshfs
```
**На HQ-SRV** *(монтирование `/backup` и установка клиента — выбрать вариант `5`)*:
```bash
systemctl stop urbackupsrv
sshfs sshuser@192.168.200.5:/backup /backup \
  -o allow_other \
  -o default_permissions \
  -o uid=$(id -u urbackup) \
  -o gid=$(id -g urbackup)
systemctl start urbackupsrv

wget "[https://hndl.urbackup.org/Client/2.5.29/UrBackup%20Client%20Linux%202.5.29.sh](https://hndl.urbackup.org/Client/2.5.29/UrBackup%20Client%20Linux%202.5.29.sh)" -O /tmp/urbackup-client.sh
bash /tmp/urbackup-client.sh
```
**В браузере HQ-CLI (`http://192.168.100.2:55414`):**
1. Настройки → Пользователи → создать `irpoadmin` / `P@ssw0rd` (Administrator).
2. Добавить новую группу `irpo`.
3. Статус → Добавить клиента `192.168.100.2`.
4. Настройки клиента → Файловые бэкапы → каталог `/etc`, привязать к группе `irpo`, сохранить.
5. Статус → запустить **Полный файловый бэкап**. Проверить на HQ-CLI: `ls -la /backup/`.

---

## МОДУЛЬ 4. ДИАГНОСТИКА И ОБСЛУЖИВАНИЕ ИНФРАСТРУКТУРЫ

### 4.1. Тест пропускной способности `iperf3`
```bash
# На HQ-SRV (сервер)
DEBIAN_FRONTEND=noninteractive apt install -y iperf3
iperf3 -s
```
```bash
# На BR-SRV (клиент)
DEBIAN_FRONTEND=noninteractive apt install -y iperf3
iperf3 -c 192.168.100.2 -t 10 | tee /tmp/speedtest.txt
cat /tmp/speedtest.txt
```

### 4.2. Планировщик задач Cron (HQ-SRV)
**Зачем:** ежедневная очистка кэша DNS (перезапуск `dnsmasq`) в 08:00.
```bash
(crontab -l 2>/dev/null; echo "0 8 * * * systemctl restart dnsmasq") | crontab -
crontab -l && systemctl is-active cron
```

### 4.3. Автовосстановление FRR через Ansible (BR-SRV)
```bash
wget [http://192.168.227.92:8081/frr_recovery.yml](http://192.168.227.92:8081/frr_recovery.yml) -O /etc/ansible/frr_recovery.yml
ansible-playbook -i /etc/ansible/hosts /etc/ansible/frr_recovery.yml
```
Проверка на HQ-RTR / BR-RTR / BR-FW: `systemctl is-enabled frr-recovery`.

### 4.4. Мониторинг процессов `htop` (HQ-SRV)
```bash
apt install -y htop
htop
```
Внутри нажать `F4` → ввести `apache2` → `Enter`.

### 4.5. Анализ журнала SSH (HQ-SRV)
```bash
journalctl -u ssh | grep "Failed password" > /tmp/failed_logins.txt
ls -l /tmp/failed_logins.txt && cat /tmp/failed_logins.txt
```
```
