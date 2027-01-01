# 画像→プロンプト生成

画像を添付すると、画像生成用の**プロンプト**と**ネガティブプロンプト**を生成するツールです。

公開URL: https://leica-experiment.github.io/image-prompt-generator/

- 添付枠は1つ、最大4枚まで（タップ選択／ドラッグ＆ドロップ／貼り付け）
- 「タグで生成」「文章で生成」「構図出力」「自分で作成」の各ボタン
- 生成結果はボタンの下に、プロンプト／ネガティブプロンプトを分けて表示（コピー付き）
- キャラクター・人物・NSFW・グロテスク系の要素にも対応
- 複数枚の場合は共通要素を優先して1つのプロンプトに統合
- UIにネオン系統の発光色は使っていません

## 仕組み

- まずブラウザ内のエンジン（WD ConvNeXt Tagger v3 INT8、ONNX Runtime Web）で画像を読み取り、プロンプトとネガティブプロンプトを作成します。初回のみ約100MBのモデルをダウンロードし、以降はブラウザのキャッシュを使います。
- Gemini APIキーを設定している場合、全ての生成ボタンで、エンジン生成後に画像＋プロンプト＋ネガティブプロンプトをGemini APIへ送り、修正・追加・整形した結果を表示します（Geminiエンジン）。キー未設定・Gemini失敗時はエンジンの結果のみを表示します。
- 「Tsubaki.2 Proで生成」は、PixAI Tsubaki.2（Proモード）向けの自然言語プロンプトをGeminiで生成する機能です。追加指示欄があり、画像なし＋テキスト指示のみでも生成できます。

## Gemini連携（BYOK方式）

APIキーはコード内に含まれていません。使う人が自分のGemini APIキーを入力し、ブラウザの `localStorage` にのみ保存する方式です。

1. [Google AI Studio](https://aistudio.google.com/) で「Get API key」→「Create API key」からキーを作成します。課金は有効にせず、無料枠のキーを使ってください。
2. 公開ページを開き、「Geminiエンジン（自分のAPIキー）」パネルでキーを入力して保存します。モデルは無料枠のFlash系（既定 `gemini-3.8-flash`）から選べます。混雑時は別の無料枠モデルへ自動で切り替えます。
3. 画像を添付して各生成ボタンを押すと、エンジン生成後にGeminiで整形されます。「Tsubaki.2 Proで生成」は追加指示と合わせて使えます。

注意:

- Gemini整形・Tsubaki.2生成のときだけ、画像がGoogleのGemini APIへ送信されます。無料枠では、送った内容がGoogleの製品改善に使われることがあります。
- キーのHTTPリファラー制限をかける場合は、公開URL `https://leica-experiment.github.io/image-prompt-generator/*` を許可してください。
- Geminiのチャット側からこのリポジトリへ直接接続する機能はありません。Geminiにリポジトリの内容を読ませたい場合は、下記のraw URLを渡してください。

## ファイル

- `index.html` … ツール本体（Geminiエンジン・Tsubaki.2 Pro生成を含む単一ファイル）
- `gemini-tsubaki2.js` … Tsubaki.2 Pro生成モジュールの参照用コード（システムプロンプト全文を含む）
- `tags.csv` … モデルのタグ一覧（selected_tags.csv）
- `manifest.json` … PWAマニフェスト
- `LICENSE-model.txt` / `NOTICE.md` … モデルのライセンスと帰属表示

## raw URL（外部AIに読ませる用）

- README: https://raw.githubusercontent.com/Leica-experiment/image-prompt-generator/main/README.md
- gemini-tsubaki2.js: https://raw.githubusercontent.com/Leica-experiment/image-prompt-generator/main/gemini-tsubaki2.js
- gemini-tsubaki2.txt（.jsが取得できないAI向けの同一内容テキスト版）: https://raw.githubusercontent.com/Leica-experiment/image-prompt-generator/main/gemini-tsubaki2.txt
- index.html: https://raw.githubusercontent.com/Leica-experiment/image-prompt-generator/main/index.html
