---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::AppendMessages 方法"
linktitle: "AppendMessages"
articleTitle: "AppendMessages"
second_title: "Aspose.Email for C++"
description: "将邮件上传到指定的文件夹"
type: docs
weight: 40
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/appendmessages/
---

## AppendMessages (1 of 5) {#appendmessages_1}

将邮件上传到指定的文件夹

**Returns:** List of uri of created messages

```cpp
AppendMessages(const System::ArrayPtr< System::SharedPtr < MailMessage >> & messages)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 要上传的消息 |

---

## AppendMessages (2 of 5) {#appendmessages_2}

将邮件上传到指定的文件夹

**Returns:** List of uri of created messages

```cpp
AppendMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 要上传的消息 |

---

## AppendMessages (3 of 5) {#appendmessages_3}

将邮件上传到指定的文件夹

**Returns:** List of uri of created messages

```cpp
AppendMessages(System::String folderUri, const System::ArrayPtr< System::SharedPtr < MailMessage >> & messages)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 消息上传到的文件夹 URI. |
| 消息 | 要上传的消息 |

---

## AppendMessages (4 of 5) {#appendmessages_4}

将邮件消息上传到指定文件夹

**Returns:** List of uri of created messages

```cpp
AppendMessages(System::String folderUri, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 消息上传到的文件夹 URI. |
| 消息 | 要上传的消息 |

---

## AppendMessages (5 of 5) {#appendmessages_5}

将 mapi 消息上传到指定文件夹

**Returns:** List of uri of created messages

```cpp
AppendMessages(System::String folderUri, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::MapiMessage >>> messages)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 消息上传到的文件夹 URI. |
| 消息 | 要上传的消息 |

