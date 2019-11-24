# Gitタグの使い方
使い方が分からなかったので、本運用に関係しそうな所だけを摘んでまとめた
署名付きのタグについては省略

## 参考サイト
- [Git公式ドキュメント](https://git-scm.com/book/ja/v1/Git-%E3%81%AE%E5%9F%BA%E6%9C%AC-%E3%82%BF%E3%82%B0#%E3%82%BF%E3%82%B0%E3%81%AE%E4%B8%80%E8%A6%A7%E8%A1%A8%E7%A4%BA)

## 概略


## タグの作成
### タグには注釈付き版 (annotated)と軽量版 (lightweight) の2通りがある
#### 注釈付き (annotated) 版
- 注釈付きタグとは  
タグにタグを作成した人の名前・メールアドレス・作成日時・タグ付け時のメッセージを付与出来る  
- タグの作成方法
``` bash
$ git tag -a v1.4 -m 'my version 1.4'
```  
- タグの確認方法  

タグの一覧表示
``` bash
$ git tag
v0.1
v1.3
v1.4
```  
タグの詳細表示  
``` bash
$ git show v1.4
tag v1.4
Tagger: Scott Chacon <schacon@gee-mail.com>
Date:   Mon Feb 9 14:45:11 2009 -0800

my version 1.4

commit 15027957951b64cf874c3557a0f3547bd83b3ff6
Merge: 4a447f7... a6b4c97...
Author: Scott Chacon <schacon@gee-mail.com>
Date:   Sun Feb 8 19:02:46 2009 -0800

    Merge branch 'experiment'
```  

#### 軽量 (lightweight) 版
- シンプルにタグを作成するだけ
- タグの作成方法
```
$ git tag v1.0
```
- タグの確認方法  

タグの一覧表示  
```
$ git tag
v0.1
v1.3
v1.4
```

タグの詳細表示  
``` bash
$ git show v1.4
tag v1.4
Tagger: Scott Chacon <schacon@gee-mail.com>
Date:   Mon Feb 9 14:45:11 2009 -0800

my version 1.4

commit 15027957951b64cf874c3557a0f3547bd83b3ff6
Merge: 4a447f7... a6b4c97...
Author: Scott Chacon <schacon@gee-mail.com>
Date:   Sun Feb 8 19:02:46 2009 -0800

    Merge branch 'experiment'
```

