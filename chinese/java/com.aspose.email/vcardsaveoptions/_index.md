---
title: "VCardSaveOptions"
second_title: "Aspose.Email for Java API 参考"
description: "表示 vCard 保存选项"
type: docs
weight: 749
url: /zh/java/com.aspose.email/vcardsaveoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.ContactSaveOptions](../../com.aspose.email/contactsaveoptions)
```
public final class VCardSaveOptions extends ContactSaveOptions
```

表示 vCard 保存选项
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [VCardSaveOptions()](#VCardSaveOptions--) | 初始化 [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) 类的新实例 |
| [VCardSaveOptions(int version, boolean useExtensions)](#VCardSaveOptions-int-boolean-) | 初始化 [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) 类的新实例 |
| [VCardSaveOptions(int version)](#VCardSaveOptions-int-) | 初始化 [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) 类的新实例 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDefault()](#getDefault--) | 获取默认的 [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) |
| [getPreferredTextEncoding()](#getPreferredTextEncoding--) | 获取或设置用于保存 Contact 的 Encoding。 |
| [getSaveFormat()](#getSaveFormat--) | 获取保存格式 |
| [getUseExtensions()](#getUseExtensions--) | 获取或设置一个值，指示是否可以使用扩展类型 |
| [getVersion()](#getVersion--) | 获取或设置 vCard 版本。如果 ContactSaveFormat 设置为 VCard，则此属性有意义。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setPreferredTextEncoding(Charset value)](#setPreferredTextEncoding-java.nio.charset.Charset-) | 获取或设置用于保存 Contact 的 Encoding。 |
| [setUseExtensions(boolean value)](#setUseExtensions-boolean-) | 获取或设置一个值，指示是否可以使用扩展类型 |
| [setVersion(int value)](#setVersion-int-) | 获取或设置 vCard 版本。如果 ContactSaveFormat 设置为 VCard，则此属性有意义。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardSaveOptions() {#VCardSaveOptions--}
```
public VCardSaveOptions()
```


初始化 [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) 类的新实例

### VCardSaveOptions(int version, boolean useExtensions) {#VCardSaveOptions-int-boolean-}
```
public VCardSaveOptions(int version, boolean useExtensions)
```


初始化 [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| version | int | vCard 版本 |
| useExtensions | boolean | 指示是否可以使用扩展类型。 |

### VCardSaveOptions(int version) {#VCardSaveOptions-int-}
```
public VCardSaveOptions(int version)
```


初始化 [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| version | int | vCard 版本 |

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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDefault() {#getDefault--}
```
public static VCardSaveOptions getDefault()
```


获取默认的 [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions)

**Returns:**
[VCardSaveOptions](../../com.aspose.email/vcardsaveoptions)
### getPreferredTextEncoding() {#getPreferredTextEncoding--}
```
public final Charset getPreferredTextEncoding()
```


获取或设置用于保存 Contact 的 Encoding。

**Returns:**
java.nio.charset.Charset
### getSaveFormat() {#getSaveFormat--}
```
public final int getSaveFormat()
```


获取保存格式

**Returns:**
int
### getUseExtensions() {#getUseExtensions--}
```
public final boolean getUseExtensions()
```


获取或设置一个值，指示是否可以使用扩展类型

**Returns:**
boolean
### getVersion() {#getVersion--}
```
public final int getVersion()
```


获取或设置 vCard 版本。如果 ContactSaveFormat 设置为 VCard，则此属性有意义。

**Returns:**
int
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




### setPreferredTextEncoding(Charset value) {#setPreferredTextEncoding-java.nio.charset.Charset-}
```
public final void setPreferredTextEncoding(Charset value)
```


获取或设置用于保存 Contact 的 Encoding。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.nio.charset.Charset |  |

### setUseExtensions(boolean value) {#setUseExtensions-boolean-}
```
public final void setUseExtensions(boolean value)
```


获取或设置一个值，指示是否可以使用扩展类型

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setVersion(int value) {#setVersion-int-}
```
public final void setVersion(int value)
```


获取或设置 vCard 版本。如果 ContactSaveFormat 设置为 VCard，则此属性有意义。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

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

