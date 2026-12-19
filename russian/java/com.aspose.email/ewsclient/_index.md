---
title: "EWSClient"
second_title: "Aspose.Email for Java API Reference"
description: "Обеспечивает доступ к серверу MS Exchange с помощью Exchange Web Services (EWS)."
type: docs
weight: 165
url: /ru/java/com.aspose.email/ewsclient/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.ExchangeClientBase](../../com.aspose.email/exchangeclientbase)
```
public abstract class EWSClient extends ExchangeClientBase
```

Обеспечивает доступ к MS Exchange Server с использованием Exchange Web Services (EWS).
## Поля

| Поле | Описание |
| --- | --- |
| [CalendarFolderServerNotifications](#CalendarFolderServerNotifications) | Происходит, когда возникает указанный тип события для папки Calendar. |
| [ContactsFolderServerNotifications](#ContactsFolderServerNotifications) | Происходит, когда возникает указанный тип события для папки Contacts. |
| [DeletedItemsFolderServerNotifications](#DeletedItemsFolderServerNotifications) | Происходит, когда возникает указанный тип события для папки DeletedItems. |
| [DraftsFolderServerNotifications](#DraftsFolderServerNotifications) | Происходит, когда возникает указанный тип события для папки Drafts. |
| [InboxFolderServerNotifications](#InboxFolderServerNotifications) | Происходит, когда возникает указанный тип события для папки Inbox. |
| [JournalFolderServerNotifications](#JournalFolderServerNotifications) | Происходит, когда возникает указанный тип события для папки Journal. |
| [NotesFolderServerNotifications](#NotesFolderServerNotifications) | Происходит, когда возникает указанный тип события для папки Notes. |
| [OutboxFolderServerNotifications](#OutboxFolderServerNotifications) | Происходит, когда возникает указанный тип события для папки Outbox. |
| [RootFolderServerNotifications](#RootFolderServerNotifications) | Происходит, когда возникает указанный тип события для папки Root. |
| [SentItemsFolderServerNotifications](#SentItemsFolderServerNotifications) | Происходит, когда возникает указанный тип события для папки SentItems. |
| [TasksFolderServerNotifications](#TasksFolderServerNotifications) | Происходит, когда возникает указанный тип события для папки Tasks. |
## Методы

| Метод | Описание |
| --- | --- |
| [close()](#close--) |  |
| [disableSAAJCertificateValidation()](#disableSAAJCertificateValidation--) | Отключить проверку сертификата SAAJ |
| [dispose()](#dispose--) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCalendarFolderEventFilter()](#getCalendarFolderEventFilter--) | getCalendarFolderEventFilter. |
| [getClass()](#getClass--) |  |
| [getContactsFolderEventFilter()](#getContactsFolderEventFilter--) | getContactsFolderEventFilter. |
| [getCredentials()](#getCredentials--) | Получает или задает учетные данные |
| [getDeletedItemsFolderEventFilter()](#getDeletedItemsFolderEventFilter--) | getDeletedItemsFolderEventFilter. |
| [getDraftsFolderEventFilter()](#getDraftsFolderEventFilter--) | getDraftsFolderEventFilter. |
| [getEWSClient(int serverVersion, boolean formbasedAuthenticationRequired, String formbasedAuthenticationLocation, String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy)](#getEWSClient-int-boolean-java.lang.String-java.lang.String-com.aspose.ms.System.Net.ICredentials-com.aspose.ms.System.Net.WebProxy-) | Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient) |
| [getEWSClient(int serverVersion, String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy)](#getEWSClient-int-java.lang.String-com.aspose.ms.System.Net.ICredentials-com.aspose.ms.System.Net.WebProxy-) | Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient) |
| [getEWSClient(int serverVersion, String mailboxUri, String username, String password)](#getEWSClient-int-java.lang.String-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient) |
| [getEWSClient(String mailboxUri, System.Net.ICredentials credentials)](#getEWSClient-java.lang.String-com.aspose.ms.System.Net.ICredentials-) | Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient) |
| [getEWSClient(String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy)](#getEWSClient-java.lang.String-com.aspose.ms.System.Net.ICredentials-com.aspose.ms.System.Net.WebProxy-) | Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient) |
| [getEWSClient(String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy, int timeout)](#getEWSClient-java.lang.String-com.aspose.ms.System.Net.ICredentials-com.aspose.ms.System.Net.WebProxy-int-) | Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient) |
| [getEWSClient(String mailboxUri, String username, String password)](#getEWSClient-java.lang.String-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient) |
| [getEWSClient(String mailboxUri, String username, String password, System.Net.WebProxy proxy)](#getEWSClient-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.Net.WebProxy-) | Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient) |
| [getEWSClient(String mailboxUri, String username, String password, String domain)](#getEWSClient-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient) |
| [getEWSClient(String mailboxUri, String username, String password, String domain, System.Net.WebProxy proxy)](#getEWSClient-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.Net.WebProxy-) | Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient) |
| [getEWSClient(URL mailboxUrl)](#getEWSClient-java.net.URL-) | Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient) |
| [getEWSClient(URL mailboxUrl, int serverVersion)](#getEWSClient-java.net.URL-int-) | Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient) |
| [getInboxFolderEventFilter()](#getInboxFolderEventFilter--) | getInboxFolderEventFilter. |
| [getJournalFolderEventFilter()](#getJournalFolderEventFilter--) | getJournalFolderEventFilter. |
| [getLogFileName()](#getLogFileName--) | Получает или задает имя файла журнала. |
| [getMailboxUri()](#getMailboxUri--) | Получает или задает URI почтового ящика |
| [getNotesFolderEventFilter()](#getNotesFolderEventFilter--) | getNotesFolderEventFilter. |
| [getNotificationTimeout()](#getNotificationTimeout--) | getNotificationTimeout. |
| [getNotificationsCheckInterval()](#getNotificationsCheckInterval--) | getNotificationsCheckInterval. |
| [getOutboxFolderEventFilter()](#getOutboxFolderEventFilter--) | getOutboxFolderEventFilter. |
| [getProxy()](#getProxy--) | Получает или задает прокси. |
| [getRootFolderEventFilter()](#getRootFolderEventFilter--) | getRootFolderEventFilter. |
| [getSentItemsFolderEventFilter()](#getSentItemsFolderEventFilter--) | getSentItemsFolderEventFilter. |
| [getTasksFolderEventFilter()](#getTasksFolderEventFilter--) | getTasksFolderEventFilter. |
| [getTimeout()](#getTimeout--) | Получает или задает количество миллисекунд ожидания до истечения времени операции. |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [hashCode()](#hashCode--) |  |
| [listItemsWithChangeKey(boolean value)](#listItemsWithChangeKey-boolean-) | Устанавливает значение, указывающее, включает ли URI результата списка элементов значение ChangeKey. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [resetLogSettings()](#resetLogSettings--) | Сбрасывает настройки журналирования к значениям по умолчанию. |
| [setCalendarFolderEventFilter(int value)](#setCalendarFolderEventFilter-int-) | setCalendarFolderEventFilter. |
| [setCommonLogFileName(String value)](#setCommonLogFileName-java.lang.String-) | Устанавливает имя файла журнала для всех сеансов. |
| [setContactsFolderEventFilter(int value)](#setContactsFolderEventFilter-int-) | setContactsFolderEventFilter. |
| [setCredentials(System.Net.ICredentials value)](#setCredentials-com.aspose.ms.System.Net.ICredentials-) | Получает или задает учетные данные |
| [setDeletedItemsFolderEventFilter(int value)](#setDeletedItemsFolderEventFilter-int-) | setDeletedItemsFolderEventFilter. |
| [setDraftsFolderEventFilter(int value)](#setDraftsFolderEventFilter-int-) | setDraftsFolderEventFilter. |
| [setInboxFolderEventFilter(int value)](#setInboxFolderEventFilter-int-) | setInboxFolderEventFilter. |
| [setJournalFolderEventFilter(int value)](#setJournalFolderEventFilter-int-) | setJournalFolderEventFilter. |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | Получает или задает имя файла журнала. |
| [setMailboxUri(String value)](#setMailboxUri-java.lang.String-) | Получает или задает URI почтового ящика |
| [setNotesFolderEventFilter(int value)](#setNotesFolderEventFilter-int-) | setNotesFolderEventFilter. |
| [setNotificationTimeout(int value)](#setNotificationTimeout-int-) | setNotificationTimeout. |
| [setNotificationsCheckInterval(int value)](#setNotificationsCheckInterval-int-) | setNotificationsCheckInterval. |
| [setOutboxFolderEventFilter(int value)](#setOutboxFolderEventFilter-int-) | setOutboxFolderEventFilter. |
| [setProxy(System.Net.WebProxy value)](#setProxy-com.aspose.ms.System.Net.WebProxy-) | Получает или задает прокси. |
| [setRootFolderEventFilter(int value)](#setRootFolderEventFilter-int-) | setRootFolderEventFilter. |
| [setSentItemsFolderEventFilter(int value)](#setSentItemsFolderEventFilter-int-) | setSentItemsFolderEventFilter. |
| [setTasksFolderEventFilter(int value)](#setTasksFolderEventFilter-int-) | setTasksFolderEventFilter. |
| [setTimeout(int value)](#setTimeout-int-) | Получает или задает количество миллисекунд ожидания до истечения времени операции. |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [toString()](#toString--) |  |
| [useOAUTHImpersonation(boolean value)](#useOAUTHImpersonation-boolean-) | Устанавливает значение, указывающее, используется ли имперсонация OAUTH2. |
| [useSAAJAPI(boolean value)](#useSAAJAPI-boolean-) | Устанавливает значение, указывающее, используется ли SAAJ. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### CalendarFolderServerNotifications {#CalendarFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> CalendarFolderServerNotifications
```


Происходит, когда возникает указанный тип события для папки Calendar.

### ContactsFolderServerNotifications {#ContactsFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> ContactsFolderServerNotifications
```


Происходит, когда возникает указанный тип события для папки Contacts.

### DeletedItemsFolderServerNotifications {#DeletedItemsFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> DeletedItemsFolderServerNotifications
```


Происходит, когда возникает указанный тип события для папки DeletedItems.

### DraftsFolderServerNotifications {#DraftsFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> DraftsFolderServerNotifications
```


Происходит, когда возникает указанный тип события для папки Drafts.

### InboxFolderServerNotifications {#InboxFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> InboxFolderServerNotifications
```


Происходит, когда возникает указанный тип события для папки Inbox.

### JournalFolderServerNotifications {#JournalFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> JournalFolderServerNotifications
```


Происходит, когда возникает указанный тип события для папки Journal.

### NotesFolderServerNotifications {#NotesFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> NotesFolderServerNotifications
```


Происходит, когда возникает указанный тип события для папки Notes.

### OutboxFolderServerNotifications {#OutboxFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> OutboxFolderServerNotifications
```


Происходит, когда возникает указанный тип события для папки Outbox.

### RootFolderServerNotifications {#RootFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> RootFolderServerNotifications
```


Происходит, когда возникает указанный тип события для папки Root.

### SentItemsFolderServerNotifications {#SentItemsFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> SentItemsFolderServerNotifications
```


Происходит, когда возникает указанный тип события для папки SentItems.

### TasksFolderServerNotifications {#TasksFolderServerNotifications}
```
public final Event<System.EventHandler<ServerNotificationEventArgs>> TasksFolderServerNotifications
```


Происходит, когда возникает указанный тип события для папки Tasks.

### close() {#close--}
```
public void close()
```




### disableSAAJCertificateValidation() {#disableSAAJCertificateValidation--}
```
public static void disableSAAJCertificateValidation()
```


Отключить проверку сертификата SAAJ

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
### getCalendarFolderEventFilter() {#getCalendarFolderEventFilter--}
```
public int getCalendarFolderEventFilter()
```


getCalendarFolderEventFilter.

**Returns:**
int — целое число.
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
int — целое число.
### getCredentials() {#getCredentials--}
```
public System.Net.ICredentials getCredentials()
```


Получает или задает учетные данные

Значение: ICredentials

**Returns:**
com.aspose.ms.System.Net.ICredentials
### getDeletedItemsFolderEventFilter() {#getDeletedItemsFolderEventFilter--}
```
public int getDeletedItemsFolderEventFilter()
```


getDeletedItemsFolderEventFilter.

**Returns:**
int — целое число.
### getDraftsFolderEventFilter() {#getDraftsFolderEventFilter--}
```
public int getDraftsFolderEventFilter()
```


getDraftsFolderEventFilter.

**Returns:**
int — целое число.
### getEWSClient(int serverVersion, boolean formbasedAuthenticationRequired, String formbasedAuthenticationLocation, String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy) {#getEWSClient-int-boolean-java.lang.String-java.lang.String-com.aspose.ms.System.Net.ICredentials-com.aspose.ms.System.Net.WebProxy-}
```
public static IEWSClient getEWSClient(int serverVersion, boolean formbasedAuthenticationRequired, String formbasedAuthenticationLocation, String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy)
```


Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| serverVersion | int | Версии серверов Exchange |
| formbasedAuthenticationRequired | boolean | Установите true, если требуется аутентификация через форму, иначе установите false. |
| formbasedAuthenticationLocation | java.lang.String | URL для аутентификации через форму |
| mailboxUri | java.lang.String | URI почтового ящика |
| credentials | com.aspose.ms.System.Net.ICredentials | Содержит учетные данные для аутентификации. |
| proxy | com.aspose.ms.System.Net.WebProxy | Содержит настройки HTTP-прокси |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(int serverVersion, String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy) {#getEWSClient-int-java.lang.String-com.aspose.ms.System.Net.ICredentials-com.aspose.ms.System.Net.WebProxy-}
```
public static IEWSClient getEWSClient(int serverVersion, String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy)
```


Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| serverVersion | int | Версии серверов Exchange |
| mailboxUri | java.lang.String | URI почтового ящика |
| credentials | com.aspose.ms.System.Net.ICredentials | Содержит учетные данные для аутентификации. |
| proxy | com.aspose.ms.System.Net.WebProxy | Содержит настройки HTTP-прокси |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(int serverVersion, String mailboxUri, String username, String password) {#getEWSClient-int-java.lang.String-java.lang.String-java.lang.String-}
```
public static IEWSClient getEWSClient(int serverVersion, String mailboxUri, String username, String password)
```


Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| serverVersion | int | Версии серверов Exchange |
| mailboxUri | java.lang.String | URI почтового ящика |
| username | java.lang.String | Имя пользователя |
| пароль | java.lang.String | Пароль |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(String mailboxUri, System.Net.ICredentials credentials) {#getEWSClient-java.lang.String-com.aspose.ms.System.Net.ICredentials-}
```
public static IEWSClient getEWSClient(String mailboxUri, System.Net.ICredentials credentials)
```


Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | java.lang.String | URI почтового ящика |
| credentials | com.aspose.ms.System.Net.ICredentials | Содержит учетные данные для аутентификации. |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy) {#getEWSClient-java.lang.String-com.aspose.ms.System.Net.ICredentials-com.aspose.ms.System.Net.WebProxy-}
```
public static IEWSClient getEWSClient(String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy)
```


Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | java.lang.String | URI почтового ящика |
| credentials | com.aspose.ms.System.Net.ICredentials | Содержит учетные данные для аутентификации. |
| proxy | com.aspose.ms.System.Net.WebProxy | Содержит настройки HTTP-прокси |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy, int timeout) {#getEWSClient-java.lang.String-com.aspose.ms.System.Net.ICredentials-com.aspose.ms.System.Net.WebProxy-int-}
```
public static IEWSClient getEWSClient(String mailboxUri, System.Net.ICredentials credentials, System.Net.WebProxy proxy, int timeout)
```


Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | java.lang.String | URI почтового ящика |
| credentials | com.aspose.ms.System.Net.ICredentials | Содержит учетные данные для аутентификации. |
| proxy | com.aspose.ms.System.Net.WebProxy | Содержит настройки HTTP-прокси |
| тайм-аут | int | Устанавливает количество миллисекунд ожидания до истечения времени операции. |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(String mailboxUri, String username, String password) {#getEWSClient-java.lang.String-java.lang.String-java.lang.String-}
```
public static IEWSClient getEWSClient(String mailboxUri, String username, String password)
```


Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | java.lang.String | URI почтового ящика |
| username | java.lang.String | Имя пользователя |
| пароль | java.lang.String | Пароль |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(String mailboxUri, String username, String password, System.Net.WebProxy proxy) {#getEWSClient-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.Net.WebProxy-}
```
public static IEWSClient getEWSClient(String mailboxUri, String username, String password, System.Net.WebProxy proxy)
```


Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | java.lang.String | URI почтового ящика |
| username | java.lang.String | Имя пользователя |
| пароль | java.lang.String | Пароль |
| proxy | com.aspose.ms.System.Net.WebProxy | Содержит настройки HTTP-прокси |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(String mailboxUri, String username, String password, String domain) {#getEWSClient-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public static IEWSClient getEWSClient(String mailboxUri, String username, String password, String domain)
```


Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | java.lang.String | URI почтового ящика |
| username | java.lang.String | Имя пользователя |
| пароль | java.lang.String | Пароль |
| домен | java.lang.String | Имя домена |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(String mailboxUri, String username, String password, String domain, System.Net.WebProxy proxy) {#getEWSClient-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.Net.WebProxy-}
```
public static IEWSClient getEWSClient(String mailboxUri, String username, String password, String domain, System.Net.WebProxy proxy)
```


Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | java.lang.String | URI почтового ящика |
| username | java.lang.String | Имя пользователя |
| пароль | java.lang.String | Пароль |
| домен | java.lang.String | Имя домена |
| proxy | com.aspose.ms.System.Net.WebProxy | Содержит настройки HTTP-прокси |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(URL mailboxUrl) {#getEWSClient-java.net.URL-}
```
public static IEWSClient getEWSClient(URL mailboxUrl)
```


Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUrl | java.net.URL | URL почтового ящика |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getEWSClient(URL mailboxUrl, int serverVersion) {#getEWSClient-java.net.URL-int-}
```
public static IEWSClient getEWSClient(URL mailboxUrl, int serverVersion)
```


Инициализирует новый экземпляр класса на основе [EWSClient](../../com.aspose.email/ewsclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUrl | java.net.URL | URL почтового ящика |
| serverVersion | int | Версии серверов Exchange |

**Returns:**
[IEWSClient](../../com.aspose.email/iewsclient) - Instance of the class based on the [EWSClient](../../com.aspose.email/ewsclient) class.
### getInboxFolderEventFilter() {#getInboxFolderEventFilter--}
```
public int getInboxFolderEventFilter()
```


getInboxFolderEventFilter.

**Returns:**
int — целое число.
### getJournalFolderEventFilter() {#getJournalFolderEventFilter--}
```
public int getJournalFolderEventFilter()
```


getJournalFolderEventFilter.

**Returns:**
int — целое число.
### getLogFileName() {#getLogFileName--}
```
public final String getLogFileName()
```


Получает или задает имя файла журнала.

**Returns:**
java.lang.String
### getMailboxUri() {#getMailboxUri--}
```
public String getMailboxUri()
```


Получает или задает URI почтового ящика

Значение: Uri почтового ящика

**Returns:**
java.lang.String
### getNotesFolderEventFilter() {#getNotesFolderEventFilter--}
```
public int getNotesFolderEventFilter()
```


getNotesFolderEventFilter.

**Returns:**
int — целое число.
### getNotificationTimeout() {#getNotificationTimeout--}
```
public int getNotificationTimeout()
```


getNotificationTimeout.

**Returns:**
int — целое число.
### getNotificationsCheckInterval() {#getNotificationsCheckInterval--}
```
public int getNotificationsCheckInterval()
```


getNotificationsCheckInterval.

**Returns:**
int — целое число.
### getOutboxFolderEventFilter() {#getOutboxFolderEventFilter--}
```
public int getOutboxFolderEventFilter()
```


getOutboxFolderEventFilter.

**Returns:**
int — целое число.
### getProxy() {#getProxy--}
```
public System.Net.WebProxy getProxy()
```


Получает или задает прокси.

**Returns:**
com.aspose.ms.System.Net.WebProxy
### getRootFolderEventFilter() {#getRootFolderEventFilter--}
```
public int getRootFolderEventFilter()
```


getRootFolderEventFilter.

**Returns:**
int — целое число.
### getSentItemsFolderEventFilter() {#getSentItemsFolderEventFilter--}
```
public int getSentItemsFolderEventFilter()
```


getSentItemsFolderEventFilter.

**Returns:**
int — целое число.
### getTasksFolderEventFilter() {#getTasksFolderEventFilter--}
```
public int getTasksFolderEventFilter()
```


getTasksFolderEventFilter.

**Returns:**
int — целое число.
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


Устанавливает значение, указывающее, включает ли URI результата списка элементов значение ChangeKey.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean | Истина, если ChangeKey включён в URI. |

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

### setCalendarFolderEventFilter(int value) {#setCalendarFolderEventFilter-int-}
```
public void setCalendarFolderEventFilter(int value)
```


setCalendarFolderEventFilter.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int | целое число. |

### setCommonLogFileName(String value) {#setCommonLogFileName-java.lang.String-}
```
public static void setCommonLogFileName(String value)
```


Устанавливает имя файла журнала для всех сеансов.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String | Имя файла журнала. |

### setContactsFolderEventFilter(int value) {#setContactsFolderEventFilter-int-}
```
public void setContactsFolderEventFilter(int value)
```


setContactsFolderEventFilter.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int | целое число. |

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

### setDeletedItemsFolderEventFilter(int value) {#setDeletedItemsFolderEventFilter-int-}
```
public void setDeletedItemsFolderEventFilter(int value)
```


setDeletedItemsFolderEventFilter.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int | целое число. |

### setDraftsFolderEventFilter(int value) {#setDraftsFolderEventFilter-int-}
```
public void setDraftsFolderEventFilter(int value)
```


setDraftsFolderEventFilter.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int | целое число. |

### setInboxFolderEventFilter(int value) {#setInboxFolderEventFilter-int-}
```
public void setInboxFolderEventFilter(int value)
```


setInboxFolderEventFilter.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int | целое число. |

### setJournalFolderEventFilter(int value) {#setJournalFolderEventFilter-int-}
```
public void setJournalFolderEventFilter(int value)
```


setJournalFolderEventFilter.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int | целое число. |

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

### setNotesFolderEventFilter(int value) {#setNotesFolderEventFilter-int-}
```
public void setNotesFolderEventFilter(int value)
```


setNotesFolderEventFilter.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int | целое число. |

### setNotificationTimeout(int value) {#setNotificationTimeout-int-}
```
public void setNotificationTimeout(int value)
```


setNotificationTimeout.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int | целое число. |

### setNotificationsCheckInterval(int value) {#setNotificationsCheckInterval-int-}
```
public void setNotificationsCheckInterval(int value)
```


setNotificationsCheckInterval.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int | целое число. |

### setOutboxFolderEventFilter(int value) {#setOutboxFolderEventFilter-int-}
```
public void setOutboxFolderEventFilter(int value)
```


setOutboxFolderEventFilter.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int | целое число. |

### setProxy(System.Net.WebProxy value) {#setProxy-com.aspose.ms.System.Net.WebProxy-}
```
public void setProxy(System.Net.WebProxy value)
```


Получает или задает прокси.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.WebProxy |  |

### setRootFolderEventFilter(int value) {#setRootFolderEventFilter-int-}
```
public void setRootFolderEventFilter(int value)
```


setRootFolderEventFilter.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int | целое число. |

### setSentItemsFolderEventFilter(int value) {#setSentItemsFolderEventFilter-int-}
```
public void setSentItemsFolderEventFilter(int value)
```


setSentItemsFolderEventFilter.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int | целое число. |

### setTasksFolderEventFilter(int value) {#setTasksFolderEventFilter-int-}
```
public void setTasksFolderEventFilter(int value)
```


setTasksFolderEventFilter.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int | целое число. |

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
### useOAUTHImpersonation(boolean value) {#useOAUTHImpersonation-boolean-}
```
public static void useOAUTHImpersonation(boolean value)
```


Устанавливает значение, указывающее, используется ли имперсонация OAUTH2.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean | Истина, если следует использовать имитацию OAUTH2. |

### useSAAJAPI(boolean value) {#useSAAJAPI-boolean-}
```
public static void useSAAJAPI(boolean value)
```


Устанавливает значение, указывающее, используется ли SAAJ.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean | Истина, если следует использовать SAAJ API. |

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

