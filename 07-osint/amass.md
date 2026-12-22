# Amass: пошук субдоменів

## 1. Середовище

Kali Linux ARM64 у UTM, Amass 3.23.3. Ціль: `softserveinc.com`, домен з інструкції уроку.

**Відхилення від інструкції:** в інструкції встановлюється Amass 4, але в ньому вже немає команд `track` і `db` та параметра `-src`. Тому використано версію 3.23.3, де є всі команди уроку.

## 2. Хід роботи

### 2.1. Встановлення та довідка

Офіційний архів із GitHub, перевірка контрольної суми та запуск довідки.

```bash
mkdir -p ~/osint && cd ~/osint
wget https://github.com/owasp-amass/amass/releases/download/v3.23.3/amass_Linux_arm64.zip
wget https://github.com/owasp-amass/amass/releases/download/v3.23.3/amass_checksums.txt
grep amass_Linux_arm64.zip amass_checksums.txt | sha256sum -c
unzip amass_Linux_arm64.zip
alias amass=~/osint/amass_Linux_arm64/amass
amass -version
amass -h
```

```text
amass_Linux_arm64.zip: OK
v3.23.3
Usage: amass intel|enum|viz|track|db [options]
```

![Перевірка архіву, версія та довідка Amass](images/amass-01-install.png)

### 2.2. Базовий пошук субдоменів

`-d` задає цільовий домен.

```bash
amass enum -d softserveinc.com
```

Amass знайшов 82 імені:

```text
82 names discovered - cert: 31, api: 29, dns: 7, scrape: 15
The enumeration has finished
```

![Знайдені субдомени](images/amass-02-enum-names.png)

Підсумок за автономними системами (ASN) і підмережами:

![Підсумок сканування за ASN](images/amass-03-enum-summary.png)

### 2.3. Пасивний пошук із джерелами

`-passive` вимикає DNS-перевірку знайдених імен, `-src` показує джерело кожного імені.

```bash
amass enum -passive -d softserveinc.com -src
```

Уривок виводу (найбільше імен дав Crtsh, база журналів сертифікатів):

```text
[HackerTarget]    myheart.softserveinc.com
[HackerTarget]    manage.softserveinc.com
[HackerTarget]    mail.softserveinc.com
[RapidDNS]        opentech.softserveinc.com
[CertSpotter]     qad-support.softserveinc.com
[Maltiverse]      prex.softserveinc.com
[DNS SRV]         _sips._tcp.softserveinc.com
[Bing]            www.softserveinc.com
[Crtsh]           moodle.softserveinc.com
[Crtsh]           e-learning.softserveinc.com
...
The enumeration has finished
Discoveries are being migrated into the local database
```

![Пасивний пошук: перша частина виводу](images/amass-04-enum-passive.png)

### 2.4. Пошук за організацією

Шукає автономні системи (AS), в описі яких є вказана назва.

```bash
amass intel -org google
```

```text
ASN: 44384 - Test a hrefwww.google.comtesta.
        92.61.192.0/20
        185.111.140.0/22
```

![Пошук за назвою google](images/amass-05-intel-org.png)

Пошук іде за текстом опису, тому збіг слова не означає, що мережа належить Google. Тут в описі лише згадано `www.google.com`.

### 2.5. Reverse Whois

Параметр `-whois` виконує зворотний пошук (reverse whois): знаходить інші домени, пов'язані з власником указаного домену.

```bash
amass intel -d softserveinc.com -whois
```

![Запуск reverse whois](images/amass-10-intel-whois.png)

Команда завершилася без виводу й без помилок: пов'язаних доменів не знайдено. API-ключі для Amass не налаштовано, а більшість джерел reverse whois без них не працює.

### 2.6. Порівняння сканувань

Показує зміни між збереженими скануваннями з кроків 2.2 і 2.3.

```bash
amass track -d softserveinc.com
```

```text
Between 12/22 23:33:44 2026 UTC -> 12/22 23:37:39 2026 UTC
and     12/22 23:38:31 2026 UTC -> 12/22 23:38:46 2026 UTC
Found: staffing-board.softserveinc.com
Found: admin.softserveinc.com
Found: cdninc.softserveinc.com
...
```

![Порівняння двох сканувань: перша частина виводу](images/amass-06-track.png)

`Found` позначає імена, яких не було в попередньому скануванні. Тут вони з'явилися не тому, що компанія створила нові субдомени за кілька хвилин: друге сканування було пасивним і додало імена без перевірки через DNS.

### 2.7. Перегляд збережених результатів

`-show` виводить результати з локальної бази й підсумок за мережами.

```bash
amass db -show -d softserveinc.com
```

```text
82 names discovered - cert: 63, api: 3, scrape: 3, dns: 13
```

![Імена з локальної бази](images/amass-07-db-names.png)

![Підсумок із бази за ASN](images/amass-08-db-summary.png)

База показує ті самі 82 імені, що й крок 2.2.

`-names` виводить лише імена.

```bash
amass db -names -d softserveinc.com
```

![Імена з бази: перша частина виводу](images/amass-09-db-only-names.png)

Цей список довший: у ньому є й імена лише з пасивного сканування, наприклад `1c`, `dashboard`, `saml-lv-gw3`. `-show` вивів тільки імена, для яких відомі IP-адреси.
