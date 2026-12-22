# Перехоплення Telnet у Wireshark

Практичне завдання з Network Forensics, курс Cybersecurity Fundamentals (SoftServe Academy).
Умова: [telnetPCAP.md](https://github.com/dimdimuzun/CSF-tcpdump/blob/main/telnetPCAP.md)

## 1. Середовище

| Роль | Машина | IP |
|---|---|---|
| Attacker (клієнт, Wireshark) | Kali Linux ARM64, `kali` | 192.168.64.2 |
| Victim (telnet-сервер) | Клон Kali Linux ARM64, `victim` | 192.168.64.4 |

Обидві віртуальні машини працюють в UTM на Mac з Apple Silicon і перебувають в одній мережі.

**Відхилення від умови:** замість Ubuntu роль Victim виконує клон Kali Linux. На результат це не впливає: Telnet передає дані відкритим текстом незалежно від дистрибутива.

Для входу створено окремого тестового користувача `student` з паролем `123456`.

## 2. Хід роботи

### 2.1. Telnet-сервер на Victim

```bash
sudo apt update
sudo apt install -y telnetd
sudo update-inetd --enable telnet
sudo systemctl enable inetutils-inetd
sudo systemctl restart inetutils-inetd
```

Перевірка версії пакета і того, що порт 23 слухає:

```bash
dpkg -s inetutils-telnetd | grep Version
sudo ss -tlnp | grep :23
```

![Telnet-сервер слухає порт 23](images/01-telnet-server.png)

### 2.2. Захоплення і вхід через Telnet

На `kali` у Wireshark запущено захоплення на інтерфейсі `eth0`, після чого виконано вхід:

```bash
telnet 192.168.64.4
```

![Вхід через Telnet](images/02-telnet-login.png)

### 2.3. Фільтр у Wireshark

```
tcp.port == 23
```

Із 1986 захоплених пакетів фільтр залишив 83. Перші три – це TCP-рукостискання (`SYN`, `SYN, ACK`, `ACK`), далі йдуть пакети `TELNET`.

![Пакети Telnet після фільтрації](images/03-wireshark-filter.png)

### 2.4. Follow TCP Stream

Правою кнопкою на пакеті `TELNET` → **Follow → TCP Stream**. Червоним показано дані клієнта, синім – сервера.

![Логін і пароль у TCP Stream](images/04-tcp-stream.png)
