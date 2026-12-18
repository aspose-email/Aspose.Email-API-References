---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListSubFoldersByPage 方法"
linktitle: "ListSubFoldersByPage"
articleTitle: "ListSubFoldersByPage"
second_title: "Aspose.Email for C++"
description: "在给定的父文件夹中搜索指定的文件夹，方法支持分页。"
type: docs
weight: 1060
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/listsubfoldersbypage/
---

## ListSubFoldersByPage (1 of 3) {#listsubfoldersbypage_1}

在给定的父文件夹中分页搜索指定的文件夹。该方法支持分页，并在分页循环的首次调用时执行。

**Returns:** A ExchangeFolderPageInfo containing the found folder if folder name is specified; otherwise, returns all subfolders

```cpp
ListSubFoldersByPage(System::String parentFolderUri, int32_t itemsPerPage)
```

| 参数 | 描述 |
| --- | --- |
| parentFolderUri | 父文件夹的 URI |
| itemsPerPage | 页面中的文件夹数量 |

---

## ListSubFoldersByPage (2 of 3) {#listsubfoldersbypage_2}

在给定的父文件夹中搜索指定的文件夹，方法支持分页。

**Returns:** A ExchangeFolderPageInfo containing the found folder if folder name is specified; otherwise, returns all subfolders

```cpp
ListSubFoldersByPage(System::String parentFolderUri, int32_t itemsPerPage, int32_t pageOffset)
```

| 参数 | 描述 |
| --- | --- |
| parentFolderUri | 父文件夹的 URI |
| itemsPerPage | 页面中的文件夹数量 |
| pageOffset | 视图中下一个项目的偏移量 |

---

## ListSubFoldersByPage (3 of 3) {#listsubfoldersbypage_3}

在给定的父文件夹中搜索指定的文件夹，方法支持分页。

**Returns:** A ExchangeFolderPageInfo containing the found folder if folder name is specified; otherwise, returns all subfolders

```cpp
ListSubFoldersByPage(System::String parentFolderUri, System::SharedPtr < PageInfo > page)
```

| 参数 | 描述 |
| --- | --- |
| parentFolderUri | 父文件夹的 URI |
| 页 | 页面信息 |

