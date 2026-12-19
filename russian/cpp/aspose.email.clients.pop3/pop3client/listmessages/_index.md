---
title: "Aspose::Email::Clients::Pop3::Pop3Client::ListMessages метод"
linktitle: "ListMessages"
articleTitle: "ListMessages"
second_title: "Aspose.Email for C++"
description: "Перечисляет сообщения."
type: docs
weight: 530
url: /ru/cpp/aspose.email.clients.pop3/pop3client/listmessages/
---

## ListMessages (1 of 14) {#listmessages_1}

Перечисляет сообщения. Получает информацию о каждом сообщении

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages()
```

---

## ListMessages (2 of 14) {#listmessages_2}

Перечисляет сообщения. Получает информацию о каждом сообщении

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(bool closeTransaction)
```

| Параметр | Описание |
| --- | --- |
| closeTransaction | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |

---

## ListMessages (3 of 14) {#listmessages_3}

Перечисляет сообщения.

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(Pop3ListFields fields)
```

| Параметр | Описание |
| --- | --- |
| поля | Поля, которые мы хотим получить |

---

## ListMessages (4 of 14) {#listmessages_4}

Перечисляет сообщения.

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(Pop3ListFields fields, bool closeTransaction, System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| поля | Поля, которые мы хотим получить |
| closeTransaction | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| запрос | Объект MailQuery. |

---

## ListMessages (5 of 14) {#listmessages_5}

Перечисляет сообщения. Получает информацию о каждом сообщении

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |

---

## ListMessages (6 of 14) {#listmessages_6}

Перечисляет сообщения. Получает информацию о каждом сообщении

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection, bool closeTransaction)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| closeTransaction | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |

---

## ListMessages (7 of 14) {#listmessages_7}

Перечисляет сообщения.

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection, Pop3ListFields fields)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| поля | Поля, которые мы хотим получить |

---

## ListMessages (8 of 14) {#listmessages_8}

Перечисляет сообщения.

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection, Pop3ListFields fields, bool closeTransaction, System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| поля | Поля, которые мы хотим получить |
| closeTransaction | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| запрос | Объект MailQuery. |

---

## ListMessages (9 of 14) {#listmessages_9}

Перечисляет сообщения. Получает информацию о каждом сообщении

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumberLst | список sequenceNumber для Pop3MessageInfo, получаемый с сервера. |

---

## ListMessages (10 of 14) {#listmessages_10}

Перечисляет сообщения. Получает информацию о каждом сообщении

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueIdLst | список UniqueId для Pop3MessageInfo, получаемый с сервера. |

---

## ListMessages (11 of 14) {#listmessages_11}

Перечисляет сообщения.

**Returns:** Collection of Pop3MessageInfo objects.

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| запрос | Объект MailQuery. |

---

## ListMessages (12 of 14) {#listmessages_12}

Перечисляет сообщения. Получает информацию о каждом сообщении

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumberLst | список sequenceNumber для Pop3MessageInfo, получаемый с сервера. |

---

## ListMessages (13 of 14) {#listmessages_13}

Перечисляет сообщения. Получает информацию о каждом сообщении

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst)
```

| Параметр | Описание |
| --- | --- |
| uniqueIdLst | список UniqueId для Pop3MessageInfo, получаемый с сервера. |

---

## ListMessages (14 of 14) {#listmessages_14}

Перечисляет сообщения.

**Returns:** Collection of Pop3MessageInfo objects.

```cpp
ListMessages(System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| запрос | Объект MailQuery. |

