---
title: "EWSClient"
second_title: "Aspose.Email for Java API 参考"
description: "通过使用 Exchange Web Services（EWS）提供对 MS Exchange Server 的访问。"
type: docs
weight: 165
url: /zh/java/com.aspose.email/ewsclient/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.ExchangeClientBase](../../com.aspose.email/exchangeclientbase)
```
public abstract class EWSClient extends ExchangeClientBase
```

通过使用 Exchange Web Services (EWS) 提供对 MS Exchange Server 的访问。
## 字段

| 字段 | 描述 |
| --- | --- |
| [CalendarFolderServerNotifications](#CalendarFolderServerNotifications) | 当 Calendar 文件夹出现指定的事件类型时触发。 |
| [ContactsFolderServerNotifications](#ContactsFolderServerNotifications) | 当 Contacts 文件夹出现指定的事件类型时触发。 |
| [DeletedItemsFolderServerNotifications](#DeletedItemsFolderServerNotifications) | 当 DeletedItems 文件夹出现指定的事件类型时触发。 |
| [DraftsFolderServerNotifications](#DraftsFolderServerNotifications) | 当 Drafts 文件夹出现指定的事件类型时触发。 |
| [InboxFolderServerNotifications](#InboxFolderServerNotifications) | 当 Inbox 文件夹出现指定的事件类型时触发。 |
| [JournalFolderServerNotifications](#JournalFolderServerNotifications) | 当 Journal 文件夹出现指定的事件类型时触发。 |
| [NotesFolderServerNotifications](#NotesFolderServerNotifications) | 当 Notes 文件夹出现指定的事件类型时触发。 |
| [OutboxFolderServerNotifications](#OutboxFolderServerNotifications) | 当 Outbox 文件夹出现指定的事件类型时触发。 |
| [RootFolderServerNotifications](#RootFolderServerNotifications) | 当 Root 文件夹出现指定的事件类型时触发。 |
| [SentItemsFolderServerNotifications](#SentItemsFolderServerNotifications) | 当 SentItems 文件夹出现指定的事件类型时触发。 |
| [TasksFolderServerNotifications](#TasksFolderServerNotifications) | 当 Tasks 文件夹出现指定的事件类型时触发。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [close()](#close--) |  |
| [disableSAAJCertificateValidation()](#disableSAAJCertificateValidation--) | 禁用 SAAJ 证书验证 |
| [dispose()](#dispose--) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCalendarFolderEventFilter()](#getCalendarFolderEventFilter--) | getCalendarFolderEventFilter. |
| [getClass()](#getClass--) |  |
| [getContactsFolderEventFilter()](#getContactsFolderEventFilter--) | getContactsFolderEventFilter. |
| [getCredentials()](#getCredentials--) | 获取或设置凭据 |
| [getDeletedItemsFolderEventFilter()](#getDeletedItemsFolderEventFilter--) | getDeletedItemsFolderEventFilter. |
| [getDraftsFolderEventFilter()](#getDraftsFolderEventFilter--) | getDraftsFolderEventFilter. |
| [getEWSClient(int serverVersion, boolean formbasedAuthenticationRequired, String formbasedAuthenticationLocation, String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy)](#getEWSClient-int-boolean-java.lang.String-java.lang.String-com.aspose.ms.System.Net.ICredentials-com.aspose.ms.System.Net.WebProxy-) | 初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例 |
| [getEWSClient(int serverVersion, String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy)](#getEWSClient-int-java.lang.String-com.aspose.ms.System.Net.ICredentials-com.aspose.ms.System.Net.WebProxy-) | 初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例 |
| [getEWSClient(int serverVersion, String mailboxUri, String username, String password)](#getEWSClient-int-java.lang.String-java.lang.String-java.lang.String-) | 初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例 |
| [getEWSClient(String mailboxUri, System.Net.ICredentials credentials)](#getEWSClient-java.lang.String-com.aspose.ms.System.Net.ICredentials-) | 初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例 |
| [getEWSClient(String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy)](#getEWSClient-java.lang.String-com.aspose.ms.System.Net.ICredentials-com.aspose.ms.System.Net.WebProxy-) | 初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例 |
| [getEWSClient(String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy, int timeout)](#getEWSClient-java.lang.String-com.aspose.ms.System.Net.ICredentials-com.aspose.ms.System.Net.WebProxy-int-) | 初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例 |
| [getEWSClient(String mailboxUri, String username, String password)](#getEWSClient-java.lang.String-java.lang.String-java.lang.String-) | 初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例 |
| [getEWSClient(String mailboxUri, String username, String password, System.Net.WebProxy proxy)](#getEWSClient-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.Net.WebProxy-) | 初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例 |
| [getEWSClient(String mailboxUri, String username, String password, String domain)](#getEWSClient-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | 初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例 |
| [getEWSClient(String mailboxUri, String username, String password, String domain, System.Net.WebProxy proxy)](#getEWSClient-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.Net.WebProxy-) | 初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例 |
| [getEWSClient(URL mailboxUrl)](#getEWSClient-java.net.URL-) | 初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例 |
| [getEWSClient(URL mailboxUrl, int serverVersion)](#getEWSClient-java.net.URL-int-) | 初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例 |
| [getInboxFolderEventFilter()](#getInboxFolderEventFilter--) | getInboxFolderEventFilter. |
| [getJournalFolderEventFilter()](#getJournalFolderEventFilter--) | getJournalFolderEventFilter. |
| [getLogFileName()](#getLogFileName--) | 获取或设置日志文件名 |
| [getMailboxUri()](#getMailboxUri--) | 获取或设置邮箱 URI |
| [getNotesFolderEventFilter()](#getNotesFolderEventFilter--) | getNotesFolderEventFilter. |
| [getNotificationTimeout()](#getNotificationTimeout--) | getNotificationTimeout. |
| [getNotificationsCheckInterval()](#getNotificationsCheckInterval--) | getNotificationsCheckInterval. |
| [getOutboxFolderEventFilter()](#getOutboxFolderEventFilter--) | getOutboxFolderEventFilter. |
| [getProxy()](#getProxy--) | 获取或设置代理. |
| [getRootFolderEventFilter()](#getRootFolderEventFilter--) | getRootFolderEventFilter. |
| [getSentItemsFolderEventFilter()](#getSentItemsFolderEventFilter--) | getSentItemsFolderEventFilter. |
| [getTasksFolderEventFilter()](#getTasksFolderEventFilter--) | getTasksFolderEventFilter. |
| [getTimeout()](#getTimeout--) | 获取或设置在操作超时前等待的毫秒数. |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | 获取或设置一个值，指示是否需要在日志文件名中使用日期。 |
| [hashCode()](#hashCode--) |  |
| [listItemsWithChangeKey(boolean value)](#listItemsWithChangeKey-boolean-) | 设置指示列表项结果 URI 是否包含 ChangeKey 值的标志. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [resetLogSettings()](#resetLogSettings--) | 将日志设置重置为默认值. |
| [setCalendarFolderEventFilter(int value)](#setCalendarFolderEventFilter-int-) | setCalendarFolderEventFilter. |
| [setCommonLogFileName(String value)](#setCommonLogFileName-java.lang.String-) | 为所有会话设置日志文件名. |
| [setContactsFolderEventFilter(int value)](#setContactsFolderEventFilter-int-) | setContactsFolderEventFilter. |
| [setCredentials(System.Net.ICredentials value)](#setCredentials-com.aspose.ms.System.Net.ICredentials-) | 获取或设置凭据 |
| [setDeletedItemsFolderEventFilter(int value)](#setDeletedItemsFolderEventFilter-int-) | setDeletedItemsFolderEventFilter. |
| [setDraftsFolderEventFilter(int value)](#setDraftsFolderEventFilter-int-) | setDraftsFolderEventFilter. |
| [setInboxFolderEventFilter(int value)](#setInboxFolderEventFilter-int-) | setInboxFolderEventFilter. |
| [setJournalFolderEventFilter(int value)](#setJournalFolderEventFilter-int-) | setJournalFolderEventFilter. |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | 获取或设置日志文件名 |
| [setMailboxUri(String value)](#setMailboxUri-java.lang.String-) | 获取或设置邮箱 URI |
| [setNotesFolderEventFilter(int value)](#setNotesFolderEventFilter-int-) | setNotesFolderEventFilter. |
| [setNotificationTimeout(int value)](#setNotificationTimeout-int-) | setNotificationTimeout. |
| [setNotificationsCheckInterval(int value)](#setNotificationsCheckInterval-int-) | setNotificationsCheckInterval. |
| [setOutboxFolderEventFilter(int value)](#setOutboxFolderEventFilter-int-) | setOutboxFolderEventFilter. |
| [setProxy(System.Net.WebProxy value)](#setProxy-com.aspose.ms.System.Net.WebProxy-) | 获取或设置代理. |
| [setRootFolderEventFilter(int value)](#setRootFolderEventFilter-int-) | setRootFolderEventFilter. |
| [setSentItemsFolderEventFilter(int value)](#setSentItemsFolderEventFilter-int-) | setSentItemsFolderEventFilter. |
| [setTasksFolderEventFilter(int value)](#setTasksFolderEventFilter-int-) | setTasksFolderEventFilter. |
| [setTimeout(int value)](#setTimeout-int-) | 获取或设置在操作超时前等待的毫秒数. |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | 获取或设置一个值，指示是否需要在日志文件名中使用日期。 |
| [toString()](#toString--) |  |
| [useOAUTHImpersonation(boolean value)](#useOAUTHImpersonation-boolean-) | 设置指示是否使用 OAUTH2 冒充的值。 |
| [useSAAJAPI(boolean value)](#useSAAJAPI-boolean-) | 设置指示是否使用 SAAJ 的值。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### CalendarFolderServerNotifications {#CalendarFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> CalendarFolderServerNotifications
```


当 Calendar 文件夹出现指定的事件类型时触发。

### ContactsFolderServerNotifications {#ContactsFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> ContactsFolderServerNotifications
```


当 Contacts 文件夹出现指定的事件类型时触发。

### DeletedItemsFolderServerNotifications {#DeletedItemsFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> DeletedItemsFolderServerNotifications
```


当 DeletedItems 文件夹出现指定的事件类型时触发。

### DraftsFolderServerNotifications {#DraftsFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> DraftsFolderServerNotifications
```


当 Drafts 文件夹出现指定的事件类型时触发。

### InboxFolderServerNotifications {#InboxFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> InboxFolderServerNotifications
```


当 Inbox 文件夹出现指定的事件类型时触发。

### JournalFolderServerNotifications {#JournalFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> JournalFolderServerNotifications
```


当 Journal 文件夹出现指定的事件类型时触发。

### NotesFolderServerNotifications {#NotesFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> NotesFolderServerNotifications
```


当 Notes 文件夹出现指定的事件类型时触发。

### OutboxFolderServerNotifications {#OutboxFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> OutboxFolderServerNotifications
```


当 Outbox 文件夹出现指定的事件类型时触发。

### RootFolderServerNotifications {#RootFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> RootFolderServerNotifications
```


当 Root 文件夹出现指定的事件类型时触发。

### SentItemsFolderServerNotifications {#SentItemsFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> SentItemsFolderServerNotifications
```


当 SentItems 文件夹出现指定的事件类型时触发。

### TasksFolderServerNotifications {#TasksFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> TasksFolderServerNotifications
```


当 Tasks 文件夹出现指定的事件类型时触发。

### close() {#close--}
```
public void close()
```




### disableSAAJCertificateValidation() {#disableSAAJCertificateValidation--}
```
public static void disableSAAJCertificateValidation()
```


禁用 SAAJ 证书验证

### dispose() {#dispose--}
```
public void dispose()
```


执行应用程序定义的任务，以释放、释放或重置非托管资源。

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getCalendarFolderEventFilter() {#getCalendarFolderEventFilter--}
```
public int getCalendarFolderEventFilter()
```


getCalendarFolderEventFilter.

**Returns:**
int - 一个 int。
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getContactsFolderEventFilter() {#getContactsFolderEventFilter--}
```
public int getContactsFolderEventFilter()
```


getContactsFolderEventFilter.

**Returns:**
int - 一个 int。
### getCredentials() {#getCredentials--}
```
public System.Net.ICredentials getCredentials()
```


获取或设置凭据

值: ICredentials

**Returns:**
com.aspose.ms.System.Net.ICredentials
### getDeletedItemsFolderEventFilter() {#getDeletedItemsFolderEventFilter--}
```
public int getDeletedItemsFolderEventFilter()
```


getDeletedItemsFolderEventFilter.

**Returns:**
int - 一个 int。
### getDraftsFolderEventFilter() {#getDraftsFolderEventFilter--}
```
public int getDraftsFolderEventFilter()
```


getDraftsFolderEventFilter.

**Returns:**
int - 一个 int。
### getEWSClient(int serverVersion, boolean formbasedAuthenticationRequired, String formbasedAuthenticationLocation, String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy) {#getEWSClient-int-boolean-java.lang.String-java.lang.String-com.aspose.ms.System.Net.ICredentials-com.aspose.ms.System.Net.WebProxy-}
```
public static IEWSClient getEWSClient(int serverVersion, boolean formbasedAuthenticationRequired, String formbasedAuthenticationLocation, String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy)
```


初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| serverVersion | int | Exchange 服务器版本 |
| formbasedAuthenticationRequired | boolean | 如果需要基于表单的身份验证，则设为 true，否则设为 false。 |
| formbasedAuthenticationLocation | java.lang.String | 用于基于表单的身份验证的 url |
| mailboxUri | java.lang.String | 邮箱的 URI |
| credentials | com.aspose.ms.System.Net.ICredentials | 包含用于身份验证的凭据。 |
| proxy | com.aspose.ms.System.Net.WebProxy | 包含 HTTP 代理设置 |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(int serverVersion, String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy) {#getEWSClient-int-java.lang.String-com.aspose.ms.System.Net.ICredentials-com.aspose.ms.System.Net.WebProxy-}
```
public static IEWSClient getEWSClient(int serverVersion, String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy)
```


初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| serverVersion | int | Exchange 服务器版本 |
| mailboxUri | java.lang.String | 邮箱的 URI |
| credentials | com.aspose.ms.System.Net.ICredentials | 包含用于身份验证的凭据。 |
| proxy | com.aspose.ms.System.Net.WebProxy | 包含 HTTP 代理设置 |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(int serverVersion, String mailboxUri, String username, String password) {#getEWSClient-int-java.lang.String-java.lang.String-java.lang.String-}
```
public static IEWSClient getEWSClient(int serverVersion, String mailboxUri, String username, String password)
```


初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| serverVersion | int | Exchange 服务器版本 |
| mailboxUri | java.lang.String | 邮箱的 URI |
| username | java.lang.String | 用户名 |
| 密码 | java.lang.String | 密码 |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(String mailboxUri, System.Net.ICredentials credentials) {#getEWSClient-java.lang.String-com.aspose.ms.System.Net.ICredentials-}
```
public static IEWSClient getEWSClient(String mailboxUri, System.Net.ICredentials credentials)
```


初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | java.lang.String | 邮箱的 URI |
| credentials | com.aspose.ms.System.Net.ICredentials | 包含用于身份验证的凭据。 |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy) {#getEWSClient-java.lang.String-com.aspose.ms.System.Net.ICredentials-com.aspose.ms.System.Net.WebProxy-}
```
public static IEWSClient getEWSClient(String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy)
```


初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | java.lang.String | 邮箱的 URI |
| credentials | com.aspose.ms.System.Net.ICredentials | 包含用于身份验证的凭据。 |
| proxy | com.aspose.ms.System.Net.WebProxy | 包含 HTTP 代理设置 |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy, int timeout) {#getEWSClient-java.lang.String-com.aspose.ms.System.Net.ICredentials-com.aspose.ms.System.Net.WebProxy-int-}
```
public static IEWSClient getEWSClient(String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy, int timeout)
```


初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | java.lang.String | 邮箱的 URI |
| credentials | com.aspose.ms.System.Net.ICredentials | 包含用于身份验证的凭据。 |
| proxy | com.aspose.ms.System.Net.WebProxy | 包含 HTTP 代理设置 |
| 超时 | int | 设置在操作超时前等待的毫秒数。 |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(String mailboxUri, String username, String password) {#getEWSClient-java.lang.String-java.lang.String-java.lang.String-}
```
public static IEWSClient getEWSClient(String mailboxUri, String username, String password)
```


初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | java.lang.String | 邮箱的 URI |
| username | java.lang.String | 用户名 |
| 密码 | java.lang.String | 密码 |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(String mailboxUri, String username, String password, System.Net.WebProxy proxy) {#getEWSClient-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.Net.WebProxy-}
```
public static IEWSClient getEWSClient(String mailboxUri, String username, String password, System.Net.WebProxy proxy)
```


初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | java.lang.String | 邮箱的 URI |
| username | java.lang.String | 用户名 |
| 密码 | java.lang.String | 密码 |
| proxy | com.aspose.ms.System.Net.WebProxy | 包含 HTTP 代理设置 |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(String mailboxUri, String username, String password, String domain) {#getEWSClient-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public static IEWSClient getEWSClient(String mailboxUri, String username, String password, String domain)
```


初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | java.lang.String | 邮箱的 URI |
| username | java.lang.String | 用户名 |
| 密码 | java.lang.String | 密码 |
| 域 | java.lang.String | 域名 |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(String mailboxUri, String username, String password, String domain, System.Net.WebProxy proxy) {#getEWSClient-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.Net.WebProxy-}
```
public static IEWSClient getEWSClient(String mailboxUri, String username, String password, String domain, System.Net.WebProxy proxy)
```


初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | java.lang.String | 邮箱的 URI |
| username | java.lang.String | 用户名 |
| 密码 | java.lang.String | 密码 |
| 域 | java.lang.String | 域名 |
| proxy | com.aspose.ms.System.Net.WebProxy | 包含 HTTP 代理设置 |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(URL mailboxUrl) {#getEWSClient-java.net.URL-}
```
public static IEWSClient getEWSClient(URL mailboxUrl)
```


初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUrl | java.net.URL | 邮箱的 URL |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(URL mailboxUrl, int serverVersion) {#getEWSClient-java.net.URL-int-}
```
public static IEWSClient getEWSClient(URL mailboxUrl, int serverVersion)
```


初始化基于 [EWSClient](../../com.aspose.email/ewsclient) 的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUrl | java.net.URL | 邮箱的 URL |
| serverVersion | int | Exchange 服务器版本 |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getInboxFolderEventFilter() {#getInboxFolderEventFilter--}
```
public int getInboxFolderEventFilter()
```


getInboxFolderEventFilter.

**Returns:**
int - 一个 int。
### getJournalFolderEventFilter() {#getJournalFolderEventFilter--}
```
public int getJournalFolderEventFilter()
```


getJournalFolderEventFilter.

**Returns:**
int - 一个 int。
### getLogFileName() {#getLogFileName--}
```
public final String getLogFileName()
```


获取或设置日志文件名

**Returns:**
java.lang.String
### getMailboxUri() {#getMailboxUri--}
```
public String getMailboxUri()
```


获取或设置邮箱 URI

值：邮箱的 Uri

**Returns:**
java.lang.String
### getNotesFolderEventFilter() {#getNotesFolderEventFilter--}
```
public int getNotesFolderEventFilter()
```


getNotesFolderEventFilter.

**Returns:**
int - 一个 int。
### getNotificationTimeout() {#getNotificationTimeout--}
```
public int getNotificationTimeout()
```


getNotificationTimeout.

**Returns:**
int - 一个 int。
### getNotificationsCheckInterval() {#getNotificationsCheckInterval--}
```
public int getNotificationsCheckInterval()
```


getNotificationsCheckInterval.

**Returns:**
int - 一个 int。
### getOutboxFolderEventFilter() {#getOutboxFolderEventFilter--}
```
public int getOutboxFolderEventFilter()
```


getOutboxFolderEventFilter.

**Returns:**
int - 一个 int。
### getProxy() {#getProxy--}
```
public System.Net.WebProxy getProxy()
```


获取或设置代理.

**Returns:**
com.aspose.ms.System.Net.WebProxy
### getRootFolderEventFilter() {#getRootFolderEventFilter--}
```
public int getRootFolderEventFilter()
```


getRootFolderEventFilter.

**Returns:**
int - 一个 int。
### getSentItemsFolderEventFilter() {#getSentItemsFolderEventFilter--}
```
public int getSentItemsFolderEventFilter()
```


getSentItemsFolderEventFilter.

**Returns:**
int - 一个 int。
### getTasksFolderEventFilter() {#getTasksFolderEventFilter--}
```
public int getTasksFolderEventFilter()
```


getTasksFolderEventFilter.

**Returns:**
int - 一个 int。
### getTimeout() {#getTimeout--}
```
public int getTimeout()
```


获取或设置在操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。

值：超时（毫秒）

**Returns:**
int
### getUseDateInLogFileName() {#getUseDateInLogFileName--}
```
public final boolean getUseDateInLogFileName()
```


获取或设置一个值，指示是否需要在日志文件名中使用日期。

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### listItemsWithChangeKey(boolean value) {#listItemsWithChangeKey-boolean-}
```
public static void listItemsWithChangeKey(boolean value)
```


设置指示列表项结果 URI 是否包含 ChangeKey 值的标志.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean | 如果在 URI 中包含 ChangeKey，则为 True。 |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### resetLogSettings() {#resetLogSettings--}
```
public final void resetLogSettings()
```


将日志设置重置为默认值.

### setCalendarFolderEventFilter(int value) {#setCalendarFolderEventFilter-int-}
```
public void setCalendarFolderEventFilter(int value)
```


setCalendarFolderEventFilter.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int | 一个 int。 |

### setCommonLogFileName(String value) {#setCommonLogFileName-java.lang.String-}
```
public static void setCommonLogFileName(String value)
```


为所有会话设置日志文件名.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String | 日志文件名。 |

### setContactsFolderEventFilter(int value) {#setContactsFolderEventFilter-int-}
```
public void setContactsFolderEventFilter(int value)
```


setContactsFolderEventFilter.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int | 一个 int。 |

### setCredentials(System.Net.ICredentials value) {#setCredentials-com.aspose.ms.System.Net.ICredentials-}
```
public void setCredentials(System.Net.ICredentials value)
```


获取或设置凭据

值: ICredentials

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.ICredentials |  |

### setDeletedItemsFolderEventFilter(int value) {#setDeletedItemsFolderEventFilter-int-}
```
public void setDeletedItemsFolderEventFilter(int value)
```


setDeletedItemsFolderEventFilter.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int | 一个 int。 |

### setDraftsFolderEventFilter(int value) {#setDraftsFolderEventFilter-int-}
```
public void setDraftsFolderEventFilter(int value)
```


setDraftsFolderEventFilter.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int | 一个 int。 |

### setInboxFolderEventFilter(int value) {#setInboxFolderEventFilter-int-}
```
public void setInboxFolderEventFilter(int value)
```


setInboxFolderEventFilter.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int | 一个 int。 |

### setJournalFolderEventFilter(int value) {#setJournalFolderEventFilter-int-}
```
public void setJournalFolderEventFilter(int value)
```


setJournalFolderEventFilter.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int | 一个 int。 |

### setLogFileName(String value) {#setLogFileName-java.lang.String-}
```
public final void setLogFileName(String value)
```


获取或设置日志文件名

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setMailboxUri(String value) {#setMailboxUri-java.lang.String-}
```
public void setMailboxUri(String value)
```


获取或设置邮箱 URI

值：邮箱的 Uri

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setNotesFolderEventFilter(int value) {#setNotesFolderEventFilter-int-}
```
public void setNotesFolderEventFilter(int value)
```


setNotesFolderEventFilter.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int | 一个 int。 |

### setNotificationTimeout(int value) {#setNotificationTimeout-int-}
```
public void setNotificationTimeout(int value)
```


setNotificationTimeout.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int | 一个 int。 |

### setNotificationsCheckInterval(int value) {#setNotificationsCheckInterval-int-}
```
public void setNotificationsCheckInterval(int value)
```


setNotificationsCheckInterval.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int | 一个 int。 |

### setOutboxFolderEventFilter(int value) {#setOutboxFolderEventFilter-int-}
```
public void setOutboxFolderEventFilter(int value)
```


setOutboxFolderEventFilter.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int | 一个 int。 |

### setProxy(System.Net.WebProxy value) {#setProxy-com.aspose.ms.System.Net.WebProxy-}
```
public void setProxy(System.Net.WebProxy value)
```


获取或设置代理.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.WebProxy |  |

### setRootFolderEventFilter(int value) {#setRootFolderEventFilter-int-}
```
public void setRootFolderEventFilter(int value)
```


setRootFolderEventFilter.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int | 一个 int。 |

### setSentItemsFolderEventFilter(int value) {#setSentItemsFolderEventFilter-int-}
```
public void setSentItemsFolderEventFilter(int value)
```


setSentItemsFolderEventFilter.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int | 一个 int。 |

### setTasksFolderEventFilter(int value) {#setTasksFolderEventFilter-int-}
```
public void setTasksFolderEventFilter(int value)
```


setTasksFolderEventFilter.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int | 一个 int。 |

### setTimeout(int value) {#setTimeout-int-}
```
public void setTimeout(int value)
```


获取或设置在操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。

值：超时（毫秒）

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setUseDateInLogFileName(boolean value) {#setUseDateInLogFileName-boolean-}
```
public final void setUseDateInLogFileName(boolean value)
```


获取或设置一个值，指示是否需要在日志文件名中使用日期。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### useOAUTHImpersonation(boolean value) {#useOAUTHImpersonation-boolean-}
```
public static void useOAUTHImpersonation(boolean value)
```


设置指示是否使用 OAUTH2 冒充的值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean | 如果应使用 OAUTH2 Impersonation，则为 True。 |

### useSAAJAPI(boolean value) {#useSAAJAPI-boolean-}
```
public static void useSAAJAPI(boolean value)
```


设置指示是否使用 SAAJ 的值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean | 如果应使用 SAAJ API，则为 True。 |

### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

