---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::FetchMapiMessages 方法"
linktitle: "FetchMapiMessages"
articleTitle: "FetchMapiMessages"
second_title: "Aspose.Email for C++"
description: "获取指定的消息"
type: docs
weight: 430
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/fetchmapimessages/
---

## FetchMapiMessages (1 of 2) {#fetchmapimessages_1}

获取指定的消息

**Returns:** virtual System::ArrayPtr< System::SharedPtr < Mapi::MapiMessage > > Aspose::Email::Clients::Exchange::WebService::

```cpp
FetchMapiMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uris)
```

| 参数 | 描述 |
| --- | --- |
| uris | 一个 IEnumerable<string> \"/>，其中包含要检索的消息 URI</param> <returns>一个 <see cref=\"MapiMessage\">包含已获取的消息 |

---

## FetchMapiMessages (2 of 2) {#fetchmapimessages_2}

获取指定的消息

**Returns:** An array of MapiMessage containing fetched messages

```cpp
FetchMapiMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uris, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::PropertyDescriptor >>> extendedProperties)
```

| 参数 | 描述 |
| --- | --- |
| uris | 一个 StringCollection，包含要检索的消息 URI |
| extendedProperties | 扩展属性的枚举 |

