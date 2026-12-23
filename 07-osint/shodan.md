# Shodan: пошук пристроїв і відкритих портів

## 1. Середовище

Kali Linux ARM64 у UTM, Shodan CLI 1.31.0, безплатний обліковий запис Shodan.

API-ключ і власну зовнішню IP-адресу у звіті приховано.

## 2. Хід роботи

### 2.1. Встановлення та довідка

Встановлення з репозиторію Kali.

```bash
sudo apt update
sudo apt install -y python3-shodan
shodan -h
```

```text
Usage: shodan [OPTIONS] COMMAND [ARGS]...
```

![Встановлення та довідка Shodan CLI](images/shodan-01-install.png)

### 2.2. Ініціалізація та власна IP-адреса

Замість `<api_key>` підставляється ключ з облікового запису Shodan.

```bash
shodan init <api_key>
shodan myip
```

```text
Successfully initialized
```

![Ініціалізація та зовнішня IP-адреса](images/shodan-02-init-myip.png)

### 2.3. Кількість результатів

Скільки результатів Shodan має для запиту `apache`.

```bash
shodan count apache
```

```text
13470877
```

![Кількість результатів для apache](images/shodan-03-count.png)

Це кількість записів у базі Shodan, де трапляється слово `apache`, а не точна кількість серверів Apache.

### 2.4. Кредити API

Залишок пошукових і скануючих кредитів.

```bash
shodan info
```

```text
Query credits available: 0
Scan credits available: 0
```

![Залишок кредитів](images/shodan-04-info.png)

Безплатний обліковий запис не має кредитів. Команди `count` і `stats` їх не витрачають, тому наступні кроки все одно працюють.

### 2.5. Фільтр за HTML-кодом

Статистика для сторінок, у HTML яких є `Apache`, за запитом `google.com`.

```bash
shodan stats http.html:Apache google.com
```

```text
Top 10 Results for Facet: country
US                                   163
FR                                    54
DE                                    51
...
Top 10 Results for Facet: org
OVH SAS                               38
Hetzner Online GmbH                   37
Amazon Technologies Inc.              27
...
```

![Статистика за країнами та організаціями](images/shodan-05-stats-html.png)

`google.com` тут – звичайне слово для пошуку, а не фільтр за доменом. Тому більшість результатів розміщена не в Google, а в OVH, Hetzner, Amazon та інших.

### 2.6. IP-адреса сайту

IP-адреса `softserveinc.com`.

```bash
ping -c 2 softserveinc.com
```

```text
PING softserveinc.com (45.60.63.61) 56(84) bytes of data.
2 packets transmitted, 2 received, 0% packet loss, time 1003ms
```

![IP-адреса softserveinc.com](images/shodan-06-ping.png)

Адреса `45.60.63.61` входить у діапазон `45.60.62.0/23` мережі Incapsula (див. [звіт Amass](amass.md), крок 2.2). Тобто сайт працює через захисний проксі, а не відкриває адресу власного сервера.

### 2.7. Порти однієї IP-адреси

Адреса з кроку 2.6.

```bash
shodan stats --facets port net:45.60.63.61
```

```text
Top 10 Results for Facet: port
25                                     1
43                                     1
80                                     1
81                                     1
82                                     1
83                                     1
84                                     1
88                                     1
135                                    1
389                                    1
```

![Порти адреси 45.60.63.61](images/shodan-07-ports-ip.png)

`stats` показує лише перші 10 значень, тому це не повний список портів. Адреса належить проксі Incapsula, тож ці порти не доводять, що на сервері SoftServe працюють відповідні служби.

### 2.8. Порти підмережі /24

Та сама адреса, але для всього діапазону `/24`.

```bash
shodan stats --facets port net:45.60.63.61/24
```

```text
Top 10 Results for Facet: port
3001                                 127
8081                                 127
9000                                 127
3460                                 100
50000                                 99
4444                                  96
2404                                  95
8883                                  95
8000                                  94
443                                   91
```

![Порти підмережі /24](images/shodan-08-ports-subnet.png)

Число праворуч – кількість записів Shodan із цим портом. Підмережа належить Incapsula, тому результат охоплює й адреси інших її клієнтів, а не лише SoftServe.
