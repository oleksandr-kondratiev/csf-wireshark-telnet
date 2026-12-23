# Перехоплення Telnet у Wireshark

Умова: [telnetPCAP.md](https://github.com/dimdimuzun/CSF-tcpdump/blob/main/telnetPCAP.md)

| Роль | Машина | IP |
|---|---|---|
| Attacker (клієнт, Wireshark) | Kali Linux, `kali` | 192.168.64.2 |
| Victim (telnet-сервер) | Клон Kali Linux, `victim` | 192.168.64.4 |

Замість Ubuntu роль Victim виконує клон Kali. На результат це не впливає. Для входу створено тестового користувача `student`.

## 1. Telnet-сервер на Victim

```bash
sudo apt install -y telnetd
sudo update-inetd --enable telnet
sudo systemctl enable inetutils-inetd
sudo systemctl restart inetutils-inetd
```

![Telnet-сервер слухає порт 23](images/01-telnet-server.png)

## 2. Вхід через Telnet

![Вхід через Telnet](images/02-telnet-login.png)

## 3. Фільтр у Wireshark

![Пакети Telnet після фільтрації](images/03-wireshark-filter.png)

## 4. Follow TCP Stream

Логін і пароль видно відкритим текстом. Червоним показано дані клієнта, синім – сервера.

![Логін і пароль у TCP Stream](images/04-tcp-stream.png)
