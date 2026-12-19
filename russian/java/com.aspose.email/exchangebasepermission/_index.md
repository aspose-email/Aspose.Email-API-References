---
title: "ExchangeBasePermission"
second_title: "Aspose.Email for Java API Reference"
description: "Предоставляет абстрактный базовый класс для разрешений к папкам на сервере Exchange."
type: docs
weight: 191
url: /ru/java/com.aspose.email/exchangebasepermission/
---

**Inheritance:**
java.lang.Object
```
public abstract class ExchangeBasePermission
```

Предоставляет абстрактный базовый класс для разрешений к папкам на сервере Exchange.
## Методы

| Метод | Описание |
| --- | --- |
| [canCreateItems()](#canCreateItems--) | Получает или задает значение, указывающее, может ли клиент создавать элементы в папке. |
| [canCreateItems(boolean value)](#canCreateItems-boolean-) | Получает или задает значение, указывающее, может ли клиент создавать элементы в папке. |
| [canCreateSubFolders()](#canCreateSubFolders--) | Получает или задает значение, указывающее, может ли клиент создавать подпапки. |
| [canCreateSubFolders(boolean value)](#canCreateSubFolders-boolean-) | Получает или задает значение, указывающее, может ли клиент создавать подпапки. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDeleteItems()](#getDeleteItems--) | Получает или задает значение, указывающее, может ли клиент удалять элементы. |
| [getEditItems()](#getEditItems--) | Получает или задает значение, указывающее, может ли клиент редактировать элементы. |
| [getUserInfo()](#getUserInfo--) | Получает или задает пользователя или делегированного пользователя, имеющего разрешения доступа к папке. |
| [hashCode()](#hashCode--) |  |
| [isFolderContact()](#isFolderContact--) | Получает или задает значение, указывающее, является ли пользователь контактом для папки. |
| [isFolderOwner()](#isFolderOwner--) | Получает или задает значение, указывающее, является ли пользователь владельцем папки. |
| [isFolderVisible()](#isFolderVisible--) | Получает или задает значение, указывающее, может ли пользователь просматривать папку. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDeleteItems(int value)](#setDeleteItems-int-) | Получает или задает значение, указывающее, может ли клиент удалять элементы. |
| [setEditItems(int value)](#setEditItems-int-) | Получает или задает значение, указывающее, может ли клиент редактировать элементы. |
| [setFolderContact(boolean value)](#setFolderContact-boolean-) | Получает или задает значение, указывающее, является ли пользователь контактом для папки. |
| [setFolderOwner(boolean value)](#setFolderOwner-boolean-) | Получает или задает значение, указывающее, является ли пользователь владельцем папки. |
| [setFolderVisible(boolean value)](#setFolderVisible-boolean-) | Получает или задает значение, указывающее, может ли пользователь просматривать папку. |
| [setUserInfo(ExchangeFolderUserInfo value)](#setUserInfo-com.aspose.email.ExchangeFolderUserInfo-) | Получает или задает пользователя или делегированного пользователя, имеющего разрешения доступа к папке. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### canCreateItems() {#canCreateItems--}
```
public final boolean canCreateItems()
```


Получает или задает значение, указывающее, может ли клиент создавать элементы в папке.

**Returns:**
boolean
### canCreateItems(boolean value) {#canCreateItems-boolean-}
```
public final void canCreateItems(boolean value)
```


Получает или задает значение, указывающее, может ли клиент создавать элементы в папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### canCreateSubFolders() {#canCreateSubFolders--}
```
public final boolean canCreateSubFolders()
```


Получает или задает значение, указывающее, может ли клиент создавать подпапки.

**Returns:**
boolean
### canCreateSubFolders(boolean value) {#canCreateSubFolders-boolean-}
```
public final void canCreateSubFolders(boolean value)
```


Получает или задает значение, указывающее, может ли клиент создавать подпапки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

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
### getDeleteItems() {#getDeleteItems--}
```
public final int getDeleteItems()
```


Получает или задает значение, указывающее, может ли клиент удалять элементы.

**Returns:**
int
### getEditItems() {#getEditItems--}
```
public final int getEditItems()
```


Получает или задает значение, указывающее, может ли клиент редактировать элементы.

**Returns:**
int
### getUserInfo() {#getUserInfo--}
```
public final ExchangeFolderUserInfo getUserInfo()
```


Получает или задает пользователя или делегированного пользователя, имеющего разрешения доступа к папке.

**Returns:**
[ExchangeFolderUserInfo](../../com.aspose.email/exchangefolderuserinfo)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isFolderContact() {#isFolderContact--}
```
public final boolean isFolderContact()
```


Получает или задает значение, указывающее, является ли пользователь контактом для папки.

**Returns:**
boolean
### isFolderOwner() {#isFolderOwner--}
```
public final boolean isFolderOwner()
```


Получает или задает значение, указывающее, является ли пользователь владельцем папки.

**Returns:**
boolean
### isFolderVisible() {#isFolderVisible--}
```
public final boolean isFolderVisible()
```


Получает или задает значение, указывающее, может ли пользователь просматривать папку.

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setDeleteItems(int value) {#setDeleteItems-int-}
```
public final void setDeleteItems(int value)
```


Получает или задает значение, указывающее, может ли клиент удалять элементы.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setEditItems(int value) {#setEditItems-int-}
```
public final void setEditItems(int value)
```


Получает или задает значение, указывающее, может ли клиент редактировать элементы.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setFolderContact(boolean value) {#setFolderContact-boolean-}
```
public final void setFolderContact(boolean value)
```


Получает или задает значение, указывающее, является ли пользователь контактом для папки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setFolderOwner(boolean value) {#setFolderOwner-boolean-}
```
public final void setFolderOwner(boolean value)
```


Получает или задает значение, указывающее, является ли пользователь владельцем папки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setFolderVisible(boolean value) {#setFolderVisible-boolean-}
```
public final void setFolderVisible(boolean value)
```


Получает или задает значение, указывающее, может ли пользователь просматривать папку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setUserInfo(ExchangeFolderUserInfo value) {#setUserInfo-com.aspose.email.ExchangeFolderUserInfo-}
```
public final void setUserInfo(ExchangeFolderUserInfo value)
```


Получает или задает пользователя или делегированного пользователя, имеющего разрешения доступа к папке.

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

