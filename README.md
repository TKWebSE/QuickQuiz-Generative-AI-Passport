# QuickQuiz-Generative-AI-Passport | 生成AIパスポート

**1アプリにつき1資格**。Quick Quizの共通雛形から派生した、分野別・苦手問題の反復学習用オフラインクイズです。

## 概要と教材範囲

- 2027年2月試験から適用の新シラバス
- 2026-12-30確認・2027年2月以降に向けた独自4択
- 新5章を対象とする初期問題集。複数選択や全試験範囲を網羅しない
- 試験時間：60分
- 出題数：60問
- 合格基準：非公開

初期収録：**30問**（5分野）。区分：original: 30問。公開過去問は再利用条件を確認したものだけ収録し、他は独自類題。公式教材ではなく、全試験範囲の網羅・合格を保証しません。解説・出典を表示します。

**レビュー状況**：初期教材の技術検証版。Claudeによる正解を伏せた独立解答・根拠・問題品質レビューは未完了です。実際の試験の前には主催者の最新情報を確認してください。

| 分野 | 問数 |
| --- | ---: |
| AIの基礎と歴史 | 6 |
| 生成AI | 6 |
| AIエージェント | 6 |
| 生成AIのリスク予防・AI倫理・ガバナンス | 7 |
| 生成AIの実践と活用事例 | 5 |

## 実際の画面（この資格版の起動確認）

| PCホーム | スマートフォン問題 | 解説 | 成績 |
| --- | --- | --- | --- |
| ![PCホーム](docs/screens-current/home-1280.png) | ![問題](docs/screens-current/question-360.png) | ![解説](docs/screens-current/feedback-360.png) | ![成績](docs/screens-current/result-360.png) |

## 利用方法

- PC：リポジトリを取得し index.html をブラウザで開く。通信・ログイン不要。
- Android：独立アプリID jp.tkwebse.quickquiz.generative_ai_passport。既存Quick Quizとは別の端末保存領域。 [ビルド手順](android/README.md)。Android実機・iOS・正式署名配布は未確認。
- 分野別演習、四択、正誤、解説、成績表、苦手問題の再演習。成績は端末保存、共有・同期なし。
- 問題ファイルは quiz.js。改訂時に別問題に同じIDを再利用しない。

## 利用条件・出典



- [2027年2月以降の新シラバス](https://guga.or.jp/assets/syllabus.pdf)
- [2026年10月までの旧シラバス](https://guga.or.jp/assets/syllabus_202610.pdf)
- [新シラバス発表](https://guga.or.jp/2026-10-01-1100-2)
- [試験概要](https://guga.or.jp/outline/)
- [公式サンプル（リンクのみ）](https://guga.or.jp/assets/sample.pdf)
- [公式QA](https://guga.or.jp/qa/)

## 技術検証

JavaScript構文とオフラインPlaywrightで、PC幅は全収録問題、スマートフォン幅は分野別演習・採点・苦手復習・履歴・表示を確認。README画像はこの資格版の実画面。GitHub Actionsで再実行。元の [Quick Quiz](https://github.com/TKWebSE/quick-quiz) main 27584d71ff22581f94a8795b775be3ddb627035c から独立コピー。親アプリの成績、私的データ、鍵、Git履歴はコピーしていません。旧雛形の参考画像は本資格版の現行画面ではありません。

## マスコットの操作感（PC）

問題画面の踊るほしぐがちゃんにマウスポインターを近づけると、ガウス関数の距離減衰で絵だけが最大約10%ふくらみます。近づく・離れる動きは指数減衰で滑らかに収束します。実際のクリック領域、選択肢、得点・履歴と標準スクロールは変わりません。タッチ端末では従来のタップのみ、「動きを減らす」が有効な環境では無効です。

下の画像はオフラインChromiumの実画面（ポインターがマスコット上にある状態）です。

![問題画面で近接反応が見えるPC画面](docs/motion/mascot-proximity.jpg)
