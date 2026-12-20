---
title: "枚举 TextFormat"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.TextFormat 枚举。指定文本内容的格式，例如联系人备注"
type: docs
weight: 18510
url: /zh/net/aspose.email.personalinfo/textformat/
---
## TextFormat enumeration

指定文本内容的格式，例如联系备注。

```csharp
public enum TextFormat
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Text | `0` | 纯文本格式。文本内容以纯文本形式存储和显示，不包含任何格式。 |
| Html | `1` | HTML 格式。文本内容以 HTML 形式存储，可包含格式标签。 |

## 备注

使用 [`NotesFormat`](../contact/notesformat/) 属性来指定文本内容应视为纯文本还是 HTML。这会影响文本在联系人管理应用中的渲染和显示方式。

## 示例

[C#]

```csharp
var contact = new Contact();
contact.GivenName = "John";
contact.Surname = "Doe";

// 将备注设为纯文本
contact.Notes = "Regular text notes";
contact.NotesFormat = TextFormat.Text;

// 将备注设为 HTML
contact.Notes = "<p>HTML <strong>formatted</strong> notes</p>";
contact.NotesFormat = TextFormat.Html;
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


