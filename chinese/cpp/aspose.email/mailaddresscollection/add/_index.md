---
title: "Aspose::Email::MailAddressCollection::Add 方法"
linktitle: "添加"
articleTitle: "添加"
second_title: "Aspose.Email for C++"
description: "向集合中添加一个 MailAddress。"
type: docs
weight: 10
url: /zh/cpp/aspose.email/mailaddresscollection/add/
---

## Add (1 of 3) {#add_1}

向集合中添加一个 MailAddress。

**Returns:** void Aspose::Email::

```cpp
Add(const System::SharedPtr < MailAddress > & address)
```

| 参数 | 描述 |
| --- | --- |
| 地址 | 该 MailAddress |

---

## Add (2 of 3) {#add_2}

向集合中添加一系列电子邮件地址。

**Returns:** void Aspose::Email::

```cpp
Add(const System::String & addresses)
```

| 参数 | 描述 |
| --- | --- |
| 地址 | 地址列表。地址必须使用逗号字符分隔。 |

---

## Add (3 of 3) {#add_3}

将地址添加到集合中，并可选择验证这些地址

**Returns:** void Aspose::Email::

```cpp
Add(System::String addresses, bool checkAddresses)
```

| 参数 | 描述 |
| --- | --- |
| 地址 | 要添加的地址 |
| checkAddresses | 指示是否应检查这些地址 |

