# Shodan: пошук пристроїв і відкритих портів

## 1. Довідка

Встановлено з репозиторію Kali: `sudo apt install python3-shodan`.

![Довідка Shodan CLI](images/shodan-01-help.png)

## 2. Ініціалізація та власна IP-адреса

API-ключ і зовнішню IP-адресу приховано.

![Ініціалізація](images/shodan-02-init-myip.png)

## 3. Кількість результатів для `apache`

![Кількість результатів](images/shodan-03-count.png)

## 4. Кредити API

Команди `count` і `stats` кредитів не витрачають.

![Кредити API](images/shodan-04-info.png)

## 5. Фільтр за HTML-кодом

`google.com` тут – слово для пошуку, а не фільтр за доменом, тому більшість результатів розміщена не в Google.

![Статистика за HTML-кодом](images/shodan-05-stats-html.png)

## 6. IP-адреса сайту

Адреса належить Incapsula, захисному проксі перед сайтом.

![IP-адреса сайту](images/shodan-06-ping.png)

## 7. Порти IP-адреси

Показано перші 10 портів проксі, а не сервера SoftServe.

![Порти IP-адреси](images/shodan-07-ports-ip.png)

## 8. Порти підмережі /24

Сюди входять і адреси інших клієнтів Incapsula.

![Порти підмережі](images/shodan-08-ports-subnet.png)
