---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::UpdateNote 方法"
linktitle: "UpdateNote"
articleTitle: "UpdateNote"
second_title: "Aspose.Email for C++"
description: "更新指定的笔记。"
type: docs
weight: 1560
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/updatenote/
---

## UpdateNote (1 of 3) {#updatenote_1}

更新指定的笔记。

**Returns:** Note uri.

```cpp
UpdateNote(System::SharedPtr < Mapi::MapiNote > note)
```

| 参数 | 描述 |
| --- | --- |
| 备注 | 包含备注信息的 MapiNote。 |

---

## UpdateNote (2 of 3) {#updatenote_2}

更新指定的笔记。

**Returns:** Note uri.

```cpp
UpdateNote(System::String uri, System::SharedPtr < Mapi::MapiNote > note)
```

| 参数 | 描述 |
| --- | --- |
| uri | 注释标识符 |
| 备注 | 包含备注信息的 MapiNote。 |

---

## UpdateNote (3 of 3) {#updatenote_3}

更新指定的笔记。

**Returns:** Note uri.

```cpp
UpdateNote(System::String uri, System::SharedPtr < Mapi::MapiNote > note, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::PropertyDescriptor >>> additionalProperties)
```

| 参数 | 描述 |
| --- | --- |
| uri | 注释标识符 |
| 备注 | 包含备注信息的 MapiNote。 |
| additionalProperties | 可用于 MAPI 对象的附加 MAPI 属性。 |

