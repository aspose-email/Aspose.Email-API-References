---
title: "MboxrdStorageReader.ReadNextMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MboxrdStorageReader 方法。读取底层存储流中的下一条消息"
type: docs
weight: 40
url: /zh/net/aspose.email.storage.mbox/mboxrdstoragereader/readnextmessage/
---
## ReadNextMessage(out string) {#readnextmessage_2}

从底层存储流读取下一条消息。

```csharp
public override MailMessage ReadNextMessage(out string fromMarker)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fromMarker | String& | 在解析 MBox 存储文件时获取发件人标记。 |

### 返回值

如果可以读取，则返回一个 [`MailMessage`](../../../aspose.email/mailmessage/) 对象；如果没有更多消息可用，则返回 **null**。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [MboxrdStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxrdstoragereader/)
* assembly [Aspose.Email](../../../)

---

## ReadNextMessage(EmlLoadOptions) {#readnextmessage_1}

从底层存储流读取下一条消息。

```csharp
public override MailMessage ReadNextMessage(EmlLoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| options | EmlLoadOptions | 在从 Mbox 存储读取消息时指定 [`EmlLoadOptions`](../../../aspose.email/emlloadoptions/)。 |

### 返回值

如果可以读取，则返回一个 [`MailMessage`](../../../aspose.email/mailmessage/) 对象；如果没有更多消息可用，则返回 **null**。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [EmlLoadOptions](../../../aspose.email/emlloadoptions/)
* class [MboxrdStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxrdstoragereader/)
* assembly [Aspose.Email](../../../)

---

## ReadNextMessage(out string, EmlLoadOptions) {#readnextmessage_3}

从底层存储流读取下一条消息。

```csharp
public override MailMessage ReadNextMessage(out string fromMarker, EmlLoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fromMarker | String& | 在解析 MBox 存储文件时获取发件人标记。 |
| options | EmlLoadOptions | 在从 Mbox 存储读取消息时指定 [`EmlLoadOptions`](../../../aspose.email/emlloadoptions/)。 |

### 返回值

如果可以读取，则返回一个 [`MailMessage`](../../../aspose.email/mailmessage/) 对象；如果没有更多消息可用，则返回 **null**。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [EmlLoadOptions](../../../aspose.email/emlloadoptions/)
* class [MboxrdStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxrdstoragereader/)
* assembly [Aspose.Email](../../../)

---

## ReadNextMessage() {#readnextmessage}

从底层存储流读取下一条消息。

```csharp
public override MailMessage ReadNextMessage()
```

### 返回值

如果可以读取，则返回一个 [`MailMessage`](../../../aspose.email/mailmessage/) 对象；如果没有更多消息可用，则返回 **null**。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [MboxrdStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxrdstoragereader/)
* assembly [Aspose.Email](../../../)


