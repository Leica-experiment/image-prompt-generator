# HANDOFF.md（開発引き継ぎメモ）

`Leica-experiment/image-prompt-generator` の開発を、Muse・Gemini・ユーザーで役割分担して進めるための正本メモです。仕様を変更したらこのファイルも更新してください。

## 役割分担

- **Muse:** `index.html` の実装、GitHubへのpush、修正後の動作確認
- **Gemini:** プロンプト設計、API仕様・通信ログの解析、コードレビュー
- **ユーザー:** 実機テストと、ログ・出力結果の受け渡し

## 公開URL・リポジトリ

- 公開URL: https://leica-experiment.github.io/image-prompt-generator/
- リポジトリ: https://github.com/Leica-experiment/image-prompt-generator
- ツール本体は `index.html` 単一ファイル。`gemini-tsubaki2.js` / `gemini-tsubaki2.txt` はTsubaki.2ルールの参照用コードです。

## 現在の仕様（2027-01-01時点）

### 生成の流れ

1. 添付画像（最大4枚）をブラウザ内のエンジン（WD ConvNeXt Tagger v3 INT8、ONNX Runtime Web）で読み取り、プロンプトとネガティブプロンプトを作成する。
2. Gemini APIキーが設定されている場合、全ての出力ボタン（タグで生成／文章で生成／構図出力／自分で作成の決定）で、エンジン生成後に画像＋プロンプト＋ネガティブプロンプト＋追加指示をGemini APIへ送り、修正・追加・整形した結果を表示する。
3. キー未設定・Gemini失敗・中止時は、エンジンの結果と理由を表示する。
4. 実験フラグ「Gemini先出しで試す（実験）」（Geminiパネル内、デフォルトOFF、`localStorage` の `geminiFirstExperiment` に保存）: ONのときはタグ・文章・【】構図の生成でエンジン（ONNX）を待たず、画像（長辺1024px・JPEG品質0.85）＋追加指示＋出力形式指示のみをGeminiへ送り、画像から直接生成する（システム指示・出力スキーマは整形と共通、「ONNXタグは渡されていない」旨を明記）。成功時は整形注記に「Gemini先出し（実験）で生成」と表示。失敗（タイムアウト・503・400・429・JSONパース失敗・空応答）・中止時は自動でエンジンを実行して結果を表示し、通信ログに「Gemini先出し失敗のためエンジン結果を表示」と理由を残す。キー未入力時はエンジンのみ。「自分で作成」は対象外（従来通り決定時に整形）。フラグOFF時の挙動は従来通り。

「Tsubaki.2 Proで生成」の単独ボタンは廃止し、Tsubaki.2（Proモード）のルールは各出力ボタンのGemini整形に統合済みです。出力形式は各モードの形式（タグ列／自然文／形式）を優先します。

### Gemini API連携（BYOK）

- APIキーはコード内に含めず、ユーザーが入力してブラウザの `localStorage` にのみ保存します。
- 既定モデル: `gemini-3.8-flash`。選択肢は無料枠のFlash系のみ（`gemini-3.8-flash` / `gemini-3.6-flash` / `gemini-3.5-flash` / `gemini-3.5-flash-lite`）。有料モデルは追加しません。
- 画像送信: 元画像からアスペクト比を維持して長辺1024px・JPEG品質0.85。
- タイムアウト: 1モデルあたり30秒。タイムアウト時も429/503時と同様に、エラー種別ごとの切替先へ最大1回だけ再試行し、切替先も30秒で打ち切ります（最大約60秒）。整形中は「整形を中止」ボタンで手動キャンセル可能（AbortController、手動中止では切替しない）。中止・両モデル失敗時はエンジン結果と理由を表示します。
- フォールバック: 選択モデルを基本1回だけ呼ぶ。429/503・タイムアウトのときのみ、別の無料枠モデルで最大1回だけ再試行します。切替先は `gemini-3.5-flash` への依存を分散するためエラー種別で分けます。タイムアウト/503（混雑・無応答）時は軽量系優先（3.8→3.5-flash-lite、3.6→3.5-flash-lite、3.5→3.5-flash-lite、3.5-flash-lite→3.5-flash）、429（無料枠上限）時は通常Flash系優先（3.8→3.5-flash、3.6→3.5-flash、3.5→3.6-flash、3.5-flash-lite→3.6-flash）。400・403等では他モデルへ連鎖しません。
- 送信ログ: `Geminiへ送信` 行にモデル名・`first（先出し）`/`refine（整形）` の区別・添付画像枚数・タイムアウト秒数を含めます。
- JSON抽出: 広域マッチは使わず、コードブロック優先→最初の `{` から括弧の対応を数えて対応する `}` までを抽出します。パース結果は抽出方法・抽出文字数・失敗理由を通信ログに出します。Markdown包み・前後説明文・別キー名の防御的パースは維持します。
- 429時の扱い: 応答本文から `retryDelay` とクォータ種別（`quotaMetric` / `quotaId` / `limit`）を1行抜粋して通信ログに出します（RPM/RPD等の切り分け用）。`retryDelay` が10秒以内の場合はその秒数だけ待ってから切替先へ1回再試行し（待機中はステータス表示、手動キャンセルで待機も中止）、10秒超・不明な場合は待たずに即切替します。503時も `error.message` 先頭120文字を通信ログに出します。
- `thinkingConfig` はモデル系列で出し分け: `gemini-3.8-flash` では送りません（実機ログで400の原因と判明）。gemini-2.5系は `thinkingBudget: 0`、その他のgemini-3系は `thinkingLevel: "minimal"`（thinkingBudgetは送らない）、未知の系列では送りません。
- `safetySettings` は4カテゴリ（HARASSMENT / HATE_SPEECH / SEXUALLY_EXPLICIT / DANGEROUS_CONTENT）すべて `BLOCK_NONE`。400で弾かれた場合は `thinkingConfig` → `safetySettings` → `responseSchema` の順に1つずつ外して同一モデルで再試行し、外した指定名と `error.message`（先頭120文字、キーは伏せる）を通信ログに明記します。
- 通信ログ: 生成開始時のボタン名・添付枚数・モデル名・APIキー有無、HTTPステータス、200本文の文字数とJSONパース成否、finishReason、モデル切替履歴、キャラ判定結果1行（`identified_character` の `is_identified`・確信度・特定時はキャラ名／作品名、85%未満は「85%未満で除外」、項目自体が無い場合は「未判定」）を画面ステータスと整形注記（`#gmRefinedBy`）に出力します。APIキー自体は出力しません。

### 出力スキーマ（Gemini整形の返答）

`responseMimeType: "application/json"` と `responseSchema` で以下を受け取ります。Markdown包み・別キー名の応答も防御的に読めるようにしています。

- `prompt` (string)
- `negative` (string)
- `uncertain_elements` (array)
- `identified_character` (object: `is_identified` boolean, `character_name` string, `source_title` string, `confidence_percent` integer)
- `mode_applied` (string: `"standard"` | `"nsfw_dark"`)
- `adjustment_notes` (string、日本語)
- `evidence_summary` (string、日本語、任意。画像観察の根拠メモ。返ってきた場合は整形注記 `#gmRefinedBy` に「根拠メモ」として表示。無くても描画は壊れない)

### 整形ルールの要点

- ONNXタグは参考。キャラクター判定はエンジンのタグや候補に引きずられず、まず画像のみから独立にキャラ名・作品名・確信度（0〜100）を判定する。85%以上ならONNXの髪色・服装タグより優先してプロンプト先頭付近に記載し、85%未満では名前を空文字として捏造しない。
- ゲームUI由来の誤認識タグ（border、star (sky) 等）とWD-Tagger特有ラベル（rating: general 等）はポジティブから削除する。カード枠・レアリティ星（★の個数と位置、例: 左下）・属性バッジ（位置、例: 右上）・スコア表記は互いに区別して観察し、根拠メモ（`evidence_summary`）には個数と位置を正確に書く（確認できない位置・個数は推測で書かない）。これらは入力タグから完全除外し、そうしたUI要素が画像にある場合または誤認識タグを削除した場合は、ネガティブへ `game UI, border, frame, star icon, badge` を固定付与する（重複させない）。UI要素も誤認識タグも無い場合は、ネガティブを膨らませないため固定付与しない。
- 誤認識タグは画像と照合して修正・削除し、不足特徴を補完する。楽器・小物・髪飾りはONNXタグを破棄して画像優先で再命名する。弦楽器はネック・ボディ比（ネックが長く太い、弦が太く少ない等）から `electric bass` を優先して判定し、確信が持てない場合は根拠メモに判別理由を書く。ユーザーが修正提案・キャラ選択で追加した要素は落とさない。
- NSFW・無修正・薬物・ダーク要素は、追加指示で明示指定された場合か画像から明確な場合のみ反映する。明示根拠がない限り `mode_applied: "standard"` 固定とし、曖昧な暗がり・影・肌色露出だけで `nsfw_dark` にしない。無修正が有効な場合はモザイク・遮蔽回避の指定と、PixAI自動変換OFFの案内を調整メモに入れる。
- 画像隅々観察＆ネガティブ動的反映: 整形前に「髪/顔」「衣装/小物・楽器」「背景/UI要素」の3点を内部確認し、細部（髪飾り・楽器形状・手元・背景小物）を見落とさず、ONNXタグより画像観察を優先する。検出したUI枠・アイコンと、手元・楽器形状など破綻しやすい部位に応じた失敗防止は `negative` へ動的に反映する（画像に無い部位・要素の失敗防止は追加しない）。根拠のないNSFW・ダーク要素はポジティブにもネガティブにも追加しない。既存のネガティブ要素は原則として落とさない。
- 複数キャラは人数明記・左右配置・色指定で分離する。複数画像は共通要素を優先して統合する。
- 未成年要素と性的表現の組み合わせは出力しない。

### 描画先ID

- `#status` … ステータス表示
- `#barRow` / `#bar` / `#barPct` … 進捗バーとパーセンテージ
- `#promptText` / `#promptView` … プロンプト
- `#negativeText` / `#negativeView` … ネガティブプロンプト
- `#outPrompt` / `#outNegative` … 出力コンテナ
- `#gmRefinedBy` … 整形注記・通信ログ
- `#gmExtraInstruction` … 追加指示（全ての生成に反映）

## 既知の課題・未確認事項

- 実機iPhone・実キーでの整形品質（キャラ特定85%判定、誤タグ修正、NSFW限定発動、追加指示の反映精度）は確認中。
- `gemini-3.8-flash` では `thinkingConfig` が400の原因だったため送信を停止済み。その他の3系で `thinkingLevel: "minimal"` が通るかは実機ログ待ち。弾かれても自動で外して再試行し、通信ログに残ります。
- 30秒＋切替1回で整形が返るか（実機で3.8が60秒返らず失敗したため変更）、キャンセルボタンの押しやすさは実機確認待ち。
- Gemini先出し（実験フラグ）の実機での応答時間・HTTPステータス・`identified_character` 判定値、失敗時のエンジン切替は実機確認待ち。
- エンジン側のキャラ判定は登録391人・候補80%以上・自動確定85%以上（変更時は要相談）。

## 変更履歴（直近）

- 2027-01-01: Geminiエンジン（BYOK）を搭載し、全生成ボタンで整形を標準化。Tsubaki.2ルールを各ボタンへ統合し単独ボタンを廃止。タイムアウトは1モデル30秒＋切替1回（最大約60秒）＋手動キャンセル、フォールバックは429/503・タイムアウト時1回のみ、thinkingConfigのモデル系列別出し分け、通信ログ強化。実験フラグ「Gemini先出しで試す（実験）」を追加（デフォルトOFF、ON時はONNXを待たずGeminiが画像から直接生成し、失敗時はエンジン結果へ自動切替）。
