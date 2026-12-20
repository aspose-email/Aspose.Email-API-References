---
title: "IEWSClient.EmptyFolder"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。清空指定的文件夹。子文件夹不会被删除，已删除的项目将被移动到 DeletedItems 文件夹"
type: docs
weight: 680
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/emptyfolder/
---
## EmptyFolder(string) {#emptyfolder}

清空指定的文件夹。子文件夹不会被删除；已删除的项目将移动到 DeletedItems 文件夹。

```csharp
public void EmptyFolder(string folderUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | 字符串 | 指定要清空的文件夹 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [ExchangeException](../../../aspose.email/exchangeexception/) | 清空文件夹操作失败 |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderUri* 为 `null` 或 `empty` |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## EmptyFolder(string, EmptyFolderOptions) {#emptyfolder_1}

清空指定的文件夹

```csharp
public void EmptyFolder(string folderUri, EmptyFolderOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | 字符串 | 指定要清空的文件夹 |
| options | EmptyFolderOptions | 指定清空文件夹的选项 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [ExchangeException](../../../aspose.email/exchangeexception/) | 清空文件夹操作失败 |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderUri* 为 `null` 或 `empty` |

### 另请参见

* enum [EmptyFolderOptions](../../emptyfolderoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


