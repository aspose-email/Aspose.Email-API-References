---
title: "ExchangeClient"
second_title: "Aspose.Email for Java API 参考"
description: "ExchangeClient 类允许应用程序通过使用 WebDav Exchange Store 协议来管理 Microsoft Exchange Server 中的邮箱。"
type: docs
weight: 197
url: /zh/java/com.aspose.email/exchangeclient/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.ExchangeClientBase](../../com.aspose.email/exchangeclientbase)
```
public final class ExchangeClient extends ExchangeClientBase
```



ExchangeClient 类允许应用程序通过使用 WebDav Exchange Store 协议来管理 Microsoft Exchange Server 中的邮箱。


## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ExchangeClient(String mailboxUri, String username, String password)](#ExchangeClient-java.lang.String-java.lang.String-java.lang.String-) | 初始化类 [ExchangeClient](../../com.aspose.email/exchangeclient) 的新实例。 |
| [ExchangeClient(String mailboxUri, String username, String password, String domain)](#ExchangeClient-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | 初始化类 [ExchangeClient](../../com.aspose.email/exchangeclient) 的新实例。 |
| [ExchangeClient(String mailboxUri, System.Net.ICredentials credentials)](#ExchangeClient-java.lang.String-com.aspose.ms.System.Net.ICredentials-) | 初始化类 [ExchangeClient](../../com.aspose.email/exchangeclient) 的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [appendMessage(String folder, MailMessage message)](#appendMessage-java.lang.String-com.aspose.email.MailMessage-) | 将邮件消息上传到指定文件夹 |
| [appendMessage(String folder, MailMessage message, boolean markAsSent)](#appendMessage-java.lang.String-com.aspose.email.MailMessage-boolean-) | 将邮件消息上传到指定文件夹 |
| [backup(ExchangeFolderInfoCollection folders, OutputStream stream, int options)](#backup-com.aspose.email.ExchangeFolderInfoCollection-java.io.OutputStream-int-) | 备份指定文件夹的内容 |
| [backup(ExchangeFolderInfoCollection folders, String fileName, int options)](#backup-com.aspose.email.ExchangeFolderInfoCollection-java.lang.String-int-) | 备份指定文件夹的内容 |
| [backupInternal(ExchangeFolderInfoCollection folders, System.IO.Stream stream, int options)](#backupInternal-com.aspose.email.ExchangeFolderInfoCollection-com.aspose.ms.System.IO.Stream-int-) |  |
| [close()](#close--) |  |
| [createContact(Contact contact)](#createContact-com.aspose.email.Contact-) | 在 Exchange 存储中创建联系人项。 |
| [createFolder(String parentFolderUri, String name)](#createFolder-java.lang.String-java.lang.String-) | 在指定的父文件夹中创建具有指定名称的新文件夹。 |
| [deleteContact(Contact contact)](#deleteContact-com.aspose.email.Contact-) | 删除联系人。 |
| [deleteContact(MapiContact contact)](#deleteContact-com.aspose.email.MapiContact-) | 删除联系人。 |
| [deleteContact(String id)](#deleteContact-java.lang.String-) | 删除联系人。 |
| [deleteFolder(String folderUri)](#deleteFolder-java.lang.String-) | 删除文件夹。 |
| [deleteMessage(String messageUri)](#deleteMessage-java.lang.String-) | 删除邮件。 |
| [deleteMessage(String messageUri, boolean suppressReceipt)](#deleteMessage-java.lang.String-boolean-) | 删除邮件。 |
| [dispose()](#dispose--) | 执行应用程序定义的任务，以释放、释放或重置非托管资源。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [fetchAttachment(String attachmentUri)](#fetchAttachment-java.lang.String-) | 获取附件 |
| [fetchMapiMessage(String messageUri)](#fetchMapiMessage-java.lang.String-) | 获取具有指定 uri 的 mapi 消息。 |
| [fetchMessage(String messageUri)](#fetchMessage-java.lang.String-) | 获取具有指定 uri 的邮件。 |
| [folderExists(String parentFolderUri, String folderName)](#folderExists-java.lang.String-java.lang.String-) | 检查指定的文件夹是否存在。 |
| [folderExists(String parentFolderUri, String folderName, ExchangeFolderInfo[] folder)](#folderExists-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderInfo---) | 检查指定的文件夹是否存在。 |
| [getClass()](#getClass--) |  |
| [getClientCertificate()](#getClientCertificate--) | 获取或设置客户端证书。 |
| [getContacts(String folderUri)](#getContacts-java.lang.String-) | 列出位于服务器上指定文件夹中的联系人 |
| [getCredentials()](#getCredentials--) | 获取或设置凭据 |
| [getEncoding()](#getEncoding--) | 获取或设置编码。 |
| [getFolderInfo(String folderUri)](#getFolderInfo-java.lang.String-) | 获取文件夹信息。 |
| [getKeepAlive()](#getKeepAlive--) | 指示是否保持活动。 |
| [getLogFileName()](#getLogFileName--) | 获取或设置日志文件名 |
| [getMailboxInfo()](#getMailboxInfo--) | 获取邮箱信息。 |
| [getMailboxInfo(String mailbox)](#getMailboxInfo-java.lang.String-) | 获取邮箱信息 |
| [getMailboxSize()](#getMailboxSize--) | 获取邮箱的大小 |
| [getMailboxSize(String mailbox)](#getMailboxSize-java.lang.String-) | 获取邮箱的大小 |
| [getMailboxUri()](#getMailboxUri--) | 获取或设置邮箱 URI |
| [getMailboxes()](#getMailboxes--) | 列出全局地址列表中的邮箱。 |
| [getPreAuthenticate()](#getPreAuthenticate--) | 指示是否进行预认证。 |
| [getProxy()](#getProxy--) | 获取或设置代理. |
| [getSendChunked()](#getSendChunked--) | 获取或设置一个值，指示是否[send chunked]。 |
| [getTimeout()](#getTimeout--) | 获取或设置在操作超时前等待的毫秒数. |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | 获取或设置一个值，指示是否需要在日志文件名中使用日期。 |
| [getVersionInfo()](#getVersionInfo--) | 返回 Exchange 服务器版本信息 |
| [hashCode()](#hashCode--) |  |
| [listContacts(String folderUri)](#listContacts-java.lang.String-) | 列出位于服务器上指定文件夹中的联系人 |
| [listMailboxes()](#listMailboxes--) | 列出全局地址列表中的邮箱。 |
| [listMessages(String folder)](#listMessages-java.lang.String-) | 列出消息。 |
| [listMessages(String folder, boolean recursive)](#listMessages-java.lang.String-boolean-) | 列出指定文件夹中的邮件 |
| [listMessages(String folder, MailQuery query, boolean recursive)](#listMessages-java.lang.String-com.aspose.email.MailQuery-boolean-) | 列出消息。 |
| [listMessages(String folder, int maxNumberOfMessages)](#listMessages-java.lang.String-int-) | 列出消息。 |
| [listMessages(String folder, String query)](#listMessages-java.lang.String-java.lang.String-) | 列出消息。 |
| [listMessages(String folder, String messageClass, boolean recursive)](#listMessages-java.lang.String-java.lang.String-boolean-) | 列出消息。 |
| [listMessagesById(String folder, String messageId)](#listMessagesById-java.lang.String-java.lang.String-) | 按 ID 列出消息。 |
| [listMessagesByMaxNumberOfMessages(String folder, int maxNumberOfMessages)](#listMessagesByMaxNumberOfMessages-java.lang.String-int-) | 列出消息。 |
| [listMessagesByOption(String folder, int options)](#listMessagesByOption-java.lang.String-int-) | 列出指定文件夹中的邮件。 |
| [listMessagesByOption(String folder, int maxNumberOfMessages, int options)](#listMessagesByOption-java.lang.String-int-int-) | 列出指定文件夹中的邮件 |
| [listPublicFolders()](#listPublicFolders--) | 获取根公共文件夹中的公共文件夹集合 |
| [listSubFolders(ExchangeFolderInfo parentFolder)](#listSubFolders-com.aspose.email.ExchangeFolderInfo-) | 获取父级中的子公共文件夹集合 |
| [listSubFolders(String parentFolderUri)](#listSubFolders-java.lang.String-) | 获取父级中的子文件夹集合 |
| [moveItems(String destinationFolderUri, boolean overwrite, String[] itemsUriArray)](#moveItems-java.lang.String-boolean-java.lang.String...-) | 移动项目。 |
| [moveItems(String destinationFolderUri, String[] itemsUriArray)](#moveItems-java.lang.String-java.lang.String...-) | 移动项目。 |
| [moveMessage(ExchangeMessageInfo msgInfo, String destinationFolderUri)](#moveMessage-com.aspose.email.ExchangeMessageInfo-java.lang.String-) | 移动该消息。 |
| [moveMessage(ExchangeMessageInfo msgInfo, String destinationFolderUri, boolean overwrite)](#moveMessage-com.aspose.email.ExchangeMessageInfo-java.lang.String-boolean-) | 移动该消息。 |
| [moveMessage(String destinationFolderUri, boolean overwrite, String messageUri)](#moveMessage-java.lang.String-boolean-java.lang.String-) | 移动该消息。 |
| [moveMessage(String destinationFolderUri, String messageUri)](#moveMessage-java.lang.String-java.lang.String-) | 移动该消息。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [resetLogSettings()](#resetLogSettings--) | 将日志设置重置为默认值. |
| [resolveContacts(String unresolvedEntry)](#resolveContacts-java.lang.String-) | 解析模糊的邮箱显示名称。 |
| [restore(PersonalStorage pst, ExchangeFolderInfoCollection folders, int options)](#restore-com.aspose.email.PersonalStorage-com.aspose.email.ExchangeFolderInfoCollection-int-) | 从给定的个人存储中恢复指定的 Exchange 文件夹。 |
| [restore(PersonalStorage pst, int options)](#restore-com.aspose.email.PersonalStorage-int-) | 从给定的个人存储恢复 Exchange 文件夹。 |
| [restore(InputStream stream, ExchangeFolderInfoCollection folders, int options)](#restore-java.io.InputStream-com.aspose.email.ExchangeFolderInfoCollection-int-) | 从给定的个人存储中恢复指定的 Exchange 文件夹。 |
| [restore(InputStream stream, int options)](#restore-java.io.InputStream-int-) | 从给定的个人存储恢复 Exchange 文件夹。 |
| [restore(String fileName, ExchangeFolderInfoCollection folders, int options)](#restore-java.lang.String-com.aspose.email.ExchangeFolderInfoCollection-int-) | 从指定的个人存储文件恢复指定的 Exchange 文件夹。 |
| [restore(String fileName, int options)](#restore-java.lang.String-int-) | 从指定的个人存储文件恢复 Exchange 文件夹。 |
| [restoreInternal(System.IO.Stream stream, ExchangeFolderInfoCollection folders, int options)](#restoreInternal-com.aspose.ms.System.IO.Stream-com.aspose.email.ExchangeFolderInfoCollection-int-) |  |
| [restoreInternal(System.IO.Stream stream, int options)](#restoreInternal-com.aspose.ms.System.IO.Stream-int-) |  |
| [saveMessage(String messageUri, OutputStream stream)](#saveMessage-java.lang.String-java.io.OutputStream-) | 保存消息。 |
| [saveMessage(String messageUri, String path)](#saveMessage-java.lang.String-java.lang.String-) | 将由 URI 指定的邮件保存到本地文件系统。 |
| [saveMessageInternal(String messageUri, System.IO.Stream stream)](#saveMessageInternal-java.lang.String-com.aspose.ms.System.IO.Stream-) |  |
| [send(MailMessage message)](#send-com.aspose.email.MailMessage-) | 发送邮件。 |
| [setClientCertificate(System.Security.Cryptography.X509Certificates.X509Certificate value)](#setClientCertificate-com.aspose.ms.System.Security.Cryptography.X509Certificates.X509Certificate-) | 获取或设置客户端证书。 |
| [setCommonLogFileName(String value)](#setCommonLogFileName-java.lang.String-) | 为所有会话设置日志文件名. |
| [setCredentials(System.Net.ICredentials value)](#setCredentials-com.aspose.ms.System.Net.ICredentials-) | 获取或设置凭据 |
| [setEncoding(Charset value)](#setEncoding-java.nio.charset.Charset-) | 获取或设置编码。 |
| [setKeepAlive(boolean value)](#setKeepAlive-boolean-) | 指示是否保持活动。 |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | 获取或设置日志文件名 |
| [setMailboxUri(String value)](#setMailboxUri-java.lang.String-) | 获取或设置邮箱 URI |
| [setPreAuthenticate(boolean value)](#setPreAuthenticate-boolean-) | 指示是否进行预认证。 |
| [setProxy(System.Net.WebProxy value)](#setProxy-com.aspose.ms.System.Net.WebProxy-) | 获取或设置代理. |
| [setReadFlag(String messageUri)](#setReadFlag-java.lang.String-) | 将指定的消息标记为已读。 |
| [setReadFlag(String messageUri, boolean suppressReceipt)](#setReadFlag-java.lang.String-boolean-) | 将指定的消息标记为已读。 |
| [setSendChunked(boolean value)](#setSendChunked-boolean-) | 获取或设置一个值，指示是否[send chunked]。 |
| [setTimeout(int value)](#setTimeout-int-) | 获取或设置在操作超时前等待的毫秒数. |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | 获取或设置一个值，指示是否需要在日志文件名中使用日期。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ExchangeClient(String mailboxUri, String username, String password) {#ExchangeClient-java.lang.String-java.lang.String-java.lang.String-}
```
public ExchangeClient(String mailboxUri, String username, String password)
```


初始化类 [ExchangeClient](../../com.aspose.email/exchangeclient) 的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | java.lang.String | 邮箱的 URL |
| username | java.lang.String | 邮箱的用户名 |
| 密码 | java.lang.String | 邮箱的密码 |

### ExchangeClient(String mailboxUri, String username, String password, String domain) {#ExchangeClient-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public ExchangeClient(String mailboxUri, String username, String password, String domain)
```


初始化类 [ExchangeClient](../../com.aspose.email/exchangeclient) 的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | java.lang.String | 邮箱的 URL |
| username | java.lang.String | 邮箱的用户名 |
| 密码 | java.lang.String | 邮箱的密码 |
| 域 | java.lang.String | 用户的域 |

### ExchangeClient(String mailboxUri, System.Net.ICredentials credentials) {#ExchangeClient-java.lang.String-com.aspose.ms.System.Net.ICredentials-}
```
public ExchangeClient(String mailboxUri, System.Net.ICredentials credentials)
```


初始化类 [ExchangeClient](../../com.aspose.email/exchangeclient) 的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailboxUri | java.lang.String | 邮箱的 URL |
| credentials | com.aspose.ms.System.Net.ICredentials | 用于登录的凭据 |

### appendMessage(String folder, MailMessage message) {#appendMessage-java.lang.String-com.aspose.email.MailMessage-}
```
public final String appendMessage(String folder, MailMessage message)
```


将邮件消息上传到指定文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 消息上传到的文件夹 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 要上传的消息 |

**Returns:**
java.lang.String - 已创建消息的 URI
### appendMessage(String folder, MailMessage message, boolean markAsSent) {#appendMessage-java.lang.String-com.aspose.email.MailMessage-boolean-}
```
public final String appendMessage(String folder, MailMessage message, boolean markAsSent)
```


将邮件消息上传到指定文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于上传消息的文件夹 URI |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 要上传的消息 |
| markAsSent | boolean | 指示该消息应作为已发送邮件还是草稿追加的值。 |

**Returns:**
java.lang.String - 已创建消息的 URI
### backup(ExchangeFolderInfoCollection folders, OutputStream stream, int options) {#backup-com.aspose.email.ExchangeFolderInfoCollection-java.io.OutputStream-int-}
```
public final void backup(ExchangeFolderInfoCollection folders, OutputStream stream, int options)
```


备份指定文件夹的内容

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | 要备份的文件夹 |
| stream | java.io.OutputStream | 要写入的流 |
| 选项 | int | 备份选项 |

### backup(ExchangeFolderInfoCollection folders, String fileName, int options) {#backup-com.aspose.email.ExchangeFolderInfoCollection-java.lang.String-int-}
```
public final void backup(ExchangeFolderInfoCollection folders, String fileName, int options)
```


备份指定文件夹的内容

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | 要备份的文件夹 |
| fileName | java.lang.String | 个人存储文件的路径 |
| 选项 | int | 备份选项 |

### backupInternal(ExchangeFolderInfoCollection folders, System.IO.Stream stream, int options) {#backupInternal-com.aspose.email.ExchangeFolderInfoCollection-com.aspose.ms.System.IO.Stream-int-}
```
public void backupInternal(ExchangeFolderInfoCollection folders, System.IO.Stream stream, int options)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) |  |
| stream | com.aspose.ms.System.IO.Stream |  |
| 选项 | int |  |

### close() {#close--}
```
public void close()
```




### createContact(Contact contact) {#createContact-com.aspose.email.Contact-}
```
public final String createContact(Contact contact)
```


在 Exchange 存储中创建联系人项。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | 联系人项目 |

**Returns:**
java.lang.String - 联系 Uri
### createFolder(String parentFolderUri, String name) {#createFolder-java.lang.String-java.lang.String-}
```
public ExchangeFolderInfo createFolder(String parentFolderUri, String name)
```


在指定的父文件夹中创建具有指定名称的新文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | java.lang.String | 父文件夹的 uri。 |
| name | java.lang.String | 要创建的文件夹名称。 |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo)
### deleteContact(Contact contact) {#deleteContact-com.aspose.email.Contact-}
```
public final void deleteContact(Contact contact)
```


删除联系人。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | 联系人 |

### deleteContact(MapiContact contact) {#deleteContact-com.aspose.email.MapiContact-}
```
public final void deleteContact(MapiContact contact)
```


删除联系人。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contact | [MapiContact](../../com.aspose.email/mapicontact) | 联系人 |

### deleteContact(String id) {#deleteContact-java.lang.String-}
```
public final void deleteContact(String id)
```


删除联系人。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 联系人的标识符。 |

### deleteFolder(String folderUri) {#deleteFolder-java.lang.String-}
```
public final void deleteFolder(String folderUri)
```


删除文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹 Uri |

### deleteMessage(String messageUri) {#deleteMessage-java.lang.String-}
```
public final void deleteMessage(String messageUri)
```


删除邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | java.lang.String | 消息 URI。 |

### deleteMessage(String messageUri, boolean suppressReceipt) {#deleteMessage-java.lang.String-boolean-}
```
public final void deleteMessage(String messageUri, boolean suppressReceipt)
```


删除邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | java.lang.String | 消息 URI。 |
| suppressReceipt | boolean | 指示是否应抑制发送未读回执的值。 |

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
### fetchAttachment(String attachmentUri) {#fetchAttachment-java.lang.String-}
```
public final Attachment fetchAttachment(String attachmentUri)
```


获取附件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| attachmentUri | java.lang.String | 附件 URI。 (可以使用 ListMessages(folder, ExchangeListMessagesOptions.FetchAttachmentInformation) 方法检索附件 URI) |

**Returns:**
[Attachment](../../com.aspose.email/attachment) - [Attachment](../../com.aspose.email/attachment) that represents fetched attachment
### fetchMapiMessage(String messageUri) {#fetchMapiMessage-java.lang.String-}
```
public final MapiMessage fetchMapiMessage(String messageUri)
```


获取具有指定 uri 的 mapi 消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | java.lang.String | 消息 URI。 |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - A [MapiMessage](../../com.aspose.email/mapimessage) object contains the message.
### fetchMessage(String messageUri) {#fetchMessage-java.lang.String-}
```
public final MailMessage fetchMessage(String messageUri)
```


获取具有指定 uri 的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | java.lang.String | 消息 URI。 |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - A MailMessage object contains the message.
### folderExists(String parentFolderUri, String folderName) {#folderExists-java.lang.String-java.lang.String-}
```
public final boolean folderExists(String parentFolderUri, String folderName)
```


检查指定的文件夹是否存在。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | java.lang.String | 父文件夹的 uri。 |
| folderName | java.lang.String | 文件夹名称。 |

**Returns:**
boolean -  true  如果指定的文件夹在指定的父文件夹中存在；否则为  false 。
### folderExists(String parentFolderUri, String folderName, ExchangeFolderInfo[] folder) {#folderExists-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderInfo---}
```
public final boolean folderExists(String parentFolderUri, String folderName, ExchangeFolderInfo[] folder)
```


检查指定的文件夹是否存在。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | java.lang.String | 父文件夹的 uri。 |
| folderName | java.lang.String | 文件夹名称。 |
| folder | [ExchangeFolderInfo\[\]](../../com.aspose.email/exchangefolderinfo) | 一个 [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) 表示找到的文件夹信息，如果文件夹存在。 |

**Returns:**
boolean -  true  如果指定的文件夹在指定的父文件夹中存在；否则为  false 。
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getClientCertificate() {#getClientCertificate--}
```
public final System.Security.Cryptography.X509Certificates.X509Certificate getClientCertificate()
```


获取或设置客户端证书。

**Returns:**
com.aspose.ms.System.Security.Cryptography.X509Certificates.X509Certificate
### getContacts(String folderUri) {#getContacts-java.lang.String-}
```
public final Contact[] getContacts(String folderUri)
```


列出位于服务器上指定文件夹中的联系人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹的 URI |

**Returns:**
com.aspose.email.Contact[] - 已读取的 [Contact](../../com.aspose.email/contact) 表示联系信息的数组
### getCredentials() {#getCredentials--}
```
public System.Net.ICredentials getCredentials()
```


获取或设置凭据

值: ICredentials

**Returns:**
com.aspose.ms.System.Net.ICredentials
### getEncoding() {#getEncoding--}
```
public final Charset getEncoding()
```


获取或设置编码。

**Returns:**
java.nio.charset.Charset
### getFolderInfo(String folderUri) {#getFolderInfo-java.lang.String-}
```
public final ExchangeFolderInfo getFolderInfo(String folderUri)
```


获取文件夹信息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹 URI。 |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - A [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) that represents the folder information.
### getKeepAlive() {#getKeepAlive--}
```
public final boolean getKeepAlive()
```


指示是否保持活动。

**Returns:**
boolean
### getLogFileName() {#getLogFileName--}
```
public final String getLogFileName()
```


获取或设置日志文件名

**Returns:**
java.lang.String
### getMailboxInfo() {#getMailboxInfo--}
```
public final ExchangeMailboxInfo getMailboxInfo()
```


获取邮箱信息。

**Returns:**
[ExchangeMailboxInfo](../../com.aspose.email/exchangemailboxinfo)
### getMailboxInfo(String mailbox) {#getMailboxInfo-java.lang.String-}
```
public final ExchangeMailboxInfo getMailboxInfo(String mailbox)
```


获取邮箱信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 邮箱 | java.lang.String | 用于读取的邮箱。注意：如果邮箱被设置为 null 或 empty，将使用默认邮箱。 |

**Returns:**
[ExchangeMailboxInfo](../../com.aspose.email/exchangemailboxinfo) - [ExchangeMailboxInfo](../../com.aspose.email/exchangemailboxinfo) that represents mailbox information
### getMailboxSize() {#getMailboxSize--}
```
public final long getMailboxSize()
```


获取邮箱的大小

**Returns:**
long - 邮箱的大小
### getMailboxSize(String mailbox) {#getMailboxSize-java.lang.String-}
```
public final long getMailboxSize(String mailbox)
```


获取邮箱的大小

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 邮箱 | java.lang.String | 邮箱。注意：如果它被设置为 null 或 empty，将使用默认邮箱。 |

**Returns:**
long - 邮箱的大小
### getMailboxUri() {#getMailboxUri--}
```
public String getMailboxUri()
```


获取或设置邮箱 URI

值：邮箱的 Uri

**Returns:**
java.lang.String
### getMailboxes() {#getMailboxes--}
```
public final Contact[] getMailboxes()
```


列出全局地址列表中的邮箱。

**Returns:**
com.aspose.email.Contact[] - 一个包含 [Contact](../../com.aspose.email/contact) 对象的数组。
### getPreAuthenticate() {#getPreAuthenticate--}
```
public final boolean getPreAuthenticate()
```


指示是否进行预认证。

**Returns:**
boolean
### getProxy() {#getProxy--}
```
public System.Net.WebProxy getProxy()
```


获取或设置代理.

**Returns:**
com.aspose.ms.System.Net.WebProxy
### getSendChunked() {#getSendChunked--}
```
public final boolean getSendChunked()
```


获取或设置一个值，指示是否[send chunked]。

值： true 如果 [send chunked]；否则 false。

**Returns:**
boolean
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
### getVersionInfo() {#getVersionInfo--}
```
public final String getVersionInfo()
```


返回 Exchange 服务器版本信息

**Returns:**
java.lang.String - 返回 Exchange 服务器版本信息
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### listContacts(String folderUri) {#listContacts-java.lang.String-}
```
public final MapiContact[] listContacts(String folderUri)
```


列出位于服务器上指定文件夹中的联系人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹的 URI |

**Returns:**
com.aspose.email.MapiContact[] - 一个读取的 [MapiContact](../../com.aspose.email/mapicontact) 数组，表示联系信息
### listMailboxes() {#listMailboxes--}
```
public final MapiContactCollection listMailboxes()
```


列出全局地址列表中的邮箱。

**Returns:**
[MapiContactCollection](../../com.aspose.email/mapicontactcollection) - A [MapiContactCollection](../../com.aspose.email/mapicontactcollection) that represents contact information.
### listMessages(String folder) {#listMessages-java.lang.String-}
```
public final ExchangeMessageInfoCollection listMessages(String folder)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 文件夹。 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection)
### listMessages(String folder, boolean recursive) {#listMessages-java.lang.String-boolean-}
```
public final ExchangeMessageInfoCollection listMessages(String folder, boolean recursive)
```


列出指定文件夹中的邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 文件夹 Uri |
| recursive | boolean | 指示是否进行递归列出。 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A collection of message info
### listMessages(String folder, MailQuery query, boolean recursive) {#listMessages-java.lang.String-com.aspose.email.MailQuery-boolean-}
```
public final ExchangeMessageInfoCollection listMessages(String folder, MailQuery query, boolean recursive)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 包含消息的文件夹的 URI。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | 表示搜索条件的 [MailQuery](../../com.aspose.email/mailquery)。 |
| recursive | boolean | 指示是否进行递归列出。 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - The message info collection.
### listMessages(String folder, int maxNumberOfMessages) {#listMessages-java.lang.String-int-}
```
public final ExchangeMessageInfoCollection listMessages(String folder, int maxNumberOfMessages)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 文件夹。 |
| maxNumberOfMessages | int | 最大消息数 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection)
### listMessages(String folder, String query) {#listMessages-java.lang.String-java.lang.String-}
```
public final ExchangeMessageInfoCollection listMessages(String folder, String query)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 文件夹。 |
| 查询 | java.lang.String | 查询。 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - 
### listMessages(String folder, String messageClass, boolean recursive) {#listMessages-java.lang.String-java.lang.String-boolean-}
```
public final ExchangeMessageInfoCollection listMessages(String folder, String messageClass, boolean recursive)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 文件夹。 |
| messageClass | java.lang.String | 邮件类。 |
| recursive | boolean | 如果设置为 true [recursive]。 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - 
### listMessagesById(String folder, String messageId) {#listMessagesById-java.lang.String-java.lang.String-}
```
public final ExchangeMessageInfoCollection listMessagesById(String folder, String messageId)
```


按 ID 列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 文件夹。 |
| messageId | java.lang.String | 消息 ID。 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - 
### listMessagesByMaxNumberOfMessages(String folder, int maxNumberOfMessages) {#listMessagesByMaxNumberOfMessages-java.lang.String-int-}
```
public final ExchangeMessageInfoCollection listMessagesByMaxNumberOfMessages(String folder, int maxNumberOfMessages)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 文件夹。 |
| maxNumberOfMessages | int | 最大消息数 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A  ExchangeMessageInfoCollection 
### listMessagesByOption(String folder, int options) {#listMessagesByOption-java.lang.String-int-}
```
public final ExchangeMessageInfoCollection listMessagesByOption(String folder, int options)
```


列出指定文件夹中的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 文件夹 URL |
| 选项 | int | 指定列表的设置 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) collection.
### listMessagesByOption(String folder, int maxNumberOfMessages, int options) {#listMessagesByOption-java.lang.String-int-int-}
```
public ExchangeMessageInfoCollection listMessagesByOption(String folder, int maxNumberOfMessages, int options)
```


列出指定文件夹中的邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 文件夹 Uri |
| maxNumberOfMessages | int | 最大消息数 |
| 选项 | int | 指定列表的设置 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A collection of message info
### listPublicFolders() {#listPublicFolders--}
```
public final ExchangeFolderInfoCollection listPublicFolders()
```


获取根公共文件夹中的公共文件夹集合

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) - [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) that contains subfolders from the root public folder
### listSubFolders(ExchangeFolderInfo parentFolder) {#listSubFolders-com.aspose.email.ExchangeFolderInfo-}
```
public final ExchangeFolderInfoCollection listSubFolders(ExchangeFolderInfo parentFolder)
```


获取父级中的子公共文件夹集合

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolder | [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) | 父级 [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) |

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) - [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) that contains subfolders from the parent folder
### listSubFolders(String parentFolderUri) {#listSubFolders-java.lang.String-}
```
public final ExchangeFolderInfoCollection listSubFolders(String parentFolderUri)
```


获取父级中的子文件夹集合

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | java.lang.String | 父文件夹的 URI |

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) - [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) that contains subfolders from the parent folder
### moveItems(String destinationFolderUri, boolean overwrite, String[] itemsUriArray) {#moveItems-java.lang.String-boolean-java.lang.String...-}
```
public final void moveItems(String destinationFolderUri, boolean overwrite, String[] itemsUriArray)
```


移动项目。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| destinationFolderUri | java.lang.String | 项目的新目标位置。 |
| 覆盖 | boolean | 指定服务器在处理 MOVE 操作时是否应覆盖已有的消息。 |
| itemsUriArray | java.lang.String[] | 项目 URI 数组 |

### moveItems(String destinationFolderUri, String[] itemsUriArray) {#moveItems-java.lang.String-java.lang.String...-}
```
public final void moveItems(String destinationFolderUri, String[] itemsUriArray)
```


移动项目。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| destinationFolderUri | java.lang.String | 项目的新目标位置。 |
| itemsUriArray | java.lang.String[] | 项目 URI 数组 |

### moveMessage(ExchangeMessageInfo msgInfo, String destinationFolderUri) {#moveMessage-com.aspose.email.ExchangeMessageInfo-java.lang.String-}
```
public final void moveMessage(ExchangeMessageInfo msgInfo, String destinationFolderUri)
```


移动该消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msgInfo | [ExchangeMessageInfo](../../com.aspose.email/exchangemessageinfo) | 表示从 Exchange 存储获取的电子邮件信息。 |
| destinationFolderUri | java.lang.String | 目标文件夹的 URI。 |

### moveMessage(ExchangeMessageInfo msgInfo, String destinationFolderUri, boolean overwrite) {#moveMessage-com.aspose.email.ExchangeMessageInfo-java.lang.String-boolean-}
```
public final void moveMessage(ExchangeMessageInfo msgInfo, String destinationFolderUri, boolean overwrite)
```


移动该消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msgInfo | [ExchangeMessageInfo](../../com.aspose.email/exchangemessageinfo) | 表示从 Exchange 存储获取的电子邮件信息。 |
| destinationFolderUri | java.lang.String | 目标文件夹的 URI。 |
| 覆盖 | boolean | 指定服务器在处理 MOVE 操作时是否应覆盖已有的消息。 |

### moveMessage(String destinationFolderUri, boolean overwrite, String messageUri) {#moveMessage-java.lang.String-boolean-java.lang.String-}
```
public final void moveMessage(String destinationFolderUri, boolean overwrite, String messageUri)
```


移动该消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| destinationFolderUri | java.lang.String | 目标文件夹的 URI。 |
| 覆盖 | boolean | 指定服务器在处理 MOVE 操作时是否应覆盖已有的消息。 |
| messageUri | java.lang.String | 表示电子邮件的 URI。 |

### moveMessage(String destinationFolderUri, String messageUri) {#moveMessage-java.lang.String-java.lang.String-}
```
public final void moveMessage(String destinationFolderUri, String messageUri)
```


移动该消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| destinationFolderUri | java.lang.String | 目标文件夹的 URI。 |
| messageUri | java.lang.String | 表示电子邮件的 URI。 |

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

### resolveContacts(String unresolvedEntry) {#resolveContacts-java.lang.String-}
```
public final Contact[] resolveContacts(String unresolvedEntry)
```


解析模糊的邮箱显示名称。注意：返回的联系人最大数量为 100。这是所使用的 Exchange 命令的限制。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| unresolvedEntry | java.lang.String | 要解析的联系人名称。 |

**Returns:**
com.aspose.email.Contact[] - 一个包含 [Contact](../../com.aspose.email/contact) 对象的数组。
### restore(PersonalStorage pst, ExchangeFolderInfoCollection folders, int options) {#restore-com.aspose.email.PersonalStorage-com.aspose.email.ExchangeFolderInfoCollection-int-}
```
public final void restore(PersonalStorage pst, ExchangeFolderInfoCollection folders, int options)
```


从给定的个人存储中恢复指定的 Exchange 文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pst | [PersonalStorage](../../com.aspose.email/personalstorage) | 包含已备份 Exchange 文件夹的个人存储。 |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | 要恢复的文件夹。 |
| 选项 | int | 恢复选项。 |

### restore(PersonalStorage pst, int options) {#restore-com.aspose.email.PersonalStorage-int-}
```
public final void restore(PersonalStorage pst, int options)
```


从给定的个人存储恢复 Exchange 文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pst | [PersonalStorage](../../com.aspose.email/personalstorage) | 包含已备份 IMAP 文件夹的个人存储。 |
| 选项 | int | 恢复选项。 |

### restore(InputStream stream, ExchangeFolderInfoCollection folders, int options) {#restore-java.io.InputStream-com.aspose.email.ExchangeFolderInfoCollection-int-}
```
public final void restore(InputStream stream, ExchangeFolderInfoCollection folders, int options)
```


从给定的个人存储中恢复指定的 Exchange 文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.InputStream | 包含个人存储的流。 |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | 要恢复的文件夹。 |
| 选项 | int | 恢复选项。 |

### restore(InputStream stream, int options) {#restore-java.io.InputStream-int-}
```
public final void restore(InputStream stream, int options)
```


从给定的个人存储恢复 Exchange 文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.InputStream | 包含个人存储的流。 |
| 选项 | int | 恢复选项。 |

### restore(String fileName, ExchangeFolderInfoCollection folders, int options) {#restore-java.lang.String-com.aspose.email.ExchangeFolderInfoCollection-int-}
```
public final void restore(String fileName, ExchangeFolderInfoCollection folders, int options)
```


从指定的个人存储文件恢复指定的 Exchange 文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | java.lang.String | 个人存储文件的路径。 |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | 要恢复的文件夹。 |
| 选项 | int | 恢复选项。 |

### restore(String fileName, int options) {#restore-java.lang.String-int-}
```
public final void restore(String fileName, int options)
```


从指定的个人存储文件恢复 Exchange 文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | java.lang.String | 个人存储文件的路径。 |
| 选项 | int | 恢复选项。 |

### restoreInternal(System.IO.Stream stream, ExchangeFolderInfoCollection folders, int options) {#restoreInternal-com.aspose.ms.System.IO.Stream-com.aspose.email.ExchangeFolderInfoCollection-int-}
```
public void restoreInternal(System.IO.Stream stream, ExchangeFolderInfoCollection folders, int options)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream |  |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) |  |
| 选项 | int |  |

### restoreInternal(System.IO.Stream stream, int options) {#restoreInternal-com.aspose.ms.System.IO.Stream-int-}
```
public void restoreInternal(System.IO.Stream stream, int options)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream |  |
| 选项 | int |  |

### saveMessage(String messageUri, OutputStream stream) {#saveMessage-java.lang.String-java.io.OutputStream-}
```
public final void saveMessage(String messageUri, OutputStream stream)
```


保存消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | java.lang.String | 消息 URI。 |
| stream | java.io.OutputStream | 该流。 |

### saveMessage(String messageUri, String path) {#saveMessage-java.lang.String-java.lang.String-}
```
public final void saveMessage(String messageUri, String path)
```


将由 URI 指定的邮件保存到本地文件系统。邮件文件符合 RFC 822 格式（EML）。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | java.lang.String | 邮件的 URI |
|  | 路径 | java.lang.String | 保存消息的目标路径 |

--------------------

如果您想解析邮件文件，请使用 [MailMessage](../../com.aspose.email/mailmessage)。 |

### saveMessageInternal(String messageUri, System.IO.Stream stream) {#saveMessageInternal-java.lang.String-com.aspose.ms.System.IO.Stream-}
```
public void saveMessageInternal(String messageUri, System.IO.Stream stream)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | java.lang.String |  |
| stream | com.aspose.ms.System.IO.Stream |  |

### send(MailMessage message) {#send-com.aspose.email.MailMessage-}
```
public final void send(MailMessage message)
```


发送邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 待发送的邮件。 |

### setClientCertificate(System.Security.Cryptography.X509Certificates.X509Certificate value) {#setClientCertificate-com.aspose.ms.System.Security.Cryptography.X509Certificates.X509Certificate-}
```
public final void setClientCertificate(System.Security.Cryptography.X509Certificates.X509Certificate value)
```


获取或设置客户端证书。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Security.Cryptography.X509Certificates.X509Certificate |  |

### setCommonLogFileName(String value) {#setCommonLogFileName-java.lang.String-}
```
public static void setCommonLogFileName(String value)
```


为所有会话设置日志文件名.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String | 日志文件名。 |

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

### setEncoding(Charset value) {#setEncoding-java.nio.charset.Charset-}
```
public final void setEncoding(Charset value)
```


获取或设置编码。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.nio.charset.Charset |  |

### setKeepAlive(boolean value) {#setKeepAlive-boolean-}
```
public final void setKeepAlive(boolean value)
```


指示是否保持活动。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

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

### setPreAuthenticate(boolean value) {#setPreAuthenticate-boolean-}
```
public final void setPreAuthenticate(boolean value)
```


指示是否进行预认证。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setProxy(System.Net.WebProxy value) {#setProxy-com.aspose.ms.System.Net.WebProxy-}
```
public void setProxy(System.Net.WebProxy value)
```


获取或设置代理.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.WebProxy |  |

### setReadFlag(String messageUri) {#setReadFlag-java.lang.String-}
```
public final void setReadFlag(String messageUri)
```


将指定的消息标记为已读。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | java.lang.String | 消息 URI。 |

### setReadFlag(String messageUri, boolean suppressReceipt) {#setReadFlag-java.lang.String-boolean-}
```
public final void setReadFlag(String messageUri, boolean suppressReceipt)
```


将指定的消息标记为已读。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | java.lang.String | 消息 URI。 |
| suppressReceipt | boolean | 一个指示是否应抑制发送已读回执的值。 |

### setSendChunked(boolean value) {#setSendChunked-boolean-}
```
public final void setSendChunked(boolean value)
```


获取或设置一个值，指示是否[send chunked]。

值： true 如果 [send chunked]；否则 false。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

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

