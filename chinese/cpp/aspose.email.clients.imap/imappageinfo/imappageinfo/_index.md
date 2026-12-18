---
title: "Aspose::Email::Clients::Imap::ImapPageInfo::ImapPageInfo 构造函数"
linktitle: "ImapPageInfo"
articleTitle: "ImapPageInfo"
second_title: "Aspose.Email for C++"
description: "初始化 ImapPageInfo 类的新实例"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.imap/imappageinfo/imappageinfo/
---

## ImapPageInfo (1 of 2) {#imappageinfo_1}

初始化 ImapPageInfo 类的新实例

**Returns:** Aspose::Email::Clients::Imap::

```cpp
ImapPageInfo(int32_t totalCount, int32_t itemsPerPage, int32_t offset, bool lastPage, System::SharedPtr < System::Collections::Generic::ListExt< int64_t >> searchedSeqNums)
```

| 参数 | 描述 |
| --- | --- |
| totalCount | 视图中项目的总计数 |
| itemsPerPage | 页面中项目的数量 |
| offset | 页面视图中的偏移量 |
| lastPage | 指示当前页面是否是视图中的最后一页 |
| searchedSeqNums | 已搜索项目的集合 |

---

## ImapPageInfo (2 of 2) {#imappageinfo_2}

初始化 ImapPageInfo 类的新实例

**Returns:** Aspose::Email::Clients::Imap::

```cpp
ImapPageInfo(int32_t totalCount, int32_t itemsPerPage, int32_t offset, bool lastPage, System::SharedPtr < ImapMessageInfoCollection > items)
```

| 参数 | 描述 |
| --- | --- |
| totalCount | 视图中项目的总计数 |
| offset | 页面视图中的偏移量 |
| lastPage | 指示当前页面是否是视图中的最后一页 |
| itemsPerPage | 页面中项目的数量 |
| 项目 | ImapMessageInfo 对象的集合 |

