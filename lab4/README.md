# Лабораторная работа 4 Безопасность системы и управление файловыми системами в Debian Linux.
# Эканем Э.Э. ИЭ-25

---

## 1. Настройка сетевого экрана (UFW)

Для фильтрации сетевого трафика установил пакет ufw надстройки над системным межсетевым экраном iptables

### Установка и проверка исходного состояния
Обновляю индекс пакетов, устанавливаю утилиту и проверяю её статус до настройки

```bash
sudo apt update && sudo apt install -y ufw
sudo ufw status
```
<img width="802" height="400" alt="Снимок экрана 2026-12-19 022017 — копия" src="https://github.com/user-attachments/assets/7dab1ee1-1065-4a19-ac18-a05e3a23dd5d" />
<img width="287" height="47" alt="Снимок экрана 2026-12-19 022048 — копия" src="https://github.com/user-attachments/assets/49d9c058-d76c-43aa-b516-ee470e97dbf7" />

### Настройка правил и запуск
Настраиваю базовую политику безопасности блокирую весь входящий трафик и разрешаю весь исходящий. Открываю только три необходимых порта: SSH для удалённого доступа, а также HTTP и HTTPS для веб-трафика, после активирую защиту

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https
sudo ufw enable
```
<img width="505" height="443" alt="Снимок экрана 2026-12-19 022257 — копия" src="https://github.com/user-attachments/assets/6904cf30-90ab-49d6-a261-f937bb8cb3e9" />


### Проверка применяемых правил
Убеждаюсь, что правила применились как на уровне интерфейса ufw, так и на уровне таблиц ядра Linux (iptables)

```bash
sudo ufw status
sudo iptables -L -n
```
<img width="542" height="256" alt="Снимок экрана 2026-12-19 022438 — копия" src="https://github.com/user-attachments/assets/deded21e-4c76-487b-844f-294cc9f6a423" />
<img width="818" height="537" alt="Снимок экрана 2026-12-19 022551 — копия" src="https://github.com/user-attachments/assets/294e3503-cfda-45ac-a1d1-fc29a7e27a28" />



---

## 2. Обеспечение безопасности системы

### Автоматические обновления безопасности
Для автоматической установки критических обновлений установил и настроил пакет unattended-upgrades

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

Проверяю сгенерированный конфигурационный файл /etc/apt/apt.conf.d/20auto-upgrades и убеждаюсь, что фоновая служба запущена

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
systemctl status unattended-upgrades --no-pager
```
<img width="821" height="512" alt="Снимок экрана 2026-12-19 022728 — копия" src="https://github.com/user-attachments/assets/45577e7a-7e63-44e3-85b1-a4180c29c472" />
<img width="803" height="520" alt="Снимок экрана 2026-12-19 023631 — копия" src="https://github.com/user-attachments/assets/143d7ebb-c0d7-4384-9f0a-b03d7fbf55b5" />

---

### Защита от брутфорс-атак (Fail2ban)
Для автоматической блокировки IP-адресов при подборе паролей установил сервис fail2ban и добавил в автозагрузку

```bash
sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban
```
<img width="780" height="418" alt="Снимок экрана 2026-12-19 023905 — копия" src="https://github.com/user-attachments/assets/ee2db675-cde2-429e-be8e-7e14b9e3e85e" />
<img width="802" height="90" alt="Снимок экрана 2026-12-19 024007 — копия" src="https://github.com/user-attachments/assets/38b5fcf7-94d9-4a07-b79c-a9d18fcc9bca" />


Создал локальный конфигурационный файл ```/etc/fail2ban/jail.local``` с индивидуальными параметрами блокировки для службы SSH ```bantime = 30m, findtime = 15m, maxretry = 5``` и чтением логов через systemd

<img width="286" height="245" alt="Снимок экрана 2026-12-19 035316" src="https://github.com/user-attachments/assets/5c858ad8-896d-4b42-a73c-266af79244f2" />


Перезапускаю сервис и проверяю активность фильтрации для SSH

```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd
```
<img width="651" height="372" alt="Снимок экрана 2026-12-19 024944 — копия" src="https://github.com/user-attachments/assets/c48d66a1-4df0-40a3-b4d6-06b0b3435ed5" />


---

## 3. Управление файловыми системами

### Подключение и разметка нового виртуального диска
К виртуальной машине через контроллер SATA подключил дополнительный виртуальный диск (Debchick.vdi) объёмом 700мб в системе он определился как блочное устройство /dev/sdb.

<img width="343" height="387" alt="Снимок экрана 2026-12-19 025736 — копия" src="https://github.com/user-attachments/assets/5e8c2195-a760-4e6c-9d35-8bbce4aad506" />


С помощью утилиты fdisk на диске создал основной раздел /dev/sdb1, после чего раздел отформатировал в файловую систему ext4 и смонтировал в каталог /mnt/storage

```bash
lsblk
sudo fdisk /dev/sdb
sudo mkfs.ext4 /dev/sdb1
sudo mkdir -p /mnt/storage
sudo mount /dev/sdb1 /mnt/storage
df -hT /mnt/storage
```
<img width="457" height="207" alt="Снимок экрана 2026-12-19 030220 — копия" src="https://github.com/user-attachments/assets/fa69745b-85ca-4446-a49a-08ae88f60cec" />
<img width="448" height="197" alt="Снимок экрана 2026-12-19 030509 — копия" src="https://github.com/user-attachments/assets/acb593af-7c6e-44ca-bf64-cc9c6ab7b113" />
<img width="771" height="392" alt="Снимок экрана 2026-12-19 030805" src="https://github.com/user-attachments/assets/60d4a31d-3192-40c4-b7a4-4d3cbfcf4273" />

### Настройка автоматического монтирования
Чтобы диск подключался автоматически при каждом запуске ОС, в файл /etc/fstab добавил запись с использованием уникального идентификатора раздела (UUID) и опцией nofail

```UUID=f43a72ff-ff0a-4056-8290-4fdad6258c63  /mnt/storage  ext4  defaults,nofail  0  2```
Выполнил проверку корректности конфигурации

```bash
sudo systemctl daemon-reload
sudo umount /mnt/storage
sudo mount -a
df -h /mnt/storage
```
<img width="797" height="391" alt="Снимок экрана 2026-12-19 031525" src="https://github.com/user-attachments/assets/287e18b7-8deb-47b1-9184-41059a8cabdf" />
<img width="727" height="180" alt="Снимок экрана 2026-12-19 031801" src="https://github.com/user-attachments/assets/8017100a-f590-4fcb-9324-bb6eb2cab8af" />

---

## 4. Мониторинг дискового пространства

### Анализ дискового пространства системными утилитами
Провел диагностику разделов, каталогов и блочных устройств с помощью базовых утилит

```bash
df -h
sudo du -sh /mnt/storage /var/log
lsblk -f
sudo fdisk -l /dev/sdb
```
<img width="741" height="308" alt="Снимок экрана 2026-12-19 031857" src="https://github.com/user-attachments/assets/3d4f657c-7b68-4849-abd0-82b25e1baa4c" />
<img width="791" height="416" alt="Снимок экрана 2026-12-19 031945" src="https://github.com/user-attachments/assets/d2a90bb3-219d-426f-8580-7fb5264a4c03" />
<img width="570" height="245" alt="Снимок экрана 2026-12-19 032015" src="https://github.com/user-attachments/assets/a8f7583d-e479-444c-9d0e-fd85fb230e60" />

---

### Автоматическое оповещение при заполнении диска на 80%
Написан исполняемый bash скрипт /usr/local/bin/disk_check.sh, который отслеживает процент занятого места в разделе /mnt/storage и при достижении порога в 80% записывает предупреждение с меткой времени в журнал /var/log/disk_alert.log

```bash
#!/bin/bash

TARGET="/mnt/storage"
LIMIT=80
LOG_FILE="/var/log/disk_alert.log"

USAGE=$(df -P "$TARGET" | awk 'NR==2 {gsub("%",""); print $5}')

if [ "$USAGE" -ge "$LIMIT" ]; then
    echo "$(date '+%Y-%m-%d %H:%M:%S') [ВНИМАНИЕ] Раздел $TARGET заполнен на ${USAGE}% (порог: ${LIMIT}%)" >> "$LOG_FILE"
fi
```
<img width="1263" height="327" alt="Снимок экрана 2026-12-19 033230" src="https://github.com/user-attachments/assets/53f1dc9b-7bb3-496f-8e71-e6c074b8d92d" />
<img width="577" height="48" alt="Снимок экрана 2026-12-19 033157" src="https://github.com/user-attachments/assets/3ca9e801-20b7-4cf5-8655-0d02744ef9d3" />


Выдал права на исполнение и добавил периодическую задачу в планировщик cron суперпользователя

```bash
sudo chmod +x /usr/local/bin/disk_check.sh
sudo crontab -e
```

Содержимое crontab

<img width="420" height="23" alt="Снимок экрана 2026-12-19 033443" src="https://github.com/user-attachments/assets/738c99e7-2010-46f5-b7e3-15ffeb997b02" />

### Проверка срабатывания оповещения
Для тестирования скрипта на разделе /mnt/storage создал временный файл размером 570мб заполнение около 85%, после чего зафиксировано появление тревожной записи в журнале и выполнено удаление тестового файла

```bash
sudo fallocate -l 570M /mnt/storage/big_test_file.img
df -h /mnt/storage
cat /var/log/disk_alert.log
sudo rm /mnt/storage/big_test_file.img
```
<img width="787" height="200" alt="Снимок экрана 2026-12-19 033810" src="https://github.com/user-attachments/assets/434e0393-fa9d-48b6-b40c-9ed922e8e8e8" />

---

## Вывод
В ходе лабораторной работы настроен межсетевой экран UFW, активированы автоматические обновления безопасности и защита от брутфорс-атак Fail2ban, подключён и настроен дополнительный раздел ext4 с автомонтированием через /etc/fstab, а также реализован автоматический мониторинг заполнения диска на базе bash-скрипта и планировщика cron.
