---
title: "Конструктор Aspose::Email::Clients::SocksProxy::SocksProxy"
linktitle: "SocksProxy"
articleTitle: "SocksProxy"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса SocksProxy для подключения к серверу SOCKS4 без аутентификации."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients/socksproxy/socksproxy/
---

## SocksProxy (1 of 4) {#socksproxy_1}

Инициализирует новый экземпляр класса SocksProxy для подключения к серверу SOCKS4 без аутентификации.

**Returns:** Aspose::Email::Clients::

```cpp
SocksProxy(System::String address, int32_t port)
```

| Параметр | Описание |
| --- | --- |
| адрес | Имя домена или IP-адрес прокси |
| port | Номер порта прокси |

---

## SocksProxy (2 of 4) {#socksproxy_2}

Инициализирует новый экземпляр класса SocksProxy для подключения к серверу SOCKS4 или SOCKS5 без аутентификации.

**Returns:** Aspose::Email::Clients::

```cpp
SocksProxy(System::String address, int32_t port, SocksVersion version)
```

| Параметр | Описание |
| --- | --- |
| адрес | Имя домена или IP-адрес прокси |
| port | Номер порта прокси |
| version | Требуемая версия сервера SOCKS. |

---

## SocksProxy (3 of 4) {#socksproxy_3}

Инициализирует новый экземпляр класса SocksProxy для подключения к серверу SOCKS4 без аутентификации.

**Returns:** Aspose::Email::Clients::

```cpp
SocksProxy(System::String address, int32_t port, System::String userID)
```

| Параметр | Описание |
| --- | --- |
| адрес | Имя домена или IP-адрес прокси |
| port | Номер порта прокси |
| userID | UserID для протокола идентификации Socks4 (RFC 1413) |

---

## SocksProxy (4 of 4) {#socksproxy_4}

Инициализирует новый экземпляр класса SocksProxy для подключения к серверу SOCKS5 с заданными именем пользователя и паролем.

**Returns:** Aspose::Email::Clients::

```cpp
SocksProxy(System::String address, int32_t port, System::String username, System::String password)
```

| Параметр | Описание |
| --- | --- |
| адрес | Имя домена или IP-адрес прокси |
| port | Номер порта прокси |
| username | Имя пользователя для аутентификации |
| password | Пароль для аутентификации |

