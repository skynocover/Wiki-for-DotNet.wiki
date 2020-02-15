# ToString()

> ToString()可以被覆寫
> 在偵錯時查看物件就是使用ToString()

```C#
public override string ToString(){
    return "suits:"+this.suits +" values:"+this.values;
}
```

- 覆寫前  
![覆寫前](./pic/tostring_0.png)

- 覆寫後  
![覆寫後](./pic/tostring_1.png)
