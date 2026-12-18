---
title: "MapiRecipientType 枚举"
linktitle: "MapiRecipientType"
articleTitle: "MapiRecipientType"
second_title: "Aspose.Email for C++"
description: "表示 PR_RECIPIENT_TYPE 属性，该属性包含消息收件人的收件人类型。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapirecipienttype/
---

## MapiRecipientType enumeration (6 values)

表示 PR_RECIPIENT_TYPE 属性，该属性包含消息收件人的收件人类型。

| 值 | 描述 |
| --- | --- |
| MAPI_BCC | 收件人是密件抄送 (BCC) 收件人。主要收件人和抄送收件人不知道密件抄送收件人的存在。 |
| MAPI_CC | 收件人是抄送 (CC) 收件人，即在主要收件人之外接收消息的收件人。 |
| MAPI_P1 | 收件人在上一次尝试中未成功接收消息。这是对先前传输的重新发送。 |
| MAPI_SUBMITTED | 收件人已经收到该消息，无需再次接收。这是对先前传输的重新发送。此标志与 MAPI_TO、MAPI_CC 和 MAPI_BCC 值一起设置。 |
| MAPI_TO | 收件人是主要（To）收件人。客户端必须处理主要收件人；所有其他类型为可选。 |
| 未知 | 未知。 |

