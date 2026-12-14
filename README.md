# 【VRChatワールド用】狸道具シリーズ｜和風ギミック5点セット

<img src="images/logo.png" width="104" alt="葉に丸の紋">

VRChatのワールドに、大鏡、六色の筆、掛け軸、画像共有タブレット、操作盤を置くための説明書です。使いたい道具だけを選んで設置できます。初めての方は、**大鏡**を1つ置き、右側の木札で反射を入／切してみてください。

[展示室をVRChatで開く](https://vrchat.com/home/world/wrld_0d4fabdc-a437-49a6-a725-e640a30d97e8)

5点の道具に、おまけの筆机が付属します。展示室のシーンは含まれません。ご購入前に[利用規約（日本語・English）](LICENSE.md)をご確認ください。

## 使いたい道具を選ぶ

各ページの「VRChatでの使い方」から、ワールドに入った後の操作を確認できます。

| 道具と説明書 | できること | 配布版の配置用Prefab |
|---|---|---|
| [大鏡](Mirror.md) | 枠の札で反射を切り替える | `Mirror/TanukiMirrorSet.prefab` |
| [六色の筆](Pen.md) | 空中に描き、一筆ずつ、色ごと、または全色まとめて消す | `Pen/PenSet.prefab` |
| [掛け軸（動画プレイヤー）](VideoPlayer.md) | 動画や配信を一緒に観る | `VideoPlayer/TanukiVideoSet.prefab` |
| [画像共有タブレット](ImagePad.md) | URLで画像を共有し、タブレットを持ち運ぶ | `ImagePad/TanukiImagePad.prefab` |
| [操作盤](ControlPanel.md) | 道具の操作や音量、灯りの切り替えをまとめる | まずは「シーンの道具を操作盤にまとめる…」を使用 |

表のパスは `Assets/Tanuki_no_happado/TanukiGimmicks/` からの相対パスです。ご自身のワールドのシーンに配置してください。

## 1．Unityにインポートする

制作時の環境は Unity 2022.3.22f1、Built-in Render Pipeline（Linear）、VRChat Worlds SDK 3.10.6（UdonSharpを含む）、TextMeshPro 3.0.6 です。

1. `TanukiGimmicks.unitypackage` を用意します。ZIPで受け取った場合は先に展開します。既存のワールドに導入するときは、先にプロジェクトのバックアップを取っておくと安心です。
2. VRChat Creator Companion（VCC）などで **Worlds SDK** が入ったワールド用プロジェクトを開き、設置先のシーンを開きます。
3. Unity上部の **Assets → Import Package → Custom Package…** で `.unitypackage` を選びます。インポート画面では共通素材や関連ファイルも含め、すべてを選んで **Import** を押します。
4. TextMeshProの初期設定を求められたら **Import TMP Essentials** を実行します。後から実行する場合は **Window → TextMeshPro → Import TMP Essential Resources** を選びます。
5. 読み込みとコンパイルが終わったら、**Window → General → Console** で赤いエラーが出ていないか確認します。Projectに `Assets/Tanuki_no_happado/TanukiGimmicks/` があれば、次の手順に進みます。フォルダーはインポート時の配置でお使いください。

## 2．道具を置いて設定する

Unity上部の **Tanuki Gimmicks → 狸道具の設定** を開きます。上の「配置する」で道具を選び、下の「シーン内の設定」で置いた道具を調整します。

![「狸道具の設定」の配置ボタンとシーン内の設定一覧](images/toolbox.png)

1. **配置する** で道具の **プレハブ** を押します。この段階ではProject内のファイルが選択されます。
2. 選択されたPrefabを **Project** から **Hierarchy** にドラッグします。Hierarchyは今開いているシーンに置いた物の一覧です。
3. Hierarchyで追加したセットの一番上のオブジェクトを選び、**Inspector → Transform** の **Position** と **Rotation** で位置と向きを調整します。各ページで「−Z側」と書かれた面は、移動ツールを **Local** にしたときの青い矢印と反対の側です。
4. **シーン内の設定** で「鏡の動作」などを選ぶと、対応するオブジェクトが選択されます。Inspectorで値を変更し、必要に応じて **詳細設定** を開きます。「内部参照」は通常そのまま使えます。同じ道具を複数置いたときは、一覧の項目にポインターを重ねて配置先を確かめてください。
5. ほかの道具も同じ手順で置き、シーンを保存します。まとめて操作したい場合は、最後に **シーンの道具を操作盤にまとめる…** を押します。[操作盤の作り方](ControlPanel.md)に沿って進めれば、空の操作盤を先に置く必要はありません。

**置いた直後の確認例**　六色の筆なら、筆立ての左右に木札、左奥に筆洗いがあります。道具を個別に移動する前に、セット全体を選んで位置と向きを合わせます。

| UnityのHierarchy | ワールドでの見え方 |
| --- | --- |
| ![配置したPenSetを展開した状態](images/hierarchy.png) | ![天板の内側に置いた筆セット](images/pen.png) |

写真では `PenSet` の中にある `Pen_Stand` を展開しています。位置合わせにはいちばん上の `PenSet` を使います。青い立方体のアイコンが付いた行を選択し、Sceneビューで移動ツール（W）と回転ツール（E）を使ってください。

## おまけの筆机

**Tanuki Gimmicks → 狸道具の設定** の「おまけ　筆机」で **木地** または **藍の前幕** を押し、Project で選ばれたプレハブをシーンにドラッグします。

| 仕上げ | プレハブ |
|---|---|
| 木地 | `Bonus/FudeDesk/FudeDesk.prefab` |
| 藍の前幕 | `Bonus/FudeDesk/FudeDesk_Indigo.prefab` |

| 木地の筆机 | 藍の前幕を付けた筆机 |
|---|---|
| ![木地の筆机に置いた筆立て](images/desk-plain.png) | ![前幕付きの筆机に置いた画像共有タブレット](images/desk-indigo.png) |

1. 脚元の中央を床に合わせます。初期寸法は幅186 cm、奥行き66 cm、高さ84 cmです。
2. 配置した机を選び、**Tanuki Gimmicks → 筆机の寸法** を開きます。幅120〜300 cm、奥行き45〜110 cm、高さ60〜110 cmの範囲で、1 cmずつ調整できます。
3. 「藍の前幕」の有無を選び、**選択した机に適用** を押します。脚元の位置を保ったまま、木組みと当たり判定が変わります。
4. 筆立てや画像共有タブレットは別々に配置します。寸法を変えても道具は移動しないので、最後に天板の高さに合わせてください。

変更した寸法のメッシュは `Assets/TanukiGimmicks_UserData/FudeDesk/` に保存されます。シーンを別のプロジェクトへ移すときは、使用中のメッシュも一緒に移してください。

## 導入で困ったとき

- **メニューが出ない**　コンパイルの完了を待ち、Consoleに出た最初の赤いエラーを確認します。Worlds SDKとTextMeshProが入っているか、インポート時にファイルを外していないかも確認してください。
- **ボタンを押してもシーンに増えない**　Projectで選ばれたPrefabをHierarchyにドラッグします。ファイルが見つからない場合は上の表のパスを確認してください。
- **設定を変えても戻ってしまう**　Unityの再生を止め、Hierarchyに置いた道具を選び直してから編集し、シーンを保存します。
- **ポインターが届かない**　道具の正面に立ち、家具や壁の当たり判定（Collider）がボタンや画面の手前を覆っていないか確認してください。
