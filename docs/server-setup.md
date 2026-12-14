# Конфигурация виртуальной машины devops-vm

## 1. Параметры машины
- Гипервизор: Oracle VirtualBox 7.x, имя машины devops-vm
- ОС: Ubuntu Server 26.04.1 LTS (образ ubuntu-26.04.1-live-server-amd64.iso), тип Linux / Ubuntu (64-bit)
- Оперативная память: 2048 МБ
- Процессоры: 2 ядра
- Диск: 25 ГБ, динамический (без предварительного выделения), вся область диска без LVM
- Установка ручная (автоматическая установка VirtualBox отключена), установлен OpenSSH server
- Имя узла: devops-vm, полное имя devops-vm.devops.local (hostnamectl и строка 127.0.1.1 в /etc/hosts)

## 2. Сетевые интерфейсы
- Адаптер 1, тип NAT, интерфейс enp0s3, адрес 10.0.2.15/24: выход в интернет и доступ с хоста через проброс порта
- Адаптер 2, тип Host-only (VirtualBox Host-Only Ethernet Adapter), интерфейс enp0s8, адрес 192.168.56.101/24 (DHCP): прямой доступ с хоста, сеть 192.168.56.0/24, адрес хоста 192.168.56.1
- На хосте в файл hosts добавлена запись 192.168.56.101 devops.local

## 3. Правило проброса портов
- Адаптер 1 (NAT), правило ssh, протокол TCP
- Адрес хоста 127.0.0.1, порт хоста 2222, порт гостевой системы 2222
- Первоначально порт гостевой системы был 22, после смены порта SSH изменён на 2222

## 4. Учётные записи
- student: создан при установке, группа sudo, парольный вход в консоли ВМ; по SSH недоступен (AllowUsers devops)
- devops: группы devops, sudo, users; создан командой sudo adduser devops, затем sudo usermod -aG sudo devops; вход по SSH только по ключу
- Ключ: пара ed25519 devops_vm, создана на хосте командой ssh-keygen -t ed25519 -C "devops-vm-key" -f ~/.ssh/devops_vm; открытый ключ добавлен в /home/devops/.ssh/authorized_keys (права каталога .ssh 700, файла 600)
- Вход с хоста: ssh devops (запись Host devops в ~/.ssh/config хоста: HostName 127.0.0.1, Port 2222, User devops, IdentityFile ~/.ssh/devops_vm, IdentitiesOnly yes)

## 5. Служба SSH
- Порт 2222 (вместо 22)
- Резервная копия исходного файла: /etc/ssh/sshd_config.backup; основной файл /etc/ssh/sshd_config не изменялся
- Файл настроек: /etc/ssh/sshd_config.d/99-hardening.conf
- Директивы: Port 2222, PermitRootLogin no, PasswordAuthentication no, PubkeyAuthentication yes, PermitEmptyPasswords no, MaxAuthTries 3, LoginGraceTime 30, AllowUsers devops, X11Forwarding no, ClientAliveInterval 300, ClientAliveCountMax 2
- В файле /etc/ssh/sshd_config.d/50-cloud-init.conf строка PasswordAuthentication yes закомментирована (иначе она имеет приоритет над 99-hardening.conf)
- Команды применения: sudo systemctl disable --now ssh.socket, sudo systemctl enable --now ssh.service, sudo systemctl restart ssh
- Проверка: sudo sshd -t, sudo sshd -T, sudo ss -tlnp | grep sshd (ожидается 0.0.0.0:2222)

## 6. Правила межсетевого экрана
- Политики по умолчанию: deny incoming, allow outgoing, routed disabled
- Правила: 2222/tcp LIMIT (SSH rate-limited), 80/tcp ALLOW (HTTP), 443/tcp ALLOW (HTTPS), для IPv4 и IPv6
- Порядок применения: сначала default deny incoming, default allow outgoing и правила allow для 2222, 80, 443, затем sudo ufw enable, затем замена allow 2222/tcp на sudo ufw limit 2222/tcp
- Журнал событий: sudo ufw logging medium, файл /var/log/ufw.log

## 7. Снимки состояния
- 01-clean-install: 14.12.2026 11:24, чистая установка и обновление системы
- 02-keys-configured: 14.12.2026 11:35, пользователь devops, вход по ключу, ~/.ssh/config на хосте
- 03-ssh-hardened: 14.12.2026 11:43, усиление защиты SSH, порт 2222
