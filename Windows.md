# Windows

## Basic Concept and working of Framework Windows

### **Himani::HWindow**
    Inherits from: HHandleWrapperBaseClass<T> 
This is the most Basic Type of Window with just a corresponding Window Handle(HWND). Has Wrapper functions for hiding the raw Handle behind.

## Types of Windows Supported by Framework
1. PredefinedWindows (Provided by Framework)
2. CustomWindow(Created by user for Custom features)

### PredefinedWindows
*  Simply Create Instance of the class 


### CustomWindows
*  Should Inherit from Himani::HCustomWindow
*  Should Define Class Properties using `CLASS_ALL_PROPERTIES or CLASS_PROPERTIES`
*  Should Create Window by calling CreateWin function in the Class Constructor
*  Should Declare Message Map using MACROS
     `DECLARE_MESSAGE_MAP, MESSAGE_MAP_BEGIN, MESSAGE_MAP_END, MESSAGE_MAP_ENTRY, etc`





