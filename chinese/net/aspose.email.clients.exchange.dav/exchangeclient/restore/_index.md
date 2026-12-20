---
title: "ExchangeClient.Restore"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ExchangeClient 方法。从指定的个人存储文件恢复 Exchange 文件夹。"
type: docs
weight: 350
url: /zh/net/aspose.email.clients.exchange.dav/exchangeclient/restore/
---
## Restore(string, RestoreOptions) {#restore_5}

从指定的个人存储文件中恢复 Exchange 文件夹。

```csharp
public void Restore(string fileName, RestoreOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 个人存储文件的路径。 |
| options | RestoreOptions | 恢复选项。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *fileName* 未指定。 |

### 另请参见

* enum [RestoreOptions](../../../aspose.email.storage.pst/restoreoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## Restore(Stream, RestoreOptions) {#restore_3}

从给定的个人存储中恢复 Exchange 文件夹。

```csharp
public void Restore(Stream stream, RestoreOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 包含个人存储的流。 |
| options | RestoreOptions | 恢复选项。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| NotSupportedException | 该 *stream* 不支持读取。 |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *stream* 为 `null`。 |

### 另请参见

* enum [RestoreOptions](../../../aspose.email.storage.pst/restoreoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## Restore(PersonalStorage, RestoreOptions) {#restore_1}

从给定的个人存储中恢复 Exchange 文件夹。

```csharp
public void Restore(PersonalStorage pst, RestoreOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pst | PersonalStorage | 包含已备份 imap 文件夹的个人存储。 |
| options | RestoreOptions | 恢复选项。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *pst* 为 `null`。 |

### 另请参见

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* enum [RestoreOptions](../../../aspose.email.storage.pst/restoreoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## Restore(string, ExchangeFolderInfoCollection, RestoreOptions) {#restore_4}

从指定的个人存储文件中恢复指定的 Exchange 文件夹。

```csharp
public void Restore(string fileName, ExchangeFolderInfoCollection folders, RestoreOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 个人存储文件的路径。 |
| 文件夹 | ExchangeFolderInfoCollection | 要恢复的文件夹。 |
| options | RestoreOptions | 恢复选项。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *fileName* 未指定。 |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* 为 `null`。 |

### 另请参见

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* enum [RestoreOptions](../../../aspose.email.storage.pst/restoreoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## Restore(Stream, ExchangeFolderInfoCollection, RestoreOptions) {#restore_2}

从给定的个人存储中恢复指定的 Exchange 文件夹。

```csharp
public void Restore(Stream stream, ExchangeFolderInfoCollection folders, RestoreOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 包含个人存储的流。 |
| 文件夹 | ExchangeFolderInfoCollection | 要恢复的文件夹。 |
| options | RestoreOptions | 恢复选项。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| NotSupportedException | 该 *stream* 不支持读取。 |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *stream* 或 *folders* 为 `null`。 |

### 另请参见

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* enum [RestoreOptions](../../../aspose.email.storage.pst/restoreoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## Restore(PersonalStorage, ExchangeFolderInfoCollection, RestoreOptions) {#restore}

从给定的个人存储中恢复指定的 Exchange 文件夹。

```csharp
public void Restore(PersonalStorage pst, ExchangeFolderInfoCollection folders, 
    RestoreOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pst | PersonalStorage | 包含已备份的 Exchange 文件夹的个人存储。 |
| 文件夹 | ExchangeFolderInfoCollection | 要恢复的文件夹。 |
| options | RestoreOptions | 恢复选项。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *pst* 或 *folders* 为 `null`。 |

### 另请参见

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* enum [RestoreOptions](../../../aspose.email.storage.pst/restoreoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


