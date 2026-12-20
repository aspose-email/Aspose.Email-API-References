---
title: "JmapClient.ListMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "JmapClient 方法。列出一页邮件元数据，可选使用 MailQuery 进行过滤"
type: docs
weight: 240
url: /zh/net/aspose.email.clients.jmap/jmapclient/listmessages/
---
## JmapClient.ListMessages method

列出一页消息元数据，可选使用 MailQuery 进行过滤。

```csharp
public IList<JmapMessageInfo> ListMessages(string folderId = null, MailQuery query = null, 
    int position = 0, int limit = 100, CancellationToken cancellationToken = default)
```

## 备注

Position 适用于服务器查询。查询/获取之间缺失的邮件将被跳过。默认顺序为 receivedAt 降序。不支持的搜索运算符将被拒绝。

### 另请参见

* class [JmapMessageInfo](../../jmapmessageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [JmapClient](../)
* namespace [Aspose.Email.Clients.Jmap](../../jmapclient/)
* assembly [Aspose.Email](../../../)


