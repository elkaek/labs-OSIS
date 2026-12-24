# Лабораторная работа 5 Настройка сети для 2ух виртуальных машин
# Эканем Э.Э. ИЭ-25

---

## Архитектура стенда

Для выполнения работы исходная виртуальная машина (debian) была клонирована мною с генерацией новых MAC-адресов сетевых адаптеров (debian-clientik) во избежание конфликтов на канальном уровне.

<img width="820" height="496" alt="Снимок экрана 2026-12-25 004847" src="https://github.com/user-attachments/assets/611edbb1-0ba3-438c-b381-bbffe0ffabda" />
<img width="320" height="426" alt="Снимок экрана 2026-12-25 004855" src="https://github.com/user-attachments/assets/78fc8874-c73f-4874-bcb3-90b6cdfa60fe" />

---

## 1. Настройка сети, SSH и межсетевого экрана UFW

### 1.1. Конфигурация сети и решение проблемы с DNS в режиме моста
Обе машины были переведены в режим Сетевого моста Bridged со стат. адресацией в подсети 192.168.1.0/24. Связь между машинами по локальной сети работала корректно но WiFi драйвер хостовой ОС (Windows) блокировал разрешение внешних DNS-запросов для виртуальных адаптеров в режиме моста, из-за чего менеджер пакетов apt не мог норм загружать пакеты из репозиториев.

По итогу к каждой виртуальной машине добавил второй сетевой интерфейс в режиме NAT, а из настроек enp0s3 удалил шлюз по умолчанию gateway, чтобы избежать конфликта маршрутизации. В результате локальный трафик между ВМ идёт через мост enp0s3, а выход в интернет для установки пакетов через enp0s8, вот.

Пример конфигурации /etc/network/interfaces на сервере:

```bash
allow-hotplug enp0s3
iface enp0s3 inet static
    address 192.168.1.150
    netmask 255.255.255.0

auto enp0s8
iface enp0s8 inet dhcp
```
Проверка сетевой связности с клиента до сервера:
```ping -c 4 192.168.1.150```

---

до

<img width="771" height="348" alt="Снимок экрана 2026-12-25 005355" src="https://github.com/user-attachments/assets/896952e2-aa68-405d-afe2-472d2847dceb" />
<img width="812" height="515" alt="Снимок экрана 2026-12-25 005955" src="https://github.com/user-attachments/assets/50ad7f4f-e463-46c7-b704-479eff37bfb9" />
<img width="795" height="530" alt="Снимок экрана 2026-12-25 010157" src="https://github.com/user-attachments/assets/f4f81bae-d6b9-4c01-9b1a-6aa721386a70" />
<img width="795" height="202" alt="Снимок экрана 2026-12-25 010430" src="https://github.com/user-attachments/assets/e9393074-b2d2-4d8d-957b-366228e8a437" />
<img width="802" height="267" alt="Снимок экрана 2026-12-25 010641" src="https://github.com/user-attachments/assets/0156a6eb-0d5e-4369-860b-6b5de0b4dace" />
<img width="652" height="342" alt="Снимок экрана 2026-12-25 010900" src="https://github.com/user-attachments/assets/e07955fd-d961-4089-b34b-ef1516ef3f5b" />

 ---

после
 
<img width="801" height="446" alt="Снимок экрана 2026-12-25 012749" src="https://github.com/user-attachments/assets/370517ec-c802-4e27-b364-e876e0930146" />
<img width="802" height="477" alt="Снимок экрана 2026-12-25 013232" src="https://github.com/user-attachments/assets/dba15519-ba70-4fa6-a68d-9c6f83643fac" />

---

### 1.2. Настройка SSH-доступа по ключам
На сервере установил и запустил openssh-server. На клиенте сгенерировал криптографическую пару ключей и выполненил передачу публичного ключа на сервер для аутентификации без ввода пароля:
```bash
ssh-keygen -t ed25519
ssh-copy-id el@192.168.1.150
ssh el@192.168.1.150
```
<img width="770" height="452" alt="Снимок экрана 2026-12-25 013720" src="https://github.com/user-attachments/assets/9985c416-8eb8-4f18-9661-7c54c59c1a65" />
<img width="802" height="376" alt="Снимок экрана 2026-12-25 013846" src="https://github.com/user-attachments/assets/fab60775-f5d2-4233-b2c2-f29afd8c2dd2" />
<img width="795" height="332" alt="Снимок экрана 2026-12-25 014146" src="https://github.com/user-attachments/assets/2d700033-8b8b-4b1e-89cb-4a72406c07bf" />

---

### 1.3. Настройка файрвола UFW
На сервере установил и активировал межсетевой экран ufw с политикой блокировки всех входящих подключений по умолчанию и разрешением только необходимых служб
```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw enable
sudo ufw status verbose
```
<img width="776" height="522" alt="Снимок экрана 2026-12-25 013644" src="https://github.com/user-attachments/assets/e031c31a-3289-4b5b-9610-df5c2d7fb5a3" />

---

## 2. Развёртывание веб-сервера Nginx

### 2.1. Установка и устранение конфликта на 80-м порту
После установки пакета nginx служба не смогла запуститься автоматически, т.к. 80 TCPпорт был занят ранее установленным веб-сервером apache2. Старый сервис остановил и исключил из автозагрузки, после чего запустил nginx и открыл трафик в ufw
```bash
sudo systemctl disable --now apache2
sudo systemctl enable --now nginx
sudo ufw allow 'Nginx Full'
```
<img width="801" height="527" alt="Снимок экрана 2026-12-25 014323" src="https://github.com/user-attachments/assets/79b6d7d5-e769-4fcb-a9ac-7a7d127510da" />
<img width="805" height="522" alt="Снимок экрана 2026-12-25 014552" src="https://github.com/user-attachments/assets/2e859fe0-90c6-4504-bc39-9c174b49305d" />

### 2.2. Создание веб-страницы и настройка кодировки
В файл /var/www/html/index.html добавмл пользовательскую htmlразметку. При первом трае в браузере клиента кириллица отображалась некорректно из-за отсутствия заголовка кодировки в ответе сервера. Проблему решил добавлением директивы charset utf-8; в /etc/nginx/conf.d/charset.conf, перезагрузкой конфигурации (systemctl reload nginx) и потом принудительным сбросом кэша браузера (Ctrl + Shift + R).

<img width="796" height="316" alt="Снимок экрана 2026-12-25 015614" src="https://github.com/user-attachments/assets/68f81f32-1ab0-4c2e-a83a-6773b3542d5c" />
<img width="797" height="175" alt="Снимок экрана 2026-12-25 015645" src="https://github.com/user-attachments/assets/b29d008d-dd3c-4080-875c-c95061a8a5c5" />
<img width="818" height="450" alt="Снимок экрана 2026-12-25 020803" src="https://github.com/user-attachments/assets/5f3ec578-cbab-419e-aec4-363619d9214d" />

---

## 3. Настройка сетевой файловой системы NFS

### 3.1. Настройка NFS-сервера
На сервере установлил nfs-kernel-server, создал общую директорию /srv/nfs_share с тестовым файлом server_testik.txt. В файл /etc/exports добавил правило экспорта для клиента (в процессе настройки была допущена и ОПЕРАТИВНО ИСПРАВЛЕНА синтаксическая опечатка в записи IP-адреса 192/168.1.151 на 192.168.1.151)

```/srv/nfs_share 192.168.1.151(rw,sync,no_subtree_check)```

Применение правил и открытие портов
```bash
sudo exportfs -ra
sudo systemctl restart nfs-kernel-server
sudo ufw allow from 192.168.1.151 to any port nfs
sudo ufw allow from 192.168.1.151 to any port 111
```
<img width="796" height="532" alt="Снимок экрана 2026-12-25 021911" src="https://github.com/user-attachments/assets/d66e9f54-fb12-46e0-bc79-9b6d5e66bbe9" />
<img width="805" height="422" alt="Снимок экрана 2026-12-25 022616" src="https://github.com/user-attachments/assets/b0e52227-8dc4-4abc-bc8b-0c73201e6401" />
<img width="687" height="105" alt="Снимок экрана 2026-12-25 022747" src="https://github.com/user-attachments/assets/01c70b4c-681d-4886-aed9-63cc360983f4" />

### 3.2. Монтирование и проверка на клиенте
На клиенте установил пакет nfs-common и выполнил монтирование удалённого каталога в /mnt/nfs_client
```bash
sudo mount 192.168.1.150:/srv/nfs_share /mnt/nfs_client
df -h | grep nfs
cat /mnt/nfs_client/server_testik.txt
echo "Вот тут поверил" > /mnt/nfs_client/client_testik.txt
```
Созданный в клиентике файл успешно отобразился на стороне сервера в /srv/nfs_share.

<img width="807" height="131" alt="Снимок экрана 2026-12-25 023057" src="https://github.com/user-attachments/assets/3fa0f85c-4ad9-4f1f-b14f-75ce98d0ca92" />
<img width="798" height="291" alt="Снимок экрана 2026-12-25 023431" src="https://github.com/user-attachments/assets/d67e2383-804f-48f7-84ac-d41f6eb1f945" />
<img width="682" height="200" alt="Снимок экрана 2026-12-25 023546" src="https://github.com/user-attachments/assets/7293b9ed-4a9a-4765-8fc7-29bc83fe894d" />

---

## 4. Настройка общей папки Samba

### 4.1. Конфигурация Samba на сервере
Установил пакет самба, создал директорию /srv/samba_share (при выдаче прав сначала ошибочно использовал команду chown вместо chmod, что было СРАЗУ исправлено), задал отдельный пароль самба (sudo smbpasswd -a el).

В конфигурационный файл /etc/samba/smb.conf добавил секцию общего ресурса
```bash
[SambaShare]
   comment = Папка для всех лаб
   path = /srv/samba_share
   browseable = yes
   read only = no
   guest ok = no
   valid users = el
   ```
Службы smbd и nmbd перезапустил, порты разрешил командой sudo ufw allow Samba.
<img width="796" height="527" alt="Снимок экрана 2026-12-25 023800" src="https://github.com/user-attachments/assets/35905bd5-bd80-426c-ab81-f34814bf338d" />
<img width="815" height="590" alt="Снимок экрана 2026-12-25 024442" src="https://github.com/user-attachments/assets/3b6d2d66-b091-47d1-9178-050e337672fa" />
<img width="803" height="220" alt="Снимок экрана 2026-12-25 024616" src="https://github.com/user-attachments/assets/cc7d032e-e3ba-4b8f-bef2-55c1a4d05281" />
<img width="520" height="110" alt="Снимок экрана 2026-12-25 024724" src="https://github.com/user-attachments/assets/9907d93a-4f51-460e-b54d-da024d454f95" />


### 4.2. Проверка доступа с клиента Debian
Тк сетевой мост через WiFi адаптер хоста ограничивал прямые SMBподключения со стороны Windows (а стандартный порт 445 на хосте и вовсе занят системной службой Windows Сервер), проверка работоспособности самбы провёл напрямую между виртуальными машинами со стороны клиента с помощью утилиты smbclient
```bash
sudo apt install -y smbclient cifs-utils
smbclient -L //192.168.1.150 -U el
```
В списке доступных сетевых ресурсов успешно отобразилась папка SambaShare.

<img width="805" height="537" alt="Снимок экрана 2026-12-25 025115" src="https://github.com/user-attachments/assets/f62ec047-b626-452e-b35f-fcab5cfca6c5" />
<img width="803" height="222" alt="Снимок экрана 2026-12-25 030137" src="https://github.com/user-attachments/assets/f76f6cd3-8d32-4204-8991-a46a05e149a6" />

---

## 5. Мониторинг сетевой активности

На сервере установbk утилитe анализа трафика tcpdump и запуcnbk захват пакетов на локальном интерфейсе enp0s3
```sudo tcpdump -i enp0s3```
Во время генерации запросов с клиента (ping и curl http://192.168.1.150) перехвачено 170 пакетов, среди которых зафиксированы
* ICMP-запросы и ответы между 192.168.1.151 и 192.168.1.150;
* HTTP-трафик на 80-м порту;
* фоновые RPC/NFS-запросы (getattr) к смонтированной сетевой папке;
* широковещательные ARP-запросы в локальной сети.

Далее выполнил захват и сохранение трафика в файл traffic.pcap итоговый размер файла составил 8,7 КБ, перехвачено 56 пакетов
```bash
sudo tcpdump -i enp0s3 -w traffic.pcap
ls -lh traffic.pcap
```

<img width="796" height="448" alt="Снимок экрана 2026-12-25 030500" src="https://github.com/user-attachments/assets/3737a79d-3766-43b4-bfba-d0f9f70ae4f4" />
<img width="1890" height="795" alt="Снимок экрана 2026-12-25 031008" src="https://github.com/user-attachments/assets/34b0df7c-2008-490e-bb37-06c13f0efdee" />
<img width="1852" height="772" alt="Снимок экрана 2026-12-25 031254" src="https://github.com/user-attachments/assets/b024f6f7-9321-4f87-aa0b-e43bdb37b573" />

---

## 6. Мониторинг системных ресурсов и нагрузка

### 6.1. Анализ показателей системы в состоянии покоя
На сервере запустил интерактивную утилиту top с ускоренным интервалом обновления экрана 0.5 сек для отслеживания пиковых нагрузок (скриншот пытался поймать). В спокойном состоянии система демонстрирует показатели
* **Нагрузка на систему (load average):** 0,13 (за 1 мин), 0,13 (за 5 мин), 0,10 (за 15 мин);
* **Использование ЦП (%Cpu(s)):** 0,6% us, 0,0% sy, 99,4% id (простой процессора);
* **Оперативная память (MiB Mem):** 3921,9 всего, 703,2 занято, 2566,0 свободно;
* **Зомби-процессы (zombie):** 0 (зависших дочерних процессов нет).
  
### 6.2. Нагрузочное тестирование веб-сервера Nginx
С клиентской машины с помощью утилиты Apache Benchmark apache2-utils на сервер отправил 50 000 HTTP-запросов в 50 параллельных потоков
```ab -n 50000 -c 50 http://192.168.1```
Результаты:
* Сервер обработал все 50 000 запросов без единой ошибки со средней скоростью 10 565,06 запросов/сек (передано 31,5 МБ HTML-данных);
* Средняя задержка ответа составила 9,465 мс;
* Показатель средней нагрузки load average за последнюю минуту в top вырос более чем в 5 раз — с **0,13 до 0,68**.
### P.S. Были потом ещё тесты со 100000 запросами и 100 потоков

<img width="1875" height="707" alt="Снимок экрана 2026-12-25 031412" src="https://github.com/user-attachments/assets/47cedb94-7bca-47a5-8a6a-042df77d72c7" />
<img width="1897" height="717" alt="Снимок экрана 2026-12-25 032512" src="https://github.com/user-attachments/assets/dc74272e-26b6-4227-8081-ac57f5d4f0cb" />


---

## Вывод

В ходе лабораторной работы был развёрнут и настроен клиент-серверный стенд на базе ОС Debian 13. Были решены практические задачи по маршрутизации трафика между двумя сетевыми интерфейсами (Bridged и NAT), настройке безопасного доступа по SSH-ключам и фильтрации трафика через ufw. Успешно запущены и протестированы веб-сервер Nginx, сетевая файловая система NFS и файловый сервер Samba, а также освоены инструменты диагностики сетевого трафика (tcpdump) и анализа производительности системы под нагрузкой (top, ab).
