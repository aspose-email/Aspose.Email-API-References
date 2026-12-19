---
title: "MapiDistributionListMember"
second_title: "Aspose.Email for Java API 参考"
description: "表示个人分发列表的成员。"
type: docs
weight: 456
url: /zh/java/com.aspose.email/mapidistributionlistmember/
---

**Inheritance:**
java.lang.Object
```
public final class MapiDistributionListMember
```

表示个人分发列表的成员。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [MapiDistributionListMember(String displayName, String emailAddress)](#MapiDistributionListMember-java.lang.String-java.lang.String-) | 初始化一个新的 [MapiDistributionListMember](../../com.aspose.email/mapidistributionlistmember) 类的实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAddressType()](#getAddressType--) | 获取或设置收件人的电子邮件地址类型。 |
| [getClass()](#getClass--) |  |
| [getContactAddressType()](#getContactAddressType--) | 获取或设置地址的类型，当 EntryId 属性包含联系人对象的 EntryID 时。 |
| [getDisplayName()](#getDisplayName--) | 获取或设置收件人的显示名称。 |
| [getEmailAddress()](#getEmailAddress--) | 获取或设置收件人的电子邮件地址。 |
| [getEntryId()](#getEntryId--) | 获取或设置个人分发列表成员的 EntryID。 |
| [getEntryIdType()](#getEntryIdType--) | 获取或设置 EntryID 的类型。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAddressType(String value)](#setAddressType-java.lang.String-) | 获取或设置收件人的电子邮件地址类型。 |
| [setContactAddressType(int value)](#setContactAddressType-int-) | 获取或设置地址的类型，当 EntryId 属性包含联系人对象的 EntryID 时。 |
| [setDisplayName(String value)](#setDisplayName-java.lang.String-) | 获取或设置收件人的显示名称。 |
| [setEmailAddress(String value)](#setEmailAddress-java.lang.String-) | 获取或设置收件人的电子邮件地址。 |
| [setEntryId(byte[] value)](#setEntryId-byte---) | 获取或设置个人分发列表成员的 EntryID。 |
| [setEntryIdType(int value)](#setEntryIdType-int-) | 获取或设置 EntryID 的类型。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MapiDistributionListMember(String displayName, String emailAddress) {#MapiDistributionListMember-java.lang.String-java.lang.String-}
```
public MapiDistributionListMember(String displayName, String emailAddress)
```


初始化一个新的 [MapiDistributionListMember](../../com.aspose.email/mapidistributionlistmember) 类的实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| displayName | java.lang.String | 显示名称。 |
|  | emailAddress | java.lang.String | 电子邮件地址。 |

--------------------

如果  displayName  为 null 或为空，则在 Outlook 中打开此 DistributionList 时此元素将不会显示。 |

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
### getAddressType() {#getAddressType--}
```
public final String getAddressType()
```


获取或设置收件人的电子邮件地址类型。

值：地址的类型。

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getContactAddressType() {#getContactAddressType--}
```
public final int getContactAddressType()
```


获取或设置地址的类型，当 EntryId 属性包含联系人对象的 EntryID 时。

值：地址的类型。

**Returns:**
int
### getDisplayName() {#getDisplayName--}
```
public final String getDisplayName()
```


获取或设置收件人的显示名称。

值：显示名称。

--------------------

如果 DisplayName 值为 null 或为空，则在 Outlook 中打开此 DistributionList 时此元素将不会显示。

**Returns:**
java.lang.String
### getEmailAddress() {#getEmailAddress--}
```
public final String getEmailAddress()
```


获取或设置收件人的电子邮件地址。

值：电子邮件地址。

**Returns:**
java.lang.String
### getEntryId() {#getEntryId--}
```
public final byte[] getEntryId()
```


获取或设置个人分发列表成员的 EntryID。

值：条目 ID。

**Returns:**
byte[]
### getEntryIdType() {#getEntryIdType--}
```
public final int getEntryIdType()
```


获取或设置 EntryID 的类型。

值：条目 ID 的类型。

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




### setAddressType(String value) {#setAddressType-java.lang.String-}
```
public final void setAddressType(String value)
```


获取或设置收件人的电子邮件地址类型。

值：地址的类型。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setContactAddressType(int value) {#setContactAddressType-int-}
```
public final void setContactAddressType(int value)
```


获取或设置地址的类型，当 EntryId 属性包含联系人对象的 EntryID 时。

值：地址的类型。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setDisplayName(String value) {#setDisplayName-java.lang.String-}
```
public final void setDisplayName(String value)
```


获取或设置收件人的显示名称。

值：显示名称。

--------------------

如果 DisplayName 值为 null 或为空，则在 Outlook 中打开此 DistributionList 时此元素将不会显示。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setEmailAddress(String value) {#setEmailAddress-java.lang.String-}
```
public final void setEmailAddress(String value)
```


获取或设置收件人的电子邮件地址。

值：电子邮件地址。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setEntryId(byte[] value) {#setEntryId-byte---}
```
public final void setEntryId(byte[] value)
```


获取或设置个人分发列表成员的 EntryID。

值：条目 ID。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | byte[] |  |

### setEntryIdType(int value) {#setEntryIdType-int-}
```
public final void setEntryIdType(int value)
```


获取或设置 EntryID 的类型。

值：条目 ID 的类型。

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

