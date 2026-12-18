# Лабораторная работа 3
# Выполнил Эканем Э.Э. ИЭ-25

## 1. Управление пакетами

### Настройка репозиториев (/etc/apt/sources.list)
Сделал резервную копию исходного файла конфигурации и добавил зеркальный репозиторий Яндекса для Debian 13 (trixie) к уже имеющимся официальным репозиториям.

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo nano /etc/apt/sources.list
```

Добавленные строки:
# Зеркальный репозиторий (Яндекс)

```bash
deb http://yandex.ru trixie main non-free-firmware
deb http://yandex.ru trixie-updates main non-free-firmware
```

Обновление списка доступных пакетов:
sudo apt update
<img width="1280" height="800" alt="VirtualBox_Debian_18_12_2026_23_06_53" src="https://github.com/user-attachments/assets/2daf01fe-460b-4860-9b5e-b95d2a1e0044" />
<img width="1280" height="800" alt="VirtualBox_Debian_18_12_2026_23_11_50" src="https://github.com/user-attachments/assets/9cd3fb97-b5ed-4b07-bee7-e17a65127fa9" />

---

### Создание bash-скрипта и установка пакетов
Создал скрипт install_packages.sh для автоматической установки пакетов vim, curl, net-tools и apache2, выдал права на исполнение и после был выполнен запуск.

```nano install_packages.sh```

Содержимое скрипта:

```bash
#!/bin/bash
sudo apt update
sudo apt install -y vim curl net-tools apache2
```

Запуск скрипта и проверка установленных пакетов:
chmod +x install_packages.sh
./install_packages.sh
dpkg -l vim curl net-tools apache2
<img width="1280" height="800" alt="VirtualBox_Debian_18_12_2026_23_22_27" src="https://github.com/user-attachments/assets/ee4eb58a-6217-4ea7-a23e-b58561a9522a" />
<img width="1280" height="800" alt="VirtualBox_Debian_19_12_2026_00_10_58" src="https://github.com/user-attachments/assets/2b3eb176-6ce6-422b-850b-cf5000ff676d" />
<img width="1023" height="351" alt="Снимок экрана 2026-12-19 001646" src="https://github.com/user-attachments/assets/69674280-f469-48b3-87a8-680923b42e52" />



---

## 2. Работа с системными сервисами

### Настройка автозапуска и управление через systemctl
Включён автозапуск служб apache2 и ssh при старте системы, выполнена проверка их текущего статуса (active (running)), а также продемонстрировано отключение и повторное включение автозапуска.

```bash
sudo systemctl enable --now apache2 ssh
systemctl status apache2 ssh --no-pager
sudo systemctl disable apache2
sudo systemctl enable apache2
```
<img width="1021" height="156" alt="Снимок экрана 2026-12-19 001940" src="https://github.com/user-attachments/assets/a6eefa70-de4a-4040-af4e-633248bbbc97" />
<img width="878" height="482" alt="Снимок экрана 2026-12-19 002014" src="https://github.com/user-attachments/assets/03c0e82e-28e6-4a48-919b-1e8befd23598" />
<img width="1060" height="288" alt="Снимок экрана 2026-12-19 002401" src="https://github.com/user-attachments/assets/a93badab-aab7-4b17-a99b-ca79cfe48fed" />


### Настройка ежедневного перезапуска аpache через cron
В планировщик задач администратора добавил правило для ежедневного перезапуска веб-сервера apache2 в 12 дня

```sudo crontab -e```
Добавленная строка:
```0 12 * * * /usr/bin/systemctl restart apache2```
Проверка сохранённых задач:
```sudo crontab -l```
<img width="710" height="442" alt="Снимок экрана 2026-12-19 002658" src="https://github.com/user-attachments/assets/005fbdce-d08e-49de-9050-8760584f79c8" />

---

## 3. Конфигурация сети

### Настройка статического IP-адреса в /etc/network/interfaces
Изучены текущие параметры сети (ip -br a, ip r), создана резервная копия /etc/network/interfaces, после чего интерфейс enp0s3 переведён с DHCP на статический IP-адрес 10.0.2.20/24.

```bash
sudo cp /etc/network/interfaces /etc/network/interfaces.bak
sudo nano /etc/network/interfaces
```
<img width="975" height="462" alt="Снимок экрана 2026-12-19 003859" src="https://github.com/user-attachments/assets/961cda32-da75-4884-814e-ffff6396e018" />

Конфигурация интерфейса в /etc/network/interfaces:
```bash
allow-hotplug enp0s3
iface enp0s3 inet static
    address 10.0.2.20
    netmask 255.255.255.0
    gateway 10.0.2.2
    dns-nameservers 8.8.8.8 1.1.1.1
```
<img width="466" height="227" alt="Снимок экрана 2026-12-19 003635" src="https://github.com/user-attachments/assets/6e13bd13-0799-4e54-8985-86aa1dff88bc" />

Применение настроек сети:
```sudo systemctl restart networking```

### Проверка сетевой конфигурации
Проверил присвоение статического IP адреса, доступность внешних узлов и работу днс.

```bash
ip a
sudo ifconfig
ping -c 4 8.8.8.8
ping -c 4 ya.ru
```

<img width="872" height="438" alt="Снимок экрана 2026-12-19 004421" src="https://github.com/user-attachments/assets/225f2fd5-895b-4617-bc24-3fc50685511d" />
<img width="696" height="440" alt="Снимок экрана 2026-12-19 004432" src="https://github.com/user-attachments/assets/a9a8c3f6-a609-446b-b339-64c1df87ebdf" />

---

## 4. Диагностика сетевых проблем

Установлена утилита traceroute и выполнена диагностика маршрутов и открытых сетевых портов с помощью traceroute, netstat и ss.

```bash
sudo apt install -y traceroute
sudo traceroute -I ya.ru
sudo netstat -tulnp
sudo ss -tulnp
```
<img width="902" height="240" alt="Снимок экрана 2026-12-19 004555" src="https://github.com/user-attachments/assets/09d0c20d-debf-465e-a103-b8dc87530ad8" />
<img width="660" height="337" alt="Снимок экрана 2026-12-19 004948" src="https://github.com/user-attachments/assets/a132da4a-6819-43c6-9b62-126dabc9caa3" />
<img width="987" height="357" alt="Снимок экрана 2026-12-19 005158" src="https://github.com/user-attachments/assets/7ca624c6-5016-4aaa-8c45-6e5c9961685f" />
<img width="1022" height="501" alt="Снимок экрана 2026-12-19 005242" src="https://github.com/user-attachments/assets/4a4a7c51-6344-4215-a57f-990e11d341a9" />


### Пояснение команд и примеры использования

* **traceroute** это утилита для отслеживания маршрута прохождения пакетов от текущего устройства до указанного узла. Показывает промежуточные маршрутизаторы (прыжки прыгучие) и время задержки на каждом участке, это помогает определить, на каком этапе теряется связь или возникает задержка
    * ```traceroute 8.8.8.8``` трассировка маршрута до DNS-сервера Google
    * ```sudo traceroute -I ya.ru``` с использованием ICMP-пакетов (позволяет увидеть внешние узлы при работе за NAT как у меня)

* **netstat** классическая утилита (из пакета net-tools) для просмотра активных сетевых соединений, открытых портов, таблиц маршрутизации и статистики сетевых интерфейсов.
    * sudo netstat -tulnp вывести все прослушиваемые TCP- и UDP-порты вместе с PID и именами процессов
    * netstat -rn показать таблицу маршрутизации в числовом формате без DNS-запросов

* **ss** замена netstat, получающая данные напрямую из ядра Linux. Используется для анализа сетевых сокетов, открытых портов и активных соединений.
    * sudo ss -tulnp показать список всех слушающих TCP/UDP сокетов и связанных с ними программ
    * ss -s вывести краткую сводную статистику по всем сетевым сокетам в системе
---

## Вывод

В ходе выполнения лабораторной работы были получены практические навыки базового администрирования ОС Debian Linux. Настроены официальные и зеркальные репозитории пакетов, автоматизирована установка программного обеспечения (vim, curl, net-tools, apache2) с помощью bash-скрипта. Освоено управление системными службами через systemctl и настроен регулярный перезапуск веб-сервера apache2 по расписанию через cron. Также выполнена ручная настройка статического IP-адреса в /etc/network/interfaces, проверена работоспособность сети и изучены основные утилиты для диагностики сетевых соединений (traceroute, netstat, ss).
