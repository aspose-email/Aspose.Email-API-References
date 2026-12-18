---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::CreatePublicFolder 方法"
linktitle: "CreatePublicFolder"
articleTitle: "CreatePublicFolder"
second_title: "Aspose.Email for C++"
description: "在根公共文件夹中创建指定的公共文件夹"
type: docs
weight: 200
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/createpublicfolder/
---

## CreatePublicFolder (1 of 3) {#createpublicfolder_1}

在根公共文件夹中创建指定的公共文件夹

**Returns:** Returns folder information

```cpp
CreatePublicFolder(System::String name, System::SharedPtr < ExchangeFolderPermissionCollection > permissions)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 新文件夹的名称 |
| permissions | 新文件夹的权限 |

---

## CreatePublicFolder (2 of 3) {#createpublicfolder_2}

在根公共文件夹中创建指定的公共文件夹

**Returns:** Returns folder information

```cpp
CreatePublicFolder(System::String name, System::SharedPtr < ExchangeFolderPermissionCollection > permissions, ExchangeFolderType folderType)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 新文件夹的名称 |
| permissions | 新文件夹的权限 |
| folderType | 文件夹类型 |

---

## CreatePublicFolder (3 of 3) {#createpublicfolder_3}

在根公共文件夹中创建指定的公共文件夹

**Returns:** Returns folder information

```cpp
CreatePublicFolder(System::String parentFolderUri, System::String name, System::SharedPtr < ExchangeFolderPermissionCollection > permissions)
```

| 参数 | 描述 |
| --- | --- |
| parentFolderUri | 父文件夹的 URI |
| 名称 | 新文件夹的名称 |
| permissions | 新文件夹的权限 |

