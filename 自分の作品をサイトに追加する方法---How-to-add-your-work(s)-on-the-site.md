方法は2つあります。どちらかを選んでください。
# ①HTMLに自分で作品を追加する
1. masterから作業ブランチを切る
1. HTMLに書き加える（既に載っている作品を参考に）   
例：li~/liが一つの作品を表示する塊だと思ってください。classも同じようにつけないと、見た目が他の作品と同じようになりません。 
```html
<li class="works__card">
    <a class="works__link works__link--twitter"
       href="https://twitter.com/akane45_gun/status/1233648245290594305">
    <img class="works__img"
         src="https://pbs.twimg.com/media/ER7Mif7UcAAg8ng.jpg"/>
    </a>
</li>
```
3. 作業ブランチからmasterにプルリクを送る

→masterにプルリク送る際にこちらで確認します
# ②作品追加依頼のissueを立てる
1. issue内に作品公開場所へのリンク、もしくは作品データ本体を貼る

→手が空いてる時に林が追加します

# 注意点
載せることができるのは、GitHubのリポジトリに直接上げても良い画像・動画（GIF含む）、Twitterの画像、NEORTの画像・動画（iframeタグで埋め込めるもの）です。

Twitter上の動画は載せることができません。（Twitterの動画へのリンクアドレスは、別ドメインであるこのサイトから直接参照できないため。）