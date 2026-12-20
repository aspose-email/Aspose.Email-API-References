---
title: "OlmStorage.EnumerateMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "OlmStorage 方法。公开支持遍历文件夹中消息的枚举器"
type: docs
weight: 60
url: /zh/net/aspose.email.storage.olm/olmstorage/enumeratemessages/
---
## OlmStorage.EnumerateMessages method

公开枚举器，支持对文件夹中消息的迭代。

```csharp
public IEnumerable<MapiMessage> EnumerateMessages(OlmFolder folder)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | OlmFolder | [`OlmFolder`](../../olmfolder/) 表示 OLM 存储中关于文件夹的信息。 |

### 返回值

IEnumerable，表示遍历文件夹中消息的枚举器。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果文件夹为 null，则抛出异常 |

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [OlmFolder](../../olmfolder/)
* class [OlmStorage](../)
* namespace [Aspose.Email.Storage.Olm](../../olmstorage/)
* assembly [Aspose.Email](../../../)


