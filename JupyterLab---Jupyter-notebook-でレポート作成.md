## JupyterLab / Jupyter notebook について

Python プログラムをブラウザから逐次実行し、その場で結果などを確認できます。また状態が保存れているので、あとで処理を追加するのも簡単です。

プログラムとMarkdownが両方記述できるので、分析結果のようなプログラムとデータが多いレポートとして最適です。

現在ではPythonだけでなく様々な言語に対応できています(プラグインのインストールが必要)。今回はPython3をベースに使用します。

## Anaconda Navigator を起動
スタートメニュー(Windows)やLaunchpad(OSX)などから"Anaconda-Navigator"を起動します。

## JupyterLab / Jupyter notebook を起動

Anaconda-NavigatorのメニューからJupyterLab もしくは Jupyter notebook をクリックして起動します。

デフォルトのブラウザが立ち上がりJupyterLab / Jupyter notebookが利用できるようになります。

## 基本的な操作

画面の左側のツリーでフォルダやファイルの操作します。
notebookの新規作成では "Python 3"を選択してください。

各行に四角い枠が表示されますが、これが編集、実行の単位となります。上部の"Code"と書かれている箇所をクリックするとその枠がどのように処理されるかを変更できます。今回は "Code" もしくは "Markdown"を使用してレポートを作成していきます。

Shift+Enterでその枠内の処理を実行することができます。CodeであればPythonが実行され、Markdownであれば書式の設定が反映されます。

実際に作成したサンプルは以下です。

http://nbviewer.jupyter.org/gist/yoshinori-koide/c65c2aab04c09c8844dbd62a16999fb7/npb2018_repo.ipynb

## Gist でnotebook の共有

レポートが作成できたら Gist で公開をします。

GithubからGistを新規作成し、作成した.ipynbファイルをアップロードするだけで完了です！

Gistのページでは内部のjson形式とnotebook形式両方が表示されるので多少、見辛いです。

## nbviewer で表示

http://nbviewer.jupyter.org/ にアクセスし、上記で追加した gistのURLをトップページに貼り付ければ簡単に表示できます！

これでレポートの公開は完了です。
