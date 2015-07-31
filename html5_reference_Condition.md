# WebAPI Document - GUIソリューション - リファレンス

## 探索条件パーツ

 * **構築**

 | 書式 | 解説 |
 | ---- | ---- |
 | expGuiCondition(container) | container の中に探索条件に必要な HTMLElement を生成します。<br>var conditonApp = new expGuiCondition(document.getElementById("condition")); |

 * **関数**

 | 書式 | 戻り値 | 解説 |
 | ---- | ------ | ---- |
 | dispConditionLight() | なし | 探索条件パーツを表示します |
 | getConditionLight([定数](html5_reference_Value):探索条件) | なし | 指定した探索条件を取得します  |
 | setConfigure(name, value) |  なし | 環境設定変更を行います |

 * **環境設定**

 | 書式 | 引数 | 説明 |
 | ---- | ---- | ---- |
 | plane | visible:表示/hidden:非表示 | 飛行機 |
 | shinkansen | visible:表示/hidden:非表示 | 新幹線 |
 | limitedExpress | visible:表示/hidden:非表示 | 特急 |
 | localBus | visible:表示/hidden:非表示 | バス |

## 全パーツ共通の環境設定

 * **環境設定**

 | パラメータ名 | 引数 | 説明 |
 | ------------ | ---- | ---- |
 | apiURL | 文字列(URL) | APIのURLを指定します |
 | agent | [定数](html5_reference_Value):端末種別 | 指定した端末種別向けのデザインに変更します |

 ※端末種別の指定は指定した端末以外を制限するものではありません。
