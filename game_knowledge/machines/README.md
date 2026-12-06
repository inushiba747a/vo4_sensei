# machines

機体別の知識を **系列 > 機体** の入れ子で置く。

```
machines/
├── _templates/        ひな形(系列・機体)
├── <系列スラッグ>/
│   ├── _series.md       系列共通の特徴・設計思想・共通の注意点
│   └── <機体スラッグ>.md  個々の機体(系列との差分・固有点のみ)
```

## ルール
- 系列共通の内容は `_series.md` に1回だけ書く。機体ファイルには固有点・差分のみ書く
- 新しい系列は `_templates/_series.md` をコピーして `<系列スラッグ>/_series.md` を作る
- 新しい機体は `_templates/machine.md` をコピーして系列ディレクトリ内に置く
- 系列・機体名の分類は公式情報に従い、自分で確定させる

## 系列ディレクトリ一覧

| スラッグ | 系列 |
|---|---|
| temjin | テムジン |
| vox | VOX |
| raiden | RAIDEN |
| bal | BAL |
| apharmd | APHARMD |
| myzr | MYZR |
| specineff | SPECINEFF |
| kagekiyo | 景清 |
| fei-yen | FEI-YEN |
| angelan | ANGELAN |
| guarayakha | GUARAYAKHA |

スラッグは英小文字(単語区切りのみハイフン可)。景清は `kagekiyo` としている。
