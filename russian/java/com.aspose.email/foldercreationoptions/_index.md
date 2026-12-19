---
title: "FolderCreationOptions"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет параметры для создания подпапки в хранилище сообщений Outlook PST."
type: docs
weight: 256
url: /ru/java/com.aspose.email/foldercreationoptions/
---

**Inheritance:**
java.lang.Object
```
public class FolderCreationOptions
```

Представляет параметры для создания подпапки в хранилище сообщений Outlook PST. Этот класс служит контейнером для настройки конкретных параметров, связанных с созданием подпапок.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [FolderCreationOptions()](#FolderCreationOptions--) | Инициализирует новый экземпляр класса [FolderCreationOptions](../../com.aspose.email/foldercreationoptions) со значениями по умолчанию. |
| [FolderCreationOptions(boolean createHierarchy, boolean allowNameCaseDifference)](#FolderCreationOptions-boolean-boolean-) | Инициализирует новый экземпляр класса [FolderCreationOptions](../../com.aspose.email/foldercreationoptions) с указанными параметрами. |
| [FolderCreationOptions(boolean createHierarchy, boolean allowNameCaseDifference, String containerClass)](#FolderCreationOptions-boolean-boolean-java.lang.String-) | Инициализирует новый экземпляр класса [FolderCreationOptions](../../com.aspose.email/foldercreationoptions) с указанными параметрами. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAllowNameCaseDifference()](#getAllowNameCaseDifference--) | Получает или задает значение, указывающее, разрешать ли различие в регистре имен при сравнении имен папок. |
| [getClass()](#getClass--) |  |
| [getContainerClass()](#getContainerClass--) | Получает или задает класс контейнера для новой подпапки. |
| [getCreateHierarchy()](#getCreateHierarchy--) | Получает или задает значение, указывающее, создавать ли иерархию родительских папок. |
| [getEnforceContainerClassMatching()](#getEnforceContainerClassMatching--) | Получает или задает значение, указывающее, применять ли проверку класса контейнера. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAllowNameCaseDifference(boolean value)](#setAllowNameCaseDifference-boolean-) | Получает или задает значение, указывающее, разрешать ли различие в регистре имен при сравнении имен папок. |
| [setContainerClass(String value)](#setContainerClass-java.lang.String-) | Получает или задает класс контейнера для новой подпапки. |
| [setCreateHierarchy(boolean value)](#setCreateHierarchy-boolean-) | Получает или задает значение, указывающее, создавать ли иерархию родительских папок. |
| [setEnforceContainerClassMatching(boolean value)](#setEnforceContainerClassMatching-boolean-) | Получает или задает значение, указывающее, применять ли проверку класса контейнера. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FolderCreationOptions() {#FolderCreationOptions--}
```
public FolderCreationOptions()
```


Инициализирует новый экземпляр класса [FolderCreationOptions](../../com.aspose.email/foldercreationoptions) со значениями по умолчанию.

### FolderCreationOptions(boolean createHierarchy, boolean allowNameCaseDifference) {#FolderCreationOptions-boolean-boolean-}
```
public FolderCreationOptions(boolean createHierarchy, boolean allowNameCaseDifference)
```


Инициализирует новый экземпляр класса [FolderCreationOptions](../../com.aspose.email/foldercreationoptions) с указанными параметрами.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| createHierarchy | boolean | Значение, указывающее, создавать ли иерархию родительских папок, если они не существуют. |
| allowNameCaseDifference | boolean | Значение, указывающее, разрешать ли различие в регистре имен при сравнении имен папок. |

### FolderCreationOptions(boolean createHierarchy, boolean allowNameCaseDifference, String containerClass) {#FolderCreationOptions-boolean-boolean-java.lang.String-}
```
public FolderCreationOptions(boolean createHierarchy, boolean allowNameCaseDifference, String containerClass)
```


Инициализирует новый экземпляр класса [FolderCreationOptions](../../com.aspose.email/foldercreationoptions) с указанными параметрами.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| createHierarchy | boolean | Значение, указывающее, создавать ли иерархию родительских папок, если они не существуют. |
| allowNameCaseDifference | boolean | Значение, указывающее, разрешать ли различие в регистре имен при сравнении имен папок. |
| containerClass | java.lang.String | Класс контейнера для новой подпапки. |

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
### getAllowNameCaseDifference() {#getAllowNameCaseDifference--}
```
public final boolean getAllowNameCaseDifference()
```


Получает или задает значение, указывающее, разрешать ли различие в регистре имен при сравнении имен папок.

Значение:  true  если различие в регистре имен должно быть разрешено при сравнении имен папок; иначе  false . Значение по умолчанию —  false .

--------------------

Если при добавлении новой папки уже существует папка с тем же именем и параметр AllowNameCaseDifference (\\#getAllowNameCaseDifference.getAllowNameCaseDifference/\\#setAllowNameCaseDifference(boolean).setAllowNameCaseDifference(boolean)) установлен в  true , имена папок будут рассматриваться как разные, даже если регистр отличается. В этом случае исключение не будет выброшено, и папка будет добавлена. Когда параметр AllowNameCaseDifference (\\#getAllowNameCaseDifference.getAllowNameCaseDifference/\\#setAllowNameCaseDifference(boolean).setAllowNameCaseDifference(boolean)) установлен в  false , сравнение будет нечувствительным к регистру, и операция создания папки будет рассматривать папки с одинаковым именем, но разным регистром, как дубликаты, бросая InvalidOperationException, указывающий, что папка с указанным именем уже существует.

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getContainerClass() {#getContainerClass--}
```
public final String getContainerClass()
```


Получает или задает класс контейнера для новой подпапки.

--------------------

Класс контейнера представляет класс сообщения новой подпапки. Значение по умолчанию — "IPF.Note".

**Returns:**
java.lang.String
### getCreateHierarchy() {#getCreateHierarchy--}
```
public final boolean getCreateHierarchy()
```


Получает или задает значение, указывающее, создавать ли иерархию родительских папок.

Значение:  true  если должна быть создана иерархия родительских папок. В этом случае имя создаваемой подпапки рассматривается как путь;  false  если должна быть создана только подпапка с указанным именем. Значение по умолчанию —  false .

--------------------

При указании пути к подпапке используйте обратный слеш (\\) в качестве разделителя между именами папок. Например, "parent1\\parent2\\subfolder".

**Returns:**
boolean
### getEnforceContainerClassMatching() {#getEnforceContainerClassMatching--}
```
public final boolean getEnforceContainerClassMatching()
```


Получает или задает значение, указывающее, применять ли проверку класса контейнера.

Значение: True если проверка класса контейнера должна быть принудительной; иначе false. По умолчанию false.

--------------------

Указывает, следует ли принудительно проверять класс контейнера добавляемой папки относительно класса контейнера родительской папки. Если установить значение true, будет выброшено исключение, если классы контейнеров не совпадают.

**Returns:**
boolean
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




### setAllowNameCaseDifference(boolean value) {#setAllowNameCaseDifference-boolean-}
```
public final void setAllowNameCaseDifference(boolean value)
```


Получает или задает значение, указывающее, разрешать ли различие в регистре имен при сравнении имен папок.

Значение:  true  если различие в регистре имен должно быть разрешено при сравнении имен папок; иначе  false . Значение по умолчанию —  false .

--------------------

Если при добавлении новой папки уже существует папка с тем же именем и параметр AllowNameCaseDifference (\\#getAllowNameCaseDifference.getAllowNameCaseDifference/\\#setAllowNameCaseDifference(boolean).setAllowNameCaseDifference(boolean)) установлен в  true , имена папок будут рассматриваться как разные, даже если регистр отличается. В этом случае исключение не будет выброшено, и папка будет добавлена. Когда параметр AllowNameCaseDifference (\\#getAllowNameCaseDifference.getAllowNameCaseDifference/\\#setAllowNameCaseDifference(boolean).setAllowNameCaseDifference(boolean)) установлен в  false , сравнение будет нечувствительным к регистру, и операция создания папки будет рассматривать папки с одинаковым именем, но разным регистром, как дубликаты, бросая InvalidOperationException, указывающий, что папка с указанным именем уже существует.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setContainerClass(String value) {#setContainerClass-java.lang.String-}
```
public final void setContainerClass(String value)
```


Получает или задает класс контейнера для новой подпапки.

--------------------

Класс контейнера представляет класс сообщения новой подпапки. Значение по умолчанию — "IPF.Note".

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setCreateHierarchy(boolean value) {#setCreateHierarchy-boolean-}
```
public final void setCreateHierarchy(boolean value)
```


Получает или задает значение, указывающее, создавать ли иерархию родительских папок.

Значение:  true  если должна быть создана иерархия родительских папок. В этом случае имя создаваемой подпапки рассматривается как путь;  false  если должна быть создана только подпапка с указанным именем. Значение по умолчанию —  false .

--------------------

При указании пути к подпапке используйте обратный слеш (\\) в качестве разделителя между именами папок. Например, "parent1\\parent2\\subfolder".

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setEnforceContainerClassMatching(boolean value) {#setEnforceContainerClassMatching-boolean-}
```
public final void setEnforceContainerClassMatching(boolean value)
```


Получает или задает значение, указывающее, применять ли проверку класса контейнера.

Значение: True если проверка класса контейнера должна быть принудительной; иначе false. По умолчанию false.

--------------------

Указывает, следует ли принудительно проверять класс контейнера добавляемой папки относительно класса контейнера родительской папки. Если установить значение true, будет выброшено исключение, если классы контейнеров не совпадают.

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

