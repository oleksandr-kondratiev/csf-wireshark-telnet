# Sherlock: пошук нікнейму

## 1. Середовище

Kali Linux ARM64 у UTM, Sherlock 0.16.0 із пакета Kali. Нікнейм: `softserve`, приклад з інструкції уроку.

## 2. Хід роботи

### 2.1. Встановлення та версія

Встановлення з репозиторію Kali.

```bash
sudo apt update
sudo apt install -y sherlock
sherlock --version
```

```text
Sherlock v0.16.0
```

![Встановлення і версія Sherlock](images/sherlock-01-install.png)

### 2.2. Пошук з усіма результатами

`--print-all` показує і ті сайти, де нікнейм не знайдено.

```bash
mkdir -p ~/osint && cd ~/osint
sherlock softserve --print-all
```

```text
[*] Checking username softserve on:
[-] 2Dimensions: Not Found!
[+] Behance: https://www.behance.net/softserve
[-] BOOTH: Blocked by bot detection (proxy may help)
[-] Championat: Error Connecting
[+] YouTube: https://www.youtube.com/@softserve
...
[*] Search completed with 116 results
```

![Початок виводу](images/sherlock-02-print-all-start.png)

![Кінець виводу](images/sherlock-03-print-all-end.png)

`[+]` означає, що профіль знайдено, `Not Found!` – що його немає. `Blocked by bot detection`, `Error Connecting` і `Timeout Error` означають, що сайт перевірити не вдалося.

Sherlock перевіряє лише нікнейм, тому 116 збігів не доводять, що всі ці профілі належать компанії SoftServe.

### 2.3. Локальний список сайтів

`--local` бере список сайтів із встановленого пакета, а не з мережі.

```bash
sherlock --local softserve
```

```text
⬜ ВСТАВИТИ ВИВІД
```

### 2.4. Збереження в текстовий файл

`-o` задає файл для результатів.

```bash
sherlock softserve -o ~/result.txt
```

```text
[*] Search completed with 117 results
```

![Початок виводу](images/sherlock-05-output-start.png)

![Кінець виводу](images/sherlock-06-output-end.png)

Результатів на один більше, ніж у кроці 2.2, через сайт Archive of Our Own. У 2.2 він не відповів вчасно (`Timeout Error`), тут профіль позначено як знайдений, а в кроці 2.5 – `Not Found!`. Тому цей збіг непідтверджений і може бути хибним (false positive).

Вміст збереженого файлу:

```bash
cat ~/result.txt
```

![Вміст result.txt: перша частина](images/sherlock-07-result-txt.png)

У файл потрапляють лише адреси знайдених профілів. Кожен запуск із `-o ~/result.txt` перезаписує файл. На знімку вміст після іншого запуску, ніж вище, тому адреси Archive of Our Own у ньому немає.

### 2.5. Консоль і файл одночасно

Повний перебіг у консолі, знайдені профілі у файлі.

```bash
sherlock softserve -o ~/result.txt --print-all
tail -n 5 ~/result.txt
```

```text
[*] Search completed with 116 results
```

![Початок виводу](images/sherlock-08-output-print-all-start.png)

![Кінець виводу](images/sherlock-09-output-print-all-end.png)

Кінець збереженого файлу:

![Останні рядки result.txt](images/sherlock-10-tail.png)

У консолі видно всі перевірені сайти, а у файлі лише знайдені профілі та їхня кількість. Обидва джерела показують 116.

### 2.6. Експорт у CSV

Файл `softserve.csv` створюється в поточній папці.

```bash
sherlock softserve --csv
ls -al ~/result.txt softserve.csv
head -n 5 softserve.csv
```

```text
⬜ ВСТАВИТИ ВИВІД
```
