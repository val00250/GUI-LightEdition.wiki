# WebAPI Document - GUIソリューション - チュートリアル

## 1.はじめに

 * **ファイルの利用方法**

 ファイルをダウンロードして表示するサーバーへ設置してください。<br>
 なお、表示するページごとにJavaScriptをインクルードする必要があります。<br>
 インクルードは下記使用例を参考に記述してください。<br>

 `<script type="text/javascript" src="コンポーネント名.js?key=keycode" charset="UTF-8"></script>`

 ※ keycode の部分には、弊社発行のキーコードを記述します。<br>
 ※ コンポーネントのご利用には認証キーが必要になります。認証キーはサービス契約時に弊社より送付されます。<br>

 また、下記のパーツをご利用の場合はCSSファイルのインクルードも必要になります。<br>
 ・日付入力パーツ<br>
 ・駅名入力パーツ<br>
 ・探索条件パーツ<br>

 `<link class="css" rel="stylesheet" type="text/css" href="expCss/コンポーネント名.css">`

 * **UTF-8以外のエンコードの場合**

 スクリプト、および、CSSのエンコードはUTF-8で行っております。
 編集する場合はUTF-8対応のエディタをご利用ください。

 **対象環境**

 | OS            | バージョン | ブラウザ    | 備考 |
 | -------------- | ---------- | ------------ | ----- |
 | Windows       | xp/Vista/7 | IE8         | 追加のライブラリ("json2.js"等)が必要です。また、表示が崩れることがあります。 |
 | Windows       | Vista/7   | IE9         | 追加のライブラリ("json2.js"等)が必要です。 |
 | Windows       | 7/8       | IE10/IE11   | |
 | Windows       | 8.1       | IE11        | |
 | MacOSX        | 10.7以降  | Safari      | 最新版のみ対応 |
 | Windows/Mac   | -         | FireFox     | 最新版のみ対応 |
 | Windows/Mac   | -         | Chrome      | 最新版のみ対応 |
 | iOS | 5.1.1以降 | Safari    |             | |
 | Android(2.x系) | 2.3.4以降 | 標準ブラウザ | 一部端末では表示が崩れることがあります |
 | Android(3.x系) | 3.1以降   | 標準ブラウザ | |
 | Android(4.x系) | 4.0       | 標準ブラウザ | 4.1以降は未対応 |
 | Android(4.x系) | 4.0以降   | Chrome      | |
 | Android(5.x系) | 5.0以降   | Chrome      | |

## 2.基本機能

 1. [日付入力パーツ](html5_tutorial_DateTime)
 1. [駅名入力パーツ](html5_tutorial_Station)
 1. [探索条件パーツ](html5_tutorial_Condition)
 1. [ランドマークパーツ](html5_tutorial_Landmark)
 1. [回数券情報パーツ](html5_tutorial_Coupon)
 1. [経路探索パーツ](html5_tutorial_CourseLight)
 1. [駅情報パーツ](html5_tutorial_StationInfo)
 1. [路線情報パーツ](html5_tutorial_Rail)

## 3.IE8/IE9での制限

 * **制限事項**

 IE8/IE9は標準でJSONに対応していないため、そのままでは利用することが出来ません。<br>

 * **回避方法**

 IE8/IE9の場合は"json2.js"等を利用し、JSONへの拡張を行なってください。<br>
 なお、IE10/IE11やFIrefox、Chromeは標準で対応していますので、追加は不要です。<br>
