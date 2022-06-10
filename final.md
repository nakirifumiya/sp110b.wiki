# 期末作業：請繳交你對本課程的學習筆記

---
## 系統程式筆記
* 這份筆記針對我自己不太了解的名詞做了知識補充
## 記憶體流失
* (source : https://zh.wikipedia.org/zh-tw/%E5%86%85%E5%AD%98%E6%B3%84%E6%BC%8F)
* 記憶體流失(memory leak)是電腦科學中的一種資源漏失，主因是計算機程式的記憶體管理失當，因而失去對一段已分配記憶體空間的控制，程式繼續占用已不再使用的記憶體空間，或是記憶體所儲存之物件無法透過執行程式碼而存取，令記憶體資源空耗
* 後果 : 記憶體流失會因為減少可用記憶體的數量從而降低電腦的效能。在最糟糕的情況下，過多的可用記憶體被分配掉導致全部或部分裝置停止正常工作，或者應用程式崩潰
## 未使用淨式呼叫及未釋放記憶體的示範程式 
* (source : https://www.slideshare.net/ccckmit/c-58955508)
```c
#include<stdio.h>
#include<stdlib.h>

double* add(double *a, double *b, int n){
    double *c=malloc(sizeof(double)*n); //此處使用malloc函數分配記憶體
    for(int i=0; i<n; i++) c[i]=a[i]+b[i];
    return c;
}
void print(double *a,int n){
    for(int i =0; i<n; i++)printf("%6.2f",a[i]);
}
int main(){
    double a[]={1,2,3,4};
    double b[]={4,3,2,1};
    double *c=add(a,b,4);
    print(c,4);
}
```
## 使用malloc(),free()函數的時機 :
* 變數並不知道何時會被使用，希望在使用到的時候再配置空間給變數
* 在變數不使用的時候，將變數所佔有的空間還給記憶體
## 使用malloc函數的缺點(malloc分配過多情況下) : 
* 容易造成記憶體縫隙過多
* 使分配速度變慢
* 容易造成malloc失敗
## 使用淨式(無動態分配)呼叫的優點 :
* 使程式執行速度加快
* 使程式在執行時更穩定
## malloc(),calloc(),realloc() :
* (source : https://morosedog.gitlab.io/C-20191024-C-20/)
```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *ptr = malloc(sizeof(int));
    printf("空間位置:%p\n", ptr);
    printf("空間儲存值：%d\n", *ptr);
    *ptr = 200;
    printf("空間位置:%p\n", ptr);
    printf("空間儲存值：%d\n", *ptr);
    free(ptr);
    return 0;
}
```
* 使用malloc()函式動態配置的空間，在整個程式結束前並不會自動歸還給記憶體，必須使用free()函式將空間還給記憶體，如上面的程式在結束前所作的動作
```c
int *arr = calloc(1000, sizeof(int));
```
* 這個程式將宣告1000個int大小的空間，並將所有的空間值初始為0
```c
#include <stdio.h>
#include <stdlib.h>
int main() {
    int size = 0;
    printf("請輸入陣列長度：");
    scanf("%d", &size);
    int *arr1 = malloc(size * sizeof(int));
    printf("指定元素值：\n");
    for(int i = 0; i < size; i++) {
        printf("arr1[%d] = ", i);
        scanf("%d" , arr1 + i);
    }
    printf("顯示元素值：\n");
    for(int i = 0; i < size; i++) {
        printf("arr1[%d] = %d\n", i, *(arr1+i));
    }
    int *arr2 = realloc(arr1, sizeof(int) * size * 2);
    printf("顯示元素值：\n");
    for(int i = 0; i < size * 2; i++) {
        printf("arr2[%d] = %d\n", i, *(arr2+i));
    }
    printf("arr1 address: %p\n", arr1);
    printf("arr2 address: %p\n", arr2);
    free(arr2);
    return 0;
}
```
* 如果要改變先前配置的記憶體大小，則可以使用realloc()，你必須先使用malloc()、calloc()或realloc()配置記憶體，而後使用所得到的位址來使用realloc()重新配置記憶體大小
## 有使用淨式函數，使用malloc函數後有釋放記憶體的程式 
* (source : https://www.slideshare.net/ccckmit/c-58955508)
```c
#include<stdio.h>
#include<stdlib.h>

double* add(double *c, double *a, double *b, int n){ //淨式函數
    for(int i=0; i<n; i++) c[i]=a[i]+b[i];
}
void print(double *a,int n){
    for(int i =0; i<n; i++)printf("%6.2f",a[i]);
}
int main(){
    double a[]={1,2,3,4};
    double b[]={4,3,2,1};
    double *c = malloc(sizeof(a)); //使用malloc函數分配記憶體
    int len = sizeof(a)/sizeof(double);
    add(c,a,b,len);
    print(c,len);
    free(c); //記憶體釋放
```
## 使用malloc函數分配記憶體的一道保障
* 需在malloc每次分配之後檢查分配是否成功
## 有對malloc函數分配情形進行偵測及錯誤處理的程式
* (source : https://www.slideshare.net/ccckmit/c-58955508)
```c
#include<stdio.h>
#include<stdlib.h>

double* add(double *c, double *a, double *b, int n){
    for(int i=0; i<n; i++) c[i]=a[i]+b[i];
}
void print(double *a,int n){
    for(int i =0; i<n; i++)printf("%6.2f",a[i]);
}
int main(){
    double a[]={1,2,3,4};
    double b[]={4,3,2,1};
    double *c = malloc(sizeof(a));
    if(c==NULL){printf("malloc fail");exit(1);} //malloc分配情況檢測，如果失敗就進行錯誤處理
    int len = sizeof(a)/sizeof(double);
    add(c,a,b,len);
    print(c,len);
    free(c);
    return 0;
}
```
## 參考資料出處 :  
* [用十分鐘瞭解《如何避免寫出悲劇的 C 語言》](https://www.slideshare.net/ccckmit/c-58955508)
* [C語言 - 第二十章 | 指標 - malloc()、free()、calloc() 與 realloc() | J.J.'s Blogs](https://morosedog.gitlab.io/C-20191024-C-20/)
* [記憶體流失- 維基百科，自由的百科全書](https://zh.wikipedia.org/zh-tw/%E5%86%85%E5%AD%98%E6%B3%84%E6%BC%8F)