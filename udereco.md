# うでレコ プライバシーポリシー

最終更新日: 2026-11-30

「うでレコ」(以下「本アプリ」)は、Apple Watchで録音し、iPhoneで文字起こしをするアプリです。本ポリシーは、本アプリが取り扱う情報について説明します。

## 取り扱う情報

### 録音と文字起こし
Apple Watchのマイクで録音した音声は、iPhoneへ転送され、お客様の端末の中に保存されます。文字起こしの結果、サマリー、ToDoも端末の中に保存されます。本アプリの開発者は、これらを受け取るサーバーを運営しておらず、内容を見ることはできません。

### アカウント情報
本アプリはアカウント登録を必要とせず、氏名・メールアドレス等の個人情報を収集しません。

### APIキー
外部AIサービスを使うためにお客様が入力したAPIキーは、端末のキーチェーンに保存され、そのサービスへの接続にのみ使用されます。

### 保存場所とバックアップ
録音、文字起こし、設定は、iPhoneの「ファイル」アプリの「うでレコ」フォルダから見ることができ、パソコンへつないで取り出すこともできます。iCloudバックアップまたはパソコンへのバックアップを有効にしている場合、これらはそのバックアップに含まれます。

## 情報の送信先

初期設定では、文字起こしはiPhoneの中で行われ(iPhoneの音声認識、またはアプリに同梱したWhisper)、録音も文字も外部へ送信されません。iPhoneの音声認識に使うモデルは、iOSがAppleから取り寄せて端末に置きます。このときに録音がAppleへ送られることはありません。

お客様が設定で外部AIサービスを選び、送信に同意した場合に限り、次の情報をそのサービスへ送信します。送信した情報の扱いは、各サービスの規約とプライバシーポリシーによります。

- 文字起こしに外部AIサービスを選んだ場合: 録音した音声と、辞書に登録した語。OpenAIには、文のつながりを保つために、直前の文字起こしの末尾の1行も送ります。お客様が指定した接続先には、録音の開始時刻とフラグの位置も送ります
- サマリー、ToDo、校正を有効にした場合: 文字起こしの文面と、辞書に登録した語

選べる送信先は、OpenAI、xAI(Grok)、Google(Gemini)、およびお客様が指定した接続先です。送信先を変えたときは、あらためて同意を求めます。「接続を確認」を押すと、同意の前でも、APIキーをそのサービスへ送ってつながるかを確かめます。このときに録音や文字起こしは送りません。

このほか、アプリの更新を確認するために、Expo(expo.dev)の配信サーバーへ接続します。この接続で録音や文字起こしの内容が送られることはありません。

## 権限

- マイク(Apple Watch): 録音のために使用します。
- 通知: 録音の状態をお知らせするために使用します。

許可はいつでも端末の設定から取り消せます。

## データの削除

録音と文字起こしは、アプリ内で削除できます。音声は、設定した保存期間(初期設定は7日)を過ぎると自動で削除されます。まだ文字にしていない音声は、保存期間を過ぎても残ります。アプリを削除すると、端末に保存した録音、文字起こし、設定が消えます。APIキーは端末のキーチェーンに残りますが、本アプリを入れ直したときに消去されます。

## 録音についてのお願い

会話を録音するときは、相手の同意を得るなど、お住まいの地域の法令と、職場や施設の決まりに従ってください。

## 広告・解析

本アプリは広告SDK・アクセス解析SDKを使用していません。

## 特定商取引法に基づく表記

- 販売事業者、所在地、電話番号: 請求があれば遅滞なく開示します。下記のお問い合わせ先までご連絡ください。
- 販売価格: App Storeの本アプリのページに表示する価格(消費税込み)
- 代金のほかに必要な費用: 通信料。外部AIサービスを使う場合は、そのサービスの利用料(お客様とサービスの間の契約によります)
- 支払方法と支払時期: App Storeの定める方法と時期によります。
- 引渡時期: 購入の手続きが終わりしだい、ダウンロードして利用できます。
- 返品・キャンセル: デジタルコンテンツの性質上、購入後の返品はお受けできません。返金はAppleの定める手続き(reportaproblem.apple.com)によります。
- 動作環境: App Storeの本アプリのページに表示します。

## お問い合わせ

vincourir.apps@gmail.com

---

# Privacy Policy (English)

Last updated: 2026-11-30

"Udereco" records audio on Apple Watch and transcribes it on iPhone.

- **Recordings and transcripts**: Audio recorded on Apple Watch is transferred to your iPhone and stored on your device, together with transcripts, summaries, and to-dos. The developer operates no server that receives them and cannot see them.
- **No accounts**: The app collects no personal information such as name or email address.
- **API keys**: API keys you enter are stored in the device keychain and used only to connect to the service you chose.
- **Storage and backups**: Recordings, transcripts, and settings can be seen in the Udereco folder of the Files app and copied to a computer. If iCloud Backup or computer backups are on, they are included in those backups.
- **Data sent to third parties**: By default, transcription runs on your iPhone and nothing is sent out. The speech model used by iOS is downloaded from Apple by the system; your recordings are not sent to Apple. Only if you choose an external service in Settings and agree to sending, the app sends your audio (for transcription) or transcript text (for summaries, to-dos, and proofreading), plus your dictionary words, to that service: OpenAI, xAI (Grok), Google (Gemini), or an endpoint you specify. For OpenAI, the last line of the previous transcript is also sent to keep sentences connected. For an endpoint you specify, the start time of the recording and the positions of your flags are also sent. Their terms and privacy policies apply. The app asks again when you change the destination. Test Connection sends only your API key to the service, even before you agree; no recordings or transcripts are sent.
- **App updates**: The app contacts Expo (expo.dev) to check for updates. No recordings or transcripts are sent.
- **Permissions**: Microphone (Apple Watch) for recording; Notifications for recording status. You can revoke them at any time in device settings.
- **Deletion**: You can delete recordings and transcripts in the app. Audio is deleted automatically after the retention period you set (7 days by default); audio that has not been transcribed yet is kept. Deleting the app removes the recordings, transcripts, and settings stored on the device. API keys remain in the device keychain and are erased when the app is installed again.
- **Recording others**: Follow local laws and the rules of your workplace or venue, such as obtaining consent, when recording conversations.
- **No ads or analytics**: The app contains no advertising or analytics SDKs.

Contact: vincourir.apps@gmail.com
