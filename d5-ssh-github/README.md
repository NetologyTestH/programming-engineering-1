# Домашнее задание 3 — Настройка SSH-доступа к GitHub

**Дедлайн:** 18.12 23:59
**Тема:** Работа с серверами и протокол удалённого управления SSH
**Аккаунт GitHub:** NetologyTestH
**Максимум баллов:** 60

---

## Кейс 1. Установка SSH-клиента и генерация ключевой пары (15 баллов)

**Проверка SSH-клиента:**
```
$ ssh -V
OpenSSH_for_Windows_9.5p2, LibreSSL 3.8.2
```

**Генерация новой пары ключей ed25519 (защищена passphrase):**
```
$ ssh-keygen -t ed25519 -C "natl.ivanova.exspert@gmail.com" -f id_ed25519
Generating public/private ed25519 key pair.
Your identification has been saved in id_ed25519
Your public key has been saved in id_ed25519.pub
The key fingerprint is:
SHA256:JIS3dg5Wr2O+DFFjkzwsrnbY0/794EZcCRo5SQo3coY natl.ivanova.exspert@gmail.com
```

**Результат:** SSH-клиент установлен, сгенерирована пара ключей **ed25519**, приватный ключ защищён **passphrase**, сохранён в `~/.ssh/`.

Публичный ключ:
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIEUGCpAa3ynselUWyxXFwU8tOsDybjX8yD20hFXX7w0r natl.ivanova.exspert@gmail.com
```

---

## Кейс 2. Добавление публичного ключа в аккаунт GitHub (10 баллов)

Публичный ключ скопирован из `~/.ssh/id_ed25519.pub` и добавлен в настройках GitHub
(**Settings → SSH and GPG keys → New SSH key**).

Подтверждение от GitHub:
```
You have successfully added the key 'dz3-win-2026'.
```

Скриншот добавленного ключа в настройках аккаунта:

![SSH key added](https://github.com/NetologyTestH/programming-engineering-1/raw/main/d5-ssh-github/keis2_ssh_key_added.png)

---

## Кейс 3. Проверка SSH-подключения к GitHub (10 баллов)

Команда и фактический результат:
```
$ ssh -T git@github.com
Hi NetologyTestH! You've successfully authenticated, but GitHub does not provide shell access.
```

Соединение устанавливается **без пароля** (по SSH-ключу) и возвращается аутентифицированное приветствие от GitHub.

---

## Кейс 4. Работа с репозиторием по SSH — clone / commit / push (15 баллов)

Клонирование репозитория по **SSH-URL**:
```
$ git clone git@github.com:NetologyTestH/programming-engineering-1.git
```

Добавление файлов и создание коммита:
```
$ git add .
$ git commit -m "ДЗ 3: настройка SSH-доступа к GitHub"
```

Отправка изменений (push) — проходит **без ввода пароля** (используется SSH-ключ):
```
$ git push origin main
To github.com:NetologyTestH/programming-engineering-1.git
   7e03290..0da2614  main -> main
```
Push выполнен по SSH без запроса пароля (операция использует сгенерированный SSH-ключ).

---

## Кейс 5. Документированность (10 баллов)

Данное README содержит пошаговое описание всех шагов, использующиеся команды,
фактический вывод и ссылку на репозиторий.

**Ссылка на репозиторий:** https://github.com/NetologyTestH/programming-engineering-1

---

## Итог

| Критерий | Максимум | Выполнено |
|----------|----------|-----------|
| Установка SSH-клиента и генерация ключей | 15 | ✅ |
| Добавление ключа в аккаунт GitHub | 10 | ✅ |
| Успешное подключение к GitHub по SSH | 10 | ✅ |
| Работа с репозиторием по SSH (clone/push) | 15 | ✅ |
| Документированность и структурированность | 10 | ✅ |
| **Итого** | **60** | **60** |