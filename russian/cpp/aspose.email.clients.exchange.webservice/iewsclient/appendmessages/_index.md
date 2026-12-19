---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::AppendMessages метод"
linktitle: "AppendMessages"
articleTitle: "AppendMessages"
second_title: "Aspose.Email for C++"
description: "Загружает почтовое сообщение в указанную папку"
type: docs
weight: 40
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/appendmessages/
---

## AppendMessages (1 of 5) {#appendmessages_1}

Загружает почтовое сообщение в указанную папку

**Returns:** List of uri of created messages

```cpp
AppendMessages(const System::ArrayPtr< System::SharedPtr < MailMessage >> & messages)
```

| Параметр | Описание |
| --- | --- |
| сообщения | Сообщения для загрузки |

---

## AppendMessages (2 of 5) {#appendmessages_2}

Загружает почтовое сообщение в указанную папку

**Returns:** List of uri of created messages

```cpp
AppendMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| Параметр | Описание |
| --- | --- |
| сообщения | Сообщения для загрузки |

---

## AppendMessages (3 of 5) {#appendmessages_3}

Загружает почтовое сообщение в указанную папку

**Returns:** List of uri of created messages

```cpp
AppendMessages(System::String folderUri, const System::ArrayPtr< System::SharedPtr < MailMessage >> & messages)
```

| Параметр | Описание |
| --- | --- |
| folderUri | URI папки, в которую загружается сообщение. |
| сообщения | Сообщения для загрузки |

---

## AppendMessages (4 of 5) {#appendmessages_4}

Загружает почтовые сообщения в указанную папку

**Returns:** List of uri of created messages

```cpp
AppendMessages(System::String folderUri, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| Параметр | Описание |
| --- | --- |
| folderUri | URI папки, в которую загружается сообщение. |
| сообщения | Сообщения для загрузки |

---

## AppendMessages (5 of 5) {#appendmessages_5}

Загружает сообщения MAPI в указанную папку

**Returns:** List of uri of created messages

```cpp
AppendMessages(System::String folderUri, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::MapiMessage >>> messages)
```

| Параметр | Описание |
| --- | --- |
| folderUri | URI папки, в которую загружается сообщение. |
| сообщения | Сообщения для загрузки |

