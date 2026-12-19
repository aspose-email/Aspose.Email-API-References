---
title: "Aspose::Email::Clients::Imap::ImapClient::AppendMessage метод"
linktitle: "AppendMessage"
articleTitle: "AppendMessage"
second_title: "Aspose.Email for C++"
description: "Загружает почтовое сообщение в текущую папку. Если текущая папка не указана, используется папка по умолчанию."
type: docs
weight: 20
url: /ru/cpp/aspose.email.clients.imap/imapclient/appendmessage/
---

## AppendMessage (1 of 8) {#appendmessage_1}

Загружает почтовое сообщение в текущую папку. Если текущая папка не указана, используется папка по умолчанию.

**Returns:** An unique id of appended message

```cpp
AppendMessage(System::SharedPtr < IConnection > connection, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщение | Почтовое сообщение для загрузки |

---

## AppendMessage (2 of 8) {#appendmessage_2}

Загружает почтовое сообщение в текущую папку. Если текущая папка не указана, используется папка по умолчанию.

**Returns:** An unique id of appended message

```cpp
AppendMessage(System::SharedPtr < IConnection > connection, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| fileName | Имя файла (*.eml) почтового сообщения, которое будет загружено |

---

## AppendMessage (3 of 8) {#appendmessage_3}

Загружает почтовое сообщение в указанную папку

**Returns:** An unique id of appended message

```cpp
AppendMessage(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, которая получит почтовое сообщение |
| сообщение | Почтовое сообщение для загрузки |

---

## AppendMessage (4 of 8) {#appendmessage_4}

Загружает почтовое сообщение в указанную папку

**Returns:** An unique id of appended message

```cpp
AppendMessage(System::SharedPtr < IConnection > connection, System::String folderName, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, которая получит почтовое сообщение |
| fileName | Имя файла (*.eml) почтового сообщения, которое будет загружено |

---

## AppendMessage (5 of 8) {#appendmessage_5}

Загружает почтовое сообщение в текущую папку. Если текущая папка не указана, используется папка по умолчанию.

**Returns:** An unique id of appended message

```cpp
AppendMessage(System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Почтовое сообщение для загрузки |

---

## AppendMessage (6 of 8) {#appendmessage_6}

Загружает почтовое сообщение в текущую папку. Если текущая папка не указана, используется папка по умолчанию.

**Returns:** An unique id of appended message

```cpp
AppendMessage(System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| fileName | Имя файла (*.eml) почтового сообщения, которое будет загружено |

---

## AppendMessage (7 of 8) {#appendmessage_7}

Загружает почтовое сообщение в указанную папку

**Returns:** An unique id of appended message

```cpp
AppendMessage(System::String folderName, System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, которая получит почтовое сообщение |
| сообщение | Почтовое сообщение для загрузки |

---

## AppendMessage (8 of 8) {#appendmessage_8}

Загружает почтовое сообщение в указанную папку

**Returns:** An unique id of appended message

```cpp
AppendMessage(System::String folderName, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, которая получит почтовое сообщение |
| fileName | Имя файла (*.eml) почтового сообщения, которое будет загружено |

