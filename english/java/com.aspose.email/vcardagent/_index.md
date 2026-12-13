---
title: VCardAgent
second_title: Aspose.Email for Java API Reference
description: Represents the agent property of a vCard AGENT another person who acts on behalf of the contact such as an assistant or a secretary.
type: docs
weight: 741
url: /java/com.aspose.email/vcardagent/
---

**Inheritance:**
java.lang.Object
```
public final class VCardAgent
```

Represents the agent property of a vCard (AGENT): another person who acts on behalf of the contact, such as an assistant or a secretary.

The agent of a contact is held in [VCardOrganization.getAgent()](../../com.aspose.email/vcardorganization\#getAgent--), which [VCardContact.getOrganization()](../../com.aspose.email/vcardcontact\#getOrganization--) exposes.

The agent is described either by a vCard of its own, embedded in this one and available in \#getAgentCard().getAgentCard(), or by an address that points at such a vCard, in \#getUri().getUri(). \#getValueLocation().getValueLocation() says which of the two applies.

```

 VCardAgent agent = new VCardAgent();
 agent.setValueLocation(VCardValueLocation.URI);
 agent.setUri("https://www.company.com/assistant.vcf");
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardAgent()](#VCardAgent--) | Initializes a new instance of the [VCardAgent](../../com.aspose.email/vcardagent) class with no agent set. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAgentCard()](#getAgentCard--) | Gets the vCard of the agent, embedded in this one. |
| [getClass()](#getClass--) |  |
| [getUri()](#getUri--) | Gets the address the vCard of the agent is stored at. |
| [getValueLocation()](#getValueLocation--) | Gets whether the agent is described by an embedded vCard or by a reference to one. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAgentCard(VCardContact value)](#setAgentCard-com.aspose.email.VCardContact-) | Sets the vCard of the agent, embedded in this one. |
| [setUri(String value)](#setUri-java.lang.String-) | Sets the address the vCard of the agent is stored at. |
| [setValueLocation(int value)](#setValueLocation-int-) | Sets whether the agent is described by an embedded vCard or by a reference to one. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardAgent() {#VCardAgent--}
```
public VCardAgent()
```


Initializes a new instance of the [VCardAgent](../../com.aspose.email/vcardagent) class with no agent set.

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAgentCard() {#getAgentCard--}
```
public final VCardContact getAgentCard()
```


Gets the vCard of the agent, embedded in this one.

**Returns:**
[VCardContact](../../com.aspose.email/vcardcontact) - The [VCardContact](../../com.aspose.email/vcardcontact) that describes the agent, or  null  when \#getValueLocation().getValueLocation() is not [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE), in which case the vCard is at \#getUri().getUri().
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getUri() {#getUri--}
```
public final String getUri()
```


Gets the address the vCard of the agent is stored at.

**Returns:**
java.lang.String - The URI of the vCard, or  null  when \#getValueLocation().getValueLocation() is [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE), in which case the vCard is in \#getAgentCard().getAgentCard().
### getValueLocation() {#getValueLocation--}
```
public final int getValueLocation()
```


Gets whether the agent is described by an embedded vCard or by a reference to one.

**Returns:**
int - A [VCardValueLocation](../../com.aspose.email/vcardvaluelocation) value: [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE) when the vCard of the agent is in \#getAgentCard().getAgentCard(), otherwise the kind of reference \#getUri().getUri() holds.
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




### setAgentCard(VCardContact value) {#setAgentCard-com.aspose.email.VCardContact-}
```
public final void setAgentCard(VCardContact value)
```


Sets the vCard of the agent, embedded in this one.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [VCardContact](../../com.aspose.email/vcardcontact) | The [VCardContact](../../com.aspose.email/vcardcontact) that describes the agent, or  null  when \#getValueLocation().getValueLocation() is not [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE), in which case the vCard is at \#getUri().getUri(). |

### setUri(String value) {#setUri-java.lang.String-}
```
public final void setUri(String value)
```


Sets the address the vCard of the agent is stored at.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The URI of the vCard, or  null  when \#getValueLocation().getValueLocation() is [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE), in which case the vCard is in \#getAgentCard().getAgentCard(). |

### setValueLocation(int value) {#setValueLocation-int-}
```
public final void setValueLocation(int value)
```


Sets whether the agent is described by an embedded vCard or by a reference to one.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [VCardValueLocation](../../com.aspose.email/vcardvaluelocation) value: [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE) when the vCard of the agent is in \#getAgentCard().getAgentCard(), otherwise the kind of reference \#getUri().getUri() holds. |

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
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

