---
title: "SpamAnalyzer.LoadDatabase"
second_title: "Aspose.Email 的 .NET API 参考"
description: "SpamAnalyzer 方法。从文件加载贝叶斯数据库"
type: docs
weight: 20
url: /zh/net/aspose.email.antispam/spamanalyzer/loaddatabase/
---
## LoadDatabase(string) {#loaddatabase_1}

从文件加载贝叶斯数据库。

```csharp
public void LoadDatabase(string filePath)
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

## LoadDatabase(Stream) {#loaddatabase}

从流中加载贝叶斯数据库。

```csharp
public void LoadDatabase(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 一个包含贝叶斯数据库的输入流。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *stream* 为 null。 |

### 另请参见

* class [SpamAnalyzer](../)
* namespace [Aspose.Email.AntiSpam](../../spamanalyzer/)
* assembly [Aspose.Email](../../../)


