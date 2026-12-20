---
title: "MapiRecipientCollection.Add"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiRecipientCollection 方法。添加收件人"
type: docs
weight: 20
url: /zh/net/aspose.email.mapi/mapirecipientcollection/add/
---
## Add(string, string, MapiRecipientType) {#add}

添加收件人。

```csharp
public MapiRecipient Add(string address, string displayName, MapiRecipientType recipientType)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 地址 | 字符串 | 电子邮件地址。 |
| displayName | 字符串 | 显示名称。 |
| recipientType | MapiRecipientType | 类型：To、CC 或 BCC。 |

### 返回值

新的 [`MapiRecipient`](../../mapirecipient/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *address* 为 `null` 或为空。 |
| ArgumentException | *address* 无效。 |

## 备注

添加收件人还会根据收件人的类型更新消息的 [`DisplayTo`](../../mapimessage/displayto/)、[`DisplayCc`](../../mapimessage/displaycc/) 或 [`DisplayBcc`](../../mapimessage/displaybcc/)。

### 另请参见

* class [MapiRecipient](../../mapirecipient/)
* enum [MapiRecipientType](../../mapirecipienttype/)
* class [MapiRecipientCollection](../)
* namespace [Aspose.Email.Mapi](../../mapirecipientcollection/)
* assembly [Aspose.Email](../../../)

---

## Add(string, string, string, MapiRecipientType) {#add_1}

添加具有指定类型地址的收件人。

```csharp
public MapiRecipient Add(string address, string addressType, string displayName, 
    MapiRecipientType recipientType)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 地址 | 字符串 | 地址。 |
| addressType | 字符串 | 地址的类型，例如 `SMTP` 或 `EX`。 |
| displayName | 字符串 | 显示名称。 |
| recipientType | MapiRecipientType | 类型：To、CC 或 BCC。 |

### 返回值

新的 [`MapiRecipient`](../../mapirecipient/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *address* 为 `null` 或为空。 |
| ArgumentException | *address* 无效。 |

## 备注

添加收件人还会根据收件人的类型更新消息的 [`DisplayTo`](../../mapimessage/displayto/)、[`DisplayCc`](../../mapimessage/displaycc/) 或 [`DisplayBcc`](../../mapimessage/displaybcc/)。

### 另请参见

* class [MapiRecipient](../../mapirecipient/)
* enum [MapiRecipientType](../../mapirecipienttype/)
* class [MapiRecipientCollection](../)
* namespace [Aspose.Email.Mapi](../../mapirecipientcollection/)
* assembly [Aspose.Email](../../../)

---

## Add(MapiRecipient) {#add_2}

将现有收件人添加到集合的末尾。

```csharp
public void Add(MapiRecipient item)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 项目 | MapiRecipient | 要添加的收件人。 |

### 另请参见

* class [MapiRecipient](../../mapirecipient/)
* class [MapiRecipientCollection](../)
* namespace [Aspose.Email.Mapi](../../mapirecipientcollection/)
* assembly [Aspose.Email](../../../)


