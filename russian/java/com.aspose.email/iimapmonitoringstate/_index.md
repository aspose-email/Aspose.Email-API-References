---
title: "IImapMonitoringState"
second_title: "Aspose.Email for Java API Reference"
description: "Содержит состояние мониторинга папки."
type: docs
weight: 782
url: /ru/java/com.aspose.email/iimapmonitoringstate/
---
```
public interface IImapMonitoringState
```

Содержит состояние мониторинга папки. Это может быть использовано для возобновления мониторинга папки с места, где он остановился из‑за ошибки. Используйте метод [ImapClient.resumeMonitoring(ImapMonitoringEventHandler,ImapMonitoringErrorEventHandler,IImapMonitoringState)](../../com.aspose.email/imapclient\\#resumeMonitoring-ImapMonitoringEventHandler-ImapMonitoringErrorEventHandler-IImapMonitoringState-) метод.
## Методы

| Метод | Описание |
| --- | --- |
| [getFolderName()](#getFolderName--) | Папка, для которой хранится состояние мониторинга. |
### getFolderName() {#getFolderName--}
```
public abstract String getFolderName()
```


Папка, для которой хранится состояние мониторинга.

**Returns:**
java.lang.String
