---
title: "AccessControlRule"
second_title: "Aspose.Email for Java API Reference"
description: "Правило контроля доступа."
type: docs
weight: 10
url: /ru/java/com.aspose.email/accesscontrolrule/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.BaseDataObject](../../com.aspose.email/basedataobject)
```
public class AccessControlRule extends BaseDataObject
```

Правило контроля доступа.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [AccessControlRule()](#AccessControlRule--) | Инициализирует новый экземпляр класса AccessControlRule. |
| [AccessControlRule(AclScope scope, int role)](#AccessControlRule-com.aspose.email.AclScope-int-) | Инициализирует новый экземпляр класса AccessControlRule. |
| [AccessControlRule(String id, AclScope scope, int role)](#AccessControlRule-java.lang.String-com.aspose.email.AclScope-int-) | Инициализирует новый экземпляр класса AccessControlRule. |
| [AccessControlRule(String id, String eTag, AclScope scope, int role)](#AccessControlRule-java.lang.String-java.lang.String-com.aspose.email.AclScope-int-) | Инициализирует новый экземпляр класса AccessControlRule. |
## Поля

| Поле | Описание |
| --- | --- |
| [ACCESS_CONTROL_RULE_KIND](#ACCESS-CONTROL-RULE-KIND) | Тип ресурса ("calendar\#calendar"). |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getETag()](#getETag--) | ETag или тег сущности — один из нескольких механизмов, которые HTTP предоставляет для проверки валидности веб‑кэша и который позволяет клиенту выполнять условные запросы. |
| [getId()](#getId--) | Идентификатор ресурса. |
| [getKind()](#getKind--) | Тип ресурса |
| [getRole()](#getRole--) | Роль, назначенная области. |
| [getScope()](#getScope--) | Область правила. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setETag(String value)](#setETag-java.lang.String-) | ETag или тег сущности — один из нескольких механизмов, которые HTTP предоставляет для проверки валидности веб‑кэша и который позволяет клиенту выполнять условные запросы. |
| [setId(String value)](#setId-java.lang.String-) | Идентификатор ресурса. |
| [setRole(int value)](#setRole-int-) | Роль, назначенная области. |
| [setScope(AclScope value)](#setScope-com.aspose.email.AclScope-) | Область правила. |
| [toString()](#toString--) | Возвращает строку, представляющую экземпляр объекта. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AccessControlRule() {#AccessControlRule--}
```
public AccessControlRule()
```


Инициализирует новый экземпляр класса AccessControlRule.

### AccessControlRule(AclScope scope, int role) {#AccessControlRule-com.aspose.email.AclScope-int-}
```
public AccessControlRule(AclScope scope, int role)
```


Инициализирует новый экземпляр класса AccessControlRule.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| scope | [AclScope](../../com.aspose.email/aclscope) | Область правила. |
| role | int | Роль, назначенная области. |

### AccessControlRule(String id, AclScope scope, int role) {#AccessControlRule-java.lang.String-com.aspose.email.AclScope-int-}
```
public AccessControlRule(String id, AclScope scope, int role)
```


Инициализирует новый экземпляр класса AccessControlRule.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор ресурса. |
| scope | [AclScope](../../com.aspose.email/aclscope) | Область правила. |
| role | int | Роль, назначенная области. |

### AccessControlRule(String id, String eTag, AclScope scope, int role) {#AccessControlRule-java.lang.String-java.lang.String-com.aspose.email.AclScope-int-}
```
public AccessControlRule(String id, String eTag, AclScope scope, int role)
```


Инициализирует новый экземпляр класса AccessControlRule.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор ресурса. |
| eTag | java.lang.String | Тег сущности |
| scope | [AclScope](../../com.aspose.email/aclscope) | Область правила. |
| role | int | Роль, назначенная области. |

### ACCESS_CONTROL_RULE_KIND {#ACCESS-CONTROL-RULE-KIND}
```
public static final String ACCESS_CONTROL_RULE_KIND
```


Тип ресурса ("calendar\#calendar").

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
### getETag() {#getETag--}
```
public String getETag()
```


ETag или тег сущности — один из нескольких механизмов, которые HTTP предоставляет для проверки валидности веб‑кэша и который позволяет клиенту выполнять условные запросы. Это делает кэши более эффективными и экономит пропускную способность, поскольку веб‑серверу не нужно отправлять полный ответ, если содержимое не изменилось. ETag также могут использоваться для оптимистичного контроля конкурентности, как способ предотвратить перезапись друг друга при одновременных обновлениях ресурса.

**Returns:**
java.lang.String
### getId() {#getId--}
```
public String getId()
```


Идентификатор ресурса.

**Returns:**
java.lang.String
### getKind() {#getKind--}
```
public String getKind()
```


Тип ресурса

**Returns:**
java.lang.String
### getRole() {#getRole--}
```
public final int getRole()
```


Роль, назначенная области.

**Returns:**
int
### getScope() {#getScope--}
```
public final AclScope getScope()
```


Область правила.

**Returns:**
[AclScope](../../com.aspose.email/aclscope)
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




### setETag(String value) {#setETag-java.lang.String-}
```
public void setETag(String value)
```


ETag или тег сущности — один из нескольких механизмов, которые HTTP предоставляет для проверки валидности веб‑кэша и который позволяет клиенту выполнять условные запросы. Это делает кэши более эффективными и экономит пропускную способность, поскольку веб‑серверу не нужно отправлять полный ответ, если содержимое не изменилось. ETag также могут использоваться для оптимистичного контроля конкурентности, как способ предотвратить перезапись друг друга при одновременных обновлениях ресурса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setId(String value) {#setId-java.lang.String-}
```
public void setId(String value)
```


Идентификатор ресурса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setRole(int value) {#setRole-int-}
```
public final void setRole(int value)
```


Роль, назначенная области.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setScope(AclScope value) {#setScope-com.aspose.email.AclScope-}
```
public final void setScope(AclScope value)
```


Область правила.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [AclScope](../../com.aspose.email/aclscope) |  |

### toString() {#toString--}
```
public String toString()
```


Возвращает строку, представляющую экземпляр объекта.

**Returns:**
java.lang.String — возвращает строку, представляющую экземпляр объекта.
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

