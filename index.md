# Ougi プライバシーポリシー

最終更新日：2026年12月31日

[English version is below.](#ougi-privacy-policy)

Ougi（以下「本アプリ」）は、おばけこわくない（以下「開発者」）が個人で開発している Android 向けのウェブブラウザです。このページでは、本アプリがどのような情報を扱い、どこへ送るのかを説明します。

## 1. 開発者は、あなたの情報を集めません

本アプリには、開発者が運営するサーバーがありません。アカウント登録、利用状況の分析（アナリティクス）、広告はいずれもありません。開発者が、あなたの閲覧内容や個人情報を受け取ることはありません。

## 2. 端末の中だけに保存するデータ

次のデータは、あなたの端末の中だけに保存され、開発者には送られません。

- ブックマーク（「あとで読む」を含む）、履歴、メモ、開いているタブ、スピードダイヤル
- タブとブックマークのプレビューに使う、ページの縮小画像（シークレットタブの分は残しません）
- 設定
- サイトのアイコン（ファビコン）

ブックマークは、あなたが「Google ドライブと同期」をオンにしたときだけ、あなた自身の Google ドライブにも保存されます（「3. Google ドライブとの同期」を参照）。読書モードのふりがなや「読み方」は、アプリに入っている辞書で、端末の中だけで調べます。

これらは、アプリを削除するか、アプリの設定から消すことで削除できます。「このサイトのデータを消す」を使うと、開いているサイトの Cookie と保存データだけを消せます。

### バックアップ

Android の自動バックアップには、これらのデータを含めていません。ただし、あなたが本アプリのバックアップ機能で作ったバックアップファイルには、ブックマーク、履歴、メモ、スピードダイヤル、設定が含まれます（開いているタブ、縮小画像、サイトのアイコンは含まれません）。バックアップファイルを人に渡したり、共有したりするときは注意してください。

### パスワード

本アプリは、パスワードを保存しません。パスワードの自動入力は、端末に設定されている自動入力サービス（Google パスワード マネージャーなど）が行います。

## 3. Google ドライブとの同期

「Google ドライブと同期」をオンにすると、ブックマーク、フォルダの名前、フォルダのアイコンと色を、あなたの Google ドライブの中の、本アプリ専用の場所（アプリ データ フォルダ）に保存し、同じ Google アカウントでつないだほかの端末の本アプリと合わせます。

- この機能は、はじめはオフです。オンにするときに、Google アカウントを選び、許可を与える画面が出ます。
- 本アプリが使う許可は、この専用の場所の読み書きだけです。あなたの Google ドライブにあるほかのファイルを見ることはできません。
- 保存先はあなたの Google ドライブなので、開発者がこのデータを見ることはありません。
- 同期しているアカウントのメールアドレスは、どのアカウントでつないだかを設定に表示するためだけに、端末の中に保存します。
- 履歴、メモ、タブ、パスワード、設定は同期しません。
- 設定の「Google ドライブと同期」から、いつでも同期をやめられます。やめると、本アプリへの許可も取り消します。ドライブに残ったデータは、Google ドライブの設定（アプリの管理）から消せます。

### 同期したデータの削除と保存期間

- **同期したデータの削除**：本アプリの設定の「Google ドライブと同期」→「同期をやめる」を押してから、パソコンで Google ドライブを開き、「設定」→「アプリの管理」→「Ougi」の「オプション」→「アプリデータを削除」を選ぶと、Google ドライブに保存したブックマーク、フォルダの名前、フォルダのアイコンと色がすべて消えます。
- **保存期間**：Google ドライブに保存したデータは、あなたが上の方法で消すまで残ります。端末の中のデータは、アプリを削除するか、アプリの設定から消すまで残ります。開発者のもとには、どのデータも保存されません。

## 4. シークレットタブ

シークレットタブの Cookie、ログイン状態、サイトのデータは、通常のタブとは別に保存されます。最後のシークレットタブを閉じたとき、または次にアプリを起動したときに消去されます。シークレットタブで見たページは、履歴に残りません。

## 5. 本アプリが外部と通信する場面

あなたが開いたウェブサイトとの通信のほかに、本アプリは次の場面でだけ外部と通信します。

1. **検索エンジン**：検索したときに、検索した言葉を、あなたが選んだ検索エンジンに送ります。検索候補の表示がオンのときは、入力中の文字も送ります（シークレットタブでは送りません）。
2. **Google セーフ ブラウジング**：危険なページ（詐欺サイトやウイルスを配るサイト）を開こうとしていないかを確かめるため、Android の WebView の仕組みを通じて Google に問い合わせます。アドレスをそのまま送るのではなく、主にアドレスから作った短い符号で確かめます。本アプリは、あなたを守るためこの機能を常にオンにしており、設定でオフにはできません。
3. **Google のサイトアイコン配信**：ブックマークやスピードダイヤルに登録したサイトのアイコンを取得するため、そのサイトのドメイン名（例：example.com）を、サイトごとに一度だけ Google に送ります。この機能は設定でオフにできます。
4. **Google 翻訳**：あなたがページの翻訳を選んだときだけ、そのページのアドレスを Google に送り、Google 翻訳で開きます。
5. **広告ブロックのリスト更新**：広告ブロックがオンのとき、AdAway が公開しているリストを adaway.org から、週に1回ほど自動でダウンロードします。設定から手動で更新したときも同じです。リストを受け取るだけで、あなたに関する情報は送りません。
6. **Google ドライブ**：「Google ドライブと同期」をオンにしているときだけ、ブックマークを変えた少しあとと、アプリを開いたときに、あなたの Google ドライブの本アプリ専用の場所と、ブックマークをやり取りします（「3. Google ドライブとの同期」を参照）。

### IP アドレスについて

インターネットの仕組み上、上の送り先とあなたが開いたウェブサイトには、あなたの IP アドレスが伝わります。それぞれの送り先での情報の扱いは、各社のプライバシーポリシーに従います。

## 6. ほかのアプリに渡す情報
### リンクをアプリで開く

「リンクをアプリで開く」がオンのとき、X や YouTube などの公式アプリが入っているサイトのリンクを押すと、そのページのアドレスがそのアプリに渡されます。その後の扱いは、それぞれのアプリのプライバシーポリシーに従います。この設定はオフにできます。シークレットタブでは働きません。

### 共有
あなたがウェブサイトの共有ボタンや本アプリの共有を使うと、共有する文章、アドレス、画像が、あなたが選んだアプリに渡されます。

### 読み上げ
読書モードの読み上げを使うと、記事の文章が、端末に設定されている音声合成アプリ（Google の音声サービスなど）に渡されます。

渡したあとの扱いは、それぞれのアプリのプライバシーポリシーに従います。

## 7. 端末の機能へのアクセス（権限）

- **位置情報**：本アプリは位置情報を使いません。
- **カメラ・マイク**：ウェブサイトが使おうとしたときに、サイトごとに許可を求めます。許可しなければ使われません。
- **動きのセンサー**：「ひとあおぎ」の振る操作をオンにしていて、アプリを表示している間だけ使います。スマホが振られたかを、端末の中だけで判定します。センサーの値は保存も送信もしません。
- **生体認証**：シークレットタブのロック解除などに使う指紋・顔認証は、Android の仕組みで行われます。本アプリが生体情報を受け取ることはありません。

## 8. お子さまについて

本アプリは、子ども向けに作られたものではありません。お子さまの情報を意図して集めることもありません。

## 9. このポリシーの変更

本アプリの機能の変更などに合わせて、このポリシーを更新することがあります。更新したときは、このページの最終更新日を改めます。

## 10. お問い合わせ

開発者：おばけこわくない
メール：ougi.browser@gmail.com

---

# Ougi Privacy Policy

Last updated: December 31, 2026

Ougi ("the app") is an Android web browser developed independently by Obake-kowakunai ("the developer"). This page explains what information the app handles and where it is sent.

## 1. The developer does not collect your information

The app has no servers run by the developer. There are no accounts, no analytics, and no ads. The developer never receives your browsing activity or personal information.

## 2. Data stored only on your device

The following data is stored only on your device and is never sent to the developer:

- Bookmarks (including Read later), history, notes, open tabs, and speed dial
- Small page thumbnails used for tab and bookmark previews (none are kept for incognito tabs)
- Settings
- Site icons (favicons)

Bookmarks are also saved to your own Google Drive only if you turn on "Sync with Google Drive" (see "3. Sync with Google Drive"). Furigana and "Reading" in reader mode are looked up on your device, using a dictionary included in the app.

You can delete this data by uninstalling the app or clearing it in the app's settings. "Clear this site's data" removes cookies and saved data for the current site only.

### Backups

Android's automatic backup does not include this data. However, a backup file you create with the app's backup feature includes your bookmarks, history, notes, speed dial, and settings (but not open tabs, thumbnails, or site icons). Please be careful when sharing a backup file with others.

### Passwords

The app does not store passwords. Password autofill is handled by the autofill service set on your device (such as Google Password Manager).

## 3. Sync with Google Drive

If you turn on "Sync with Google Drive", your bookmarks, folder names, and folder icons and colors are saved in a private area of your Google Drive reserved for the app (the app data folder), and kept in step with the app on your other devices connected to the same Google account.

- This feature is off by default. When you turn it on, you choose a Google account and grant permission.
- The only permission the app uses is reading and writing this reserved area. It cannot see any other files in your Google Drive.
- The data is stored in your Google Drive, so the developer never sees it.
- The email address of the synced account is stored on your device only, so the settings can show which account is connected.
- History, notes, tabs, passwords, and settings are not synced.
- You can stop syncing at any time from "Sync with Google Drive" in settings. Stopping also revokes the app's permission. You can delete the data left in your Drive from Google Drive's settings (Manage apps).

### Deleting synced data and retention

- **Deleting synced data**: In the app, open "Sync with Google Drive" in settings and tap "Stop syncing". Then open Google Drive on a computer, go to Settings > Manage apps, find "Ougi", and choose Options > Delete hidden app data. This deletes all bookmarks, folder names, and folder icons and colors saved in your Google Drive.
- **Retention**: Data saved in your Google Drive stays there until you delete it as described above. Data on your device stays until you uninstall the app or clear it in the app's settings. No data is stored by the developer.

## 4. Incognito tabs

Cookies, sign-ins, and site data in incognito tabs are kept separately from normal tabs. They are erased when you close the last incognito tab, or the next time the app starts. Pages you visit in incognito tabs are not added to your history.

## 5. When the app connects to outside services

Besides the websites you open, the app connects to outside services only in these cases:

1. **Search engine**: When you search, your search terms are sent to the search engine you chose. If search suggestions are on, the text you type is also sent (never from incognito tabs).
2. **Google Safe Browsing**: To check whether a page is dangerous (such as a scam or malware site), Android's WebView checks with Google, mostly using a short code made from the address rather than the address itself. The app always keeps this on to protect you, and there is no setting to turn it off.
3. **Google's site icon service**: To get the icon of a site you added to bookmarks or speed dial, the site's domain name (for example, example.com) is sent to Google, once per site. You can turn this off in settings.
4. **Google Translate**: Only when you choose to translate a page, that page's address is sent to Google and the page is opened through Google Translate.
5. **Ad block list updates**: While ad blocking is on, the app automatically downloads the public list provided by AdAway from adaway.org about once a week. It also does so when you update the list yourself in settings. The app only receives the list and sends no information about you.
6. **Google Drive**: Only while "Sync with Google Drive" is on, the app exchanges your bookmarks with its reserved area in your Google Drive shortly after you change bookmarks and when you open the app (see "3. Sync with Google Drive").

### About IP addresses

Because of how the internet works, the services above and the websites you open receive your IP address. How each service handles information is governed by its own privacy policy.

## 6. Information passed to other apps
### Opening links in apps

When "Open links in apps" is on and you tap a link to a site that has an official app installed (such as X or YouTube), the page's address is passed to that app. How that app handles it is governed by its own privacy policy. You can turn this setting off. It never works in incognito tabs.

### Sharing
When you use a share button on a website or the app's own share feature, the text, address, and images you share are passed to the app you choose.

### Read aloud
When you use read aloud in reader mode, the article text is passed to the text-to-speech app set on your device (such as Google's speech services).

How those apps handle this information is governed by their own privacy policies.

## 7. Access to device features (permissions)

- **Location**: The app does not use your location.
- **Camera and microphone**: When a website tries to use them, the app asks for your permission for each site. They are not used unless you allow it.
- **Motion sensor**: The app uses this sensor only while shaking for "Fan Away" is turned on and the app is on screen. It checks on your device whether the phone was shaken. Sensor readings are never saved or sent.
- **Biometrics**: Fingerprint or face unlock (for example, to unlock incognito tabs) is handled by Android. The app never receives your biometric data.

## 8. Children

The app is not designed for children and does not knowingly collect information from children.

## 9. Changes to this policy

This policy may be updated when the app's features change. When it is updated, the "Last updated" date on this page will be changed.

## 10. Contact

Developer: Obake-kowakunai
Email: ougi.browser@gmail.com
