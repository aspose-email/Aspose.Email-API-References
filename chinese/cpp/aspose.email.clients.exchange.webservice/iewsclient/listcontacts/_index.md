---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListContacts 方法"
linktitle: "ListContacts"
articleTitle: "ListContacts"
second_title: "Aspose.Email for C++"
description: "列出位于服务器上指定文件夹中的联系人"
type: docs
weight: 960
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/listcontacts/
---

## ListContacts (1 of 2) {#listcontacts_1}

列出位于服务器上指定文件夹中的联系人

**Returns:** An array of read MapiContact that represents contact information

```cpp
ListContacts(System::String folderUri)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 文件夹的 URI |

---

## ListContacts (2 of 2) {#listcontacts_2}

列出位于服务器上指定文件夹中的联系人

**Returns:** An array of read MapiContact that represents contact information

```cpp
ListContacts(System::String folderUri, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::PropertyDescriptor >>> mapiProperties)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 用于搜索联系人的文件夹 |
| mapiProperties | 所需的附加 MAPI 属性 |

