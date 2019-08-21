# **BasePacket**

    ...

## **Details**

* Op Code: 0
* Direction: Bidirectional

## **Structure**

Field Type|Field Length|Field Name|Comments
:--------:|:----------:|:--------:|:-------
short     |2           | Op-code  |...     



### **C++ Structure**
```c++
struct BasePacket
{
  short PacketID {0};
};
```