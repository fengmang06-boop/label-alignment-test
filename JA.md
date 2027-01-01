# A4 ラベルの印刷ずれを普通紙 2 枚で確認する

コーヒー豆の袋や商品のシールをまとめて印刷する前に、用紙の送り方と倍率を確認できます。

[ブラウザーで無料チェック（英語）](https://sheetnudge.comet-mink-8698.chatgpt.site/label-alignment-test?utm_source=github) ・ [A4 テスト用紙](./A4-Gauge.pdf) ・ [レターサイズ](./Letter-Gauge.pdf)

## A4 ラベル 144 枚の無料練習

ZIP の展開や印刷は不要です。[元の 3 ページ PDF](https://github.com/fengmang06-boop/label-alignment-test/raw/refs/heads/main/A4-48-Practice.pdf) を保存し、[無料補正ツール](https://sheetnudge.comet-mink-8698.chatgpt.site/?utm_source=github#shift-only) の「Open PDF」で開きます。全体が右へ 2 mm、上へ 1.2 mm ずれる例です。「Same shift everywhere」で横に **2**、縦に **-1.2** を入力します。「Export page 1 free」で書き出し、[正解の先頭ページ](https://github.com/fengmang06-boop/label-alignment-test/raw/refs/heads/main/A4-48-Expected-page-1.pdf) と同じ倍率で四隅を比べます。数値は練習用です。実際の印刷にはご自身の測定値を使ってください。

## 普通紙を使う手順

1. オフラインで使う場合は、GitHub の「Code → Download ZIP」から一式をダウンロードし、展開後に Check.html を開きます。PDF は同じフォルダーに置いてください。
2. 用紙サイズを A4 に合わせます。普通紙に同じ設定で 2 回印刷します。縦向き、実際のサイズ（100%）を選び、用紙に合わせる設定やフチなし拡大を解除します。
3. 紙の端から最も近い十字の中心までを mm で測ります。入力順は Left（左）、Right（右）、Top（上）、Bottom（下）です。基準は各 20 mm です。ずれの量ではなく、実測した距離を入力してください。
4. 線が斜めになる、または曲がる場合はチェックを入れます。「Check alignment」を押します。

| 表示 | 次に試すこと |
| --- | --- |
| Mostly a fixed shift | 例えば 2 枚とも左 22、右 18、上 20、下 20 なら、原稿を左へ 2 mm 移動します。 |
| Scale drift | 下の段ほどずれる場合は倍率と用紙サイズを確認します。 |
| Pause before printing | 給紙ガイドや用紙設定を確認して再測定します。2 回の差が 0.5 mm を超える場合は補正を見送ります。 |
| No clear printer error | ラベルの品番、余白、行間隔を確認します。 |

数値は判断の目安です。実機での印刷試験は行っていません。普通紙とラベル紙では送り方が変わるため、試し刷りを未使用のラベル用紙と重ね、光に透かして四隅と最下段を確認してください。

この資料は SheetNudge の開発者が提供しています。測定と PDF の先頭 1 ページの補正は無料です。複数ページの一括補正と設定保存が必要な方には有料版もあります（1 名用、買い切り 6.90 米ドル）。個人情報や実際の宛名は GitHub に投稿しないでください。

## 左右・上下の入力を見比べる

[無料キットをダウンロード](https://github.com/fengmang06-boop/label-alignment-test/archive/refs/heads/main.zip)し、展開後に **Shift.html** を開きます。[A4 練習用 PDF](./A4-48-Practice.pdf) は 4 列 × 12 段、全 3 ページです。特定のラベル製品用のひな形ではありません。

すべての段が右へ 2 mm、上へ 1.2 mm ずれる例です。「Show after correction」で補正後の位置を確認できます。[PDF 補正ツール](https://sheetnudge.comet-mink-8698.chatgpt.site/?utm_source=github#shift-only)で「Same shift everywhere」を選び、横に **2**、縦に **-1.2** と入力します。ツールが左へ 2 mm、下へ 1.2 mm 移動します。符号を自分で反転しないでください。

先頭ページの書き出しは無料です。PDF 上で左上の枠の位置が左から 6 mm、上から 14.2 mm になれば正解です。実際の印刷には「Use my readings」を選び、ご自身で測定した値を使ってください。段ごとにずれ方が異なる場合は先に Check.html を使ってください。
