---
title: "Aspose::Email::Clients::Imap::ImapClient::CommitDeletes метод"
linktitle: "CommitDeletes"
articleTitle: "CommitDeletes"
second_title: "Aspose.Email for C++"
description: "Подтвердить удаления"
type: docs
weight: 540
url: /ru/cpp/aspose.email.clients.imap/imapclient/commitdeletes/
---

## CommitDeletes (1 of 10) {#commitdeletes_1}

Подтвердить удаления

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes()
```

---

## CommitDeletes (2 of 10) {#commitdeletes_2}

Подтвердить удаления

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(int32_t sleep)
```

| Параметр | Описание |
| --- | --- |
| sleep | Время ожидания завершения операции в миллисекундах |

---

## CommitDeletes (3 of 10) {#commitdeletes_3}

Подтвердить удаления

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(System::SharedPtr < IConnection > connection)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |

---

## CommitDeletes (4 of 10) {#commitdeletes_4}

Подтвердить удаления

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(System::SharedPtr < IConnection > connection, int32_t sleep)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sleep | Время ожидания завершения операции в миллисекундах |

---

## CommitDeletes (5 of 10) {#commitdeletes_5}

Подтвердить удаления Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uidSet | Набор уникальных идентификаторов сообщений |

---

## CommitDeletes (6 of 10) {#commitdeletes_6}

Подтвердить удаления Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |

---

## CommitDeletes (7 of 10) {#commitdeletes_7}

Подтвердить удаления

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | UID сообщения |

---

## CommitDeletes (8 of 10) {#commitdeletes_8}

Подтвердить удаления Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet)
```

| Параметр | Описание |
| --- | --- |
| uidSet | Набор уникальных идентификаторов сообщений |

---

## CommitDeletes (9 of 10) {#commitdeletes_9}

Подтвердить удаления Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(System::String startUid, System::String endUid)
```

| Параметр | Описание |
| --- | --- |
| startUid | Начальный UID списка сообщений |
| endUid | Конечный UID списка сообщений |

---

## CommitDeletes (10 of 10) {#commitdeletes_10}

Подтвердить удаления Этот метод работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | UID сообщения |

