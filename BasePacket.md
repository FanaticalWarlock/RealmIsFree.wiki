# **BasePacket**

    ...

## **Details**

* Op Code: 0
* Direction: Both
## **Structure**

Field Type|Field Length|Field Name|Comments
:--------:|:----------:|:--------:|:-------
Short     |2           | PacketID  |...     



### **C++ Structure**
```c++
struct BasePacket
{
  short PacketID {0};
};
```