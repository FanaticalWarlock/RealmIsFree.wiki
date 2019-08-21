# **BasePacket**

    ...

## **Details**

* Op Code: 0
* Direction: Bidirectional

## **Structure**

Field Type|Field Length|Field Name|Comments
:--------:|:----------:|:--------:|:-------
short     |2           | PacketID  |...     



### **C++ Structure**
```c++
struct BasePacket
{
  short PacketID {0};
};
```