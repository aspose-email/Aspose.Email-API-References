---
title: "FolderInfo.GetContents"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。获取文件夹中邮件的信息，可选择读取损坏的邮件列表。"
type: docs
weight: 280
url: /zh/net/aspose.email.storage.pst/folderinfo/getcontents/
---
## GetContents(bool) {#getcontents_4}

获取文件夹中邮件的信息，可选地读取损坏的邮件列表。

```csharp
public MessageInfoCollection GetContents(bool tryToReadCorruptedContents)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tryToReadCorruptedContents | 布尔 | `true` 表示即使部分内容损坏也尝试读取邮件列表；当 `GetContents()` 因文件损坏而失败时使用它。`false` 的结果与 `GetContents()` 相同。 |

### 返回值

有关邮件的信息。使用 `PersonalStorage.ExtractMessage` 加载完整邮件。

### 另请参见

* class [MessageInfoCollection](../../messageinfocollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetContents() {#getcontents}

获取文件夹中所有邮件的信息。

```csharp
public MessageInfoCollection GetContents()
```

### 返回值

有关邮件的信息。使用 `PersonalStorage.ExtractMessage` 加载完整邮件。

## 备注

整个列表会被读取到内存中。对于大型文件夹，`EnumerateMessages` 会一次读取一封邮件。

### 另请参见

* class [MessageInfoCollection](../../messageinfocollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetContents(MessageKind) {#getcontents_1}

获取指定类型邮件的信息。

```csharp
public MessageInfoCollection GetContents(MessageKind kind)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 类型 | MessageKind | 普通邮件、文件夹关联信息（FAI）项，或两者皆有。 |

### 返回值

有关邮件的信息。使用 `PersonalStorage.ExtractMessage` 加载完整邮件。

### 另请参见

* class [MessageInfoCollection](../../messageinfocollection/)
* enum [MessageKind](../../messagekind/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetContents(MailQuery) {#getcontents_2}

获取匹配查询的邮件的信息。

```csharp
public MessageInfoCollection GetContents(MailQuery query)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | MailQuery | 使用 [`PersonalStorageQueryBuilder`](../../personalstoragequerybuilder/) 构建的搜索查询。 |

### 返回值

有关邮件的信息。使用 `PersonalStorage.ExtractMessage` 加载完整邮件。

### 另请参见

* class [MessageInfoCollection](../../messageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetContents(MailQuery, int, int) {#getcontents_3}

获取匹配查询的邮件的一段范围的信息。

```csharp
public MessageInfoCollection GetContents(MailQuery query, int startIndex, int count)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | MailQuery | 使用 [`PersonalStorageQueryBuilder`](../../personalstoragequerybuilder/) 构建的搜索查询。 |
| startIndex | Int32 | 要返回的第一条消息的零基索引。 |
| 计数 | Int32 | 要返回的最大消息数。 |

### 返回值

有关邮件的信息。使用 `PersonalStorage.ExtractMessage` 加载完整邮件。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | *startIndex* 小于 0。 |
| ArgumentOutOfRangeException | *startIndex* 大于或等于文件夹中的邮件数量，这包括空文件夹中的任何起始索引。 |

## 备注

如果 *count* 为负或大于剩余邮件的数量，则返回所有剩余邮件。

### 另请参见

* class [MessageInfoCollection](../../messageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetContents(int, int) {#getcontents_5}

获取文件夹中一段范围内邮件的信息。

```csharp
public MessageInfoCollection GetContents(int startIndex, int count)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startIndex | Int32 | 要返回的第一条消息的零基索引。 |
| 计数 | Int32 | 要返回的最大消息数。 |

### 返回值

有关邮件的信息。使用 `PersonalStorage.ExtractMessage` 加载完整邮件。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | *startIndex* 小于 0。 |
| ArgumentOutOfRangeException | *startIndex* 大于或等于文件夹中的邮件数量，这包括空文件夹中的任何起始索引。 |

## 备注

如果 *count* 为负或大于剩余邮件的数量，则返回所有剩余邮件。

### 另请参见

* class [MessageInfoCollection](../../messageinfocollection/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


