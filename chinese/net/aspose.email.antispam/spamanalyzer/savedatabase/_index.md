---
title: "SpamAnalyzer.SaveDatabase"
second_title: "Aspose.Email 的 .NET API 参考"
description: "SpamAnalyzer 方法。将贝叶斯数据库保存到文件。"
type: docs
weight: 40
url: /zh/net/aspose.email.antispam/spamanalyzer/savedatabase/
---
## SaveDatabase(string) {#savedatabase_1}

将贝叶斯数据库保存到文件中。

```csharp
public void SaveDatabase(string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 包含贝叶斯数据库的文件的完整或相对路径。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | 如果 *filePath* 为 null 或空字符串。 |

### 另请参见

* class [SpamAnalyzer](../)
* namespace [Aspose.Email.AntiSpam](../../spamanalyzer/)
* assembly [Aspose.Email](../../../)

---

## SaveDatabase(Stream) {#savedatabase}

将贝叶斯数据库保存到流中。

```csharp
public void SaveDatabase(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 一个包含贝叶斯数据库的输出流。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *stream* 为 null。 |

### 另请参见

* class [SpamAnalyzer](../)
* namespace [Aspose.Email.AntiSpam](../../spamanalyzer/)
* assembly [Aspose.Email](../../../)


