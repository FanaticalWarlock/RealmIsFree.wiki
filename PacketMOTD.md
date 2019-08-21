# **PacketMOTD : *[BasePacket](BasePacket)***

   ### **C++ Structure**
```c++
struct PacketMOTD
{
 const SoeUtil::StringFixed<512>;
 const SoeUtil::StringFixed<512>;
};
```
## **Details**

* Op Code: 87
* Direction: Server ==> Client

## **Structure**

Field Type|Field Length|Field Name|Comments
:--------:|:----------:|:--------:|:-------
String       |SoeUtil::StringFixed<512>        |...       |...     
String       |SoeUtil::StringFixed<512>         |...       |...