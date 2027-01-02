# 【VRChatワールド用】狸道具シリーズ｜和風ギミック5点セット

<img src="images/logo.png" width="104" alt="葉に丸の紋">

鏡、筆、動画プレイヤー、画像共有タブレットは、それぞれ単独で使えます。複数の道具をまとめて操作したいときは、道具を置いた後に操作盤を作ります。

- **Unityで設置する**　[インポート](#unityにインポートする) → [道具の配置](#道具を置いて設定する) → [動作確認](#置いた直後の確認例)
- **ワールドで使う**　[鏡](Mirror.md#vrchatでの使い方) ／ [筆](Pen.md#vrchatでの使い方) ／ [動画プレイヤー](VideoPlayer.md#vrchatでの使い方) ／ [画像共有タブレット](ImagePad.md#vrchatでの使い方) ／ [操作盤](ControlPanel.md#vrchatでの使い方)
- **操作盤を編集する**　[新規作成](ControlPanel.md#セットアップで接続済みの操作盤を作る) ／ [既存を更新](ControlPanel.md#既存の操作盤を更新する) ／ [筆机との連動](ControlPanel.md#筆机と道具を連動させる) ／ [関数ボタン](ControlPanel.md#関数ボタンを追加する)

5点のギミックに、木地と藍の前幕付きの[筆机](#おまけの筆机)が付属します。商品画像のワールドやアバターは含まれません。

ご購入前に[利用規約（日本語・English）](LICENSE.md)をご確認ください。

## 導入の流れ

初めての方は鏡を1台置いてみてください。「狸道具の設定」で鏡の「プレハブ」を押すと、Projectでファイルが選ばれます。**選ばれたファイルをHierarchyにドラッグすると、シーンに鏡が現れます**。反射は鏡の右側の木札で切り替えられます。

<details>
<summary>導入の流れを図で見る</summary>

[![狸道具の導入手順。Unityに取り込み、道具を置いて位置と表示を調整し、必要に応じて操作盤を追加してから、保存してVRChatで試します。](images/tanuki-setup.png)](images/tanuki-setup.png)

</details>

## 使いたい道具を選ぶ

道具名を押すと、設置方法とワールド内での使い方を確認できます。表のパスは `Assets/Tanuki_no_happado/TanukiGimmicks/` からの相対パスです。

| 道具と説明書 | できること | 配置用Prefab・作成方法 |
|---|---|---|
| [鏡](Mirror.md) | 枠の札で反射を切り替える | `Mirror/TanukiMirrorSet.prefab` |
| [筆](Pen.md) | 空中に描き、一筆ずつ、色ごと、または全色まとめて消す | `Pen/PenSet.prefab` |
| [動画プレイヤー](VideoPlayer.md) | 動画や配信を一緒に観る | `VideoPlayer/TanukiVideoSet.prefab` |
| [画像共有タブレット](ImagePad.md) | URLで画像を共有する | `ImagePad/TanukiImagePad.prefab` |
| [操作盤](ControlPanel.md) | 道具の操作や音量、灯りの切り替えをまとめる | [操作盤セットアップで作成](ControlPanel.md#セットアップで接続済みの操作盤を作る) |

操作盤は大型、立て札、壁掛け、[手持ち](ControlPanel.md#手持ち操作盤)の4種類です。立て札と壁掛けは、5行までなら1列、6〜10行なら2列に自動で並びます。

操作盤で道具全体を出し入れするときの初期設定は、鏡と動画プレイヤーがローカル、筆と画像共有タブレットがグローバルです。「操作盤セットアップ」の「4 出し入れの範囲と初期状態」で[道具ごとに変更できます](ControlPanel.md#道具の出し入れと共有範囲)。動画の再生位置、筆跡、画像のURLは、出し入れをローカルにしても同期されます。

## Unityにインポートする

制作時の環境は Unity 2022.3.22f1、Built-in Render Pipeline（Linear）、VRChat Worlds SDK 3.10.6（UdonSharpを含む）、TextMeshPro 3.0.6 です。

1. BOOTHからダウンロードしたZIPを展開します。中にある `TanukiGimmicks.unitypackage` を手順3で使います。
2. VRChat Creator Companion（VCC）などで Worlds SDK が入ったワールド用プロジェクトを開き、設置先のシーンを開きます。
3. Unity上部の「Assets → Import Package → Custom Package…」で `.unitypackage` を選びます。インポート画面では共通素材や関連ファイルも含め、すべてを選んで「Import」を押します。
4. コンパイルが終わったら、「Window → General → Console」で赤いエラーが出ていないか確認します。Projectに `Assets/Tanuki_no_happado/TanukiGimmicks/` があれば、フォルダーはその場所のまま使います。

同梱の説明書は `Assets/Tanuki_no_happado/TanukiGimmicks/Docs/README.md` から開けます。

### TMP Importerが開いたら

TextMeshProの基本設定がまだないプロジェクトでは、初めて道具をシーンに置いたときに TMP Importer が開きます。上段の **Import TMP Essentials** を押します。下段の「TMP Examples & Extras」は不要です。基本設定がすでに入っていれば、この手順は省けます。

![TMP Importer。上段のImport TMP Essentialsを選びます](images/tmp-importer.png)

閉じてしまった場合は、シーン上の道具を選び、Inspectorの「TMP Importer を開く」を押します。Unityの「Window → TextMeshPro → Import TMP Essential Resources」からも導入できます。

操作盤セットアップの下部に同じ案内が出たときは、セットアップを開いたまま導入します。選んだ行は残るので、作成や更新を続けられます。

## 道具を置いて設定する

Unity上部の「Tanuki Gimmicks → 狸道具の設定」を開きます。鏡、筆、動画プレイヤー、画像共有タブレットは、次の手順で配置します。

> 操作盤の「立て札」「壁掛け」「大型」「手持ち」は枠だけのプレハブです。ボタン付きの操作盤を作るには、道具を配置してから「シーンの道具を操作盤にまとめる…」を押します。

![「狸道具の設定」の配置ボタンとシーン内の設定一覧](images/toolbox.png)

1. 「配置する」で使いたい道具の「プレハブ」を押します。鏡ならProjectで `TanukiMirrorSet.prefab` が選ばれます。
2. 選ばれたファイルをProjectからHierarchyにドラッグします。Hierarchyはシーンに置いた物の一覧です。[TMP Importer](#tmp-importerが開いたら)が開いたら、基本設定を読み込みます。
3. Hierarchyでセットの一番上のオブジェクトを選び、Inspectorの「Transform」で位置（Position）と向き（Rotation）を調整します。
4. 「シーン内の設定」で道具を選び、Inspectorの「狸道具の設定」で値を変更します。同じ道具が複数あるときは、一覧の名前にポインターを重ねると配置先を確認できます。
5. ほかの道具も同じ手順で置き、シーンを保存します。操作盤も使う場合は、[新規作成](ControlPanel.md#セットアップで接続済みの操作盤を作る)か[既存を更新](ControlPanel.md#既存の操作盤を更新する)に進みます。

各ページで「−Z側」と書かれた面は、Unityの移動ツールを「Local」にしたときの青い矢印と反対の側です。

### 設定は一番上のオブジェクトにまとまっています

鏡なら `TanukiMirrorSet`、動画プレイヤーなら `TanukiVideoSet` を選びます。同じ種類の道具を複数選んで、まとめて変更することもできます。

![鏡を選んだときの「狸道具の設定」](images/mirror-settings.png)

よく使う設定は最初から表示されます。飾りや演出を変えるときは「詳細設定」を開きます。子オブジェクトの「内部の設定」は道具を改造する人向けです。

### 置いた直後の確認例

PCで鏡を試すには、シーンを保存し、Unityの「VRChat SDK → Show Control Panel」を開きます。「Builder」で「Build & Test Your World」を選び、「Build & Test」を押します。

初期設定のままなら、入室時は反射がオフです。鏡の正面に立ち、右側の木札で次の順に確認します。

1. 木札は「切」で、木枠と銅鏡風の面が見えます。
2. 木札を押すと「入」に変わり、自分の姿と背景が映ります。
3. もう一度押すと「切」に戻ります。反射が止まり、木枠と銅鏡風の面が残ります。

[鏡が映らない](Mirror.md#うまくいかないとき) ／ [筆で描けない](Pen.md#うまくいかないとき) ／ [動画が再生されない](VideoPlayer.md#再生できないとき) ／ [画像が出ない](ImagePad.md#うまくいかないとき)

筆なら、筆立ての左右に木札、左奥に筆洗いがあります。道具を個別に移動する前に、セット全体を選んで位置と向きを合わせます。

| UnityのHierarchy | ワールドでの見え方 |
| --- | --- |
| ![配置したPenSetを展開した状態](images/hierarchy.png) | ![天板の内側に置いた筆セット](images/pen.png) |

筆と筆立てを一緒に動かすには、Hierarchyで筆セットの親オブジェクト `PenSet` を選びます。Sceneビューで移動ツール（W）と回転ツール（E）を使ってください。

## おまけの筆机

[操作盤に筆机を登録する](ControlPanel.md#筆机と道具を連動させる)と、入／切に合わせて机が組み上がったり、収納されたりします。机の上の筆や画像共有タブレットも、机と一緒に出し入れできます。[筆机を2台置いたときの操作盤の設定例](ControlPanel.md#筆机を2台置く場合の設定例)もご覧ください。

「Tanuki Gimmicks → 狸道具の設定」の「おまけ　筆机」で「木地」または「藍の前幕」を押し、Project で選ばれたプレハブをシーンにドラッグします。

| 仕上げ | プレハブ |
|---|---|
| 木地 | `Bonus/FudeDesk/FudeDesk.prefab` |
| 藍の前幕 | `Bonus/FudeDesk/FudeDesk_Indigo.prefab` |

| 木地の筆机 | 藍の前幕を付けた筆机 |
|---|---|
| ![木地の筆机に置いた筆立て](images/desk-plain.png) | ![前幕付きの筆机に置いた画像共有タブレット](images/desk-indigo.png) |

### 寸法と前幕を変える

「寸法」を押すと、幅・奥行き・高さと前幕を設定する画面が開きます。この時点では机の形は変わりません。

配置した机を選び、「狸道具の設定 → おまけ　筆机 → 寸法」を押します。

![筆机の寸法。対象の筆机、幅、奥行き、高さ、藍の前幕と、適用・新規作成のボタン](images/desk-size.png)

1. 「対象の筆机」に変更したい机が入っているか確認します。空欄ならHierarchyから机をドラッグします。
2. 幅（120〜300 cm）、奥行き（45〜110 cm）、高さ（60〜110 cm）を1 cmずつ調整します。初期寸法は幅186 cm、奥行き66 cm、高さ84 cmです。前幕を付けるときは「藍の前幕」にチェックを入れます。
3. 今ある机を変えるには **選択した机に適用** を押します。元の机を残してもう1台置く場合は **新しい筆机を作成** を押します。新規作成は対象の机がなくても使えます。
4. 脚元の中央を床に合わせ、天板の上の道具を置き直します。寸法を変えても脚元の位置は固定され、筆、画像共有タブレット、操作盤は自動では移動しません。

変更した寸法のメッシュは `Assets/TanukiGimmicks_UserData/FudeDesk/` に保存されます。シーンを別のプロジェクトへ移すときは、使用中のメッシュも一緒に移してください。

## 導入で困ったとき

| 困ったこと | 確認するところ |
|---|---|
| 「Tanuki Gimmicks」が出ない | コンパイルが終わったらConsoleの最初の赤いエラーを確認します。Worlds SDK、TextMeshPro、パッケージ内のファイルがそろっているか確認してください。 |
| 「プレハブ」を押しても道具が増えない | Projectで選ばれたファイルをHierarchyへドラッグします。見つからない場合は[道具一覧](#使いたい道具を選ぶ)のパスから開けます。 |
| 操作盤にボタンがない | 枠だけを置くと行は空です。[操作盤セットアップ](ControlPanel.md#セットアップで接続済みの操作盤を作る)で道具を選びます。 |
| 「操作盤を作る」が見当たらない | 画面下に「TMP Importer を開く」と出ていれば、[TextMeshProの基本設定](#tmp-importerが開いたら)を読み込みます。 |
| 変更した設定が元に戻る | Unityの再生を止めてから、Hierarchyに置いた道具を選び直します。設定を変えてシーンを保存します。 |
| ポインターが届かない | 正面に立ち、家具や壁の当たり判定（Collider）がボタンや画面の手前を覆っていないか確認します。 |
