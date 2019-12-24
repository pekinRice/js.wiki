# 目的
開いてるページのイベントタイトル一覧を取得できます。（復数ページある時は、復数移動して下さい。自動スクレイピングはしてないです。）

# 使い方
Chromeで https://www.eventernote.com/users/（自分の名前）などを開く（欲しいイベントのリストページを開く）
WindowsはF12、 MacはCtrl+Shift+i を押してコンソール出す。
以下のコマンドを打つ。

```
var x='clearfix ',d=''; [...document.getElementsByClassName(x)].forEach(a=>{if(a.className==x||a.className==x+'past'){var b=a.getElementsByTagName('p')[0];var c=a.getElementsByTagName('h4')[0]; e=a.getElementsByClassName('actor')[0]; if(b){d=`${b.innerText.replace(/(\().+(\))/g, "")}${c.innerText}【${e.innerText.replace(/(\r?\n)|(出演者: )/g,"")}】\r\n`+d}}});console.log(d);
```

# 使用イメージ
![default](https://cloud.githubusercontent.com/assets/24845564/21575390/06cc50cc-cf4e-11e6-9b24-c86ce29508b7.png)

