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
⬜ ВСТАВИТИ ВИВІД
```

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
cat ~/result.txt
```

```text
⬜ ВСТАВИТИ ВИВІД
```

### 2.5. Консоль і файл одночасно

Повний перебіг у консолі, знайдені профілі у файлі.

```bash
sherlock softserve -o ~/result.txt --print-all
tail -n 5 ~/result.txt
```

```text
⬜ ВСТАВИТИ ВИВІД
```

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
