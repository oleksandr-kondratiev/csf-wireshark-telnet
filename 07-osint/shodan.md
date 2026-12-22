# Shodan: пошук пристроїв і відкритих портів

## 1. Середовище

Kali Linux ARM64 у UTM, Shodan CLI, безплатний обліковий запис Shodan.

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
⬜ ВСТАВИТИ ВИВІД
```

### 2.2. Ініціалізація та власна IP-адреса

Замість `<api_key>` підставляється ключ з облікового запису Shodan.

```bash
shodan init <api_key>
shodan myip
```

```text
⬜ ВСТАВИТИ ВИВІД
```

### 2.3. Кількість результатів

Скільки результатів Shodan має для запиту `apache`.

```bash
shodan count apache
```

```text
⬜ ВСТАВИТИ ВИВІД
```

### 2.4. Кредити API

Залишок пошукових і скануючих кредитів.

```bash
shodan info
```

```text
⬜ ВСТАВИТИ ВИВІД
```

### 2.5. Фільтр за HTML-кодом

Статистика для сторінок, у HTML яких є `Apache`, за запитом `google.com`.

```bash
shodan stats http.html:Apache google.com
```

```text
⬜ ВСТАВИТИ ВИВІД
```

### 2.6. IP-адреса сайту

IP-адреса `softserveinc.com`.

```bash
ping -c 2 softserveinc.com
```

```text
⬜ ВСТАВИТИ ВИВІД
```

### 2.7. Порти однієї IP-адреси

Замість `<ip_address>` підставляється адреса з кроку 2.6.

```bash
shodan stats --facets port net:<ip_address>
```

```text
⬜ ВСТАВИТИ ВИВІД
```

### 2.8. Порти підмережі /24

Та сама адреса, але для всього діапазону `/24`.

```bash
shodan stats --facets port net:<ip_address>/24
```

```text
⬜ ВСТАВИТИ ВИВІД
```
