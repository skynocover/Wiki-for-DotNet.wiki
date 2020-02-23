# struct

> 要良好封裝時推荐使用,因為總是回傳Struct的唯讀屬性

- 可以實作介面,不能繼承類別
- 有特性及欄位,以定義方法
- 封裝後才會存在於heap內
- 參考[記憶體的使用](記憶體的使用)

## 值複製,非參考複製

> 複製值,而非複製參考  
> 因此不需要new

- White及Ｗhite2其實指向同一物件,因此兩個會一起改變
- 但Struct是值複製,因此本體沒變

```C#
 class program
    {
        static void Main(string[] args){  
            //Class
            var white = new DogObj("White","WTF");
            var white2 = white;
            white2.name = "White2";
            white2.bark = "FTW";
            white.Bark();
            //Struct
            var dark = new DogStr("Dark","Huh?");
            var dark2 = dark;
            dark2.name = "dark2";
            dark2.bark = "huH!";
            dark.Bark();
        }
    }
    /*
    My name is White2 , FTW!FTW!
    My name is Dark , Huh?!Huh?!
    */
    public class DogObj{
        public string name;
        public string bark;
        public DogObj(string name,string bark){
            this.name = name;
            this.bark = bark;
        }
        public void Bark(){
            Console.WriteLine("My name is {0} , {1}!{1}!",name,bark);
        }
    }
    struct DogStr{
        public string name;
        public string bark;
        public DogStr(string name,string bark){
            this.name = name;
            this.bark = bark;
        }
        public void Bark(){
            Console.Write("My name is {0} , {1}!{1}!",name,bark);
        }
    }
```

## 幫助封裝

```C#
private DogStr dog;
public DogStr Dog{
    get{return dog;} //若是物件則會回傳參考,是struct則只會回傳值,不必擔心原本的物件被修改
}
```

## 與物件的差別

|Struct|Class|
|:----:|:----:|
|成員預設public|成員預設private|
|存取mthod慢|存取mthod快|
|存取member快|存取member慢|
|可以不使用new||
|只存數據推荐|大量邏輯時推荐|
|值型別|參考型別|
|可以建立副本|沒辦法建立副本|
