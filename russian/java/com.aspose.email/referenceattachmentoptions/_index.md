---
title: "ReferenceAttachmentOptions"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет параметры конфигурации для добавления ссылочного вложения к сообщению MAPI."
type: docs
weight: 623
url: /ru/java/com.aspose.email/referenceattachmentoptions/
---

**Inheritance:**
java.lang.Object
```
public class ReferenceAttachmentOptions
```

Представляет параметры конфигурации для добавления ссылочного вложения к сообщению MAPI.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ReferenceAttachmentOptions(String sharedLink, String url, String providerName)](#ReferenceAttachmentOptions-java.lang.String-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса [ReferenceAttachmentOptions](../../com.aspose.email/referenceattachmentoptions) с указанной общей ссылкой, URL и именем провайдера. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getOriginalPermissionType()](#getOriginalPermissionType--) | Получает или задает оригинальный тип разрешения для ссылочного вложения. |
| [getPermissionType()](#getPermissionType--) | Получает или задает тип разрешения для вложения ссылки. |
| [getPreviewUrl()](#getPreviewUrl--) | Получает или задает URL предварительного просмотра вложения ссылки. |
| [getProviderEndpointUrl()](#getProviderEndpointUrl--) | Получает или задает URL конечной точки поставщика. |
| [getProviderName()](#getProviderName--) | Получает или задает имя поставщика для вложения ссылки. |
| [getSharedLink()](#getSharedLink--) | Получает или задает общую ссылку вложения ссылки. |
| [getThumbnailUrl()](#getThumbnailUrl--) | Получает или задает URL миниатюры вложения ссылки. |
| [getUrl()](#getUrl--) | Получает или задает прямой URL для доступа к вложению ссылки. |
| [hashCode()](#hashCode--) |  |
| [isFolder()](#isFolder--) | Получает или задает значение, указывающее, является ли вложение ссылки папкой. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFolder(boolean value)](#setFolder-boolean-) | Получает или задает значение, указывающее, является ли вложение ссылки папкой. |
| [setOriginalPermissionType(int value)](#setOriginalPermissionType-int-) | Получает или задает оригинальный тип разрешения для ссылочного вложения. |
| [setPermissionType(int value)](#setPermissionType-int-) | Получает или задает тип разрешения для вложения ссылки. |
| [setPreviewUrl(String value)](#setPreviewUrl-java.lang.String-) | Получает или задает URL предварительного просмотра вложения ссылки. |
| [setProviderEndpointUrl(String value)](#setProviderEndpointUrl-java.lang.String-) | Получает или задает URL конечной точки поставщика. |
| [setProviderName(String value)](#setProviderName-java.lang.String-) | Получает или задает имя поставщика для вложения ссылки. |
| [setSharedLink(String value)](#setSharedLink-java.lang.String-) | Получает или задает общую ссылку вложения ссылки. |
| [setThumbnailUrl(String value)](#setThumbnailUrl-java.lang.String-) | Получает или задает URL миниатюры вложения ссылки. |
| [setUrl(String value)](#setUrl-java.lang.String-) | Получает или задает прямой URL для доступа к вложению ссылки. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ReferenceAttachmentOptions(String sharedLink, String url, String providerName) {#ReferenceAttachmentOptions-java.lang.String-java.lang.String-java.lang.String-}
```
public ReferenceAttachmentOptions(String sharedLink, String url, String providerName)
```


Инициализирует новый экземпляр класса [ReferenceAttachmentOptions](../../com.aspose.email/referenceattachmentoptions) с указанной общей ссылкой, URL и именем провайдера.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sharedLink | java.lang.String | Общая ссылка вложения ссылки. |
| url | java.lang.String | Прямой URL для доступа к вложению ссылки. |
| providerName | java.lang.String | Имя поставщика для вложения ссылки. |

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
### getOriginalPermissionType() {#getOriginalPermissionType--}
```
public final int getOriginalPermissionType()
```


Получает или задает исходный тип разрешения для вложения ссылки. Используется для указания исходного уровня разрешения до любых изменений. Значение по умолчанию — **None**.

**Returns:**
int
### getPermissionType() {#getPermissionType--}
```
public final int getPermissionType()
```


Получает или задает тип разрешения для вложения ссылки. Указывает уровень предоставленного доступа. Значение по умолчанию — **AnyoneCanEdit**.

**Returns:**
int
### getPreviewUrl() {#getPreviewUrl--}
```
public final String getPreviewUrl()
```


Получает или задает URL предварительного просмотра вложения ссылки. Этот URL может использоваться для создания предварительного просмотра ресурса, если это поддерживается поставщиком. Значение по умолчанию — **Empty**.

**Returns:**
java.lang.String
### getProviderEndpointUrl() {#getProviderEndpointUrl--}
```
public final String getProviderEndpointUrl()
```


Получает или задает URL конечной точки поставщика. Обычно используется для указания базового URL API облачного поставщика. Значение по умолчанию — **Empty**.

**Returns:**
java.lang.String
### getProviderName() {#getProviderName--}
```
public final String getProviderName()
```


Получает или задает имя поставщика для вложения ссылки. Примеры включают "GoogleDrive", "OneDrive" и т.д.

**Returns:**
java.lang.String
### getSharedLink() {#getSharedLink--}
```
public final String getSharedLink()
```


Получает или задает общую ссылку вложения ссылки. Это URL к общему ресурсу, например файлу в облачном хранилище.

**Returns:**
java.lang.String
### getThumbnailUrl() {#getThumbnailUrl--}
```
public final String getThumbnailUrl()
```


Получает или задает URL миниатюры вложения ссылки. URL указывает на изображение миниатюры ресурса для визуального представления. Значение по умолчанию — **Empty**.

**Returns:**
java.lang.String
### getUrl() {#getUrl--}
```
public final String getUrl()
```


Получает или задает прямой URL для доступа к вложению ссылки. Он может указывать на конкретный ресурс в интерфейсе поставщика.

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isFolder() {#isFolder--}
```
public final boolean isFolder()
```


Получает или задает значение, указывающее, является ли вложение ссылки папкой. Значение по умолчанию — **false**.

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




### setFolder(boolean value) {#setFolder-boolean-}
```
public final void setFolder(boolean value)
```


Получает или задает значение, указывающее, является ли вложение ссылки папкой. Значение по умолчанию — **false**.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setOriginalPermissionType(int value) {#setOriginalPermissionType-int-}
```
public final void setOriginalPermissionType(int value)
```


Получает или задает исходный тип разрешения для вложения ссылки. Используется для указания исходного уровня разрешения до любых изменений. Значение по умолчанию — **None**.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setPermissionType(int value) {#setPermissionType-int-}
```
public final void setPermissionType(int value)
```


Получает или задает тип разрешения для вложения ссылки. Указывает уровень предоставленного доступа. Значение по умолчанию — **AnyoneCanEdit**.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setPreviewUrl(String value) {#setPreviewUrl-java.lang.String-}
```
public final void setPreviewUrl(String value)
```


Получает или задает URL предварительного просмотра вложения ссылки. Этот URL может использоваться для создания предварительного просмотра ресурса, если это поддерживается поставщиком. Значение по умолчанию — **Empty**.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setProviderEndpointUrl(String value) {#setProviderEndpointUrl-java.lang.String-}
```
public final void setProviderEndpointUrl(String value)
```


Получает или задает URL конечной точки поставщика. Обычно используется для указания базового URL API облачного поставщика. Значение по умолчанию — **Empty**.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setProviderName(String value) {#setProviderName-java.lang.String-}
```
public final void setProviderName(String value)
```


Получает или задает имя поставщика для вложения ссылки. Примеры включают "GoogleDrive", "OneDrive" и т.д.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setSharedLink(String value) {#setSharedLink-java.lang.String-}
```
public final void setSharedLink(String value)
```


Получает или задает общую ссылку вложения ссылки. Это URL к общему ресурсу, например файлу в облачном хранилище.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setThumbnailUrl(String value) {#setThumbnailUrl-java.lang.String-}
```
public final void setThumbnailUrl(String value)
```


Получает или задает URL миниатюры вложения ссылки. URL указывает на изображение миниатюры ресурса для визуального представления. Значение по умолчанию — **Empty**.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setUrl(String value) {#setUrl-java.lang.String-}
```
public final void setUrl(String value)
```


Получает или задает прямой URL для доступа к вложению ссылки. Он может указывать на конкретный ресурс в интерфейсе поставщика.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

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

