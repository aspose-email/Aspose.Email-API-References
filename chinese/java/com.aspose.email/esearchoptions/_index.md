---
title: "ESearchOptions"
second_title: "Aspose.Email for Java API 参考"
description: "ESEARCH 结果选项 此方法仅在服务器支持 ESEARCH 扩展时可用。"
type: docs
weight: 164
url: /zh/java/com.aspose.email/esearchoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.QueryField](../../com.aspose.email/queryfield)
```
public class ESearchOptions extends QueryField
```

ESEARCH 结果选项 此方法仅在服务器支持 ESEARCH 扩展时可用。请阅读更多 https://tools.ietf.org/html/rfc4315
## 方法

| 方法 | 描述 |
| --- | --- |
| [createQuery()](#createQuery--) | 创建搜索键。 |
| [createQuery(MailQueryBuilder owner)](#createQuery-com.aspose.email.MailQueryBuilder-) | 创建搜索键。 |
| [equals(Object obj)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getMax()](#getMax--) | 返回最高的消息 |
| [getMin()](#getMin--) | 返回最低的消息 |
| [getNotDefined()](#getNotDefined--) | 未定义 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Addition(ESearchOptions val1, ESearchOptions val2)](#op-Addition-com.aspose.email.ESearchOptions-com.aspose.email.ESearchOptions-) | 已定义加法操作 |
| [op_Equality(ESearchOptions val1, ESearchOptions val2)](#op-Equality-com.aspose.email.ESearchOptions-com.aspose.email.ESearchOptions-) | Equel 操作已定义 |
| [op_Inequality(ESearchOptions val1, ESearchOptions val2)](#op-Inequality-com.aspose.email.ESearchOptions-com.aspose.email.ESearchOptions-) | Not equel 操作已定义 |
| [op_Subtraction(ESearchOptions val1, ESearchOptions val2)](#op-Subtraction-com.aspose.email.ESearchOptions-com.aspose.email.ESearchOptions-) | 已定义减法操作 |
| [toString()](#toString--) | 对象的字符串表示形式 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### createQuery() {#createQuery--}
```
public final MailQuery createQuery()
```


创建搜索键。

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query.
### createQuery(MailQueryBuilder owner) {#createQuery-com.aspose.email.MailQueryBuilder-}
```
public final MailQuery createQuery(MailQueryBuilder owner)
```


创建搜索键。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| owner | [MailQueryBuilder](../../com.aspose.email/mailquerybuilder) | 所有者 |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query.
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | java.lang.Object |  |

**Returns:**
布尔 -
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getMax() {#getMax--}
```
public static ESearchOptions getMax()
```


返回最高的消息

**Returns:**
[ESearchOptions](../../com.aspose.email/esearchoptions)
### getMin() {#getMin--}
```
public static ESearchOptions getMin()
```


返回最低的消息

**Returns:**
[ESearchOptions](../../com.aspose.email/esearchoptions)
### getNotDefined() {#getNotDefined--}
```
public static ESearchOptions getNotDefined()
```


未定义

**Returns:**
[ESearchOptions](../../com.aspose.email/esearchoptions)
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




### op_Addition(ESearchOptions val1, ESearchOptions val2) {#op-Addition-com.aspose.email.ESearchOptions-com.aspose.email.ESearchOptions-}
```
public static ESearchOptions op_Addition(ESearchOptions val1, ESearchOptions val2)
```


已定义加法操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| val1 | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |
| val2 | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |

**Returns:**
[ESearchOptions](../../com.aspose.email/esearchoptions)
### op_Equality(ESearchOptions val1, ESearchOptions val2) {#op-Equality-com.aspose.email.ESearchOptions-com.aspose.email.ESearchOptions-}
```
public static boolean op_Equality(ESearchOptions val1, ESearchOptions val2)
```


Equel 操作已定义

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| val1 | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |
| val2 | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |

**Returns:**
布尔 -
### op_Inequality(ESearchOptions val1, ESearchOptions val2) {#op-Inequality-com.aspose.email.ESearchOptions-com.aspose.email.ESearchOptions-}
```
public static boolean op_Inequality(ESearchOptions val1, ESearchOptions val2)
```


Not equel 操作已定义

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| val1 | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |
| val2 | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |

**Returns:**
布尔 -
### op_Subtraction(ESearchOptions val1, ESearchOptions val2) {#op-Subtraction-com.aspose.email.ESearchOptions-com.aspose.email.ESearchOptions-}
```
public static ESearchOptions op_Subtraction(ESearchOptions val1, ESearchOptions val2)
```


已定义减法操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| val1 | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |
| val2 | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |

**Returns:**
[ESearchOptions](../../com.aspose.email/esearchoptions)
### toString() {#toString--}
```
public String toString()
```


对象的字符串表示形式

**Returns:**
java.lang.String - 对象的字符串表示形式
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

