[English](README.md) | **Русский**

# Networking Basics Lab

Учебный лабораторный проект по основам компьютерных сетей, выполненный в рамках обучения в **School 21** на направлении кибербезопасности.

В репозитории оставлены результаты работы, сетевые артефакты и краткие пояснения. Официальные тексты заданий, внутренние материалы школы и инструкции для проверки не публикуются.

## Что демонстрирует проект

- перевод IPv4-адресов между десятичной и двоичной формой;
- базовое VLSM-планирование подсетей под разные сегменты сети;
- понимание broadcast- и multicast-адресации на канальном уровне;
- анализ ARP-трафика и широковещательных Ethernet-кадров;
- работа с `.pcap`-дампами;
- базовая настройка маршрутизаторов в GNS3;
- сохранение и анализ startup-config сетевого оборудования.

## Структура проекта

```text
networking-basics-lab/
├── README.md
├── docs/
│   ├── ip-addressing.md
│   ├── arp-and-broadcast.md
│   └── multicast.md
├── pcaps/
│   ├── arp.pcap
│   └── multicast.pcap
├── captures/
│   └── router-link.pcap
├── configs/
│   ├── single-router-startup-config.cfg
│   ├── R1-startup-config.cfg
│   └── R2-startup-config.cfg
└── topology/
    └── gns3/
        ├── single-router.gns3
        └── two-router-link.gns3
```

## Ключевые результаты

### IP-адресация

В документе `docs/ip-addressing.md` описан пример расчёта подсетей внутри диапазона `/22`: подобраны маски для пользовательского, серверного и технологического сегментов. Для каждого сегмента учитываются служебные адреса сети и broadcast.

### ARP и broadcast

В `docs/arp-and-broadcast.md` зафиксирован результат анализа ARP-кадра: широковещательный MAC-адрес `ff:ff:ff:ff:ff:ff` используется для доставки запроса всем узлам локального сегмента.

![Networking Basics Lab — ARP broadcast в Wireshark](docs/assets/networking-arp-broadcast.png)

### Multicast

В `docs/multicast.md` описан пример multicast MAC-адреса `01:00:5e:01:01:01` и его отличие от unicast/broadcast-передачи.

![Networking Basics Lab — multicast-трафик в Wireshark](docs/assets/networking-multicast-frame.png)

### GNS3

В проект добавлены GNS3-топологии и конфигурации маршрутизаторов. Из репозитория сознательно исключены runtime-файлы эмулятора, логи, lock-файлы, ROM/IOS-образы и сгенерированные `.ghost`-артефакты.

![Networking Basics Lab — топология из двух маршрутизаторов в GNS3](docs/assets/networking-gns3-two-router-topology.png)

## Как открыть сетевые артефакты

### PCAP-файлы

Открыть дампы можно в Wireshark:

```bash
wireshark pcaps/arp.pcap
wireshark pcaps/multicast.pcap
wireshark captures/router-link.pcap
```

### Конфигурации маршрутизаторов

Файлы в `configs/` можно читать как обычный текст:

```bash
cat configs/R1-startup-config.cfg
cat configs/R2-startup-config.cfg
```

### GNS3-топологии

Файлы в `topology/gns3/` можно импортировать в GNS3. Образы сетевого оборудования в репозиторий не добавлены: для запуска топологии потребуется локально настроенный совместимый шаблон устройства.

## Почему это важно для кибербезопасности

Базовое понимание сетей необходимо для анализа трафика, расследования инцидентов, работы с сетевыми уязвимостями, сегментацией инфраструктуры и настройкой защищённых сервисов. Этот проект показывает практическую базу: IP-адресация, ARP, broadcast/multicast, packet capture и конфигурации сетевых устройств.

## Статус проекта

Проект завершён. Официальные задания School 21 и внутренние учебные материалы в репозитории не публикуются.

