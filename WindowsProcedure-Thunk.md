# Windows Procedure Thunk

## Basic Windows Procedure

***
WINAPI provides us with way of registering a message handling function with each window which will be called automatically by the System for performing various functions like painting, events, etc. But since it is made using C and only supports C type functions and no Class functions are usable, causing problems if we want to associate some class with each Window Instance

***

## Thunk
It is basically raw code which runs behind and performs some specific actions like pushing extra parameter in a function call
Below is a great article explaining the need and the performance of using thunk instead of other ways o countering the problem of Windows Procedure

#### [C++ WinAPI Wrapper Object using thunks (x32 and x64)](https://www.codeproject.com/articles/1121696/cplusplus-winapi-wrapper-object-using-thunks-x-and)

***

Framework uses the same technique of creating a thunk which is replaced with some common WindowProc handler
This enables us to override function named

`LRESULT MessageFunc(HWND hwnd, UINT message, WPARAM wParam, LPARAM lParam) `

Same just like the traditional Window Procedure function signature but is associated with a class instance which also stores Window handle and user defined fields

## Classes for Window Procedure Thunk Creation

***

1. #### **winThunk**
Class taken from the article mentioned above

***


2. #### **Himani::FunctionThunk**

Basic Thunk Handling class which hides details and complexity of **winThunk** class and provides helper funcitons

***

3. #### **Himani::HWindowProc**

Class for Procedure for Windows

***

4. #### **Himani::HDialogProc**

Class for Procedure for Dialog Boxes