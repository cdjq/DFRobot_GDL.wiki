* [切换到中文wiki](https://github.com/cdjq/DFRobot_GDL/wiki/中文WIKI)

# GDL的API函数列表
* [C++/Aduino示例教程](#C++/Aduino示例教程)
* [参考](#参考)
    * [begin](#begin)
    * [drawPixel](#drawPixel)
    * [fillScreen](#fillScreen)
    * [drawFastVLine](#drawFastVLine)
    * [drawFastHLine](#drawFastHLine)
    * [drawRect](#drawRect)
    * [fillRect](#fillRect)
    * [drawCircle](#drawCircle)
    * [drawCircleHelper](#drawCircleHelper)
    * [fillCircle](#fillCircle)
    * [fillCircleHelper](#fillCircleHelper)
    * [drawTriangle](#drawTriangle)
    * [fillTriangle](#fillTriangle)
    * [drawRoundRect](#drawRoundRect)
    * [fillRoundRect](#fillRoundRect)
    * [drawBitmap](#drawBitmap)
    * [drawXBitmap](#drawXBitmap)
    * [drawGrayscaleBitmap](#drawGrayscaleBitmap)
    * [drawRGBBitmap](#drawRGBBitmap)
    * [drawChar](#drawChar)
    * [getTextBounds](#getTextBounds)
    * [getRotation](#getRotation)
    * [getCursorX](#getCursorX)
    * [getCursorY](#getCursorY)
    * [setTextSize](#setTextSize)
    * [setFont](#setFont)
    * [setRotation](#setRotation)
    * [setCursor](#setCursor)
    * [setTextColor](#setTextColor)
    * [setTextWrap](#setTextWrap)
    * [width](#width)
    * [hight](#hight)
    * [cp437](#cp437)
	
	
# C++/Aduino示例教程
```C++
    #include "DFRobot_GDL.h"

    #define TFT_DC  2
    #define TFT_CS  3
    #define TFT_RST 4

    DFRobot_ST7789_240x240_HW_SPI screen(/*dc=*/TFT_DC,/*cs=*/TFT_CS,/*rst=*/TFT_RST);

    void setup() {
         Serial.begin(115200);
         screen.begin();
    }

    void loop(){
        ///设置字体字号为4 字号范围1-4
        screen.setTextSize(2);
        //设置屏幕颜色
        screen.fillScreen(COLOR_RGB565_BLACK);
        screen.setFont(&FreeMono12pt7b);//设置字体为FreeMono12pt7b
        screen.setCursor(/*x=*/10,/*y=*/120);
        //设置文本颜色
        screen.setTextColor(COLOR_RGB565_LGRAY);
        //设置文本自动换行模式,true=文本自动换行，false=不自动换行
        screen.setTextWrap(true);
        screen.print("HelloWorld!");
        delay(500);
    }
```
* **说明:** 在`ino`文件中，我们针对不同IC和分辨率的屏幕，我们都有不同的构造函数；不同MCU定义了不同的引脚。用户直接调用即可。所有其他参数决定了显示器的接线。


# 参考

## begin
*  **C原型:**

```C++
void DFRobot_GDL::begin()
```

* **说明:** 初始化屏幕并给指定传输速率。
* **参数:** 无
* **返回值:** 无

## drawPixel	
* **C++/Arduino原型:**

```C++
void DFRobot_GDL::drawPixel(int16_t x, int16_t y, uint16_t color)
```

* **说明:** 在位置`(x, y)`绘制一个像素点。
* **参数:**
	* `x`:像素点的x坐标位置。
	* `y`:像素点的y坐标位置。
	* `color`:像素点的颜色，该颜色为RGB565格式。
* **返回值:** 无


## fillScreen	
* **C++/Arduino原型:**

```C++
void DFRobot_GDL::fillScreen(uint16_t color)
```

* **说明:** 这是一个刷屏函数；`color`为RGB565格式的颜色
* **参数:** 
	* `color`:填充屏幕的颜色，该颜色为RGB565格式。
* **返回值:** 无

## drawFastVLine	
* **C++/Arduino原型:**

```C++
void DFRobot_GDL::drawFastVLine(int16_t x, int16_t y, int16_t h, uint16_t color)
```

* **说明:** 快速垂直划线函数；在`(x, y)`为起点，画一个高度为`h`的直线
* **参数:**
    * `x`:垂直线的起始点的x坐标位置。
    * `y`:垂直线的起始点的y坐标位置。
    * `h`:垂直线的高度。 
	* `color`:垂直线的颜色，该颜色为RGB565格式。
* **返回值:** 无


## drawFastHLine	
* **C++/Arduino原型:**

```C++
void DFRobot_GDL::drawFastHLine(int16_t x, int16_t y, int16_t h, uint16_t color)
```

* **说明:** 快速垂直划线函数；在`(x, y)`为起点，画一个长度为`h`的直线
* **参数:**
    * `x`:水平线的起始点的x坐标位置。
    * `y`:水平线的起始点的y坐标位置。
    * `h`:水平线的高度。 
	* `color`:水平线的颜色，该颜色为RGB565格式。
* **返回值:** 无

## drawRect	
* **C++/Arduino原型:**

```C++
void DFRobot_GDL::drawRect(int16_t x, int16_t y, int16_t w, int16_t h, uint16_t color)
```

* **说明:** 在`(x, y)`位置（左上边缘）绘制一个空心矩形，`w`和`h`是矩形的长和宽。
* **参数:**
    * `x`:矩形的起始点的x坐标位置。
    * `y`:矩形的起始点的y坐标位置。
    * `w`:矩形的宽度。 
    * `h`:矩形的高度。
	* `color`:矩形的颜色，该颜色为RGB565格式。
* **返回值:** 无


## fillRect	
* **C++/Arduino原型:**

```C++
void DFRobot_GDL::fillRect(int16_t x, int16_t y, int16_t w, int16_t h, uint16_t color)
```

* **说明:** 在`(x, y)`位置（左上边缘）绘制一个实心矩形，`w`和`h`是矩形的长和宽。
* **参数:**
    * `x`:矩形的起始点的x坐标位置。
    * `y`:矩形的起始点的y坐标位置。
    * `w`:矩形的宽度。 
    * `h`:矩形的高度。
	* `color`:矩形的颜色，该颜色为RGB565格式。
* **返回值:** 无


## drawCircle	
* **C++/Arduino原型:**

```C++
void DFRobot_GDL::drawCircle(int16_t x0, int16_t y0, int16_t r, uint16_t color)
```

* **说明:** 在位置`(x0, y0)`绘制一个半径为`r`的空心圆。圆的直径为`2*r+1`。`color`可以使用指定的颜色进行绘制。
* **参数:** 
	* `x0`,`y0`:圆心的位置。
	* `r`:定义圆的大小:Radus = `r`。
	* `color`:定义绘制颜色。
* **返回值:** 无
	

## drawCircleHelper
* **C++/Arduino原型:**

```C++
void GDFRobot_GDL::drawCircleHelper(int16_t x0, int16_t y0, int16_t r, uint8_t cornername,uint16_t color)
```

* **说明:** `drawCircleHelper`在`(x0, y0)`绘制一个半径为`r`空心的四分之一圆，用于做圆形和圆角。`cornername`是屏蔽位来实现圆的四分之一，可以进行多种组合。
* **参数:**
	*  `x0`,`y0`:圆心的位置。
	* `r`:定义圆的大小:Radus = `r`。
	* `cornername`:屏蔽位＃1或位＃2以指示我们正在执行的圆的四分之一。
	* `color`:圆的颜色，该颜色为RGB565格式。
* **返回值:** 无


## fillCircle	
* **C++/Arduino原型:**

```C++
void DFRobot_GDL::fillCircle(int16_t x0, int16_t y0, int16_t r, uint16_t color)
```

* **说明:** 在位置`(x0, y0)`绘制一个半径为`r`的实心圆。圆的直径为`2*r+1`。`color`可以使用指定的颜色进行绘制。
* **参数:**
	* `x0`,`y0`:圆心的位置。
	* `r`:定义圆的大小:Radus = `r`。
	* `color`:圆的颜色，该颜色为RGB565格式。
* **返回值:** 无


## fillCircleHelper	
* **C++/Arduino原型:**

```C++
void DFRobot_GDL::fillCircleHelper(int16_t x0, int16_t y0, int16_t r, uint8_t cornername,int16_t delta, uint16_t color)
```	

* **说明:** `fillCircleHelper`在`(x0, y0)`绘制一个半径为`r`实心的四分之一圆，用于做圆形和圆角。`cornername`是屏蔽位来实现圆的四分之一，可以进行多种组合。
* **参数:**
    * `x0`,`y0`:圆心的位置。
	* `r`:定义圆的大小:Radus = `r`。
	* `cornername`:屏蔽位＃1或位＃2以指示我们正在执行的圆的四分之一。
	* `color`:圆的颜色，该颜色为RGB565格式。
* **返回值:** 无

 
## drawTriangle	
* **C++/Arduino原型:**

```C++
void DFRobot_GDL::drawTriangle(int16_t x0, int16_t y0, int16_t x1, int16_t y1,int16_t x2, int16_t y2, uint16_t color)
```

* **说明:** 绘制一个空心三角形。参数为16位，`x0/y0`,`x1/y1`,`x2/y2`为三角形的3个点。
* **参数:**
    * `x0`:X0位置点。
    * `y0`:y0位置点。	
	* `x1`:X1位置点。
	* `y1`:y1位置点。
	* `x2`:X2位置点。
	* `y2`:y2位置点。
	* `color`:三角形的颜色，该颜色为RGB565格式。
* **返回值:** 无

  
## fillTriangle	
* **C++/Arduino原型:**

```C++
void DFRobot_GDL::fillTriangle(int16_t x0, int16_t y0, int16_t x1, int16_t y1,int16_t x2, int16_t y2, uint16_t color)
```  

* **说明:** 绘制一个实心三角形。参数为16位，`x0/y0`,`x1/y1`,`x2/y2`为三角形的3个点。
* **参数:**
    * `x0`:X0位置点。
    * `y0`:y0位置点。	
	* `x1`:X1位置点。
	* `y1`:y1位置点。
	* `x2`:X2位置点。
	* `y2`:y2位置点。
	* `color`:角形的颜色，该颜色为RGB565格式。
* **返回值:** 无

## drawRoundRect	
* **C++/Arduino原型:**

```C++
void DFRobot_GDL::drawRoundRect(int16_t x0, int16_t y0, int16_t w, int16_t h,int16_t radius, uint16_t color)
```

* **说明:**  从`x`/`y`位置（左上边缘）开始绘制一个空心的圆角矩形。盒子/框架有宽`w`和高`h`。框的某些部分可以在显示边界之外。边缘具有半径r,要求`w>=2*(r+1)`和`h>=2*(r+1)`。如果`w`或`h`小于`h>=2*(r+1)`，则函数自定义r。
* **参数:**
    * `x`:左上边缘的X位置。
    * `y`:左上边缘的Y位置。	
	* `w`:矩形的宽度。
	* `h`:矩形的高度。
	* `r`:四个边缘的半径。
	* `color`:圆角矩形的颜色，该颜色为RGB565格式。
* **返回值:** 无


  
## fillRoundRect	
* **C++/Arduino原型:**

```C++
void DFRobot_GDL::fillRoundRect(int16_t x0, int16_t y0, int16_t w, int16_t h,int16_t radius, uint16_t color)
```  

* **说明:**  从`x`/`y`位置（左上边缘）开始绘制一个实心心的圆角矩形。盒子/框架有宽`w`和高`h`。框的某些部分可以在显示边界之外。边缘具有半径r,要求`w>=2*(r+1)`和`h>=2*(r+1)`。如果`w`或`h`小于`h>=2*(r+1)`，则函数自定义r。
* **参数:**
    * `x`:左上边缘的X位置。
    * `y`:左上边缘的Y位置。	
	* `w`:矩形的宽度。
	* `h`:矩形的高度。
	* `r`:四个边缘的半径。
	* `color`:圆角矩形的颜色，该颜色为RGB565格式。
* **返回值:** 无


## drawBitmap
* **C++/Arduino原型:**

```C++
void DFRobot_GDL::drawBitmap(int16_t x, int16_t y, const uint8_t bitmap[],int16_t w, int16_t h, uint16_t color);

void DFRobot_GDL::drawBitmap(int16_t x, int16_t y, const uint8_t bitmap[],int16_t w, int16_t h, uint16_t color, uint16_t bg);

void DFRobot_GDL::drawBitmap(int16_t x, int16_t y, uint8_t *bitmap,int16_t w, int16_t h, uint16_t color);

void DFRobot_GDL::drawBitmap(int16_t x, int16_t y, uint8_t *bitmap,int16_t w, int16_t h, uint16_t color, uint16_t bg);
