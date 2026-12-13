---
title: VCardSound
second_title: Aspose.Email for Java API Reference
description: Represents the sound property of a vCard which usually holds the pronunciation of the name of the contact.
type: docs
weight: 762
url: /java/com.aspose.email/vcardsound/
---

**Inheritance:**
java.lang.Object
```
public final class VCardSound
```

Represents the sound property of a vCard, which usually holds the pronunciation of the name of the contact.

The sound of a contact is held in [VCardExplanatoryInfo.getSound()](../../com.aspose.email/vcardexplanatoryinfo\#getSound--).

The audio is either embedded in the vCard, in which case it is in \#getData().getData(), or left outside it and pointed at by \#getUri().getUri(). \#getValueLocation().getValueLocation() says which of the two applies.

```

 VCardSound sound = new VCardSound();
 sound.setSoundType(VCardSoundType.WAVE);
 sound.setValueLocation(VCardValueLocation.INLINE);
 sound.setData(java.nio.file.Files.readAllBytes(java.nio.file.Paths.get("john-doe.wav")));
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardSound()](#VCardSound--) | Initializes a new instance of the [VCardSound](../../com.aspose.email/vcardsound) class with no audio. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getData()](#getData--) | Gets the audio data embedded in the vCard. |
| [getSoundType()](#getSoundType--) | Gets the audio format of the sound. |
| [getUri()](#getUri--) | Gets the address the audio is stored at. |
| [getValueLocation()](#getValueLocation--) | Gets whether the audio is stored in the vCard or referenced from it. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setData(byte[] value)](#setData-byte---) | Sets the audio data embedded in the vCard. |
| [setSoundType(int value)](#setSoundType-int-) | Sets the audio format of the sound. |
| [setUri(String value)](#setUri-java.lang.String-) | Sets the address the audio is stored at. |
| [setValueLocation(int value)](#setValueLocation-int-) | Sets whether the audio is stored in the vCard or referenced from it. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardSound() {#VCardSound--}
```
public VCardSound()
```


Initializes a new instance of the [VCardSound](../../com.aspose.email/vcardsound) class with no audio.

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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getData() {#getData--}
```
public final byte[] getData()
```


Gets the audio data embedded in the vCard.

**Returns:**
byte[] - The bytes of the audio, or  null  when \#getValueLocation().getValueLocation() is not [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE), in which case the audio is at \#getUri().getUri().
### getSoundType() {#getSoundType--}
```
public final int getSoundType()
```


Gets the audio format of the sound.

**Returns:**
int - A [VCardSoundType](../../com.aspose.email/vcardsoundtype) value, such as [VCardSoundType.WAVE](../../com.aspose.email/vcardsoundtype\#WAVE).
### getUri() {#getUri--}
```
public final String getUri()
```


Gets the address the audio is stored at.

**Returns:**
java.lang.String - The URI of the audio, or  null  when \#getValueLocation().getValueLocation() is [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE), in which case the audio is in \#getData().getData().
### getValueLocation() {#getValueLocation--}
```
public final int getValueLocation()
```


Gets whether the audio is stored in the vCard or referenced from it.

**Returns:**
int - A [VCardValueLocation](../../com.aspose.email/vcardvaluelocation) value: [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE) when the audio is in \#getData().getData(), otherwise the kind of reference \#getUri().getUri() holds.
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




### setData(byte[] value) {#setData-byte---}
```
public final void setData(byte[] value)
```


Sets the audio data embedded in the vCard.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | The bytes of the audio, or  null  when \#getValueLocation().getValueLocation() is not [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE), in which case the audio is at \#getUri().getUri(). |

### setSoundType(int value) {#setSoundType-int-}
```
public final void setSoundType(int value)
```


Sets the audio format of the sound.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [VCardSoundType](../../com.aspose.email/vcardsoundtype) value, such as [VCardSoundType.WAVE](../../com.aspose.email/vcardsoundtype\#WAVE). |

### setUri(String value) {#setUri-java.lang.String-}
```
public final void setUri(String value)
```


Sets the address the audio is stored at.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The URI of the audio, or  null  when \#getValueLocation().getValueLocation() is [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE), in which case the audio is in \#getData().getData(). |

### setValueLocation(int value) {#setValueLocation-int-}
```
public final void setValueLocation(int value)
```


Sets whether the audio is stored in the vCard or referenced from it.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [VCardValueLocation](../../com.aspose.email/vcardvaluelocation) value: [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE) when the audio is in \#getData().getData(), otherwise the kind of reference \#getUri().getUri() holds. |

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

