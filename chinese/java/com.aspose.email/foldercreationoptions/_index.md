---
title: "FolderCreationOptions"
second_title: "Aspose.Email for Java API 参考"
description: "表示在 Outlook PST 邮件存储中创建子文件夹的选项。"
type: docs
weight: 256
url: /zh/java/com.aspose.email/foldercreationoptions/
---

**Inheritance:**
java.lang.Object
```
public class FolderCreationOptions
```

表示在 Outlook PST 邮件存储中创建子文件夹的选项。此类用作配置与子文件夹创建相关的特定设置的容器。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [FolderCreationOptions()](#FolderCreationOptions--) | 使用默认值初始化 [FolderCreationOptions](../../com.aspose.email/foldercreationoptions) 类的新实例。 |
| [FolderCreationOptions(boolean createHierarchy, boolean allowNameCaseDifference)](#FolderCreationOptions-boolean-boolean-) | 使用指定的参数初始化 [FolderCreationOptions](../../com.aspose.email/foldercreationoptions) 类的新实例。 |
| [FolderCreationOptions(boolean createHierarchy, boolean allowNameCaseDifference, String containerClass)](#FolderCreationOptions-boolean-boolean-java.lang.String-) | 使用指定的参数初始化 [FolderCreationOptions](../../com.aspose.email/foldercreationoptions) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAllowNameCaseDifference()](#getAllowNameCaseDifference--) | 获取或设置一个值，指示在比较文件夹名称时是否允许名称大小写的差异。 |
| [getClass()](#getClass--) |  |
| [getContainerClass()](#getContainerClass--) | 获取或设置新子文件夹的容器类。 |
| [getCreateHierarchy()](#getCreateHierarchy--) | 获取或设置一个值，指示是否创建父文件夹的层次结构。 |
| [getEnforceContainerClassMatching()](#getEnforceContainerClassMatching--) | 获取或设置一个值，指示是否强制执行容器类检查。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAllowNameCaseDifference(boolean value)](#setAllowNameCaseDifference-boolean-) | 获取或设置一个值，指示在比较文件夹名称时是否允许名称大小写的差异。 |
| [setContainerClass(String value)](#setContainerClass-java.lang.String-) | 获取或设置新子文件夹的容器类。 |
| [setCreateHierarchy(boolean value)](#setCreateHierarchy-boolean-) | 获取或设置一个值，指示是否创建父文件夹的层次结构。 |
| [setEnforceContainerClassMatching(boolean value)](#setEnforceContainerClassMatching-boolean-) | 获取或设置一个值，指示是否强制执行容器类检查。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FolderCreationOptions() {#FolderCreationOptions--}
```
public FolderCreationOptions()
```


使用默认值初始化 [FolderCreationOptions](../../com.aspose.email/foldercreationoptions) 类的新实例。

### FolderCreationOptions(boolean createHierarchy, boolean allowNameCaseDifference) {#FolderCreationOptions-boolean-boolean-}
```
public FolderCreationOptions(boolean createHierarchy, boolean allowNameCaseDifference)
```


使用指定的参数初始化 [FolderCreationOptions](../../com.aspose.email/foldercreationoptions) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| createHierarchy | boolean | 一个值，指示如果父文件夹不存在是否创建其层次结构。 |
| allowNameCaseDifference | boolean | 一个值，指示在比较文件夹名称时是否允许名称大小写的差异。 |

### FolderCreationOptions(boolean createHierarchy, boolean allowNameCaseDifference, String containerClass) {#FolderCreationOptions-boolean-boolean-java.lang.String-}
```
public FolderCreationOptions(boolean createHierarchy, boolean allowNameCaseDifference, String containerClass)
```


使用指定的参数初始化 [FolderCreationOptions](../../com.aspose.email/foldercreationoptions) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| createHierarchy | boolean | 一个值，指示如果父文件夹不存在是否创建其层次结构。 |
| allowNameCaseDifference | boolean | 一个值，指示在比较文件夹名称时是否允许名称大小写的差异。 |
| containerClass | java.lang.String | 新子文件夹的容器类。 |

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
### getAllowNameCaseDifference() {#getAllowNameCaseDifference--}
```
public final boolean getAllowNameCaseDifference()
```


获取或设置一个值，指示在比较文件夹名称时是否允许名称大小写的差异。

值： true 表示在比较文件夹名称时应允许名称大小写的差异；否则为 false。默认值为 false。

--------------------

如果在添加新文件夹时已存在同名文件夹，并且 AllowNameCaseDifference (\\#getAllowNameCaseDifference.getAllowNameCaseDifference/\\#setAllowNameCaseDifference(boolean).setAllowNameCaseDifference(boolean)) 设置为 true，则即使大小写不同，文件夹名称也会被视为不同。在这种情况下，不会抛出异常，文件夹将被添加。当 AllowNameCaseDifference (\\#getAllowNameCaseDifference.getAllowNameCaseDifference/\\#setAllowNameCaseDifference(boolean).setAllowNameCaseDifference(boolean)) 设置为 false 时，比较将不区分大小写，文件夹创建操作会将名称相同但大小写不同的文件夹视为重复，并抛出 InvalidOperationException，以指示已存在具有指定名称的文件夹。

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


获取或设置新子文件夹的容器类。

--------------------

容器类表示新子文件夹的消息类。默认值为 \"IPF.Note\"。

**Returns:**
java.lang.String
### getCreateHierarchy() {#getCreateHierarchy--}
```
public final boolean getCreateHierarchy()
```


获取或设置一个值，指示是否创建父文件夹的层次结构。

值： true 表示应创建父文件夹的层次结构。在这种情况下，要创建的子文件夹名称被视为路径； false 表示仅创建具有指定名称的子文件夹。默认值为 false。

--------------------

指定子文件夹路径时，请使用反斜杠 (\\\\) 作为文件夹名称之间的分隔符。例如，\"parent1\\\\parent2\\\\subfolder\"。

**Returns:**
boolean
### getEnforceContainerClassMatching() {#getEnforceContainerClassMatching--}
```
public final boolean getEnforceContainerClassMatching()
```


获取或设置一个值，指示是否强制执行容器类检查。

值： True 表示应强制执行容器类检查；否则为 false。默认值为 false。

--------------------

指定是否强制检查要添加的文件夹的容器类是否与父文件夹的容器类匹配。如果设置为 true，则当容器类不匹配时会抛出异常。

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


获取或设置一个值，指示在比较文件夹名称时是否允许名称大小写的差异。

值： true 表示在比较文件夹名称时应允许名称大小写的差异；否则为 false。默认值为 false。

--------------------

如果在添加新文件夹时已存在同名文件夹，并且 AllowNameCaseDifference (\\#getAllowNameCaseDifference.getAllowNameCaseDifference/\\#setAllowNameCaseDifference(boolean).setAllowNameCaseDifference(boolean)) 设置为 true，则即使大小写不同，文件夹名称也会被视为不同。在这种情况下，不会抛出异常，文件夹将被添加。当 AllowNameCaseDifference (\\#getAllowNameCaseDifference.getAllowNameCaseDifference/\\#setAllowNameCaseDifference(boolean).setAllowNameCaseDifference(boolean)) 设置为 false 时，比较将不区分大小写，文件夹创建操作会将名称相同但大小写不同的文件夹视为重复，并抛出 InvalidOperationException，以指示已存在具有指定名称的文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setContainerClass(String value) {#setContainerClass-java.lang.String-}
```
public final void setContainerClass(String value)
```


获取或设置新子文件夹的容器类。

--------------------

容器类表示新子文件夹的消息类。默认值为 \"IPF.Note\"。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setCreateHierarchy(boolean value) {#setCreateHierarchy-boolean-}
```
public final void setCreateHierarchy(boolean value)
```


获取或设置一个值，指示是否创建父文件夹的层次结构。

值： true 表示应创建父文件夹的层次结构。在这种情况下，要创建的子文件夹名称被视为路径； false 表示仅创建具有指定名称的子文件夹。默认值为 false。

--------------------

指定子文件夹路径时，请使用反斜杠 (\\\\) 作为文件夹名称之间的分隔符。例如，\"parent1\\\\parent2\\\\subfolder\"。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setEnforceContainerClassMatching(boolean value) {#setEnforceContainerClassMatching-boolean-}
```
public final void setEnforceContainerClassMatching(boolean value)
```


获取或设置一个值，指示是否强制执行容器类检查。

值： True 表示应强制执行容器类检查；否则为 false。默认值为 false。

--------------------

指定是否强制检查要添加的文件夹的容器类是否与父文件夹的容器类匹配。如果设置为 true，则当容器类不匹配时会抛出异常。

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

