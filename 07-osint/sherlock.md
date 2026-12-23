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
[*] Search completed with 117 results
```

![Початок виводу](images/sherlock-04a-local-start.png)

![Кінець виводу](images/sherlock-04b-local-end.png)

Список знайдених профілів той самий, що й у кроці 2.6 із мережевим списком сайтів, плюс Archive of Our Own (про цей збіг див. крок 2.4).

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

Результатів на один більше, ніж у кроці 2.2, через сайт Archive of Our Own. У 2.2 він не відповів вчасно (`Timeout Error`), тут і в кроці 2.3 профіль позначено як знайдений, а в кроці 2.5 – `Not Found!`. Тому цей збіг непідтверджений і може бути хибним (false positive).

Вміст збереженого файлу:

```bash
cat ~/result.txt
```

![Вміст result.txt: перша частина](images/sherlock-07-result-txt.png)

У файл потрапляють лише адреси знайдених профілів. Кожен запуск із `-o ~/result.txt` перезаписує файл. На знімку вміст після повторного запуску тієї самої команди, який дав 116 результатів, тому адреси Archive of Our Own у ньому немає.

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
[*] Search completed with 116 results

-rw-rw-r-- 1 kali-admin kali-admin  4562 Dec 23 02:06 /home/kali-admin/result.txt
-rw-rw-r-- 1 kali-admin kali-admin 13299 Dec 23 02:11 softserve.csv

username,name,url_main,url_user,exists,http_status,response_time_s
softserve,7Cups,https://www.7cups.com/,https://www.7cups.com/@softserve,Claimed,202,0.09948402000009082
softserve,9GAG,https://www.9gag.com/,https://www.9gag.com/u/softserve,Claimed,200,1.16247589699924
softserve,Airliners,https://www.airliners.net/,https://www.airliners.net/user/softserve/profile/photos,Claimed,202,0.14418138899964106
softserve,AniWorld,https://aniworld.to/,https://aniworld.to/user/profil/softserve,Claimed,404,0.39378374999978405
```

![Початок виводу](images/sherlock-11-csv-start.png)

![Кінець виводу](images/sherlock-12-csv-end.png)

![Створені файли](images/sherlock-13-files.png)

![Перші рядки softserve.csv](images/sherlock-14-csv-head.png)

На відміну від текстового файлу, CSV містить код відповіді сайту (`http_status`). Він допомагає помітити сумнівні збіги: AniWorld позначено як `Claimed`, хоча сайт відповів `404`, тобто профіль може не існувати.
