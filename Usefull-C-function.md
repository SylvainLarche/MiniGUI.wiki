# **Usefull function found in samples**

//------------------------------------------------------------------------------
#pragma BEGINDUMP

#include <windows.h>
#include "hbapi.h"
#include "hbapiitm.h"

HB_FUNC( GETKEYBOARDMODE )
{
   HKL kbl;
   HWND CurApp;
   DWORD idthd;
   int newmode;

   CurApp=GetForegroundWindow();
   idthd=GetWindowThreadProcessId(CurApp,NULL);

   kbl=GetKeyboardLayout(idthd);
   newmode=(int)LOWORD(kbl);

   hb_retnl(newmode);
}

#pragma ENDDUMP

//------------------------------------------------------------------------------
#pragma BEGINDUMP

#include <windows.h>
#include "hbapi.h"
#include "hbapiitm.h"

HB_FUNC ( MENUITEM_SETBITMAPS )
{

	HWND himage1;
	HWND himage2;

	himage1 = (HWND) LoadImage( GetModuleHandle(NULL), hb_parc(3), IMAGE_BITMAP, 13, 13, LR_LOADMAP3DCOLORS | LR_LOADTRANSPARENT );
	if ( himage1 == NULL )
	{
		himage1 = (HWND) LoadImage( 0, hb_parc(3), IMAGE_BITMAP, 13, 13, LR_LOADFROMFILE | LR_LOADMAP3DCOLORS | LR_LOADTRANSPARENT );
	}

	himage2 = (HWND) LoadImage( GetModuleHandle(NULL), hb_parc(4), IMAGE_BITMAP, 13, 13, LR_LOADMAP3DCOLORS | LR_LOADTRANSPARENT );
	if ( himage2 == NULL )
	{
		himage2 = (HWND) LoadImage( 0, hb_parc(4), IMAGE_BITMAP, 13, 13, LR_LOADFROMFILE | LR_LOADMAP3DCOLORS | LR_LOADTRANSPARENT );
	}

	SetMenuItemBitmaps( (HMENU) hb_parnl(1) , hb_parni(2), MF_BYCOMMAND , (HBITMAP) himage1 , (HBITMAP) himage2 ) ;

}

#pragma ENDDUMP

//------------------------------------------------------------------------------
#pragma begindump

#include <windows.h>
#include "hbapi.h"

HB_BOOL flag_hhk = FALSE;
HB_BOOL PAUSE_hhk = FALSE;
HHOOK hhk = NULL;
HB_LONG VK_PRESIONADO = 0;
HB_LONG VK_lParam = 0;


LRESULT CALLBACK KeyboardProc(int nCode, WPARAM wParam, LPARAM lParam)
{
    if (nCode < 0) 
        return CallNextHookEx(hhk, nCode, wParam, lParam);
        
    if (PAUSE_hhk == FALSE)
    {   VK_PRESIONADO = (long) wParam;
        VK_lParam = (LONG) lParam;
    }
    else    
    {   VK_PRESIONADO = 0;
        VK_lParam = 0;
    }   
    
    return CallNextHookEx(hhk, nCode, wParam, lParam);
}


HB_FUNC (GET_STATE_VK_SHIFT)
{
   if (GetKeyState(VK_SHIFT) & 0x8000)
       hb_retl (TRUE); 
   else    
       hb_retl (FALSE);
}


HB_FUNC (GET_STATE_VK_CONTROL)
{
   if (GetKeyState(VK_CONTROL) & 0x8000)
       hb_retl (TRUE); 
   else    
       hb_retl (FALSE);
}


HB_FUNC (GET_STATE_VK_ALT)
{
   if (GetKeyState(VK_MENU) & 0x8000)
       hb_retl (TRUE); 
   else    
       hb_retl (FALSE);
}


HB_FUNC (GET_LAST_VK)
{
   if (flag_hhk == TRUE)
       hb_retnl (VK_PRESIONADO);
   else
      hb_retnl (0);    
}


HB_FUNC (GET_LAST_VK_NAME)
{
   CHAR cadena [128];

   if (flag_hhk == TRUE)
      {  GetKeyNameText (VK_lParam, (LPTSTR) &cadena, 128);
         hb_retc (cadena);
      }
   else
      hb_retc ("");    
}


HB_FUNC (PAUSE_READ_VK)
{
   if (hb_pcount () == 1 && hb_parinfo (1) == HB_IT_LOGICAL)   
   {   if (hb_parl (1) == TRUE) 
       {   VK_PRESIONADO = 0;
           VK_lParam = 0;
       }     
       PAUSE_hhk = hb_parl (1);
   }
}


HB_FUNC (INSTALL_READ_KEYBOARD)
{
   if (flag_hhk == FALSE)
   {    hhk = SetWindowsHookEx (WH_KEYBOARD, KeyboardProc, (HINSTANCE) NULL, GetCurrentThreadId());
        
        if (hhk == NULL) 
            hb_retl (FALSE);
        else
        {   flag_hhk = TRUE;    
            hb_retl (TRUE);                       
        }   
   }
   else
      hb_retl (TRUE);      
}


HB_FUNC (UNINSTALL_READ_KEYBOARD)
{
   if (flag_hhk == TRUE)
   {   if (UnhookWindowsHookEx (hhk) == TRUE)
       {   flag_hhk = FALSE;
           hb_retl (TRUE);           
       }
       else
           hb_retl (FALSE);   
   }
   else
      hb_retl (TRUE);      
}

#pragma enddump

//------------------------------------------------------------------------------
#pragma BEGINDUMP

#include <windows.h>
#include "hbapi.h"
#include "hbapiitm.h"

HB_FUNC( ENABLEPERMISSIONS )

{
   LUID tmpLuid;
   TOKEN_PRIVILEGES tkp, tkpNewButIgnored;
   DWORD lBufferNeeded;
   HANDLE hdlTokenHandle;
   HANDLE hdlProcessHandle = GetCurrentProcess();

   OpenProcessToken(hdlProcessHandle, TOKEN_ADJUST_PRIVILEGES | TOKEN_QUERY, &hdlTokenHandle);

   LookupPrivilegeValue(NULL, "SeShutdownPrivilege", &tmpLuid);

   tkp.PrivilegeCount            = 1;
   tkp.Privileges[0].Luid        = tmpLuid;
   tkp.Privileges[0].Attributes  = SE_PRIVILEGE_ENABLED;

   AdjustTokenPrivileges(hdlTokenHandle, FALSE, &tkp, sizeof(tkpNewButIgnored), &tkpNewButIgnored, &lBufferNeeded);
}

HB_FUNC( EXITWINDOWSEX )

{
   hb_retl( ExitWindowsEx( (UINT) hb_parni( 1 ), (DWORD) hb_parnl( 2 ) ) );
}

#pragma ENDDUMP

//------------------------------------------------------------------------------
#pragma BEGINDUMP

#include <windows.h>
#include "hbapi.h"
#include "hbapiitm.h"

HB_FUNC( SETFILEATTRIBUTES )
{
   hb_retl( SetFileAttributes( (LPCSTR) hb_parc( 1 ), (DWORD) hb_parnl( 2 ) ) ) ;
}

HB_FUNC( GETFILEATTRIBUTES )
{
   hb_retnl( (LONG) GetFileAttributes( (LPCSTR) hb_parc( 1 ) ) ) ;
}

#pragma ENDDUMP

//------------------------------------------------------------------------------
#pragma BEGINDUMP

#include <windows.h>
#include "hbapi.h"
#include "hbapiitm.h"
#include <Shellapi.h>

HB_FUNC ( EMPTYRECYCLEBIN )
{
	hb_retnl( SHEmptyRecycleBin(NULL,NULL,SHERB_NOCONFIRMATION + SHERB_NOPROGRESSUI) );
}

#pragma ENDDUMP

//------------------------------------------------------------------------------
#pragma BEGINDUMP

#define _WIN32_WINNT   0x0400

#include <windows.h>
#include "hbapi.h"

HB_FUNC( GETTICKCOUNT )
{
   hb_retnl( (LONG) GetTickCount() ) ;
}

#pragma ENDDUMP

//------------------------------------------------------------------------------
#pragma BEGINDUMP

#include <windows.h>
#include <hbapi.h>

HB_FUNC( MINIMIZE )
{
   ShowWindow( (HWND) hb_parnl(1), SW_MINIMIZE );
}

HB_FUNC( MAXIMIZE )
{
   ShowWindow( (HWND) hb_parnl(1), SW_RESTORE );
}

#pragma ENDDUMP

//------------------------------------------------------------------------------
DrawColorFrame( GetControlHandle( var_text, 'form_cas' ), {255,0,0} )

#pragma BEGINDUMP

#define _WIN32_WINNT   0x0400

#include <windows.h>
#include "hbapi.h"

#ifdef __XHARBOUR__
#define HB_PARNI( n, x ) hb_parni( n, x )
#else
#define HB_PARNI( n, x ) hb_parvni( n, x )
#endif

HB_FUNC( DRAWCOLORFRAME )
{
   HWND hWnd = ( HWND ) hb_parnl( 1 );

   HDC hdc = GetWindowDC( hWnd );
   RECT rect;
   HBRUSH hbr = CreateSolidBrush( RGB ( HB_PARNI(2, 1),
					HB_PARNI(2, 2),
					HB_PARNI(2, 3) ) );

   GetWindowRect( hWnd, &rect );
   rect.right -= rect.left;
   rect.bottom -= rect.top;
   rect.left = 0;
   rect.top = 0;

   FrameRect( hdc, &rect, hbr );
   InflateRect( &rect, -1, -1 );
   FrameRect( hdc, &rect, hbr );

   DeleteObject( hbr );
   ReleaseDC( hWnd, hdc );
}

#pragma ENDDUMP

//------------------------------------------------------------------------------
#pragma BEGINDUMP

#include <windows.h>
#include "hbapi.h"

HB_FUNC( GETCLIENTWIDTH )
{
   RECT rect;
   LONG hWnd=hb_parnl(1);

   if(hWnd==0) SystemParametersInfo( SPI_GETWORKAREA, 0, &rect, 0);
   else        GetClientRect( ( HWND ) hWnd, &rect );

   hb_retni( ( INT ) rect.right - rect.left );
}

HB_FUNC( GETCLIENTHEIGHT )
{
   RECT rect;
   LONG hWnd=hb_parnl(1);

   if(hWnd==0) SystemParametersInfo( SPI_GETWORKAREA, 0, &rect, 0);
   else        GetClientRect( ( HWND ) hWnd, &rect );

   hb_retni( ( INT ) rect.bottom - rect.top );
}

#pragma ENDDUMP

//------------------------------------------------------------------------------
#pragma BEGINDUMP

#include "mgdefs.h"

HB_FUNC( CREATECOMPATIBLEDC )
{
   HDC hdc = ( HDC ) ( LONG_PTR ) HB_PARNL( 1 );
   HDC hdc_mem;

   if( GetObjectType( hdc ) == OBJ_DC || GetObjectType( hdc ) == OBJ_MEMDC )
      hdc_mem = CreateCompatibleDC( hdc );
   else
      hdc_mem = CreateCompatibleDC( NULL );

   HB_RETNL( ( LONG_PTR ) hdc_mem );
}

HB_FUNC( DELETEDC )
{
   HDC hdc = ( HDC ) ( LONG_PTR ) HB_PARNL( 1 );

   HB_RETNL( ( LONG_PTR ) DeleteDC( hdc ) );
}

#pragma ENDDUMP

//------------------------------------------------------------------------------
#pragma BEGINDUMP

#include <mgdefs.h>
#include <commctrl.h>

#define HDF_SORTDOWN  0x0200
#define HDF_SORTUP    0x0400

//GridHeader_SetSort(nHWndLV, nColumn[, nType /*0==none, positive==UP arrow or negative==DOWN arrow*/]) -> nType (previous setting)
HB_FUNC ( GRIDHEADER_SETSORT )
{
   HWND   hWndHD = (HWND) SendMessage((HWND) HB_PARNL(1), LVM_GETHEADER, 0, 0);
   INT    nItem  = hb_parni(2) - 1;
   INT    nType;
   HDITEM hdItem;

   hdItem.mask = HDI_FORMAT;

   SendMessage(hWndHD, HDM_GETITEM, nItem, (LPARAM) &hdItem);

   if (hdItem.fmt & HDF_SORTUP)
      hb_retni(1);
   else if (hdItem.fmt & HDF_SORTDOWN)
      hb_retni(-1);
   else
      hb_retni(0);

   if ((hb_pcount() > 2) && HB_ISNUM(3))
   {
      nType = hb_parni(3);

      if (nType == 0)
        hdItem.fmt &= ~(HDF_SORTDOWN | HDF_SORTUP);
      else if (nType > 0)
        hdItem.fmt = (hdItem.fmt & ~HDF_SORTDOWN) | HDF_SORTUP;
      else
        hdItem.fmt = (hdItem.fmt & ~HDF_SORTUP) | HDF_SORTDOWN;

      SendMessage(hWndHD, HDM_SETITEM, nItem, (LPARAM) &hdItem);
   }
}

#pragma ENDDUMP
 
see sample MinuGUI\Samples\advanced\GridSort

//------------------------------------------------------------------------------
#pragma BEGINDUMP

#include <mgdefs.h>

HB_FUNC( LOADMAINICON )
{
	HICON himage;
	HINSTANCE hInstance  = ( HINSTANCE ) HB_PARNL( 1 );  // handle to application instance
	WORD      wIconName  = ( WORD )      hb_parni( 2 );  // resource identifier

	himage = ( HICON ) LoadImage( hInstance, MAKEINTRESOURCE( wIconName ), IMAGE_ICON,
				0, 0, LR_DEFAULTCOLOR );

	HB_RETNL( ( LONG_PTR ) himage );
}

#pragma ENDDUMP

see sample MiniGUI\SAMPLES\BASIC\TimerDLL
//------------------------------------------------------------------------------
#pragma BEGINDUMP

#include <windows.h>
#include "hbapi.h"

HB_FUNC ( INTERACTIVEMOVEHANDLE )
{
   keybd_event(
     VK_RIGHT, // virtual-key code
           0,  // hardware scan code
           0,  // flags specifying various function options
           0   // additional data associated with keystroke
      );
   keybd_event(
      VK_LEFT, // virtual-key code
           0,  // hardware scan code
           0,  // flags specifying various function options
           0   // additional data associated with keystroke
      );

   SendMessage( ( HWND ) hb_parnl(1), WM_SYSCOMMAND, SC_MOVE, 10 );
}

#pragma ENDDUMP

See sample MiniGUI\SAMPLES\Applications\GAME_15
//------------------------------------------------------------------------------
#pragma BEGINDUMP

#include <mgdefs.h>

HB_FUNC( HB_LOADSTRING )
{
   LPSTR cBuffer;

   cBuffer = GlobalAlloc( GPTR, 255 );
   LoadString( GetModuleHandle( NULL ), hb_parni( 1 ), cBuffer, 254 );

   hb_retc( cBuffer );
   GlobalFree( cBuffer );
}

HB_FUNC( PAINTCHILDWINDOW )
{
   HWND hwnd = (HWND) HB_PARNL( 1 );
   RECT r;
   PAINTSTRUCT ps;
   HDC hDC = BeginPaint( hwnd, &ps );

   GetClientRect( hwnd, &r );

   hb_retni( DrawText( hDC, ( LPCTSTR ) hb_parc( 2 ), -1, &r, DT_CENTER | DT_VCENTER | DT_SINGLELINE ) );

   EndPaint( hwnd, &ps );
}

#pragma ENDDUMP

see sample MiniGUI\SAMPLES\Advanced\FrameWork

//------------------------------------------------------------------------------
#pragma begindump

#define _WIN32_IE      0x0500
#define _WIN32_WINNT   0x501

#include <mgdefs.h>
#include <commctrl.h>

//******************************************************************************
// LISTVIEW_SETCOLUMNJUSTIFY (ControlHandle, nCol, nJustify)
HB_FUNC ( LISTVIEW_SETCOLUMNJUSTIFY )
{
   LV_COLUMN   COL;
   COL.mask = LVCF_FMT;
   COL.fmt  = hb_parni(3);
   ListView_SetColumn ((HWND) hb_parnl(1), hb_parni(2), &COL);
}


//******************************************************************************
// LISTVIEW_GETCOLUMNORDERARRAY (ControlHandle, nColumnCount) --> Return Array: {Column Order}
HB_FUNC ( LISTVIEW_GETCOLUMNORDERARRAY )
{
   int i, *p;
   p = (int*) GlobalAlloc (GMEM_FIXED | GMEM_ZEROINIT, sizeof(int)*hb_parni(2));
   ListView_GetColumnOrderArray ((HWND) hb_parnl(1), hb_parni(2), (int*) p);
   hb_reta (hb_parni(2));
   for( i= 0; i < hb_parni(2); i++ )
        HB_STORNI( (int)(*(p+i))+1, -1, i+1);
   GlobalFree (p);
}


//******************************************************************************
// LISTVIEW_SETCOLUMNORDERARRAY (ControlHandle, nColumnCount, aArrayOrder)
HB_FUNC ( LISTVIEW_SETCOLUMNORDERARRAY )
{
   int i, *p;
   PHB_ITEM aArray;
   aArray = hb_param (3, HB_IT_ARRAY);
   p = (int*) GlobalAlloc (GMEM_FIXED | GMEM_ZEROINIT, sizeof(int)*hb_parni(2));
   for( i= 0; i < hb_parni(2); i++ )
        *(p+i) = (int) hb_arrayGetNI (aArray, i+1)-1;
   ListView_SetColumnOrderArray ((HWND) hb_parnl(1), hb_parni(2), (int*) p);
   GlobalFree (p);
}


//******************************************************************************
// LISTVIEW_SETBKIMAGE (ControlHandle, hBitmap, yOffset, xOffset, nFlag)
HB_FUNC ( LISTVIEW_SETBKIMAGE )
{
   LVBKIMAGE plBackImage;
   ULONG flag = hb_parnl(5);

   plBackImage.ulFlags = LVBKIF_SOURCE_NONE;
   if (flag == 1)
      plBackImage.ulFlags =  LVBKIF_SOURCE_HBITMAP | LVBKIF_STYLE_NORMAL;

   if (flag == 2)
       plBackImage.ulFlags =  LVBKIF_SOURCE_HBITMAP | LVBKIF_STYLE_TILE;

   plBackImage.hbm = (HBITMAP) hb_parnl(2);
   plBackImage.pszImage = NULL;
   plBackImage.cchImageMax = 0;
   plBackImage.yOffsetPercent = hb_parni(3);
   plBackImage.xOffsetPercent = hb_parni(4);

   ListView_SetBkImage ((HWND) hb_parnl(1), &plBackImage);
}

#pragma enddump

see sample MiniGUI\SAMPLES\Advanced\DynamicGrid
//------------------------------------------------------------------------------
//------------------------------------------------------------------------------
//------------------------------------------------------------------------------
//------------------------------------------------------------------------------
//------------------------------------------------------------------------------
//------------------------------------------------------------------------------
//------------------------------------------------------------------------------