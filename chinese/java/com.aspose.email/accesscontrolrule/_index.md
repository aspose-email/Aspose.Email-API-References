---
title: "AccessControlRule"
second_title: "Aspose.Email for Java API 参考"
description: "访问控制规则。"
type: docs
weight: 10
url: /zh/java/com.aspose.email/accesscontrolrule/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.BaseDataObject](../../com.aspose.email/basedataobject)
```
public class AccessControlRule extends BaseDataObject
```

访问控制规则。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [AccessControlRule()](#AccessControlRule--) | 初始化 AccessControlRule 类的新实例。 |
| [AccessControlRule(AclScope scope, int role)](#AccessControlRule-com.aspose.email.AclScope-int-) | 初始化 AccessControlRule 类的新实例。 |
| [AccessControlRule(String id, AclScope scope, int role)](#AccessControlRule-java.lang.String-com.aspose.email.AclScope-int-) | 初始化 AccessControlRule 类的新实例。 |
| [AccessControlRule(String id, String eTag, AclScope scope, int role)](#AccessControlRule-java.lang.String-java.lang.String-com.aspose.email.AclScope-int-) | 初始化 AccessControlRule 类的新实例。 |
## 字段

| 字段 | 描述 |
| --- | --- |
| [ACCESS_CONTROL_RULE_KIND](#ACCESS-CONTROL-RULE-KIND) | 资源的类型（"calendar\#calendar"）。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getETag()](#getETag--) | ETag（实体标签）是 HTTP 提供的多种用于网页缓存验证的机制之一，可让客户端发出条件请求。 |
| [getId()](#getId--) | 资源的标识符。 |
| [getKind()](#getKind--) | 资源的类型 |
| [getRole()](#getRole--) | 分配给范围的角色。 |
| [getScope()](#getScope--) | 规则的范围。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setETag(String value)](#setETag-java.lang.String-) | ETag（实体标签）是 HTTP 提供的多种用于网页缓存验证的机制之一，可让客户端发出条件请求。 |
| [setId(String value)](#setId-java.lang.String-) | 资源的标识符。 |
| [setRole(int value)](#setRole-int-) | 分配给范围的角色。 |
| [setScope(AclScope value)](#setScope-com.aspose.email.AclScope-) | 规则的范围。 |
| [toString()](#toString--) | 返回表示对象实例的字符串。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AccessControlRule() {#AccessControlRule--}
```
public AccessControlRule()
```


初始化 AccessControlRule 类的新实例。

### AccessControlRule(AclScope scope, int role) {#AccessControlRule-com.aspose.email.AclScope-int-}
```
public AccessControlRule(AclScope scope, int role)
```


初始化 AccessControlRule 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| scope | [AclScope](../../com.aspose.email/aclscope) | 规则的范围。 |
| 角色 | int | 分配给范围的角色。 |

### AccessControlRule(String id, AclScope scope, int role) {#AccessControlRule-java.lang.String-com.aspose.email.AclScope-int-}
```
public AccessControlRule(String id, AclScope scope, int role)
```


初始化 AccessControlRule 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 资源的标识符。 |
| scope | [AclScope](../../com.aspose.email/aclscope) | 规则的范围。 |
| 角色 | int | 分配给范围的角色。 |

### AccessControlRule(String id, String eTag, AclScope scope, int role) {#AccessControlRule-java.lang.String-java.lang.String-com.aspose.email.AclScope-int-}
```
public AccessControlRule(String id, String eTag, AclScope scope, int role)
```


初始化 AccessControlRule 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 资源的标识符。 |
| eTag | java.lang.String | 实体标签 |
| scope | [AclScope](../../com.aspose.email/aclscope) | 规则的范围。 |
| 角色 | int | 分配给范围的角色。 |

### ACCESS_CONTROL_RULE_KIND {#ACCESS-CONTROL-RULE-KIND}
```
public static final String ACCESS_CONTROL_RULE_KIND
```


资源的类型（"calendar\#calendar"）。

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
### getETag() {#getETag--}
```
public String getETag()
```


ETag（实体标签）是 HTTP 提供的多种用于网页缓存验证的机制之一，可让客户端发出条件请求。这使缓存更加高效，并节省带宽，因为如果内容未改变，Web 服务器无需发送完整响应。ETag 还可用于乐观并发控制，以帮助防止资源的同步更新相互覆盖。

**Returns:**
java.lang.String
### getId() {#getId--}
```
public String getId()
```


资源的标识符。

**Returns:**
java.lang.String
### getKind() {#getKind--}
```
public String getKind()
```


资源的类型

**Returns:**
java.lang.String
### getRole() {#getRole--}
```
public final int getRole()
```


分配给范围的角色。

**Returns:**
int
### getScope() {#getScope--}
```
public final AclScope getScope()
```


规则的范围。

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


ETag（实体标签）是 HTTP 提供的多种用于网页缓存验证的机制之一，可让客户端发出条件请求。这使缓存更加高效，并节省带宽，因为如果内容未改变，Web 服务器无需发送完整响应。ETag 还可用于乐观并发控制，以帮助防止资源的同步更新相互覆盖。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setId(String value) {#setId-java.lang.String-}
```
public void setId(String value)
```


资源的标识符。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setRole(int value) {#setRole-int-}
```
public final void setRole(int value)
```


分配给范围的角色。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setScope(AclScope value) {#setScope-com.aspose.email.AclScope-}
```
public final void setScope(AclScope value)
```


规则的范围。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [AclScope](../../com.aspose.email/aclscope) |  |

### toString() {#toString--}
```
public String toString()
```


返回表示对象实例的字符串。

**Returns:**
java.lang.String - 返回表示对象实例的字符串。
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

