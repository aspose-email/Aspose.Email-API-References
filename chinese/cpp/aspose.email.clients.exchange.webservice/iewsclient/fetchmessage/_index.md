---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::FetchMessage 方法"
linktitle: "FetchMessage"
articleTitle: "FetchMessage"
second_title: "Aspose.Email for C++"
description: "获取该消息。"
type: docs
weight: 460
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/fetchmessage/
---

## FetchMessage (1 of 2) {#fetchmessage_1}

获取该消息。

**Returns:** Returns a message

```cpp
FetchMessage(System::String messageUri)
```

| 参数 | 描述 |
| --- | --- |
| messageUri | 消息 URI。 |

---

## FetchMessage (2 of 2) {#fetchmessage_2}

从服务器获取消息

**Returns:** MailMessage that represents e-mail message, if custom properties have been found and set you can access them using MailMessage::Headers collection.

```cpp
FetchMessage(System::String messageUri, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::PropertyDescriptor >>> extendedProperties)
```

| 参数 | 描述 |
| --- | --- |
| messageUri | 消息的 URI |
| extendedProperties | 扩展属性的枚举 |

