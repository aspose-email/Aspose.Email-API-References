---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::CreateFolder 方法"
linktitle: "CreateFolder"
articleTitle: "CreateFolder"
second_title: "Aspose.Email for C++"
description: "从服务器获取指定的约会。"
type: docs
weight: 160
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/createfolder/
---

## CreateFolder (1 of 6) {#createfolder_1}

从服务器获取指定的约会。

**Returns:** A fetched Appointment .

```cpp
CreateFolder(System::String name)
```

| 参数 | 描述 |
| --- | --- |
| appointmentUri | 要获取的约会 URI. |

---

## CreateFolder (2 of 6) {#createfolder_2}

在根文件夹中创建新文件夹.

**Returns:** Returns folder information

```cpp
CreateFolder(System::String name, ExchangeFolderType folderType)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 新文件夹的名称 |
| folderType | 文件夹类型 |

---

## CreateFolder (3 of 6) {#createfolder_3}

在指定的父文件夹中创建具有指定名称的新文件夹。

**Returns:** virtual System::SharedPtr < ExchangeFolderInfo > Aspose::Email::Clients::Exchange::WebService::

```cpp
CreateFolder(System::String parentFolderUri, System::String name)
```

| 参数 | 描述 |
| --- | --- |
| parentFolderUri | 父文件夹的 uri。 |
| 名称 | 要创建的文件夹名称。 |

---

## CreateFolder (4 of 6) {#createfolder_4}

创建新文件夹

**Returns:** Returns folder information

```cpp
CreateFolder(System::String parentFolderUri, System::String name, ExchangeFolderType folderType)
```

| 参数 | 描述 |
| --- | --- |
| parentFolderUri | 父文件夹的 URI |
| 名称 | 新文件夹的名称 |
| folderType | 文件夹类型 |

---

## CreateFolder (5 of 6) {#createfolder_5}

创建新文件夹

**Returns:** Returns folder information

```cpp
CreateFolder(System::String parentFolderUri, System::String name, System::SharedPtr < ExchangeFolderPermissionCollection > permissions)
```

| 参数 | 描述 |
| --- | --- |
| parentFolderUri | 父文件夹的 URI |
| 名称 | 新文件夹的名称 |
| permissions | 新文件夹的权限 |

---

## CreateFolder (6 of 6) {#createfolder_6}

创建新文件夹

**Returns:** Returns folder information

```cpp
CreateFolder(System::String parentFolderUri, System::String name, System::SharedPtr < ExchangeFolderPermissionCollection > permissions, System::String folderClass)
```

| 参数 | 描述 |
| --- | --- |
| parentFolderUri | 父文件夹的 URI |
| 名称 | 新文件夹的名称 |
| permissions | 新文件夹的权限 |
| folderClass | 新文件夹的类 |

