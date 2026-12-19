---
title: "GetUserSettingsResponse"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет ответ на вызов GetUsersSettings для отдельного пользователя."
type: docs
weight: 277
url: /ru/java/com.aspose.email/getusersettingsresponse/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.AutodiscoverResponse](../../com.aspose.email/autodiscoverresponse)
```
public final class GetUserSettingsResponse extends AutodiscoverResponse
```

Представляет ответ на вызов GetUsersSettings для отдельного пользователя.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [GetUserSettingsResponse()](#GetUserSettingsResponse--) | Инициализирует новый экземпляр класса [GetUserSettingsResponse](../../com.aspose.email/getusersettingsresponse). |
## Методы

| Метод | Описание |
| --- | --- |
| [<T>tryGetSettingValue(int setting)](#-T-tryGetSettingValue-int-) | Пытается получить значение настройки пользователя. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getErrorCode()](#getErrorCode--) | Возвращает код ошибки, возвращённый сервисом. |
| [getErrorMessage()](#getErrorMessage--) | Возвращает сообщение об ошибке, возвращённое сервисом. |
| [getRedirectTarget()](#getRedirectTarget--) | Получает redirectionTarget (URL или адрес электронной почты) |
| [getSettings()](#getSettings--) | Получает запрошенные настройки для пользователя. |
| [getSmtpAddress()](#getSmtpAddress--) | Получает SMTP-адрес, к которому относится этот ответ. |
| [getUserSettingErrors()](#getUserSettingErrors--) | Получает информацию об ошибках для настроек, которые не удалось вернуть. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GetUserSettingsResponse() {#GetUserSettingsResponse--}
```
public GetUserSettingsResponse()
```


Инициализирует новый экземпляр класса [GetUserSettingsResponse](../../com.aspose.email/getusersettingsresponse).

### <T>tryGetSettingValue(int setting) {#-T-tryGetSettingValue-int-}
```
public T <T>tryGetSettingValue(int setting)
```


Пытается получить значение настройки пользователя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| настройка | int | Настройка. |

**Returns:**
T — True, если настройка была доступна.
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
### getErrorCode() {#getErrorCode--}
```
public final int getErrorCode()
```


Возвращает код ошибки, возвращённый сервисом.

**Returns:**
int
### getErrorMessage() {#getErrorMessage--}
```
public final String getErrorMessage()
```


Возвращает сообщение об ошибке, возвращённое сервисом.

Значение: Сообщение об ошибке.

**Returns:**
java.lang.String
### getRedirectTarget() {#getRedirectTarget--}
```
public final String getRedirectTarget()
```


Получает redirectionTarget (URL или адрес электронной почты)

**Returns:**
java.lang.String
### getSettings() {#getSettings--}
```
public final System.Collections.Generic.IGenericDictionary<Integer,Object> getSettings()
```


Получает запрошенные настройки для пользователя.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericDictionary<java.lang.Integer,java.lang.Object>
### getSmtpAddress() {#getSmtpAddress--}
```
public final String getSmtpAddress()
```


Получает SMTP-адрес, к которому относится этот ответ.

**Returns:**
java.lang.String
### getUserSettingErrors() {#getUserSettingErrors--}
```
public final System.Collections.ObjectModel.Collection<UserSettingError> getUserSettingErrors()
```


Получает информацию об ошибках для настроек, которые не удалось вернуть.

**Returns:**
com.aspose.ms.System.Collections.ObjectModel.Collection<com.aspose.email.UserSettingError>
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

