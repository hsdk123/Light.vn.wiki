このページはLight.vnでノベルを作る際に必要な基礎に関してご説明します。  
Light.vn 1.0.1に基づいた内容となります。
(現在作成中)
  
---
####実行可能ファイル
* __Light.exe__  
![](https://raw.github.com/hsdk123/Light.vn/master/screenshots(tut)/light_tut151110.png)  
ノベルプログラム。ウインドウ上段にノベル名と使用中のLight.vnバージョンが書かれてあります。エンジンが最新バージョンがどうか確認するに有用なので、バグ等発生する際は先ずエンジンバージョンをご確認いただければ幸いです。
  
* __LightEditor.exe__  
![](https://raw.github.com/hsdk123/Light.vn/master/screenshots(tut)/light_tut151110_1.png)  
ノベル製作の為のエディター。右にスクリプト、左にリアルタイムプレビュー画面、左下に簡易操作ボタンとコマンド目録などがあります。エディター下段にはFPSやマウス位置情報等が表示されます。

#####[ 実行関連 ]  
Light.vnのエディターであるLightEditor.exeは.Net 4.0 fullを必要とします。
(WinXP Service Pack 3 以上の環境で動作）
PCに既にインストールされている場合も多いですが、もしエディター起動時問題が
発生した場合は以下で.Net 4.0 Fullをダウンロードしてください。
http://www.microsoft.com/en-us/download/details.aspx?id=17851

Light.vnのゲームアプリケーションであるLight.exeは
他に何かをダウンロードする必要は無く、単独で起動します。
  
---
####操作方法
  
基本的に「キーボード」と「マウス」操作を支援しております。Light.vnサンプルではEnter,左クリックでノベル進行、右クリックでメニュー表示・非表示、スペースでテキストボックス表示・非表示、マウスウィールアップでバックログ表示をしております。より詳しい内容は[「ここ」](http://wiki.lightvn.net/index.php/%E3%82%AD%E3%83%BC%E3%83%88%E3%83%AA%E3%82%AC%E3%83%BC%E8%A1%A8)をご確認ください。
  
---
####プロジェクトフォルダー構成
  
#####[ 素材関連 ]
* __BGM__  
背景音楽が入るフォルダー [(関連コマンド目録)](https://github.com/hsdk123/Light.vn/wiki/a.-%E7%B4%A0%E6%9D%90%E9%85%8D%E7%BD%AE-(%E9%9F%B3%E3%83%BB%E5%8B%95%E7%94%BB))
  
* __Fonts__  
フォントが入るフォルダー [(関連コマンド目録)](https://github.com/hsdk123/Light.vn/wiki/a.-%E7%B4%A0%E6%9D%90%E9%85%8D%E7%BD%AE-(%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88))
  
* __Images__  
背景・絵が入るフォルダー [(関連コマンド目録)](https://github.com/hsdk123/Light.vn/wiki/a.-%E7%B4%A0%E6%9D%90%E9%85%8D%E7%BD%AE-(%E8%83%8C%E6%99%AF,-%E7%B5%B5,-%E8%83%8C%E6%99%AF%E9%9F%B3))
  
* __Movies__  
動画が入るフォルダー [(関連コマンド目録)](https://github.com/hsdk123/Light.vn/wiki/a.-%E7%B4%A0%E6%9D%90%E9%85%8D%E7%BD%AE-(%E9%9F%B3%E3%83%BB%E5%8B%95%E7%94%BB))
  
* __Particles__  
パーティカル効果が入るフォルダー
  
* __Scripts__  
スクリプトが入るフォルダー [(関連コマンド目録)](https://github.com/hsdk123/Light.vn/wiki/b.-%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%EF%BC%88%E3%82%B8%E3%83%A3%E3%83%B3%E3%83%97%E7%AD%89%EF%BC%89)
  
* __SFX__  
効果音が入るフォルダー [(関連コマンド目録)](https://github.com/hsdk123/Light.vn/wiki/a.-%E7%B4%A0%E6%9D%90%E9%85%8D%E7%BD%AE-(%E9%9F%B3%E3%83%BB%E5%8B%95%E7%94%BB))
  
* __Shaders__  
特殊効果が入るフォルダー
  
* __Voices__  
ボイス関連素材が入るフォルダー [(関連コマンド目録)](https://github.com/hsdk123/Light.vn/wiki/a.-%E7%B4%A0%E6%9D%90%E9%85%8D%E7%BD%AE-(%E9%9F%B3%E3%83%BB%E5%8B%95%E7%94%BB))
  
#####[ エンジン関連 ]
* __export__  
ノベル配布関連ファイルが入るフォルダー
  
* __Config__  
ノベル設定関連ファイルが入るフォルダー
  
* __Dlls__  
エンジン関連ファイルが入るフォルダー
  
* __SaveData__  
ノベルセーブデータが入るフォルダー   
(既読スキップ、全域変数関連などもここにセーブされます)
  
---
####ノベル製作時参考出来るプロジェクト
  
[Light.vn テンプレート](http://wiki.lightvn.net/index.php/%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB)
* Light.vnでビジュアルノベル製作時すぐ使用できる「簡単なテンプレート」を提供するために作られました。Scripts\scenario_0.txt ファイルにシナリオを入れ、Scripts\title.txt ファイルの編集でタイトル画面を調整さえすれば、簡単に自分のノベルを完成できるようにしました。

[Light.vnでつくる短編ノベルゲームプロジェクト](http://lightvn.net/project/short)
* Light.vn で短編ノベルゲームを作ってみようという趣旨で、2014年7月末参加者を集め、 8月中に作業し、9月7日に公開しました。 
ギャラリー、回想モード等の機能がすべて具現されており、システム・演出・素材の配置等が自由に参考できるようプロジェクト内のスクリプトは全て公開されています。
  
---
####フィードバックに関して

* __質問・提案・機能追加の要望等__  
Light.vnはユーザーの皆さんからのフィードバックがあってこそ成長できております。質問・提案・機能追加の要望等ありましたら、[「bbs」](http://lightvn.net/bbs)や[「ツイッター」](https://twitter.com/daegon137)、メール等でご連絡いただければ幸いです。

* __バグ・エラー__  
Light.vnにはバグ・エラー等を管理するためにいくつかの装置が用意されております。バグ・エラー発生の際は[「ここ」](https://github.com/hsdk123/Light.vn/wiki/*%E3%83%90%E3%82%B0%E3%83%BB%E3%82%A8%E3%83%A9%E3%83%BC%E3%81%AB%E9%96%A2%E3%81%97%E3%81%A6)をご確認ください。

  