---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::FetchMessages 方法"
linktitle: "FetchMessages"
articleTitle: "FetchMessages"
second_title: "Aspose.Email for C++"
description: "获取指定的消息"
type: docs
weight: 470
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/fetchmessages/
---

## FetchMessages (1 of 4) {#fetchmessages_1}

获取指定的消息

**Returns:** A MailMessageCollection containing fetched messages

```cpp
FetchMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ExchangeMessageInfo >>> messageInfos)
```

| 参数 | 描述 |
| --- | --- |
| messageInfos | 要检索的消息的 IEnumerable<ExchangeMessageInfo> "/> |

---

## FetchMessages (2 of 4) {#fetchmessages_2}

获取指定的消息

**Returns:** A MailMessageCollection containing fetched messages

```cpp
FetchMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uris)
```

| 参数 | 描述 |
| --- | --- |
| uris | 一个 StringCollection，包含要检索的消息 URI |

---

## FetchMessages (3 of 4) {#fetchmessages_3}

获取指定的消息

**Returns:** A MailMessageCollection containing fetched messages

```cpp
FetchMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uris, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::PropertyDescriptor >>> extendedProperties)
```

| 参数 | 描述 |
| --- | --- |
| uris | 一个 StringCollection，包含要检索的消息 URI |
| extendedProperties | 扩展属性的枚举 |

---

## FetchMessages (4 of 4) {#fetchmessages_4}

获取指定的消息

**Returns:** A MailMessageCollection containing fetched messages

```cpp
FetchMessages(System::SharedPtr < System::Collections::Specialized::StringCollection > messageUris)
```

| 参数 | 描述 |
| --- | --- |
| messageUris | 一个 StringCollection，包含要检索的消息 URI |

