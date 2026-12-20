---
title: "IGraphClient.CreateOrUpdateOverride"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClient 方法。为由 SMTP 地址标识的发件人创建覆盖。来自该 SMTP 地址的后续邮件将始终按照覆盖中指定的方式进行分类。注意：如果已存在具有相同 SMTP 地址的覆盖，则该覆盖的 classifyAs 和 name 字段将使用提供的值进行更新。基于唯一的发件人 SMTP 地址，邮箱支持的最大覆盖数量为 1000。权限 Delegatedwork 或 school account Mail.ReadWrite Delegatedpersonal Microsoft account Mail.ReadWrite Application Mail.ReadWrite"
type: docs
weight: 200
url: /zh/net/aspose.email.clients.graph/igraphclient/createorupdateoverride/
---
## CreateOrUpdateOverride(MailAddress, ClassificationType) {#createorupdateoverride_1}

为通过 SMTP 地址标识的发件人创建覆盖。来自该 SMTP 地址的后续邮件将始终按照覆盖中指定的方式进行分类。注意：- 如果已存在具有相同 SMTP 地址的覆盖，则该覆盖的 classifyAs 和 name 字段将使用提供的值进行更新。- 对于邮箱支持的覆盖最大数量为 1000，基于唯一的发件人 SMTP 地址。权限：Delegated（工作或学校账户）Mail.ReadWrite，Delegated（个人 Microsoft 账户）Mail.ReadWrite，Application Mail.ReadWrite

```csharp
public ClassificationOverride CreateOrUpdateOverride(MailAddress sender, 
    ClassificationType classifyAs)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | MailAddress | 为创建覆盖的发件人的电子邮件地址信息。 |
| classifyAs | ClassificationType | 指定特定发件人收到的邮件应始终如何分类的值。 |

### 另请参见

* class [ClassificationOverride](../../classificationoverride/)
* class [MailAddress](../../../aspose.email/mailaddress/)
* enum [ClassificationType](../../classificationtype/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)

---

## CreateOrUpdateOverride(ClassificationOverride) {#createorupdateoverride}

为通过 SMTP 地址标识的发件人创建覆盖。来自该 SMTP 地址的后续邮件将始终按照覆盖中指定的方式进行分类。注意：- 如果已存在具有相同 SMTP 地址的覆盖，则该覆盖的 classifyAs 和 name 字段将使用提供的值进行更新。- 对于邮箱支持的覆盖最大数量为 1000，基于唯一的发件人 SMTP 地址。权限：Delegated（工作或学校账户）Mail.ReadWrite，Delegated（个人 Microsoft 账户）Mail.ReadWrite，Application Mail.ReadWrite

```csharp
public ClassificationOverride CreateOrUpdateOverride(ClassificationOverride classificationOverride)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| classificationOverride | ClassificationOverride |  |

### 另请参见

* class [ClassificationOverride](../../classificationoverride/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


