---
title: "IEWSClient.ListSubFoldersByPage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。搜索给定父文件夹中指定的文件夹，支持分页。"
type: docs
weight: 1190
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/listsubfoldersbypage/
---
## ListSubFoldersByPage(string, PageInfo) {#listsubfoldersbypage}

在给定的父文件夹中使用分页搜索指定文件夹。方法支持分页。

```csharp
public ExchangeFolderPageInfo ListSubFoldersByPage(string parentFolderUri, PageInfo page)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | 字符串 | 父文件夹 URI |
| 页面 | PageInfo | 页面信息 |

### 返回值

如果指定了文件夹名称，则返回包含找到的文件夹的 [`ExchangeFolderPageInfo`](../../../aspose.email.clients.exchange/exchangefolderpageinfo/)；否则，返回所有子文件夹。

### 另请参见

* class [ExchangeFolderPageInfo](../../../aspose.email.clients.exchange/exchangefolderpageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListSubFoldersByPage(string, int) {#listsubfoldersbypage_1}

在给定的父文件夹中使用分页搜索指定文件夹。方法支持分页。在分页周期中首次调用。

```csharp
public ExchangeFolderPageInfo ListSubFoldersByPage(string parentFolderUri, int itemsPerPage)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | 字符串 | 父文件夹 URI |
| itemsPerPage | Int32 | 页面中包含的文件夹数量 |

### 返回值

如果指定了文件夹名称，则返回包含找到的文件夹的 [`ExchangeFolderPageInfo`](../../../aspose.email.clients.exchange/exchangefolderpageinfo/)；否则，返回所有子文件夹。

### 另请参见

* class [ExchangeFolderPageInfo](../../../aspose.email.clients.exchange/exchangefolderpageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListSubFoldersByPage(string, int, int) {#listsubfoldersbypage_2}

在给定的父文件夹中使用分页搜索指定文件夹。方法支持分页。

```csharp
public ExchangeFolderPageInfo ListSubFoldersByPage(string parentFolderUri, int itemsPerPage, 
    int pageOffset)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | 字符串 | 父文件夹 URI |
| itemsPerPage | Int32 | 页面中包含的文件夹数量 |
| pageOffset | Int32 | 视图中下一个项目的偏移量 |

### 返回值

如果指定了文件夹名称，则返回包含找到的文件夹的 [`ExchangeFolderPageInfo`](../../../aspose.email.clients.exchange/exchangefolderpageinfo/)；否则，返回所有子文件夹。

### 另请参见

* class [ExchangeFolderPageInfo](../../../aspose.email.clients.exchange/exchangefolderpageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


