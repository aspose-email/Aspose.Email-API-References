---
title: "MailboxConverter.ConvertPersonalStorageToMbox"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MailboxConverter 方法。使用给定路径将 PersonalStorage 转换为 mbox 格式。"
type: docs
weight: 10
url: /zh/net/aspose.email.storage/mailboxconverter/convertpersonalstoragetombox/
---
## ConvertPersonalStorageToMbox(PersonalStorage, string, MessageAcceptanceCallback) {#convertpersonalstoragetombox_1}

使用给定路径将 [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) 转换为 mbox 格式。

```csharp
public static void ConvertPersonalStorageToMbox(PersonalStorage personalStorage, 
    string storagePath, MessageAcceptanceCallback acceptanceCallback)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| personalStorage | PersonalStorage | 个人存储。 |
| storagePath | 字符串 | 保存 *personalStorage* 结构的路径。 |
| acceptanceCallback | MessageAcceptanceCallback | 接受回调，可为 null。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *personalStorage* 为 null。 |
| ArgumentNullException | 如果 *storagePath* 为 null。 |

## 备注

生成的文件夹将包含 *personalStorage* 的完整副本，例如目录树将在磁盘上重新创建。

### 另请参见

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MessageAcceptanceCallback](../../../aspose.email/messageacceptancecallback/)
* class [MailboxConverter](../)
* namespace [Aspose.Email.Storage](../../mailboxconverter/)
* assembly [Aspose.Email](../../../)

---

## ConvertPersonalStorageToMbox(PersonalStorage, MboxStorageWriter, MessageAcceptanceCallback) {#convertpersonalstoragetombox}

使用给定的 [`MboxStorageWriter`](../../../aspose.email.storage.mbox/mboxstoragewriter/) 将 [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) 转换为 mbox 格式。

```csharp
public static void ConvertPersonalStorageToMbox(PersonalStorage personalStorage, 
    MboxStorageWriter mboxStorageWriter, MessageAcceptanceCallback acceptanceCallback)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| personalStorage | PersonalStorage | 个人存储。 |
| mboxStorageWriter | MboxStorageWriter | mbox 存储写入器。 |
| acceptanceCallback | MessageAcceptanceCallback | 接受回调，可为 null。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *personalStorage* 为 null。 |
| ArgumentNullException | 如果 *mboxStorageWriter* 为 null。 |

## 备注

生成的 mbox 存储将仅包含一个包含所有消息的普通收件箱文件夹，如果您必须保留存储的原始结构，请改用 XXX_method。

### 另请参见

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MboxStorageWriter](../../../aspose.email.storage.mbox/mboxstoragewriter/)
* delegate [MessageAcceptanceCallback](../../../aspose.email/messageacceptancecallback/)
* class [MailboxConverter](../)
* namespace [Aspose.Email.Storage](../../mailboxconverter/)
* assembly [Aspose.Email](../../../)


