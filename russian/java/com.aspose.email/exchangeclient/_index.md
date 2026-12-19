---
title: "ExchangeClient"
second_title: "Aspose.Email for Java API Reference"
description: "Класс ExchangeClient позволяет приложениям управлять почтовым ящиком в Microsoft Exchange Server, используя протокол WebDav Exchange Store."
type: docs
weight: 197
url: /ru/java/com.aspose.email/exchangeclient/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.ExchangeClientBase](../../com.aspose.email/exchangeclientbase)
```
public final class ExchangeClient extends ExchangeClientBase
```



Класс ExchangeClient позволяет приложениям управлять почтовым ящиком в Microsoft Exchange Server, используя протокол WebDav Exchange Store.


## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ExchangeClient(String mailboxUri, String username, String password)](#ExchangeClient-java.lang.String-java.lang.String-java.lang.String-) | Инициализировать новый экземпляр класса [ExchangeClient](../../com.aspose.email/exchangeclient) |
| [ExchangeClient(String mailboxUri, String username, String password, String domain)](#ExchangeClient-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | Инициализировать новый экземпляр класса [ExchangeClient](../../com.aspose.email/exchangeclient) |
| [ExchangeClient(String mailboxUri, System.Net.ICredentials credentials)](#ExchangeClient-java.lang.String-com.aspose.ms.System.Net.ICredentials-) | Инициализировать новый экземпляр класса [ExchangeClient](../../com.aspose.email/exchangeclient) |
## Методы

| Метод | Описание |
| --- | --- |
| [appendMessage(String folder, MailMessage message)](#appendMessage-java.lang.String-com.aspose.email.MailMessage-) | Загружает почтовое сообщение в указанный каталог |
| [appendMessage(String folder, MailMessage message, boolean markAsSent)](#appendMessage-java.lang.String-com.aspose.email.MailMessage-boolean-) | Загружает почтовое сообщение в указанный каталог |
| [backup(ExchangeFolderInfoCollection folders, OutputStream stream, int options)](#backup-com.aspose.email.ExchangeFolderInfoCollection-java.io.OutputStream-int-) | Создаёт резервные копии содержимого указанных папок |
| [backup(ExchangeFolderInfoCollection folders, String fileName, int options)](#backup-com.aspose.email.ExchangeFolderInfoCollection-java.lang.String-int-) | Создаёт резервные копии содержимого указанных папок |
| [backupInternal(ExchangeFolderInfoCollection folders, System.IO.Stream stream, int options)](#backupInternal-com.aspose.email.ExchangeFolderInfoCollection-com.aspose.ms.System.IO.Stream-int-) |  |
| [close()](#close--) |  |
| [createContact(Contact contact)](#createContact-com.aspose.email.Contact-) | Создаёт элемент контакта в хранилище Exchange. |
| [createFolder(String parentFolderUri, String name)](#createFolder-java.lang.String-java.lang.String-) | Создаёт новую папку с указанным именем в указанной родительской папке. |
| [deleteContact(Contact contact)](#deleteContact-com.aspose.email.Contact-) | Удаляет контакт. |
| [deleteContact(MapiContact contact)](#deleteContact-com.aspose.email.MapiContact-) | Удаляет контакт. |
| [deleteContact(String id)](#deleteContact-java.lang.String-) | Удаляет контакт. |
| [deleteFolder(String folderUri)](#deleteFolder-java.lang.String-) | Удаляет папку. |
| [deleteMessage(String messageUri)](#deleteMessage-java.lang.String-) | Удаляет почтовое сообщение. |
| [deleteMessage(String messageUri, boolean suppressReceipt)](#deleteMessage-java.lang.String-boolean-) | Удаляет почтовое сообщение. |
| [dispose()](#dispose--) | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [fetchAttachment(String attachmentUri)](#fetchAttachment-java.lang.String-) | Получает вложение |
| [fetchMapiMessage(String messageUri)](#fetchMapiMessage-java.lang.String-) | Получает mapi‑сообщение с указанным URI. |
| [fetchMessage(String messageUri)](#fetchMessage-java.lang.String-) | Получает почтовое сообщение с указанным URI. |
| [folderExists(String parentFolderUri, String folderName)](#folderExists-java.lang.String-java.lang.String-) | Проверяет, существует ли указанная папка. |
| [folderExists(String parentFolderUri, String folderName, ExchangeFolderInfo[] folder)](#folderExists-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderInfo---) | Проверяет, существует ли указанная папка. |
| [getClass()](#getClass--) |  |
| [getClientCertificate()](#getClientCertificate--) | Получает или задает клиентский сертификат. |
| [getContacts(String folderUri)](#getContacts-java.lang.String-) | Выводит список контактов, находящихся в указанной папке на сервере |
| [getCredentials()](#getCredentials--) | Получает или задает учетные данные |
| [getEncoding()](#getEncoding--) | Получает или задает кодировку. |
| [getFolderInfo(String folderUri)](#getFolderInfo-java.lang.String-) | Получает информацию о папке. |
| [getKeepAlive()](#getKeepAlive--) | Указывает, следует ли поддерживать соединение. |
| [getLogFileName()](#getLogFileName--) | Получает или задает имя файла журнала. |
| [getMailboxInfo()](#getMailboxInfo--) | Получает информацию о почтовом ящике. |
| [getMailboxInfo(String mailbox)](#getMailboxInfo-java.lang.String-) | Получает информацию о почтовом ящике |
| [getMailboxSize()](#getMailboxSize--) | Получить размер почтового ящика |
| [getMailboxSize(String mailbox)](#getMailboxSize-java.lang.String-) | Получить размер почтового ящика |
| [getMailboxUri()](#getMailboxUri--) | Получает или задает URI почтового ящика |
| [getMailboxes()](#getMailboxes--) | Перечисляет почтовые ящики в глобальном адресном списке. |
| [getPreAuthenticate()](#getPreAuthenticate--) | Указывает, следует ли выполнять предварительную аутентификацию. |
| [getProxy()](#getProxy--) | Получает или задает прокси. |
| [getSendChunked()](#getSendChunked--) | Получает или задает значение, указывающее, следует ли [send chunked]. |
| [getTimeout()](#getTimeout--) | Получает или задает количество миллисекунд ожидания до истечения времени операции. |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [getVersionInfo()](#getVersionInfo--) | Возвращает информацию о версии сервера Exchange |
| [hashCode()](#hashCode--) |  |
| [listContacts(String folderUri)](#listContacts-java.lang.String-) | Выводит список контактов, находящихся в указанной папке на сервере |
| [listMailboxes()](#listMailboxes--) | Перечисляет почтовые ящики в глобальном адресном списке. |
| [listMessages(String folder)](#listMessages-java.lang.String-) | Перечисляет сообщения. |
| [listMessages(String folder, boolean recursive)](#listMessages-java.lang.String-boolean-) | Вывести сообщения в указанной папке |
| [listMessages(String folder, MailQuery query, boolean recursive)](#listMessages-java.lang.String-com.aspose.email.MailQuery-boolean-) | Перечисляет сообщения. |
| [listMessages(String folder, int maxNumberOfMessages)](#listMessages-java.lang.String-int-) | Перечисляет сообщения. |
| [listMessages(String folder, String query)](#listMessages-java.lang.String-java.lang.String-) | Перечисляет сообщения. |
| [listMessages(String folder, String messageClass, boolean recursive)](#listMessages-java.lang.String-java.lang.String-boolean-) | Перечисляет сообщения. |
| [listMessagesById(String folder, String messageId)](#listMessagesById-java.lang.String-java.lang.String-) | Перечисляет сообщения по идентификатору. |
| [listMessagesByMaxNumberOfMessages(String folder, int maxNumberOfMessages)](#listMessagesByMaxNumberOfMessages-java.lang.String-int-) | Перечисляет сообщения. |
| [listMessagesByOption(String folder, int options)](#listMessagesByOption-java.lang.String-int-) | Перечисляет почтовое сообщение в указанной папке. |
| [listMessagesByOption(String folder, int maxNumberOfMessages, int options)](#listMessagesByOption-java.lang.String-int-int-) | Вывести сообщения в указанной папке |
| [listPublicFolders()](#listPublicFolders--) | Получает коллекцию публичных папок из корневой публичной папки |
| [listSubFolders(ExchangeFolderInfo parentFolder)](#listSubFolders-com.aspose.email.ExchangeFolderInfo-) | Получает коллекцию дочерних публичных папок из родительской |
| [listSubFolders(String parentFolderUri)](#listSubFolders-java.lang.String-) | Получает коллекцию дочерних папок из родительской |
| [moveItems(String destinationFolderUri, boolean overwrite, String[] itemsUriArray)](#moveItems-java.lang.String-boolean-java.lang.String...-) | Перемещает элементы. |
| [moveItems(String destinationFolderUri, String[] itemsUriArray)](#moveItems-java.lang.String-java.lang.String...-) | Перемещает элементы. |
| [moveMessage(ExchangeMessageInfo msgInfo, String destinationFolderUri)](#moveMessage-com.aspose.email.ExchangeMessageInfo-java.lang.String-) | Перемещает сообщение. |
| [moveMessage(ExchangeMessageInfo msgInfo, String destinationFolderUri, boolean overwrite)](#moveMessage-com.aspose.email.ExchangeMessageInfo-java.lang.String-boolean-) | Перемещает сообщение. |
| [moveMessage(String destinationFolderUri, boolean overwrite, String messageUri)](#moveMessage-java.lang.String-boolean-java.lang.String-) | Перемещает сообщение. |
| [moveMessage(String destinationFolderUri, String messageUri)](#moveMessage-java.lang.String-java.lang.String-) | Перемещает сообщение. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [resetLogSettings()](#resetLogSettings--) | Сбрасывает настройки журналирования к значениям по умолчанию. |
| [resolveContacts(String unresolvedEntry)](#resolveContacts-java.lang.String-) | Разрешает неоднозначные отображаемые имена почтовых ящиков. |
| [restore(PersonalStorage pst, ExchangeFolderInfoCollection folders, int options)](#restore-com.aspose.email.PersonalStorage-com.aspose.email.ExchangeFolderInfoCollection-int-) | Восстанавливает указанные папки Exchange из заданного личного хранилища. |
| [restore(PersonalStorage pst, int options)](#restore-com.aspose.email.PersonalStorage-int-) | Восстанавливает папки Exchange из указанного личного хранилища. |
| [restore(InputStream stream, ExchangeFolderInfoCollection folders, int options)](#restore-java.io.InputStream-com.aspose.email.ExchangeFolderInfoCollection-int-) | Восстанавливает указанные папки Exchange из заданного личного хранилища. |
| [restore(InputStream stream, int options)](#restore-java.io.InputStream-int-) | Восстанавливает папки Exchange из указанного личного хранилища. |
| [restore(String fileName, ExchangeFolderInfoCollection folders, int options)](#restore-java.lang.String-com.aspose.email.ExchangeFolderInfoCollection-int-) | Восстанавливает указанные папки Exchange из указанного файла личного хранилища. |
| [restore(String fileName, int options)](#restore-java.lang.String-int-) | Восстанавливает папки Exchange из указанного файла личного хранилища. |
| [restoreInternal(System.IO.Stream stream, ExchangeFolderInfoCollection folders, int options)](#restoreInternal-com.aspose.ms.System.IO.Stream-com.aspose.email.ExchangeFolderInfoCollection-int-) |  |
| [restoreInternal(System.IO.Stream stream, int options)](#restoreInternal-com.aspose.ms.System.IO.Stream-int-) |  |
| [saveMessage(String messageUri, OutputStream stream)](#saveMessage-java.lang.String-java.io.OutputStream-) | Сохраняет сообщение. |
| [saveMessage(String messageUri, String path)](#saveMessage-java.lang.String-java.lang.String-) | Сохраняет почтовое сообщение, указанное URI, в локальную файловую систему. |
| [saveMessageInternal(String messageUri, System.IO.Stream stream)](#saveMessageInternal-java.lang.String-com.aspose.ms.System.IO.Stream-) |  |
| [send(MailMessage message)](#send-com.aspose.email.MailMessage-) | Отправляет почтовое сообщение. |
| [setClientCertificate(System.Security.Cryptography.X509Certificates.X509Certificate value)](#setClientCertificate-com.aspose.ms.System.Security.Cryptography.X509Certificates.X509Certificate-) | Получает или задает клиентский сертификат. |
| [setCommonLogFileName(String value)](#setCommonLogFileName-java.lang.String-) | Устанавливает имя файла журнала для всех сеансов. |
| [setCredentials(System.Net.ICredentials value)](#setCredentials-com.aspose.ms.System.Net.ICredentials-) | Получает или задает учетные данные |
| [setEncoding(Charset value)](#setEncoding-java.nio.charset.Charset-) | Получает или задает кодировку. |
| [setKeepAlive(boolean value)](#setKeepAlive-boolean-) | Указывает, следует ли поддерживать соединение. |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | Получает или задает имя файла журнала. |
| [setMailboxUri(String value)](#setMailboxUri-java.lang.String-) | Получает или задает URI почтового ящика |
| [setPreAuthenticate(boolean value)](#setPreAuthenticate-boolean-) | Указывает, следует ли выполнять предварительную аутентификацию. |
| [setProxy(System.Net.WebProxy value)](#setProxy-com.aspose.ms.System.Net.WebProxy-) | Получает или задает прокси. |
| [setReadFlag(String messageUri)](#setReadFlag-java.lang.String-) | Помечает указанное сообщение как прочитанное. |
| [setReadFlag(String messageUri, boolean suppressReceipt)](#setReadFlag-java.lang.String-boolean-) | Помечает указанное сообщение как прочитанное. |
| [setSendChunked(boolean value)](#setSendChunked-boolean-) | Получает или задает значение, указывающее, следует ли [send chunked]. |
| [setTimeout(int value)](#setTimeout-int-) | Получает или задает количество миллисекунд ожидания до истечения времени операции. |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ExchangeClient(String mailboxUri, String username, String password) {#ExchangeClient-java.lang.String-java.lang.String-java.lang.String-}
```
public ExchangeClient(String mailboxUri, String username, String password)
```


Инициализировать новый экземпляр класса [ExchangeClient](../../com.aspose.email/exchangeclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | java.lang.String | URL почтового ящика |
| username | java.lang.String | Имя пользователя почтового ящика |
| пароль | java.lang.String | Пароль почтового ящика |

### ExchangeClient(String mailboxUri, String username, String password, String domain) {#ExchangeClient-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public ExchangeClient(String mailboxUri, String username, String password, String domain)
```


Инициализировать новый экземпляр класса [ExchangeClient](../../com.aspose.email/exchangeclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | java.lang.String | URL почтового ящика |
| username | java.lang.String | Имя пользователя почтового ящика |
| пароль | java.lang.String | Пароль почтового ящика |
| домен | java.lang.String | Домен пользователя |

### ExchangeClient(String mailboxUri, System.Net.ICredentials credentials) {#ExchangeClient-java.lang.String-com.aspose.ms.System.Net.ICredentials-}
```
public ExchangeClient(String mailboxUri, System.Net.ICredentials credentials)
```


Инициализировать новый экземпляр класса [ExchangeClient](../../com.aspose.email/exchangeclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | java.lang.String | URL почтового ящика |
| credentials | com.aspose.ms.System.Net.ICredentials | Учётные данные для входа |

### appendMessage(String folder, MailMessage message) {#appendMessage-java.lang.String-com.aspose.email.MailMessage-}
```
public final String appendMessage(String folder, MailMessage message)
```


Загружает почтовое сообщение в указанный каталог

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка, в которую загружается сообщение |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для загрузки |

**Returns:**
java.lang.String - URI созданного сообщения
### appendMessage(String folder, MailMessage message, boolean markAsSent) {#appendMessage-java.lang.String-com.aspose.email.MailMessage-boolean-}
```
public final String appendMessage(String folder, MailMessage message, boolean markAsSent)
```


Загружает почтовое сообщение в указанный каталог

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | URI папки, в которую загружается сообщение |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение для загрузки |
| markAsSent | boolean | Значение, указывающее, должно ли сообщение быть добавлено как отправленное или как черновик. |

**Returns:**
java.lang.String - URI созданного сообщения
### backup(ExchangeFolderInfoCollection folders, OutputStream stream, int options) {#backup-com.aspose.email.ExchangeFolderInfoCollection-java.io.OutputStream-int-}
```
public final void backup(ExchangeFolderInfoCollection folders, OutputStream stream, int options)
```


Создаёт резервные копии содержимого указанных папок

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | Папки для резервного копирования |
| stream | java.io.OutputStream | Поток для записи |
| options | int | Параметры резервного копирования |

### backup(ExchangeFolderInfoCollection folders, String fileName, int options) {#backup-com.aspose.email.ExchangeFolderInfoCollection-java.lang.String-int-}
```
public final void backup(ExchangeFolderInfoCollection folders, String fileName, int options)
```


Создаёт резервные копии содержимого указанных папок

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | Папки для резервного копирования |
| fileName | java.lang.String | Путь к файлу персонального хранилища |
| options | int | Параметры резервного копирования |

### backupInternal(ExchangeFolderInfoCollection folders, System.IO.Stream stream, int options) {#backupInternal-com.aspose.email.ExchangeFolderInfoCollection-com.aspose.ms.System.IO.Stream-int-}
```
public void backupInternal(ExchangeFolderInfoCollection folders, System.IO.Stream stream, int options)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) |  |
| stream | com.aspose.ms.System.IO.Stream |  |
| options | int |  |

### close() {#close--}
```
public void close()
```




### createContact(Contact contact) {#createContact-com.aspose.email.Contact-}
```
public final String createContact(Contact contact)
```


Создаёт элемент контакта в хранилище Exchange.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | Элемент контакта |

**Returns:**
java.lang.String - Uri контакта
### createFolder(String parentFolderUri, String name) {#createFolder-java.lang.String-java.lang.String-}
```
public ExchangeFolderInfo createFolder(String parentFolderUri, String name)
```


Создаёт новую папку с указанным именем в указанной родительской папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | java.lang.String | Uri родительской папки. |
| имя | java.lang.String | Имя папки, которую нужно создать. |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo)
### deleteContact(Contact contact) {#deleteContact-com.aspose.email.Contact-}
```
public final void deleteContact(Contact contact)
```


Удаляет контакт.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | Контакт |

### deleteContact(MapiContact contact) {#deleteContact-com.aspose.email.MapiContact-}
```
public final void deleteContact(MapiContact contact)
```


Удаляет контакт.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contact | [MapiContact](../../com.aspose.email/mapicontact) | Контакт |

### deleteContact(String id) {#deleteContact-java.lang.String-}
```
public final void deleteContact(String id)
```


Удаляет контакт.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор контакта. |

### deleteFolder(String folderUri) {#deleteFolder-java.lang.String-}
```
public final void deleteFolder(String folderUri)
```


Удаляет папку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки |

### deleteMessage(String messageUri) {#deleteMessage-java.lang.String-}
```
public final void deleteMessage(String messageUri)
```


Удаляет почтовое сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | java.lang.String | URI сообщения. |

### deleteMessage(String messageUri, boolean suppressReceipt) {#deleteMessage-java.lang.String-boolean-}
```
public final void deleteMessage(String messageUri, boolean suppressReceipt)
```


Удаляет почтовое сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | java.lang.String | URI сообщения. |
| suppressReceipt | boolean | Значение, указывающее, следует ли подавлять отправку отчёта о недоставке. |

### dispose() {#dispose--}
```
public void dispose()
```


Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов.

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### fetchAttachment(String attachmentUri) {#fetchAttachment-java.lang.String-}
```
public final Attachment fetchAttachment(String attachmentUri)
```


Получает вложение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| attachmentUri | java.lang.String | URI вложения. (URI вложения можно получить с помощью метода ListMessages(folder, ExchangeListMessagesOptions.FetchAttachmentInformation)) |

**Returns:**
[Attachment](../../com.aspose.email/attachment) - [Attachment](../../com.aspose.email/attachment) that represents fetched attachment
### fetchMapiMessage(String messageUri) {#fetchMapiMessage-java.lang.String-}
```
public final MapiMessage fetchMapiMessage(String messageUri)
```


Получает mapi‑сообщение с указанным URI.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | java.lang.String | URI сообщения. |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - A [MapiMessage](../../com.aspose.email/mapimessage) object contains the message.
### fetchMessage(String messageUri) {#fetchMessage-java.lang.String-}
```
public final MailMessage fetchMessage(String messageUri)
```


Получает почтовое сообщение с указанным URI.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | java.lang.String | URI сообщения. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - A MailMessage object contains the message.
### folderExists(String parentFolderUri, String folderName) {#folderExists-java.lang.String-java.lang.String-}
```
public final boolean folderExists(String parentFolderUri, String folderName)
```


Проверяет, существует ли указанная папка.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | java.lang.String | Uri родительской папки. |
| folderName | java.lang.String | Имя папки. |

**Returns:**
boolean -  true  если указанная папка существует в указанной родительской папке; иначе,  false .
### folderExists(String parentFolderUri, String folderName, ExchangeFolderInfo[] folder) {#folderExists-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderInfo---}
```
public final boolean folderExists(String parentFolderUri, String folderName, ExchangeFolderInfo[] folder)
```


Проверяет, существует ли указанная папка.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | java.lang.String | Uri родительской папки. |
| folderName | java.lang.String | Имя папки. |
| folder | [ExchangeFolderInfo\[\]](../../com.aspose.email/exchangefolderinfo) | A [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) представляющий найденную информацию о папке, если папка существует. |

**Returns:**
boolean -  true  если указанная папка существует в указанной родительской папке; иначе,  false .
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


Получает или задает клиентский сертификат.

**Returns:**
com.aspose.ms.System.Security.Cryptography.X509Certificates.X509Certificate
### getContacts(String folderUri) {#getContacts-java.lang.String-}
```
public final Contact[] getContacts(String folderUri)
```


Выводит список контактов, находящихся в указанной папке на сервере

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки |

**Returns:**
com.aspose.email.Contact[] - Массив прочитанных [Contact](../../com.aspose.email/contact), представляющих информацию о контакте
### getCredentials() {#getCredentials--}
```
public System.Net.ICredentials getCredentials()
```


Получает или задает учетные данные

Значение: ICredentials

**Returns:**
com.aspose.ms.System.Net.ICredentials
### getEncoding() {#getEncoding--}
```
public final Charset getEncoding()
```


Получает или задает кодировку.

**Returns:**
java.nio.charset.Charset
### getFolderInfo(String folderUri) {#getFolderInfo-java.lang.String-}
```
public final ExchangeFolderInfo getFolderInfo(String folderUri)
```


Получает информацию о папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки. |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - A [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) that represents the folder information.
### getKeepAlive() {#getKeepAlive--}
```
public final boolean getKeepAlive()
```


Указывает, следует ли поддерживать соединение.

**Returns:**
boolean
### getLogFileName() {#getLogFileName--}
```
public final String getLogFileName()
```


Получает или задает имя файла журнала.

**Returns:**
java.lang.String
### getMailboxInfo() {#getMailboxInfo--}
```
public final ExchangeMailboxInfo getMailboxInfo()
```


Получает информацию о почтовом ящике.

**Returns:**
[ExchangeMailboxInfo](../../com.aspose.email/exchangemailboxinfo)
### getMailboxInfo(String mailbox) {#getMailboxInfo-java.lang.String-}
```
public final ExchangeMailboxInfo getMailboxInfo(String mailbox)
```


Получает информацию о почтовом ящике

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | java.lang.String | Почтовый ящик для чтения. Примечание: если почтовый ящик установлен в  null  или  empty , будет использован почтовый ящик по умолчанию |

**Returns:**
[ExchangeMailboxInfo](../../com.aspose.email/exchangemailboxinfo) - [ExchangeMailboxInfo](../../com.aspose.email/exchangemailboxinfo) that represents mailbox information
### getMailboxSize() {#getMailboxSize--}
```
public final long getMailboxSize()
```


Получить размер почтового ящика

**Returns:**
long - Размер почтового ящика
### getMailboxSize(String mailbox) {#getMailboxSize-java.lang.String-}
```
public final long getMailboxSize(String mailbox)
```


Получить размер почтового ящика

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | java.lang.String | Почтовый ящик. Примечание: если он установлен в  null  или  empty , будет использован почтовый ящик по умолчанию |

**Returns:**
long - Размер почтового ящика
### getMailboxUri() {#getMailboxUri--}
```
public String getMailboxUri()
```


Получает или задает URI почтового ящика

Значение: Uri почтового ящика

**Returns:**
java.lang.String
### getMailboxes() {#getMailboxes--}
```
public final Contact[] getMailboxes()
```


Перечисляет почтовые ящики в глобальном адресном списке.

**Returns:**
com.aspose.email.Contact[] — массив объектов [Contact](../../com.aspose.email/contact).
### getPreAuthenticate() {#getPreAuthenticate--}
```
public final boolean getPreAuthenticate()
```


Указывает, следует ли выполнять предварительную аутентификацию.

**Returns:**
boolean
### getProxy() {#getProxy--}
```
public System.Net.WebProxy getProxy()
```


Получает или задает прокси.

**Returns:**
com.aspose.ms.System.Net.WebProxy
### getSendChunked() {#getSendChunked--}
```
public final boolean getSendChunked()
```


Получает или задает значение, указывающее, следует ли [send chunked].

Значение:  true  если [send chunked]; иначе,  false .

**Returns:**
boolean
### getTimeout() {#getTimeout--}
```
public int getTimeout()
```


Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд).

Значение: Тайм-аут в миллисекундах

**Returns:**
int
### getUseDateInLogFileName() {#getUseDateInLogFileName--}
```
public final boolean getUseDateInLogFileName()
```


Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала.

**Returns:**
boolean
### getVersionInfo() {#getVersionInfo--}
```
public final String getVersionInfo()
```


Возвращает информацию о версии сервера Exchange

**Returns:**
java.lang.String - Возвращает информацию о версии сервера Exchange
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


Выводит список контактов, находящихся в указанной папке на сервере

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | java.lang.String | URI папки |

**Returns:**
com.aspose.email.MapiContact[] - Массив прочитанных [MapiContact](../../com.aspose.email/mapicontact), который представляет контактную информацию
### listMailboxes() {#listMailboxes--}
```
public final MapiContactCollection listMailboxes()
```


Перечисляет почтовые ящики в глобальном адресном списке.

**Returns:**
[MapiContactCollection](../../com.aspose.email/mapicontactcollection) - A [MapiContactCollection](../../com.aspose.email/mapicontactcollection) that represents contact information.
### listMessages(String folder) {#listMessages-java.lang.String-}
```
public final ExchangeMessageInfoCollection listMessages(String folder)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка. |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection)
### listMessages(String folder, boolean recursive) {#listMessages-java.lang.String-boolean-}
```
public final ExchangeMessageInfoCollection listMessages(String folder, boolean recursive)
```


Вывести сообщения в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | URI папки |
| рекурсивный | boolean | Указывает, является ли список рекурсивным или нет. |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A collection of message info
### listMessages(String folder, MailQuery query, boolean recursive) {#listMessages-java.lang.String-com.aspose.email.MailQuery-boolean-}
```
public final ExchangeMessageInfoCollection listMessages(String folder, MailQuery query, boolean recursive)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | URI папки, содержащей сообщения. |
| query | [MailQuery](../../com.aspose.email/mailquery) | Этот [MailQuery](../../com.aspose.email/mailquery) представляет критерии поиска. |
| рекурсивный | boolean | Указывает, является ли список рекурсивным или нет. |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - The message info collection.
### listMessages(String folder, int maxNumberOfMessages) {#listMessages-java.lang.String-int-}
```
public final ExchangeMessageInfoCollection listMessages(String folder, int maxNumberOfMessages)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка. |
| maxNumberOfMessages | int | Максимальное количество сообщений |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection)
### listMessages(String folder, String query) {#listMessages-java.lang.String-java.lang.String-}
```
public final ExchangeMessageInfoCollection listMessages(String folder, String query)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка. |
| запрос | java.lang.String | Запрос. |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - 
### listMessages(String folder, String messageClass, boolean recursive) {#listMessages-java.lang.String-java.lang.String-boolean-}
```
public final ExchangeMessageInfoCollection listMessages(String folder, String messageClass, boolean recursive)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка. |
| messageClass | java.lang.String | Класс сообщения. |
| рекурсивный | boolean | если установлено значение true [recursive]. |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - 
### listMessagesById(String folder, String messageId) {#listMessagesById-java.lang.String-java.lang.String-}
```
public final ExchangeMessageInfoCollection listMessagesById(String folder, String messageId)
```


Перечисляет сообщения по идентификатору.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка. |
| messageId | java.lang.String | Идентификатор сообщения. |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - 
### listMessagesByMaxNumberOfMessages(String folder, int maxNumberOfMessages) {#listMessagesByMaxNumberOfMessages-java.lang.String-int-}
```
public final ExchangeMessageInfoCollection listMessagesByMaxNumberOfMessages(String folder, int maxNumberOfMessages)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | Папка. |
| maxNumberOfMessages | int | Максимальное количество сообщений |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A  ExchangeMessageInfoCollection 
### listMessagesByOption(String folder, int options) {#listMessagesByOption-java.lang.String-int-}
```
public final ExchangeMessageInfoCollection listMessagesByOption(String folder, int options)
```


Перечисляет почтовое сообщение в указанной папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | URL папки |
| options | int | Указывает настройки листинга |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) collection.
### listMessagesByOption(String folder, int maxNumberOfMessages, int options) {#listMessagesByOption-java.lang.String-int-int-}
```
public ExchangeMessageInfoCollection listMessagesByOption(String folder, int maxNumberOfMessages, int options)
```


Вывести сообщения в указанной папке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | java.lang.String | URI папки |
| maxNumberOfMessages | int | Максимальное количество сообщений |
| options | int | Указывает настройки листинга |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A collection of message info
### listPublicFolders() {#listPublicFolders--}
```
public final ExchangeFolderInfoCollection listPublicFolders()
```


Получает коллекцию публичных папок из корневой публичной папки

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) - [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) that contains subfolders from the root public folder
### listSubFolders(ExchangeFolderInfo parentFolder) {#listSubFolders-com.aspose.email.ExchangeFolderInfo-}
```
public final ExchangeFolderInfoCollection listSubFolders(ExchangeFolderInfo parentFolder)
```


Получает коллекцию дочерних публичных папок из родительской

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolder | [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) | Родительский [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) |

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) - [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) that contains subfolders from the parent folder
### listSubFolders(String parentFolderUri) {#listSubFolders-java.lang.String-}
```
public final ExchangeFolderInfoCollection listSubFolders(String parentFolderUri)
```


Получает коллекцию дочерних папок из родительской

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | java.lang.String | URI родительской папки |

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) - [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) that contains subfolders from the parent folder
### moveItems(String destinationFolderUri, boolean overwrite, String[] itemsUriArray) {#moveItems-java.lang.String-boolean-java.lang.String...-}
```
public final void moveItems(String destinationFolderUri, boolean overwrite, String[] itemsUriArray)
```


Перемещает элементы.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| destinationFolderUri | java.lang.String | Новое назначение для элементов. |
| перезаписать | boolean | Указывает, следует ли серверу перезаписать существующее сообщение при обработке операции MOVE. |
| itemsUriArray | java.lang.String[] | Массив URI элементов |

### moveItems(String destinationFolderUri, String[] itemsUriArray) {#moveItems-java.lang.String-java.lang.String...-}
```
public final void moveItems(String destinationFolderUri, String[] itemsUriArray)
```


Перемещает элементы.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| destinationFolderUri | java.lang.String | Новое назначение для элементов. |
| itemsUriArray | java.lang.String[] | Массив URI элементов |

### moveMessage(ExchangeMessageInfo msgInfo, String destinationFolderUri) {#moveMessage-com.aspose.email.ExchangeMessageInfo-java.lang.String-}
```
public final void moveMessage(ExchangeMessageInfo msgInfo, String destinationFolderUri)
```


Перемещает сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| msgInfo | [ExchangeMessageInfo](../../com.aspose.email/exchangemessageinfo) | Представляет информацию о сообщении электронной почты, полученную из хранилища Exchange. |
| destinationFolderUri | java.lang.String | URI целевой папки. |

### moveMessage(ExchangeMessageInfo msgInfo, String destinationFolderUri, boolean overwrite) {#moveMessage-com.aspose.email.ExchangeMessageInfo-java.lang.String-boolean-}
```
public final void moveMessage(ExchangeMessageInfo msgInfo, String destinationFolderUri, boolean overwrite)
```


Перемещает сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| msgInfo | [ExchangeMessageInfo](../../com.aspose.email/exchangemessageinfo) | Представляет информацию о сообщении электронной почты, полученную из хранилища Exchange. |
| destinationFolderUri | java.lang.String | URI целевой папки. |
| перезаписать | boolean | Указывает, следует ли серверу перезаписать существующее сообщение при обработке операции MOVE. |

### moveMessage(String destinationFolderUri, boolean overwrite, String messageUri) {#moveMessage-java.lang.String-boolean-java.lang.String-}
```
public final void moveMessage(String destinationFolderUri, boolean overwrite, String messageUri)
```


Перемещает сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| destinationFolderUri | java.lang.String | URI целевой папки. |
| перезаписать | boolean | Указывает, следует ли серверу перезаписать существующее сообщение при обработке операции MOVE. |
| messageUri | java.lang.String | Представляет URI сообщения электронной почты. |

### moveMessage(String destinationFolderUri, String messageUri) {#moveMessage-java.lang.String-java.lang.String-}
```
public final void moveMessage(String destinationFolderUri, String messageUri)
```


Перемещает сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| destinationFolderUri | java.lang.String | URI целевой папки. |
| messageUri | java.lang.String | Представляет URI сообщения электронной почты. |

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


Сбрасывает настройки журналирования к значениям по умолчанию.

### resolveContacts(String unresolvedEntry) {#resolveContacts-java.lang.String-}
```
public final Contact[] resolveContacts(String unresolvedEntry)
```


Разрешает неоднозначные отображаемые имена почтовых ящиков. Примечание: максимальное количество возвращаемых контактов — 100. Это ограничение используемой команды Exchange.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| unresolvedEntry | java.lang.String | Имя контакта для разрешения. |

**Returns:**
com.aspose.email.Contact[] — массив объектов [Contact](../../com.aspose.email/contact).
### restore(PersonalStorage pst, ExchangeFolderInfoCollection folders, int options) {#restore-com.aspose.email.PersonalStorage-com.aspose.email.ExchangeFolderInfoCollection-int-}
```
public final void restore(PersonalStorage pst, ExchangeFolderInfoCollection folders, int options)
```


Восстанавливает указанные папки Exchange из заданного личного хранилища.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| pst | [PersonalStorage](../../com.aspose.email/personalstorage) | Личное хранилище, содержащее резервные копии папок Exchange. |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | Папки, которые необходимо восстановить. |
| options | int | Параметры восстановления. |

### restore(PersonalStorage pst, int options) {#restore-com.aspose.email.PersonalStorage-int-}
```
public final void restore(PersonalStorage pst, int options)
```


Восстанавливает папки Exchange из указанного личного хранилища.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| pst | [PersonalStorage](../../com.aspose.email/personalstorage) | Личное хранилище, содержащее резервные копии папок IMAP. |
| options | int | Параметры восстановления. |

### restore(InputStream stream, ExchangeFolderInfoCollection folders, int options) {#restore-java.io.InputStream-com.aspose.email.ExchangeFolderInfoCollection-int-}
```
public final void restore(InputStream stream, ExchangeFolderInfoCollection folders, int options)
```


Восстанавливает указанные папки Exchange из заданного личного хранилища.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Поток, содержащий личное хранилище. |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | Папки, которые необходимо восстановить. |
| options | int | Параметры восстановления. |

### restore(InputStream stream, int options) {#restore-java.io.InputStream-int-}
```
public final void restore(InputStream stream, int options)
```


Восстанавливает папки Exchange из указанного личного хранилища.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Поток, содержащий личное хранилище. |
| options | int | Параметры восстановления. |

### restore(String fileName, ExchangeFolderInfoCollection folders, int options) {#restore-java.lang.String-com.aspose.email.ExchangeFolderInfoCollection-int-}
```
public final void restore(String fileName, ExchangeFolderInfoCollection folders, int options)
```


Восстанавливает указанные папки Exchange из указанного файла личного хранилища.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Путь к файлу личного хранилища. |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | Папки, которые необходимо восстановить. |
| options | int | Параметры восстановления. |

### restore(String fileName, int options) {#restore-java.lang.String-int-}
```
public final void restore(String fileName, int options)
```


Восстанавливает папки Exchange из указанного файла личного хранилища.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Путь к файлу личного хранилища. |
| options | int | Параметры восстановления. |

### restoreInternal(System.IO.Stream stream, ExchangeFolderInfoCollection folders, int options) {#restoreInternal-com.aspose.ms.System.IO.Stream-com.aspose.email.ExchangeFolderInfoCollection-int-}
```
public void restoreInternal(System.IO.Stream stream, ExchangeFolderInfoCollection folders, int options)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream |  |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) |  |
| options | int |  |

### restoreInternal(System.IO.Stream stream, int options) {#restoreInternal-com.aspose.ms.System.IO.Stream-int-}
```
public void restoreInternal(System.IO.Stream stream, int options)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream |  |
| options | int |  |

### saveMessage(String messageUri, OutputStream stream) {#saveMessage-java.lang.String-java.io.OutputStream-}
```
public final void saveMessage(String messageUri, OutputStream stream)
```


Сохраняет сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | java.lang.String | URI сообщения. |
| stream | java.io.OutputStream | Поток. |

### saveMessage(String messageUri, String path) {#saveMessage-java.lang.String-java.lang.String-}
```
public final void saveMessage(String messageUri, String path)
```


Сохраняет сообщение электронной почты, указанное URI, в локальную файловую систему. Файл сообщения соответствует формату RFC 822 (EML).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | java.lang.String | URI сообщения электронной почты |
|  | путь | java.lang.String | Целевой путь для сохранения сообщения |

--------------------

если вы хотите разобрать файлы сообщений электронной почты, используйте [MailMessage](../../com.aspose.email/mailmessage). |

### saveMessageInternal(String messageUri, System.IO.Stream stream) {#saveMessageInternal-java.lang.String-com.aspose.ms.System.IO.Stream-}
```
public void saveMessageInternal(String messageUri, System.IO.Stream stream)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | java.lang.String |  |
| stream | com.aspose.ms.System.IO.Stream |  |

### send(MailMessage message) {#send-com.aspose.email.MailMessage-}
```
public final void send(MailMessage message)
```


Отправляет почтовое сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение электронной почты для отправки. |

### setClientCertificate(System.Security.Cryptography.X509Certificates.X509Certificate value) {#setClientCertificate-com.aspose.ms.System.Security.Cryptography.X509Certificates.X509Certificate-}
```
public final void setClientCertificate(System.Security.Cryptography.X509Certificates.X509Certificate value)
```


Получает или задает клиентский сертификат.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Security.Cryptography.X509Certificates.X509Certificate |  |

### setCommonLogFileName(String value) {#setCommonLogFileName-java.lang.String-}
```
public static void setCommonLogFileName(String value)
```


Устанавливает имя файла журнала для всех сеансов.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String | Имя файла журнала. |

### setCredentials(System.Net.ICredentials value) {#setCredentials-com.aspose.ms.System.Net.ICredentials-}
```
public void setCredentials(System.Net.ICredentials value)
```


Получает или задает учетные данные

Значение: ICredentials

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.ICredentials |  |

### setEncoding(Charset value) {#setEncoding-java.nio.charset.Charset-}
```
public final void setEncoding(Charset value)
```


Получает или задает кодировку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.nio.charset.Charset |  |

### setKeepAlive(boolean value) {#setKeepAlive-boolean-}
```
public final void setKeepAlive(boolean value)
```


Указывает, следует ли поддерживать соединение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setLogFileName(String value) {#setLogFileName-java.lang.String-}
```
public final void setLogFileName(String value)
```


Получает или задает имя файла журнала.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setMailboxUri(String value) {#setMailboxUri-java.lang.String-}
```
public void setMailboxUri(String value)
```


Получает или задает URI почтового ящика

Значение: Uri почтового ящика

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setPreAuthenticate(boolean value) {#setPreAuthenticate-boolean-}
```
public final void setPreAuthenticate(boolean value)
```


Указывает, следует ли выполнять предварительную аутентификацию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setProxy(System.Net.WebProxy value) {#setProxy-com.aspose.ms.System.Net.WebProxy-}
```
public void setProxy(System.Net.WebProxy value)
```


Получает или задает прокси.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.WebProxy |  |

### setReadFlag(String messageUri) {#setReadFlag-java.lang.String-}
```
public final void setReadFlag(String messageUri)
```


Помечает указанное сообщение как прочитанное.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | java.lang.String | URI сообщения. |

### setReadFlag(String messageUri, boolean suppressReceipt) {#setReadFlag-java.lang.String-boolean-}
```
public final void setReadFlag(String messageUri, boolean suppressReceipt)
```


Помечает указанное сообщение как прочитанное.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | java.lang.String | URI сообщения. |
| suppressReceipt | boolean | Значение, указывающее, следует ли подавлять отправку уведомления о прочтении. |

### setSendChunked(boolean value) {#setSendChunked-boolean-}
```
public final void setSendChunked(boolean value)
```


Получает или задает значение, указывающее, следует ли [send chunked].

Значение:  true  если [send chunked]; иначе,  false .

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setTimeout(int value) {#setTimeout-int-}
```
public void setTimeout(int value)
```


Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд).

Значение: Тайм-аут в миллисекундах

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setUseDateInLogFileName(boolean value) {#setUseDateInLogFileName-boolean-}
```
public final void setUseDateInLogFileName(boolean value)
```


Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала.

**Parameters:**
| Параметр | Тип | Описание |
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
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

