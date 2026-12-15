# mk-IndustrialWasteBox

mkto1001 が作ったHTMLミニゲーム（クソゲー）の置き場。

**公開ページ: https://mkto1001.github.io/mk-IndustrialWasteBox/**

## 収録ゲーム

| ゲーム | ファイル | 内容 |
|---|---|---|
| セーブデータ大戦 ZXQ9 | `games/sebudetada-zhan.html` | .zxq9 セーブ文字列を半角英字で改竄して強くなるオートバトル。プレビュー付き改竄、負けるまで連戦、セーブ対戦、敗北時の呪いとバックアップ戦略 |
| DATA DUNGEON | `games/data-dungeon.html` | 毎回形が変わるダンジョン探索RPG。敵は種族×特性のランダム生成、スキル2枠の厳選制、難易度3段階、商人で金貨を使える |
| ORDER HELL | `games/order-hell.html` | シャッフルされた数字を1から順に押す。難易度ごとに盤面の呪いが増える。制限時間なし |
| 回転算数 SPIN MATH | `games/spin-math.html` | 文字が高速回転する四則演算。60秒、間違えると煽られる |
| ワードバトル | `games/wadobatoru.html` | 打った単語がステータスになって戦う。CPU戦／対人戦 |
| FLASH GRID | `games/flash-grid.html` | 光った瞬間を叩く反射神経ゲーム |
| JUST TAP! | `games/just-tap.html` | 0.1秒を狙う1本指ゲーム |
| TOKEN BURNER '79 | `games/token-burner.html` | トークンを燃やすためだけのゲーム |

## 追加のしかた

1. 単一HTMLファイルを `games/` に置く
2. トップの `index.html` にカードを1枚足す
3. push すれば GitHub Pages に反映される

各ゲームは外部ファイルなしの単一HTMLで作ること。`localStorage` は必ず try/catch ラッパー経由で使う（環境によって例外を投げるため）。
