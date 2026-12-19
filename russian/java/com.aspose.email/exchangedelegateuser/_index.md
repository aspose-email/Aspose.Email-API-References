---
title: "ExchangeDelegateUser"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет пользователя, которому предоставлен доступ к основной почтовой коробке."
type: docs
weight: 204
url: /ru/java/com.aspose.email/exchangedelegateuser/
---

**Inheritance:**
java.lang.Object
```
public final class ExchangeDelegateUser
```

Представляет пользователя, которому предоставлен доступ к основной почтовой коробке.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ExchangeDelegateUser()](#ExchangeDelegateUser--) | Создаёт новый экземпляр класса [ExchangeDelegateUser](../../com.aspose.email/exchangedelegateuser) |
| [ExchangeDelegateUser(String primarySmtpAddress, int permissionLevel)](#ExchangeDelegateUser-java.lang.String-int-) | Создаёт новый экземпляр класса [ExchangeDelegateUser](../../com.aspose.email/exchangedelegateuser) для указанного пользователя и задаёт указанный уровень разрешений для всех папок |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFolderPermissions()](#getFolderPermissions--) | Получает или задаёт разрешения папок для делегирующего пользователя |
| [getOptions()](#getOptions--) | Получает или задаёт дополнительные параметры |
| [getUserInfo()](#getUserInfo--) | Получает или задаёт информацию о пользователе |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFolderPermissions(ExchangeDelegatePermissions value)](#setFolderPermissions-com.aspose.email.ExchangeDelegatePermissions-) | Получает или задаёт разрешения папок для делегирующего пользователя |
| [setOptions(int value)](#setOptions-int-) | Получает или задаёт дополнительные параметры |
| [setUserInfo(ExchangeFolderUserInfo value)](#setUserInfo-com.aspose.email.ExchangeFolderUserInfo-) | Получает или задаёт информацию о пользователе |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ExchangeDelegateUser() {#ExchangeDelegateUser--}
```
public ExchangeDelegateUser()
```


Создаёт новый экземпляр класса [ExchangeDelegateUser](../../com.aspose.email/exchangedelegateuser)

### ExchangeDelegateUser(String primarySmtpAddress, int permissionLevel) {#ExchangeDelegateUser-java.lang.String-int-}
```
public ExchangeDelegateUser(String primarySmtpAddress, int permissionLevel)
```


Создаёт новый экземпляр класса [ExchangeDelegateUser](../../com.aspose.email/exchangedelegateuser) для указанного пользователя и задаёт указанный уровень разрешений для всех папок

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| primarySmtpAddress | java.lang.String | Основной SMTP‑адрес пользователя |
| permissionLevel | int | Уровень разрешения, предоставляемый пользователю для всех папок |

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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFolderPermissions() {#getFolderPermissions--}
```
public final ExchangeDelegatePermissions getFolderPermissions()
```


Получает или задаёт разрешения папок для делегирующего пользователя

**Returns:**
[ExchangeDelegatePermissions](../../com.aspose.email/exchangedelegatepermissions)
### getOptions() {#getOptions--}
```
public final int getOptions()
```


Получает или задаёт дополнительные параметры

**Returns:**
int
### getUserInfo() {#getUserInfo--}
```
public final ExchangeFolderUserInfo getUserInfo()
```


Получает или задаёт информацию о пользователе

**Returns:**
[ExchangeFolderUserInfo](../../com.aspose.email/exchangefolderuserinfo)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setFolderPermissions(ExchangeDelegatePermissions value) {#setFolderPermissions-com.aspose.email.ExchangeDelegatePermissions-}
```
public final void setFolderPermissions(ExchangeDelegatePermissions value)
```


Получает или задаёт разрешения папок для делегирующего пользователя

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [ExchangeDelegatePermissions](../../com.aspose.email/exchangedelegatepermissions) |  |

### setOptions(int value) {#setOptions-int-}
```
public final void setOptions(int value)
```


Получает или задаёт дополнительные параметры

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setUserInfo(ExchangeFolderUserInfo value) {#setUserInfo-com.aspose.email.ExchangeFolderUserInfo-}
```
public final void setUserInfo(ExchangeFolderUserInfo value)
```


Получает или задаёт информацию о пользователе

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [ExchangeFolderUserInfo](../../com.aspose.email/exchangefolderuserinfo) |  |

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

