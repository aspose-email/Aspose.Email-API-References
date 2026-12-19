---
title: "Aspose::Email::Clients::Imap::ImapClient::UnselectFolder метод"
linktitle: "UnselectFolder"
articleTitle: "UnselectFolder"
second_title: "Aspose.Email for C++"
description: "Окончательно удаляет все сообщения, помеченные как удалённые, из текущей выбранной папки и удаляет состояние выбора для этой папки."
type: docs
weight: 2100
url: /ru/cpp/aspose.email.clients.imap/imapclient/unselectfolder/
---

## UnselectFolder (1 of 4) {#unselectfolder_1}

Окончательно удаляет все сообщения, помеченные как удалённые, из текущей выбранной папки и удаляет состояние выбора для этой папки.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
UnselectFolder()
```

---

## UnselectFolder (2 of 4) {#unselectfolder_2}

Снимает выделение с папки, которая в данный момент выбрана. Если свойство doNotExpunge равно true, все сообщения, помеченные как удалённые, удаляются, иначе удаление отменяется. Обратите внимание, эта операция работает только в том случае, если сервер поддерживает RFC3691. Подробнее https://tools.ietf.org/html/rfc3691

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
UnselectFolder(bool doNotExpunge)
```

| Параметр | Описание |
| --- | --- |
| doNotExpunge | Указывает, следует ли удалять сообщения, помеченные как удалённые. |

---

## UnselectFolder (3 of 4) {#unselectfolder_3}

Окончательно удаляет все сообщения, помеченные как удалённые, из текущей выбранной папки и удаляет состояние выбора для этой папки.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
UnselectFolder(System::SharedPtr < IConnection > connection)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |

---

## UnselectFolder (4 of 4) {#unselectfolder_4}

Снимает выделение с папки, которая в данный момент выбрана. Если свойство doNotExpunge равно true, все сообщения, помеченные как удалённые, удаляются, иначе удаление отменяется. Обратите внимание, эта операция работает только в том случае, если сервер поддерживает RFC3691. Подробнее https://tools.ietf.org/html/rfc3691

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
UnselectFolder(System::SharedPtr < IConnection > connection, bool doNotExpunge)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| doNotExpunge | Указывает, следует ли удалять сообщения, помеченные как удалённые. |

