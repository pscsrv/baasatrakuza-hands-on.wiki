# Monacaとは

[Monaca](https://ja.monaca.io/) は

> #### 25万人が利用するアプリ開発クラウド
>  
> 汎用性の高いWeb技術でどんな種類のアプリも作れるように。Monacaを使うと、JavaScriptとHTML5の共通スキルセットで、  
> ・モバイル（iOS、Android）  
> ・デスクトップアプリ（Windows、macOS）  
> ・Webアプリ（SPA、PWA）  
> など多彩なアプリを開発できます。もちろんAngularやVue.jsなどの各種ライブラリにも対応。

*公式サイトより引用*

の説明どおり、 `HTML` と `JavaScript` を利用してスマホアプリを作成することができるクラウド型のアプリ開発プラットフォームです。

## スマホアプリ開発の歴史

日本で知名度のあるスマートフォン（以降スマホ）は `iPhone` と `Android端末` の二つだと思います。  
`iPhone` と `Android端末` の開発言語は大きく以下のようになっていました。

| 年 | iPhone | Android端末 |
|:--:|:--:|:--:|
| 2007年 | Objective-C | - |
| 2008年 | : | Java |
| 2014年 | Objective-C, Swift | : |
| 2017年 | : | Java, Kotlin |

### iPhoneの開発の歴史

#### Objective-C (2007年〜)

`Objective-C` は `C言語` をベースにしたオブジェクト指向型言語です。  
iPhoneは2007年に初代が発売されました。iPhoneには `iOS` というAppleが作成したOSが搭載されていますが、iOSのアプリ開発のネイティブ言語として採用されてのが `Objective-C` で、2007年以降iOSのアプリ開発で使われている言語です。

*Objective-C のサンプル*

```objectivec
NSString *objectId = @"object1";   // オブジェクトIDを指定します

// name 項目に対して前方一致条件を指定 ※ name LIKE "サンプル*"
RKZSearchCondition *searchCondition1 = [RKZSearchCondition initWithSearchConditionType:RKZSearchConditionLikeBefore searchColumn:@"name" searchValueArray:[@[@"サンプル"]mutableCopy]];

// short_name 項目に対して等価条件を指定 ※ short_name = "サンプル"
RKZSearchCondition *searchCondition2 = [RKZSearchCondition initWithSearchConditionType:RKZSearchConditionEqual
                                     searchColumn:@"short_name"
                                   searchValueArray:[@[@"サンプル"]mutableCopy]];
// 複数条件を指定
NSMutableArray *searchConditions = [@[searchCondition1, searchCondition2]mutableCopy];

// sort_no 項目の昇順を指定
RKZSortCondition *sortCondition1 = [RKZSortCondition initWithSortType:RKZSortTypeAsc sortColumn:@"sort_no"];
NSMutableArray *sortConditions = [@[sortCondition1]mutableCopy];

// データオブジェクト データ取得
[[RKZService sharedInstance]getDataList:objectId
                   searchConditionArray:searchConditions 
                   sortConditionArray:sortConditions
                   withBlock:^(NSMutableArray *rkzObjectDataArray, RKZResponseStatus *responseStatus) {
  if (responseStatus.isSuccess) {
    // データオブジェクト データ取得成功
    for (RKZObjectData *rkzObjectData in rkzObjectDataArray) {
      // 成功時にはuserDataに登録内容が格納されて返却されます
      NSLog(@"rkzObjectData.code          :%@", rkzObjectData.code);
      NSLog(@"rkzObjectData.name          :%@", rkzObjectData.name);
      NSLog(@"rkzObjectData.short_name      :%@", rkzObjectData.short_name);
      NSLog(@"rkzObjectData.sort_no         :%@", rkzObjectData.sort_no);
      NSLog(@"rkzObjectData.attributes['company'] :%@", rkzObjectData.attributes[@"company"]);
      NSLog(@"rkzObjectData.attributes['hoge']  :%@", rkzObjectData.attributes[@"hoge"]);
    }
  } else {
    // データオブジェクト データ取得失敗
    // 失敗時にはresponseStatusにエラー情報が格納されて返却されます
    NSLog(@"statusCode   :%@", @(responseStatus.statusCode));
    NSLog(@"message    :%@", responseStatus.message);
    NSLog(@"message    :%@", responseStatus.message);
  }
}];
```
### Swift (2014年〜)

`Swift` は2014年のWWDCで発表されました。  
`Objective-C` は大変優れた言語ではありましたが、 `Java` や `C#` など `C言語` の次世代言語と比較すると、どうしてもC言語特有の不便さが目立つようになりました。そこでモダンな次世代言語として `Swift` が開発されました。

*Swift のサンプル*

```swift
Objective-Cと同じ奴貼るぞ！
```

### Android端末の開発の歴史

#### Java (2008年〜)


