---
title: "Aspose::Email::Clients::EmailClient::EmailClient конструктор"
linktitle: "EmailClient"
articleTitle: "EmailClient"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса EmailClient."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients/emailclient/emailclient/
---

## EmailClient (1 of 9) {#emailclient_1}

Инициализирует новый экземпляр класса EmailClient.

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type)
```

| Параметр | Описание |
| --- | --- |
| type |  |

---

## EmailClient (2 of 9) {#emailclient_2}

Инициализирует новый экземпляр класса EmailClient.

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type, System::String host, int32_t port)
```

| Параметр | Описание |
| --- | --- |
| host | Имя хоста. |
| port | Номер порта. |

---

## EmailClient (3 of 9) {#emailclient_3}

Инициализирует новый экземпляр класса EmailClient.

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type, System::String host, int32_t port, Aspose::Email::Clients::SecurityOptions securityOptions)
```

| Параметр | Описание |
| --- | --- |
| host | Имя хоста. |
| port | Номер порта. |
| securityOptions | Режим безопасности для почтового клиента |

---

## EmailClient (4 of 9) {#emailclient_4}

Инициализирует новый экземпляр класса EmailClient.

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type, System::String host, int32_t port, System::String username, System::String password)
```

| Параметр | Описание |
| --- | --- |
| host | Имя хоста. |
| port | Номер порта. |
| username | Имя пользователя. |
| password | Пароль учетной записи. Ограничения пароля определяются реализацией сервера, к которому подключается клиент. |

---

## EmailClient (5 of 9) {#emailclient_5}

Инициализирует новый экземпляр класса EmailClient.

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type, System::String host, int32_t port, System::String username, System::String password, Aspose::Email::Clients::SecurityOptions securityOptions)
```

| Параметр | Описание |
| --- | --- |
| host | Имя хоста. |
| port | Номер порта. |
| username | Имя пользователя. |
| password | Пароль учетной записи. Ограничения пароля определяются реализацией сервера, к которому подключается клиент. |
| securityOptions | Режим безопасности для почтового клиента |

---

## EmailClient (6 of 9) {#emailclient_6}

Инициализирует новый экземпляр класса EmailClient.

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type, System::String host, int32_t port, System::String username, System::String authInfo, bool useOAuth)
```

| Параметр | Описание |
| --- | --- |
| host | Хост. |
| port | Порт. |
| username | Имя пользователя. |
| authInfo | Строковое представление пароля пользователя или токена доступа. Ограничения AuthInfo определяются реализацией сервера, к которому подключается клиент. |
| useOAuth | Определяет, используется ли OAuth для входа на сервер |

---

## EmailClient (7 of 9) {#emailclient_7}

Инициализирует новый экземпляр класса EmailClient.

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type, System::String host, int32_t port, System::String username, System::String authInfo, bool useOAuth, Aspose::Email::Clients::SecurityOptions securityOptions)
```

| Параметр | Описание |
| --- | --- |
| host | Хост. |
| port | Порт. |
| username | Имя пользователя. |
| authInfo | Строковое представление пароля пользователя или токена доступа. |
| useOAuth | Определяет, используется ли OAuth для входа на сервер |
| securityOptions | Режим безопасности для почтового клиента |

---

## EmailClient (8 of 9) {#emailclient_8}

Инициализирует новый экземпляр класса EmailClient.

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type, System::String host, int32_t port, System::String username, System::SharedPtr < ITokenProvider > tokenProvider)
```

| Параметр | Описание |
| --- | --- |
| host | Хост. |
| port | Порт. |
| username | Имя пользователя. |
| tokenProvider | TokenProvider, позволяющий получить токен доступа. |

---

## EmailClient (9 of 9) {#emailclient_9}

Инициализирует новый экземпляр класса EmailClient.

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type, System::String host, int32_t port, System::String username, System::SharedPtr < ITokenProvider > tokenProvider, Aspose::Email::Clients::SecurityOptions securityOptions)
```

| Параметр | Описание |
| --- | --- |
| host | Хост. |
| port | Порт. |
| username | Имя пользователя. |
| tokenProvider | TokenProvider, позволяющий получить токен доступа. |
| securityOptions |  |

