日本語 | [English](README.en.md)

# dataset-harry-potter-films

[相関図ビューアー](https://github.com/izanmaacv/relationship-visualizer) 用の映画版ハリー・ポッターの人物相関データです。『賢者の石』から『死の秘宝 PART2』まで、劇場公開された全8作を公開順に収録します。原作小説と描写が異なる場合は映画を優先し、派生作品は含めません。

## 見る・使う

1. [相関図ビューアー](https://relationship-visualizer.izanma-acv.workers.dev/)を開きます。
2. 左上の作品名 → 「手元の dataset.json を開く」を選びます。
3. このリポジトリの `dist/dataset.json` を選びます。ファイルはブラウザの外に送信されません。

このデータは「主要人物のみ」で開きます。「人物」セレクターから脇役も表示できます（アプリ 1.7.0 以降）。
人物によっては、死亡・退場などを機に指定時点から脇役となり、主要人物のみの表示から外れます。

## バージョン

| 項目 | 値 |
|---|---|
| データ形式 | `1.3` |
| 対応するアプリ | `1.7.0` 以降 |
| 確認 | `node tools/dataset.mjs version` |

## ライセンス

- このリポジトリで独自に整理したデータと紹介文は [CC0 1.0](LICENSE) です。
- `tools/` と同梱の Zod は CC0 の対象外で、[MIT License](tools/THIRD_PARTY_LICENSES.txt) です。
- 非公式のファン制作データです。作品名とキャラクターの権利は各権利者に帰属します。権利者との提携・公認関係はありません。

## ファイル

| 場所 | 内容 |
|---|---|
| `meta.json` | 作品名、時間軸、独自の関係、配置 |
| `characters/` | 人物。1人1ファイル |
| `groups/` | 寮、組織、派閥、家族。1グループ1ファイル |
| `dist/dataset.json` | アプリが読み込む自動生成ファイル |
| `tools/` | 検査と統合の道具。手で編集しない |

書き方はアプリの [DATA_SCHEMA.md](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.md) を参照してください。

## 直し方

Node.js 24 を使います。追加のインストールは不要です。

```sh
node tools/dataset.mjs validate .
node tools/dataset.mjs build .
```

データを直したら、生成した `dist/dataset.json` も一緒にコミットします。

## このデータの決まり

- **表示の時点:** 1作品につき1点で、その映画を見終えた時点までの情報を表示します。同じ映画の途中で始まり終わる主な関係も、その作品の点に載せます。
- **ネタバレ防止:** 登場・正体・関係・所属は映画で分かった時点から表示します。最終作の点にはエピローグも含まれます。JSONを直接読むと先の内容も見えます。
- **配置:** 映画4までは相関図と勢力図を寮別にし、映画5から派閥別に切り替えます。相関図を世代順にすると親子関係が段の基準になります。名付け親から名付け子、分霊箱の作り手から器に矢印を向けます。

## 出典

日本語表記と公開年は[ワーナー・ブラザースの作品一覧・キャスト情報](https://www.warnerbros.co.jp/harrypotter/feature/titlelist/)と[公式キャラクター紹介](https://www.warnerbros.co.jp/harrypotter/character/)を参照しました。登場と出来事は[映画シリーズのキャスト・各作品のあらすじ](https://en.wikipedia.org/wiki/Harry_Potter_(film_series))および [Harry Potter Wiki](https://harrypotter.fandom.com/wiki/Main_Page) の映画に関する記述を参照しています。**外部ページには先の作品のネタバレが含まれる場合があります。**

<details>
<summary>映画と原作の違い・収録しなかった情報（ネタバレあり）</summary>

| 項目 | このデータでの扱い |
|---|---|
| ビル・ウィーズリー | 写真などの背景描写を除き、本人が登場する『死の秘宝 PART1』から収録。 |
| チョウ・チャン | 『不死鳥の騎士団』では真実薬で練習場所を明かす。自発的な裏切りにはしない。 |
| ピーター・ペティグリュー | 『死の秘宝 PART1』でドビーに気絶させられた後の生死は、映画では確認できないため不明とした。 |
| ホグワーツの寮 | 映画の台詞、制服、画面での役割に基づいて収録。他の卒業生との交友関係だけでは出身寮を割り当てない。 |
| パドマ・パチル | 映画ではパチル姉妹はともにグリフィンドール。[原作ではパドマはレイブンクロー](https://www.hp-lexicon.org/character/patil-family/padma-patil/#notes)。 |
| 屋敷しもべ妖精など | クリーチャー、アラゴグ、ナギニなど、台詞があるか物語に深く関わる者を収録。ウィンキーは映画には登場しない。 |
| 原作だけの設定 | 映画で確認できない生年、血縁、卒業後の役職などは追加していない。 |

</details>
