---
title: "Aspose::Email::Clients::EmailClient::CreateConnection метод"
linktitle: "CreateConnection"
articleTitle: "CreateConnection"
second_title: "Aspose.Email for C++"
description: "Создает новое независимое соединение для операций, не связанных с потоками (не соединение по умолчанию)."
type: docs
weight: 30
url: /ru/cpp/aspose.email.clients/emailclient/createconnection/
---

## CreateConnection (1 of 2) {#createconnection_1}

Создает новое независимое соединение для операций, не связанных с потоками (не соединение по умолчанию). Вызов этого метода похож на вызов CreateConnection(createAsDefaultConnection = false). Подробнее см. в документации свойства EmailClient.ConnectionAsgmtMode.

**Returns:** Returns connection object

```cpp
CreateConnection()
```

---

## CreateConnection (2 of 2) {#createconnection_2}

Создает новое (по умолчанию или независимое) соединение для операций. Пожалуйста, см. более подробную информацию в документации свойства EmailClient.ConnectionAsgmtMode.

**Returns:** Returns connection object

```cpp
CreateConnection(bool createAsDefaultConnection)
```

| Параметр | Описание |
| --- | --- |
| createAsDefaultConnection | Указывает, должно ли соединение быть создано как соединение по умолчанию для текущего потока |

