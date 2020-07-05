# LiteWin32 API Document
## 1. Quick look
** Environment setting **
Recommend: Visual Studio 2019 Community plus Windows 10 2007
After importing the LiteWindow Engine core file, create main.cpp and use #include "LiteWindow.h" and "LiteEngine.h" to import the header file. First, you need to write the callback function of WindowProc, and then write the main function of WinMain without window For class registration and other operations, you only need to create a LiteWindow object, and then you can customize the parameters of the window. Use CreateLiteWindow() to register the window, showWindow() to display the window, and call runMessage() to perform a message loop. A simple window is The creation is complete.

## 2. APIs
### LiteWindow Class
| HWND CreateLiteWindow(HINSTANCE,const char*,WNDPROC);	 | 用于窗口类的创建和返回实例句柄。
void setTitle(const char*);	设定窗口的标题。默认为 LiteWindow Application 。
void setStyle(DWORD);	设定窗口风格。
void setCursor(HCURSOR);	设定光标样式。默认为箭头。
void setMenu(HMENU hmenu);	指定窗口的菜单。默认不带菜单。
void setFullScreen(bool b);	未实现。
void setBound(int x,int y,int width,int height);	设定窗口的边界信息。
void setSize(int width, int hight);	设定窗口的大小。
void setBackGroundColor(DWORD bgc);	设定窗口的背景。
void showWindow();	显示窗口。
int runMessage();	进行消息循环。
LPCWSTR translate_char(const char*);	未实现。

3). LiteEngine 类
void paint_engine(HWND,const char *,int,int);	打印文字。HWND 传入窗口句柄，const char * 为字符串，后两个参数为打印的坐标轴位置。
void paint_engine(HWND, LPWSTR, int, int);	打印函数的重载，可以参入 LPWSTR 格式的字符。
void add_button(HWND,LPARAM,const char*,int,int,int,int,int);	在窗口中添加按钮。参数依次为：主窗口句柄、消息结构体、按钮名称、x 坐标、 y 坐标、宽度、高度、按钮ID。
void open_file(LPWSTR&);	用于打开文件。弹出文件选择对话框（弃用）。

4). LiteBase 类
LPCWSTR translate_char(const char* data);	const char* 类型数据转换为 LPCWSTR 。
void translate_int( int,char* & );	将字符串型数据转换为 int 类型。

5). LiteString 类（未实现）
LiteString()	生成空的 LiteString 对象。
LiteString(const char *)	以字符串生成 LiteString 对象。
LiteString(LiteString&)	以 LiteString 对象构成一个相同的 LiteString 对象。
bool equal(LiteString&)	判断两个 LiteString 字符串是否等同。
void praseInt(int&)	将 LiteString 转换为 int 类型数字。
void praseChar(char*&);	将 LiteString 转换为 char 字符串。
void add(LiteString&);	在 LiteString 末尾加上另一个 LiteString 内容。
bool letterDecide(char);	检测 LiteString 对象中是否有对应提供的字符。
bool letterDecide(char,int);	检测 LiteString 对象中的指定位置是否有对应提供的字符。

6). LiteConfigManager 类（未实现）
bool save(const char *);	保存配置文件到指定位置。保存成功则返回 true。
getData(const char*,datatype);
(datatype:int,char,float,double…)	获取指定字段的 datatype 型数据。
LiteConfigManager(const char *);	从指定位置读取配置文件。

