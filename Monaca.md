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
| 2008年 | : | Java, C++ |
| 2014年 | Objective-C, Swift | : |
| 2017年 | : | Java, C++, Kotlin |

**ここに掲載した言語は、代表的な言語のみ記載しております。**

### iPhoneの開発の歴史

#### Objective-C (2007年〜)

`Objective-C` は `C言語` をベースにしたオブジェクト指向型言語です。  
iPhoneは2007年に初代が発売されました。iPhoneには `iOS` というAppleが作成したOSが搭載されていますが、iOSのアプリ開発のネイティブ言語として採用されてのが `Objective-C` で、2007年以降iOSのアプリ開発で使われている言語です。

*Objective-C のサンプル*

```objectivec
NSString* converted;
NSDate* date = [NSDate date];

NSDateFormatter* formatter = [[NSDateFormatter alloc] init];
formatter.locale = [[NSLocale alloc] initWithLocaleIdentifier:@"ja_JP"];
[formatter setDateFormat:@"YYYY-MM-dd hh:mm:ss"];
converted = [formatter stringFromDate:date];

[formatter release];
```

### Swift (2014年〜)

`Swift` は2014年のWWDCで発表されました。  
`Objective-C` は大変優れた言語ではありましたが、 `Java` や `C#` など `C言語` の次世代言語と比較すると、どうしてもC言語特有の不便さが目立つようになりました。そこでモダンな次世代言語として `Swift` が開発されました。

*Swift のサンプル*

```swift
let date = Date()
let df = DateFormatter()

df.locale = Locale(identifier: "ja_JP")

df.dateFormat = "YYYY-MM-dd hh:mm:ss"
let converted = df.string(from: date)
```

### Android端末の開発の歴史

`Android端末` とは、 Google社が2005年にAndroid社を買収した後、Googleが中心となって設立された企画団体「オープン・ハンドセット・アライアンス」より、2007年に発表された携帯電話用ソフトウェアのプラットフォーム `Android` を搭載した携帯端末を指します。  
開発に採用されている `C++` は、Androidが `C` , `C++` で開発されているので、開発言語として採用されています。  
`Java` が開発言語に採用された理由は、`Java` が当時幅広く利用されていた言語で開発者は新しい言語を習得する必要がなく、すんなりと開発が始められるからです。

#### C++ (2008年〜)

```c++
CString SYSTEMTIMEToCString(SYSTEMTIME &systime)
{
    CString st_date = _T("yyyy'/'MM'/'dd");
    CString st_time = _T("HH':'mm':'ss");
    GetDateFormat(LOCALE_USER_DEFAULT, NULL, &systime, st_date, st_date.GetBuffer(), st_date.GetLength());
    GetTimeFormat(LOCALE_USER_DEFAULT, NULL, &systime, st_time, st_time.GetBuffer(), st_time.GetLength());
    st_date.ReleaseBuffer();
    st_time.ReleaseBuffer();

    CString st_datetime;
    st_datetime.Format(_T("%s %s"), st_date, st_time);
    return st_datetime;
}
```

#### Java (2008年〜)

```java
Date date = new Date();
SimpleDateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd hh:mm:ss");
String strDate = dateFormat.format(date);
```


