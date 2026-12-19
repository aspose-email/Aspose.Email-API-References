---
title: "GraphNotebook"
second_title: "Aspose.Email for Java API Reference"
description: "... Блокнот OneNote."
type: docs
weight: 295
url: /ru/java/com.aspose.email/graphnotebook/
---

**Inheritance:**
java.lang.Object
```
public class GraphNotebook
```

[...][] A OneNote notebook.


[...]: https://docs.microsoft.com/en-us/graph/api/resources/notebook?view=graph-rest-1.0
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [GraphNotebook()](#GraphNotebook--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [fromJsonArray(JSONObject jsonValue, int resource, String resourceId)](#fromJsonArray-com.aspose.json.JSONObject-int-java.lang.String-) |  |
| [getClass()](#getClass--) |  |
| [getCreatedBy()](#getCreatedBy--) | Идентичность пользователя, устройства и приложения, создавших элемент. |
| [getCreatedDateTime()](#getCreatedDateTime--) | Дата и время создания блокнота. |
| [getDisplayName()](#getDisplayName--) | Имя блокнота. |
| [getId()](#getId--) | Уникальный идентификатор блокнота. |
| [getLastModifiedBy()](#getLastModifiedBy--) | Идентичность пользователя, устройства и приложения, создавших элемент. |
| [getLastModifiedDateTime()](#getLastModifiedDateTime--) | Дата и время последнего изменения блокнота. |
| [getLinks()](#getLinks--) | Ссылки для открытия блокнота. |
| [getSectionGroupsUrl()](#getSectionGroupsUrl--) | URL‑адрес свойства навигации sectionGroups, который возвращает все группы разделов в блокноте. |
| [getSectionsUrl()](#getSectionsUrl--) | URL‑адрес свойства навигации sections, который возвращает все разделы в блокноте. |
| [getSelf()](#getSelf--) | Конечная точка, где можно получить детали о блокноте. |
| [getUserRole()](#getUserRole--) | Возможные значения: Owner, Contributor, Reader, None. |
| [hashCode()](#hashCode--) |  |
| [isDefault()](#isDefault--) | Указывает, является ли это блокнотом по умолчанию у пользователя. |
| [isShared()](#isShared--) | Указывает, является ли блокнот общим. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDisplayName(String value)](#setDisplayName-java.lang.String-) | Имя блокнота. |
| [setLinks(GraphNotebookLinks value)](#setLinks-com.aspose.email.GraphNotebookLinks-) | Ссылки для открытия блокнота. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GraphNotebook() {#GraphNotebook--}
```
public GraphNotebook()
```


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
### fromJsonArray(JSONObject jsonValue, int resource, String resourceId) {#fromJsonArray-com.aspose.json.JSONObject-int-java.lang.String-}
```
public static GraphNotebookCollection fromJsonArray(JSONObject jsonValue, int resource, String resourceId)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| jsonValue | com.aspose.json.JSONObject |  |
| resource | int |  |
| resourceId | java.lang.String |  |

**Returns:**
[GraphNotebookCollection](../../com.aspose.email/graphnotebookcollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCreatedBy() {#getCreatedBy--}
```
public final GraphIdentitySet getCreatedBy()
```


Идентификатор пользователя, устройства и приложения, создавших элемент. Только для чтения.

**Returns:**
[GraphIdentitySet](../../com.aspose.email/graphidentityset)
### getCreatedDateTime() {#getCreatedDateTime--}
```
public final System.DateTimeOffset getCreatedDateTime()
```


Дата и время создания блокнота. Метка времени представляет информацию о дате и времени в формате ISO 8601 и всегда указана во времени UTC. Например, полночь UTC 1 января 2014 года выглядит так: '2014-01-01T00:00:00Z'. Только для чтения.

**Returns:**
com.aspose.ms.System.DateTimeOffset
### getDisplayName() {#getDisplayName--}
```
public final String getDisplayName()
```


Имя блокнота.

**Returns:**
java.lang.String
### getId() {#getId--}
```
public final String getId()
```


Уникальный идентификатор блокнота. Только для чтения.

**Returns:**
java.lang.String
### getLastModifiedBy() {#getLastModifiedBy--}
```
public final GraphIdentitySet getLastModifiedBy()
```


Идентификатор пользователя, устройства и приложения, создавших элемент. Только для чтения.

**Returns:**
[GraphIdentitySet](../../com.aspose.email/graphidentityset)
### getLastModifiedDateTime() {#getLastModifiedDateTime--}
```
public final System.DateTimeOffset getLastModifiedDateTime()
```


Дата и время последнего изменения блокнота. Метка времени представляет информацию о дате и времени в формате ISO 8601 и всегда указана во времени UTC. Например, полночь UTC 1 января 2014 года выглядит так: '2014-01-01T00:00:00Z'. Только для чтения.

**Returns:**
com.aspose.ms.System.DateTimeOffset
### getLinks() {#getLinks--}
```
public final GraphNotebookLinks getLinks()
```


Ссылки для открытия блокнота. Ссылка oneNoteClientURL открывает блокнот в нативном клиенте OneNote, если он установлен. Ссылка oneNoteWebURL открывает блокнот в OneNote в вебе.

**Returns:**
[GraphNotebookLinks](../../com.aspose.email/graphnotebooklinks)
### getSectionGroupsUrl() {#getSectionGroupsUrl--}
```
public final String getSectionGroupsUrl()
```


URL‑адрес свойства навигации sectionGroups, который возвращает все группы разделов в блокноте. Только для чтения.

**Returns:**
java.lang.String
### getSectionsUrl() {#getSectionsUrl--}
```
public final String getSectionsUrl()
```


URL‑адрес свойства навигации sections, который возвращает все разделы в блокноте. Только для чтения.

**Returns:**
java.lang.String
### getSelf() {#getSelf--}
```
public final String getSelf()
```


Конечная точка, где можно получить детали о блокноте. Только для чтения.

**Returns:**
java.lang.String
### getUserRole() {#getUserRole--}
```
public final int getUserRole()
```


Возможные значения: Owner, Contributor, Reader, None. Owner представляет доступ уровня владельца к блокноту. Contributor представляет доступ для чтения/записи к блокноту. Reader представляет доступ только для чтения к блокноту. Только для чтения.

**Returns:**
int
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isDefault() {#isDefault--}
```
public final Boolean isDefault()
```


Указывает, является ли это блокнотом по умолчанию у пользователя. Только для чтения.

**Returns:**
java.lang.Boolean
### isShared() {#isShared--}
```
public final Boolean isShared()
```


Указывает, является ли блокнот общим. Если true, содержимое блокнота может быть видно людям, отличным от владельца. Только для чтения.

**Returns:**
java.lang.Boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setDisplayName(String value) {#setDisplayName-java.lang.String-}
```
public final void setDisplayName(String value)
```


Имя блокнота.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setLinks(GraphNotebookLinks value) {#setLinks-com.aspose.email.GraphNotebookLinks-}
```
public final void setLinks(GraphNotebookLinks value)
```


Ссылки для открытия блокнота. Ссылка oneNoteClientURL открывает блокнот в нативном клиенте OneNote, если он установлен. Ссылка oneNoteWebURL открывает блокнот в OneNote в вебе.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [GraphNotebookLinks](../../com.aspose.email/graphnotebooklinks) |  |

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

