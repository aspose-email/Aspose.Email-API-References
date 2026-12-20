---
title: "ExchangeClient.FolderExists"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ExchangeClient 方法。检查指定的文件夹是否存在。"
type: docs
weight: 190
url: /zh/net/aspose.email.clients.exchange.dav/exchangeclient/folderexists/
---
## FolderExists(string, string) {#folderexists}

检查指定的文件夹是否存在。

```csharp
public bool FolderExists(string parentFolderUri, string folderName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | 字符串 | 父文件夹的 URI。 |
| folderName | 字符串 | 文件夹名称。 |

### 返回值

`true` 如果指定的文件夹在指定的父文件夹中存在；否则为 `false`。

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* 或 *folderName* 为 `null` 或 `empty` |

### 另请参见

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## FolderExists(string, string, out ExchangeFolderInfo) {#folderexists_1}

检查指定的文件夹是否存在。

```csharp
public bool FolderExists(string parentFolderUri, string folderName, out ExchangeFolderInfo folder)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | 字符串 | 父文件夹的 URI。 |
| folderName | 字符串 | 文件夹名称。 |
| folder | ExchangeFolderInfo& | 一个 [`ExchangeFolderInfo`](../../../aspose.email.clients.exchange/exchangefolderinfo/)，如果文件夹存在，则表示找到的文件夹信息。 |

### 返回值

`true` 如果指定的文件夹在指定的父文件夹中存在；否则为 `false`。

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* 或 *folderName* 为 `null` 或 `empty` |

### 另请参见

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


