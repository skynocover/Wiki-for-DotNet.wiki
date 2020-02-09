# struct與class

> .net具有三種記憶體空間

## global

> 用來存放全域或是static變數

## Heap

> 存放參考(動態產生的)

- 運行期間才分配記憶體
- 若沒有垃圾回收機制則要自己回收
- class等關鍵字

## Stack

> 存放值

- 編譯時分配運行時的記憶體
- struct等關鍵字
- 空間有限

## 邏輯

Stack :存放new出來的class的變數名稱  
並指向存放於Heap的物件

## 分別

|Struct|Class|
|:----:|:----:|
|成員預設public|成員預設private|
|存取mthod慢|存取mthod快|
|存取member快|存取member慢|
|可以不使用new||
|只存數據推荐|大量邏輯時推荐|
