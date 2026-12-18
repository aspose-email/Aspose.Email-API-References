---
title: "Aspose::Email::Clients::Graph::IGraphClient::CreateOrUpdateOverride 方法"
linktitle: "CreateOrUpdateOverride"
articleTitle: "CreateOrUpdateOverride"
second_title: "Aspose.Email for C++"
description: "为通过 SMTP 地址标识的发件人创建覆盖。"
type: docs
weight: 110
url: /zh/cpp/aspose.email.clients.graph/igraphclient/createorupdateoverride/
---

## CreateOrUpdateOverride (1 of 2) {#createorupdateoverride_1}

为通过 SMTP 地址标识的发件人创建覆盖规则。来自该 SMTP 地址的后续邮件将始终按照覆盖中指定的方式进行分类。注意：

**Returns:** virtual System::SharedPtr < ClassificationOverride > Aspose::Email::Clients::Graph::

```cpp
CreateOrUpdateOverride(System::SharedPtr < ClassificationOverride > classificationOverride)
```

| 参数 | 描述 |
| --- | --- |
| classificationOverride |  |

---

## CreateOrUpdateOverride (2 of 2) {#createorupdateoverride_2}

为通过 SMTP 地址标识的发件人创建覆盖规则。来自该 SMTP 地址的后续邮件将始终按照覆盖中指定的方式进行分类。注意：

**Returns:** virtual System::SharedPtr < ClassificationOverride > Aspose::Email::Clients::Graph::

```cpp
CreateOrUpdateOverride(System::SharedPtr < MailAddress > sender, ClassificationType classifyAs)
```

| 参数 | 描述 |
| --- | --- |
| 发件人 | 为其创建覆盖的发件人的电子邮件地址信息。 |
| classifyAs | 指定特定发件人收到的邮件应始终被分类为何种类型的值。 |

