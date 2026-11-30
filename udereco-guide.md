# うでレコ 設定ガイド

最終更新日: 2026-11-30

## はじめかた

1. iPhoneに「うでレコ」を入れると、Apple Watchにも自動で入ります。入らないときは、iPhoneのWatchアプリの「利用可能なApp」から入れてください。
2. Watchで「うでレコ」を開き、赤い丸を押すと録音が始まります。はじめにマイクの許可を求められます。
3. 録音は1時間ごとにまとめてiPhoneへ送られます。録音を止めたときは、すぐに送られます。iPhoneで「うでレコ」を開くと、会話ごとに文字が並びます。

録音中のWatchには経過時間、電池の残り、フラグのボタン(オレンジ)、停止のボタンが出ます。フラグを押した場所はあとでiPhoneの画面で見つけられます。

## 文字起こしの方法を選ぶ

iPhoneの「設定」の「文字起こし」で選びます。はじめは「高速」です。

| 方法 | 向いている場面 | 外部への送信 | 料金 |
|---|---|---|---|
| 高速 | 1日の会話をあとで振り返る | なし | なし |
| 高精度 | 取りこぼしたくない会議 | なし | なし |
| 外部AIサービス | さらに精度がほしいとき | 録音を送信 | 各サービスの利用料 |

「高速」と「高精度」はiPhoneの中で処理するので、録音が外へ出ることはありません。

「高速」は5分の録音を数秒で文字にします。アプリを閉じたあとも、しばらくは処理を続けます。聞き取れない部分は文字にしないので、小さな声は抜けることがあります。iOS 26以降のiPhoneで使えます。それより前のiOSでは「高速」は表示されず、「高精度」がはじめの設定になります。

「高精度」は小さな声や離れた声まで拾います。5分の録音に数十秒かかり、アプリを開いている間だけ進みます。声が遠い場面では、実際には話していない文が混ざることがあります。

大事な会話だけを「高精度」で起こし直すこともできます。「設定」で「高精度」を選んでから、会話の画面で「再度文字起こし」を押してください。

日本語と英語の両方を使う場合は、「文字起こしの言語」を「自動(日英混在)」にします。録音1本ごとに、日本語か英語かを選んで起こします。

## 外部AIサービスを使う

OpenAI、Grok、Gemini、または自分で用意した接続先(その他)を選べます。

1. 使いたいサービスのサイトでAPIキーを発行します。
2. 「設定」の「文字起こし」で「外部AIサービス」を選び、サービスを選んでAPIキーを貼り付けます。
3. 「接続を確認」を押して、つながることを確かめます。
4. 「送信に同意」を押します。送り先と内容を確かめる画面が出ます。同意するまで、録音は送られません。

利用料は各サービスからお客様へ直接請求されます。日本語と英語が混ざる会話には、Geminiは向きません。

## サマリー・ToDo・校正

「設定」の「文字起こし」で「外部AIサービス」を選ぶと、「サマリーと校正」の欄が出ます。スイッチを入れると、会話ごとにサマリーとToDoを作ります。校正は文字起こしの誤りをAIに直させる機能です。どれも文字起こしの文面を外部AIサービスへ送るので、APIキーと送信への同意が必要です。「高速」か「高精度」を選んでいる間は、この機能は使えません。

## ユーザー辞書

家族や同僚の名前、社名などの固有名詞を入れると、外部AIサービスでの文字起こしと校正で、その語を正しく書きやすくなります。読点か改行で区切って入れてください。

「高速」は辞書を使わないので、欄が出ません。「高精度」は声のない場面に辞書の語だけが出た行を取り除くために使います。

入れる語は10〜20語までをおすすめします。多すぎると、声のない場面で辞書の語が文字として出てしまうことがあります。

## 電池を長持ちさせる

はじめの設定では、録音は1時間ごとにまとめてiPhoneへ送られます。「設定」の「iPhoneへ音声を送る間隔」を長くするほど、Watchの電池が長持ちします。録音中にすぐ文字を見たいときは、Watchの画面を下へ送って「○本を転送」を押すと、その場で送れます。

## 音声の保存期間

音声は、はじめの設定では7日で消えます。文字は残ります。まだ文字にしていない音声は、保存期間を過ぎても消えません。「設定」の「保存期間」で、30日、無期限、文字起こし後に都度削除から選べます。

## 困ったとき

| 症状 | 確かめること |
|---|---|
| 文字が出てこない | iPhoneで「うでレコ」を開いたままにして待つ。「待機中」と出ていれば順番待ちです |
| 「送信の同意が未設定」と出る | 「設定」で「送信に同意」を押す |
| 「Wi-Fi接続時に作成」と出る | Wi-Fiにつなぐか、「モバイルデータ通信を使用」をオンにする |
| Watchに「iPhoneに接続できません」と出る | iPhoneが近くにあるか、Bluetoothがオンかを確かめる。録音はWatchに残り、つながると送られます |
| 文字起こしがおかしい | 会話の画面で「再度文字起こし」を押す。方法や言語を変えてから押すと、新しい設定でやり直します |
| Watchに「設定>プライバシーとセキュリティ>マイクで許可してください」と出る | Watchの「設定」の「プライバシーとセキュリティ」の「マイク」で、うでレコをオンにする |
| 「APIキーが正しくありません」と出る | 「設定」でAPIキーを貼り直し、「接続を確認」を押す |
| 英語の会話が読めない文字になる | 「文字起こしの言語」を「自動(日英混在)」か「English」にして、「再度文字起こし」を押す |

## 録音するときのお願い

会話を録音するときは、相手の了解を得てください。職場や施設の決まりにも従ってください。

## お問い合わせ

vincourir.apps@gmail.com

[プライバシーポリシー](./udereco)

---

# Udereco Setup Guide (English)

Last updated: 2026-11-30

## Getting started

1. Install Udereco on your iPhone. It is added to your Apple Watch automatically. If it is not, add it from Available Apps in the Watch app on your iPhone.
2. Open Udereco on the watch and tap the red circle to start recording. You are asked to allow the microphone the first time.
3. Recordings are sent to your iPhone every hour, or as soon as you stop recording. Open Udereco on the iPhone to see the text, grouped by conversation.

While recording, the watch shows the elapsed time, the battery level, a Flag button (orange), and a Stop button. Moments you flag can be found later on the iPhone.

## Choosing how to transcribe

Choose under Transcription in Settings on the iPhone. The default is Fast.

| Method | Good for | Sent externally | Cost |
|---|---|---|---|
| Fast | Looking back at the day's conversations | Nothing | None |
| Accurate | Meetings where you don't want to miss anything | Nothing | None |
| External AI Service | When you want more accuracy | Recordings | The service's fees |

Fast and Accurate run on the iPhone, so recordings never leave the device.

Fast turns a 5-minute recording into text in a few seconds and keeps working for a while after you close the app. It leaves out parts it cannot hear, so quiet voices may be missing. It requires iOS 26 or later. On earlier versions Fast is not shown and Accurate is the default.

Accurate picks up quiet and distant voices. It takes tens of seconds for a 5-minute recording and works only while the app is open. When voices are far away, it may add sentences that were never spoken.

You can transcribe only the important conversations again with Accurate. Choose Accurate in Settings, then tap Transcribe Again on the conversation screen.

If you speak both Japanese and English, set Language to Auto (Japanese and English). Each recording is transcribed in whichever language it is in.

## Using an external AI service

You can choose OpenAI, Grok, Gemini, or your own endpoint (Other).

1. Get an API key from the service's website.
2. Under Transcription in Settings, choose External AI Service, choose the service, and paste the API key.
3. Tap Test Connection to check that it works.
4. Tap Allow Sending. A dialog shows where the data goes and what is sent. Nothing is sent until you allow it.

Fees are charged to you directly by each service. Gemini is not suited to conversations that mix Japanese and English.

## Summary, To-Do, and Proofread

When External AI Service is chosen under Transcription, the Summary and Proofread section appears. Turn on the switches to get a summary and to-dos for each conversation. Proofread asks the AI to correct transcription errors. All three send the transcript text to the external AI service, so they need an API key and your agreement to send. They are not available while Fast or Accurate is chosen.

## Custom Words

Add names of family, coworkers, and companies to help the external AI service spell them correctly in transcription and proofreading. Separate words with commas or line breaks.

Fast does not use custom words, so the field is not shown. Accurate uses them only to remove lines where a custom word appears although nobody spoke.

We recommend 10 to 20 words. With too many, the words may appear as text where nobody spoke.

## Saving battery

By default, recordings are sent to your iPhone every hour. A longer interval under Send Audio to iPhone in Settings makes the watch battery last longer. To see the text sooner while recording, scroll down on the watch and tap Send Files to send the recordings right away.

## How long audio is kept

By default audio is deleted after 7 days. Text is kept. Audio that has not been transcribed yet is kept even after that period. Under Keep Audio in Settings you can choose 30 Days, Forever, or Delete After Transcription.

## Troubleshooting

| Symptom | What to check |
|---|---|
| No text appears | Keep Udereco open on the iPhone and wait. Waiting means the recording is in the queue |
| "Sending not allowed" appears | Tap Allow Sending in Settings |
| A message about Wi-Fi appears | Connect to Wi-Fi, or turn on Use Cellular Data |
| The watch shows "Can't connect to iPhone" | Check that the iPhone is nearby and Bluetooth is on. Recordings stay on the watch and are sent when it reconnects |
| The transcript looks wrong | Tap Transcribe Again on the conversation screen. Change the method or language first to use the new setting |
| The watch shows "Allow in Settings > Privacy & Security > Microphone" | On the watch, open Settings > Privacy & Security > Microphone and turn on Udereco |
| "API key is invalid" appears | Paste the API key again in Settings, then tap Test Connection |
| An English conversation becomes unreadable text | Set Language to Auto (Japanese and English) or English, then tap Transcribe Again |

## When you record

Get consent before recording a conversation. Follow the rules of your workplace or venue.

## Contact

vincourir.apps@gmail.com

[Privacy Policy](./udereco)
