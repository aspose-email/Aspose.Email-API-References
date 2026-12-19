---
title: "AclScope"
second_title: "Aspose.Email for Java API 参考"
description: "访问规则的范围。"
type: docs
weight: 12
url: /zh/java/com.aspose.email/aclscope/
---

**Inheritance:**
java.lang.Object
```
public class AclScope
```

访问规则的范围。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [AclScope()](#AclScope--) | 初始化 AclScope 类的新实例。 |
| [AclScope(int type, String value)](#AclScope-int-java.lang.String-) | 初始化 AclScope 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getType()](#getType--) | ACL 范围的类型。 |
| [getValue()](#getValue--) | 用户或组的电子邮件地址，或域名，取决于作用域类型。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setType(int value)](#setType-int-) | ACL 范围的类型。 |
| [setValue(String value)](#setValue-java.lang.String-) | 用户或组的电子邮件地址，或域名，取决于作用域类型。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AclScope() {#AclScope--}
```
public AclScope()
```


初始化 AclScope 类的新实例。

### AclScope(int type, String value) {#AclScope-int-java.lang.String-}
```
public AclScope(int type, String value)
```


初始化 AclScope 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| type | int | ACL 范围的类型。 |
| value | java.lang.String | 用户或组的电子邮件地址，或域名，取决于作用域类型。 |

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
### getType() {#getType--}
```
public final int getType()
```


ACL 范围的类型。

**Returns:**
int
### getValue() {#getValue--}
```
public final String getValue()
```


用户或组的电子邮件地址，或域名，取决于作用域类型。对于类型 "default" 将被省略。

**Returns:**
java.lang.String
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




### setType(int value) {#setType-int-}
```
public final void setType(int value)
```


ACL 范围的类型。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setValue(String value) {#setValue-java.lang.String-}
```
public final void setValue(String value)
```


用户或组的电子邮件地址，或域名，取决于作用域类型。对于类型 "default" 将被省略。

**Parameters:**
| 参数 | 类型 | 描述 |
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

