## Webアプリ

`sign-in/` ：サインイン画面

`tokyo/` ：東京都 災害対策本部 ダッシュボード

- 市区町村ごとの避難所の数
- 市区町村ごとの使用可能な避難所の割合
- 市区町村ごとの避難者の数
- 市区町村ごとの避難所のキャパシティに対する避難者の割合
- 避難した / 避難してない の割合
- 無事 / 軽傷 / 重体 / 死亡 / 行方不明 の割合
- 全体として足りない物資ランキング
- 物資が足りてない避難所ランキング

`tokyo/evacuees/` ：ダッシュボード + 避難者のリスト

`tokyo/supplies/` ：ダッシュボード + 物資のリスト

`tokyo/shelters/` ：ダッシュボード + 避難所のリスト

`tokyo/cities/[city]/` ：市区町村 ダッシュボード

- 避難所ごとの避難者の数
- 避難所ごとのキャパシティに対する避難者の割合
- 避難した / 避難してない の割合
- 無事 / 軽傷 / 重体 / 死亡 / 行方不明 の割合
- 全体として足りない物資ランキング
- 物資が足りてない避難所ランキング

`tokyo/cities/[city]/evacuees/` ：ダッシュボード + 避難者のリスト

`tokyo/cities/[city]/supplies/` ：ダッシュボード + 物資のリスト

`tokyo/cities/[city]/shelters/` ：ダッシュボード + 避難所のリスト

`tokyo/cities/[city]/shelters/[shelterId]/` ：避難所ダッシュボード

- 避難者の数
- キャパシティに対する避難者の割合
- 避難した / 避難してない の割合
- 無事 / 軽傷 / 重体 / 死亡 / 行方不明 の割合
- 足りない物資ランキング

`tokyo/cities/[city]/shelters/[shelterId]/reception/` ：QRコード表示

`tokyo/cities/[city]/shelters/[shelterId]/accesses/` ：入退履歴一覧 + 手動作成

---

<h2>全体状況ダッシュボード</h2>
<hr>
<ul>
<li>
<p>画面イメージ</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/afc63e38-d91d-4a65-829a-b233baf2d884/173828be-ae75-40fa-8a43-b62a4190e304/image.png" alt="image.png"></p>
</li>
</ul>
<p>地図上に表示するうえで必要な情報</p>
<ul>
<li>座標</li>
<li>避難所名</li>
<li>適した災害</li>
</ul>

避難所名 | 危険度 | 定員 | 避難人数 | 占有率 | 不足物資の有無 | 要請
-- | -- | -- | -- | -- | -- | --
寺尾小学校 | 安全 | 1000 | 800人 | 80％ | 無 | 無
AC大学 | 危険 | 5000 | 4500人 | 90% | 有 | 有


<!-- notionvc: e2eb390e-1b84-4616-b324-7b484c6959d9 -->