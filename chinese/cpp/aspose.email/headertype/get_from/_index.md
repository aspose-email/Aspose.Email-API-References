---
title: "Aspose::Email::HeaderType::get_From 方法"
linktitle: "get_From"
articleTitle: "get_From"
second_title: "Aspose.Email for C++"
description: "此字段包含希望发送此消息的人员身份（们）。"
type: docs
weight: 120
url: /zh/cpp/aspose.email/headertype/get_from/
---

## get_From {#get_from}

此字段包含希望发送此消息的人员身份。消息创建过程应默认将此字段设为单个已认证的机器地址，表示撰写消息的代理（人、系统或进程）。如果未这样做，必须存在 "Sender:" 字段。如果 "From:" 字段已按此方式默认，则 "Sender:" 字段为可选，并且与 "From:" 字段冗余。

**Returns:** static System::SharedPtr < HeaderType > Aspose::Email::

```cpp
get_From()
```

