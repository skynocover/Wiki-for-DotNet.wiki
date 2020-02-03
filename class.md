# class

類別若要跨多個檔案宣告,必須使用partial

## 靜態類別

```C#
public static class global{
}
// 不需要new即可使用
```

- static內的所有方法都必須是static
- new跟static最大差異就是new一次可以有多種特定資料,不會互相影響,static只有一種

## 特性

```C#
private int num;
public  int numx3;
public int Num{
    get{
        return num;
    }
    set{
        num = value; //value 被寫入的數值,不用宣告即可使用
        numx3 = num *3; //numx3 因為是公開屬性因此可以被 ~.numx3修改
    }
}
```

如果使用

```C#
get{
    set;
}
```

即可讓屬性變成唯讀
