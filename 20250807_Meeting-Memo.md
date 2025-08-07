# 20250807 打ち合わせメモ

## 作業報告

iRIC Offline インストーラを、 master_v4 ブランチに新しいコミットが push されるために生成し、 Web サイトにアップロードする仕組みを構築しました。
井上のリポジトリで試験し、正常に動作することを確認しています。

実施した内容を以下に示します。

### インストーラのビルド及びアップロードのための Python スクリプトの開発

Python スクリプト build_and_upload_installer.py を作成しました。
ファイルの内容は以下を参照して下さい。

https://github.com/kskinoue0612/online_update_v4/blob/main/build_and_upload_installer.py

処理内容は以下の通りです。

1. Qt Installer Framework の binarycreator.exe を実行して、オフラインインストーラを生成する (build_offline_installer())
2. オフラインインストーラのバージョン情報、リリースにの情報を格納した versions.csv に追記 (update_versions_csv())
3. iRIC Webサイトに掲載する HTMLを生成する (update_index_html())
4. 1. で生成したオフラインインストーラと、 3. で生成した HTML を iRIC Webサイトにアップロードする (upload_to_ftp())

### Python スクリプトが起動されるよう設定ファイルを変更

appveyor.yml を更新し、 master_v4 ブランチをビルドするたびに、build_and_upload_installer.py が実行されるようにしました。

以下を参照して下さい。

https://github.com/kskinoue0612/prepost-gui/blob/master_v4/appveyor.yml#L429

### FTP パスワードの AppVeyor への設定

Python スクリプト中に FTPサーバのパスワードを直書きしなくて済むようにするため、
build_and_upload_installer.py では、FTP パスワードを環境変数 FTP_PASSWORD から
読み取るようになっています。

そのため、 AppVeyor に、環境変数 FTP_PASSWORD に適切な値が設定されるよう、設定を追加しました。

https://ci.appveyor.com/project/kskinoue0612/prepost-gui/settings/environment

### 動作確認

実行した結果、以下で、オフラインインストーラがアップロードされていること、 index.html が適切に更新されていることを確認しました。

https://i-ric.org/installer/

### 今後の予定

* 本日の打ち合わせで、処理内容に問題ないことを確認いただいたら、本番のリポジトリに今回の変更内容を反映させます。
* 上記作業が完了したら、iRIC v4 Dev版の新機能を Release 版に反映させます。