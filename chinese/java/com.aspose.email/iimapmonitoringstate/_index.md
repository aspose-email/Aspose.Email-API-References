---
title: "IImapMonitoringState"
second_title: "Aspose.Email for Java API 参考"
description: "保存文件夹监控状态。"
type: docs
weight: 782
url: /zh/java/com.aspose.email/iimapmonitoringstate/
---
```
public interface IImapMonitoringState
```

保存文件夹监视状态。可用于在发生错误导致监视停止后，从停止的位置恢复文件夹监视。使用 [ImapClient.resumeMonitoring(ImapMonitoringEventHandler,ImapMonitoringErrorEventHandler,IImapMonitoringState)](../../com.aspose.email/imapclient\\#resumeMonitoring-ImapMonitoringEventHandler-ImapMonitoringErrorEventHandler-IImapMonitoringState-) 方法。
## 方法

| 方法 | 描述 |
| --- | --- |
| [getFolderName()](#getFolderName--) | 保存监视状态的文件夹。 |
### getFolderName() {#getFolderName--}
```
public abstract String getFolderName()
```


保存监视状态的文件夹。

**Returns:**
java.lang.String
