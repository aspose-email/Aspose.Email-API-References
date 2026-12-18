---
title: "Aspose::Email::Storage::Pst::MessageInfo::MessageInfo 构造函数"
linktitle: "MessageInfo"
articleTitle: "MessageInfo"
second_title: "Aspose.Email for C++"
description: "初始化 MessageInfo 类的新实例。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.storage.pst/messageinfo/messageinfo/
---

## MessageInfo (1 of 3) {#messageinfo_1}

初始化 MessageInfo 类的新实例。

**Returns:** Aspose::Email::Storage::Pst::

```cpp
MessageInfo()
```

---

## MessageInfo (2 of 3) {#messageinfo_2}

初始化 MessageInfo 类的新实例。

**Returns:** Aspose::Email::Storage::Pst::

```cpp
MessageInfo(System::SharedPtr < Ltp::Item > item, System::SharedPtr < Ndb::NodeId > parentNodeId, System::ArrayPtr< uint8_t > pstRecordKey, FileFormat format)
```

| 参数 | 描述 |
| --- | --- |
| 项 | 该项。 |
| parentNodeId | 父节点标识符。 |
| pstRecordKey | PST 记录键。 |
| xmlQuery | XML 查询。 |

---

## MessageInfo (3 of 3) {#messageinfo_3}

初始化 MessageInfo 类的新实例。

**Returns:** Aspose::Email::Storage::Pst::

```cpp
MessageInfo(System::SharedPtr < System::Collections::Generic::IEnumerator< System::SharedPtr < Ltp::PropertyInfo >>> enumerator, System::SharedPtr < Ndb::NodeId > msgNodeId, System::SharedPtr < Ndb::NodeId > parentNodeId, System::ArrayPtr< uint8_t > pstRecordKey, FileFormat format)
```

| 参数 | 描述 |
| --- | --- |
| 枚举器 | 该枚举器。 |
| msgNodeId | MSG 节点标识符。 |
| parentNodeId | 父节点标识符。 |
| pstRecordKey | PST 记录键。 |

