---
title: "Aspose::Email::Clients::Exchange::ExchangeMessagePageInfo::ExchangeMessagePageInfo 构造函数"
linktitle: "ExchangeMessagePageInfo"
articleTitle: "ExchangeMessagePageInfo"
second_title: "Aspose.Email for C++"
description: "初始化 ExchangeMessagePageInfo 类的新实例"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.exchange/exchangemessagepageinfo/exchangemessagepageinfo/
---

## ExchangeMessagePageInfo (1 of 6) {#exchangemessagepageinfo_1}

初始化 ExchangeMessagePageInfo 类的新实例

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeMessagePageInfo()
```

---

## ExchangeMessagePageInfo (2 of 6) {#exchangemessagepageinfo_2}

初始化 ExchangeMessagePageInfo 类的新实例

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeMessagePageInfo(int32_t itemsPerPage)
```

| 参数 | 描述 |
| --- | --- |
| itemsPerPage | 页面中项目的数量 |

---

## ExchangeMessagePageInfo (3 of 6) {#exchangemessagepageinfo_3}

初始化 ExchangeMessagePageInfo 类的新实例

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeMessagePageInfo(int32_t itemsPerPage, int32_t offset)
```

| 参数 | 描述 |
| --- | --- |
| offset | 页面视图中的偏移量 |
| itemsPerPage | 页面中项目的数量 |

---

## ExchangeMessagePageInfo (4 of 6) {#exchangemessagepageinfo_4}

初始化 ExchangeMessagePageInfo 类的新实例

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeMessagePageInfo(int32_t totalCount, int32_t itemsPerPage, int32_t offset, bool lastPage)
```

| 参数 | 描述 |
| --- | --- |
| totalCount | 视图中项目的总数 |
| offset | 页面视图中的偏移量 |
| lastPage | 指示当前页面是否是视图中的最后一页 |
| itemsPerPage | 页面中项目的数量 |

---

## ExchangeMessagePageInfo (5 of 6) {#exchangemessagepageinfo_5}

初始化 ExchangeMessagePageInfo 类的新实例

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeMessagePageInfo(System::SharedPtr < ExchangeMessageInfoCollection > items, int32_t itemsPerPage, int32_t offset)
```

| 参数 | 描述 |
| --- | --- |
| 项目 | 一个 ExchangeMessageInfo 对象的集合 |
| offset | 页面视图中的偏移量 |
| itemsPerPage | 页面中项目的数量 |

---

## ExchangeMessagePageInfo (6 of 6) {#exchangemessagepageinfo_6}

初始化 ExchangeMessagePageInfo 类的新实例

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeMessagePageInfo(System::SharedPtr < ExchangeMessageInfoCollection > items, int32_t totalCount, int32_t itemsPerPage, int32_t offset, bool lastPage)
```

| 参数 | 描述 |
| --- | --- |
| 项目 | 一个 ExchangeMessageInfo 对象的集合 |
| totalCount | 视图中项目的总计数 |
| offset | 页面视图中的偏移量 |
| lastPage | 指示当前页面是否是视图中的最后一页 |
| itemsPerPage | 页面中项目的数量 |

