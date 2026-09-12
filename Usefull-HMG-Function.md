* **HMG_DbfToArray( cFieldList, bFor, bWhile, nNext, nRec, lRest )  ➜ ?**
* **HMG_ArrayToDbf( aData, cFieldList, bProgress )  ➜ ?**
* **HMG_DbfToExcel( cFieldList, aHeader, bFor, bWhile, nNext, nRec, lRest )  ➜ ?**
* **HMG_DbfStruct( cFileName )   ➜ ?**
* **HMG_RecToHash( cFieldList, cNames ) ➜ ?**
* **HMG_HashToRec( hRec, cFieldList )   ➜ ?**

* **DbfCopyRec( cnTargetArea, lAppend ) ➜ ?**
* **DbfModStru( cDbfName, aModStru )    ➜ ?**
* **HMG_Rgb2n( aColor )➜ ?**
* **HMG_Alert( cText, [<aOptions>], [<cTitle>], [<nType>], [<cIcoName>], [<nIcoSize>], [<aBtnColors>], [<bInit>], [<lClosable>], [<cFontName>]] ) ➜ ?**

    cText      -> As in Clipper, let's separate the lines with semicolon

    aOptions   -> same as in Clipper
               -> if you pass a numeric value
                  wait so many seconds and cancel only
                  if a button is pressed, it stops waiting and ends

    cTitle     -> the title of the window, by default it leaves "Attention"

    nType      -> 1, 2, 3, 4
                  if aOptions has only one and is not passed nType
                  this one is equal 1
                  if aOptions has two or more and is not passed nType
                  this is equal 2

    cIcoName   -> optional an icon's name defined by user

    nIcoSize   -> 32 [default], 48, 64 optional an icon's size

    aBtnColors -> optional array of colors for the buttons

    bInit      -> optional initial block of code for additional tuning

* **HMG_IsUTF8WithBOM( cText ) ➜ ?**
* **HMG_SaveImage( FileName, cOutName, cEncoder, nJpgQuality, aOutSize ) ➜ ?**
* **HMG_n2RGB( nClr ) ➜ aClr ?**
* **HMG_SysWait( nDelay ) ➜ ?**
* **HMG_SetMousePos( nHandle, y1, x1 ) ➜ {c,r} ?**
* **HMG_MouseGet() ➜ {x,y} ?**
* **HMG_MouseSet( aXY ) ➜ aXYOld ?**
* **HMG_GetFormControls( cFormName, cUserType ) ➜ ?**
* **HMG_ChangeWindowStyle() ➜ ?**
* **HMG_StrCmp(Text1 , Text2 , [ lCaseSensitive ] ) ➜ CmpValue ?**
* **HMG_Upper( cMsg ) ➜ ?**

  Wrapper to encapsulate UNICODE code
* **HMG_Lower( cMsg ) ➜ ?**

  Wrapper to encapsulate UNICODE code
* **HMG_IsUpper( cMsg ) ➜ ?**

  Wrapper to encapsulate UNICODE code

* **HMG_IsLower( cMsg ) ➜ ?**

  Wrapper to encapsulate UNICODE code

* **HMG_LoadImage() ➜ ?**
* **HMG_KeyboardClearBuffer() ➜ ?**
* **HMG_MouseClearBuffer() ➜ ?**
* **HMG_UTF8RemoveBOM() ➜ ?**
* **HMG_ClrToHTML( nClr ) ➜ ?**
* **HMG_FileCopy( cSourceFile, cTargetFile, nBuffer, bEval )➜ ?**
* **HMG_IsEqualArr( aTemp, Value ) ➜ .T.**
* **HMG_IsDigit( cText ) ➜ ?**
* **HMG_IsAlpha( cText ) ➜ ?**
* **HMG_GetForms( cType, lObj ) ➜ ?**

* **HMG_IsWindowStyle() ➜ ?**
    nPos := aScan(aLabel, { |a1| HMG_IsWindowStyle( a1[LABEL_HWND], WS_BORDER) } )

* **GetControlIndex( ControlName, ParentForm ) ➜ ?**
* **GetControlName( ControlName, ParentForm ) ➜ ?**
* **GetControlHandle( ControlName, ParentForm ) ➜ ?**
* **GetControlContainerHandle( ControlName, ParentForm ) ➜ ?**
* **GetControlParentHandle( ControlName, ParentForm )  ➜ ?**
* **GetControlId( ControlName, ParentForm )  ➜ ?**
* **GetControlType( ControlName, ParentForm )  ➜ ?**
* **GetControlValue( ControlName, ParentForm )  ➜ ?**
* **GetControlPageMap( ControlName, ParentForm )  ➜ ?**





