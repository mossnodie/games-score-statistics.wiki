# 控制字符长度来实现剧中效果的ui

## **UI_H的接口列表**    

  **方法**   
    - `void                          printstr(char * s);` @desc:按照ulen长度,居中显示一串字符串  
    - `void                          printunintystr(char * s);` @desc:按照ulen长度,居中打印一串字符串,并拓展变

  **属性**  
    - `ZERO_STR                      "空串\0"` 
    - `NULL_STR                      "空值\0"` 
    - `LONG_STR                      "长串\0"` 
    - `DISPLAY_MAX_STRING_LENGTH     10 `
## **UI_C的实现列表**    
  **属性**  
    - `u_len 最大字符串长度` 

  **方法**  
    - `void                         strlength(char * s);` @desc:解决UTF8下中文长度3位但是位置长度只有两位的问题




---







`ui.h` 文件源代码  
```h
#ifndef GAMES_SCORE_STATISTICS_UI_H
#define GAMES_SCORE_STATISTICS_UI_H
#include "stdhead.h"
#define DISPLAY_MAX_STRING_LENGTH 10
#define ZERO_STR "空串\0"
#define NULL_STR "空值\0"
#define LONG_STR "长串\0"
extern void printunintystr(char * s);
extern void printstr(char * s);
static int strlength(char * s);
#endif //GAMES_SCORE_STATISTICS_UI_H
```
`ui.c` 文件源代码  
```c
#include "../lib/ui.h"

static int u_len = DISPLAY_MAX_STRING_LENGTH;
char * null_str = NULL_STR;
char * zero_str = ZERO_STR;
char * long_str = LONG_STR;

static int strlength(char * s){

    int res = 0;
    double flag_cn_op = 0.0;
    char * strp = s;
    while(*strp!='\0'){

        if(*strp >= 'A' && *strp <= 'Z')
            res += 1;
        else if(*strp >= 'a' && *strp <= 'z')
            res += 1;
        else if(*strp >= '0' && *strp <= '9')
            res += 1;
        else if(*strp == ' ')
            res += 1;
        else {

            flag_cn_op += 0.5;

            if(flag_cn_op == 1.5){
                res += 2;
                flag_cn_op = 0;
            }


        }
        ++strp;
    }
    return res;

}



extern void printstr(char * s) {

    if(!s) s = null_str;

    int str_len = strlength(s);
    //printf("%d",str_len);
    if(!str_len) {
        s = zero_str;
        str_len = strlength(s);
    }else if(str_len > u_len){
        s = long_str;
        str_len = strlength(s);
    }

    int flag_u_bnk_len_dcl = (u_len - str_len) % 2?1:0;
    int u_bnk_len = (u_len - str_len) / 2;

    int l_bak_len = u_bnk_len;
    while(l_bak_len > 0) {
        printf(" ");
        --l_bak_len;
    }


    printf(s);

    int r_bak_len = u_bnk_len;
    if(flag_u_bnk_len_dcl) printf(" ");
    while(r_bak_len > 0) {
        printf(" ");
        --r_bak_len;
    }

}
extern void printunintystr(char * s) {
    printf("|");
    printstr(s);
    printf("|");
}
```
`stdhead.h` 全局头文件
```h
#ifndef GAMES_SCORE_STATISTICS_STDHEAD_H
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#endif //GAMES_SCORE_STATISTICS_STDHEAD_H
```
`test.c` 单元测试
```c
#include "lib/ui.h"
void uitest() {

    printunintystr("中北大学\0");
    printf("\n");
    printunintystr("123asd3\0");
    printf("\n");
    printunintystr("\0");
    printf("\n");
    printunintystr("");
    printf("\n");
    printunintystr(NULL);
    printf("\n");
    printunintystr("太原理工大学\0");
    printf("\n");

}
```

结果如下:


![deepin-screen-recorder_Select area_20181223132115.gif](https://i.loli.net/2018/12/23/5c1f1bf83b6f1.gif)