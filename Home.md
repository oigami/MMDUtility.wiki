MMD上で動く便利プラグインです。以下の機能があります。

* [画面分割機能](#view_split)
* [補間曲線パレット](#ic_pallete)
* [自動保存（バックアップ）機能](#auto_save)

# <a name="view_split"> 画面分割機能 </a>
メニューから「画面分割」にチェックを入れることで分割がされます。ただし、モデルを読み込むまで初期化がされないので、気をつけてください。

<img src="https://github.com/oigami/MMDUtility/wiki/images/viewsplit/set_view_split.png" width="445" height="299" alt="" />

モデルを読み込むと、以下のようになります。

<img src="https://github.com/oigami/MMDUtility/wiki/images/viewsplit/load_model.png" width="976" height="617" alt="" />

また、ボーン移動時などに正しく描画されないので、「地面影表示」と「セルフシャドウ表示」のチェックを外してください。

<img src="https://github.com/oigami/MMDUtility/wiki/images/viewsplit/off_shadow.png" width="441" height="633" alt="" />


分割されたウィンドウは個別に移動拡大などもできます。
* ctrl+左クリック移動  
    左クリックした領域のビューを移動

* ctrl+shift+左クリック移動  
    左クリックした領域のビューのサイズを変更します。

* alt+左クリック移動  
    左クリックした領域のカメラの視点を回転します。

* alt+shift+左クリック移動  
    左クリックした領域のカメラの視点を移動します。

* alt+ctrl+shift+左クリック移動  
    左クリックした領域のカメラの距離を変更します。

<img src="https://github.com/oigami/MMDUtility/wiki/images/viewsplit/edit_view.png" width="976" height="617" alt="" />

「画面分割ウィンドウ」にチェックを入れることで設定ウィンドウを表示できます。ここで、透明度、部分的な非表示化などが設定できます。
* 全体チェックボックス  
    最初にメニューから選んだ「画面分割」と同期していて、画面分割の有効無効の設定です。

* 左上（右上・左下・右下）チェックボックス  
    部分的な有効無効の設定です。チェックを外すとその部分は非表示になります。

* 固定・モデル追従  
    モデル追従を選択すると、モデルのセンターの動きをカメラが追従するようになります。

* スライドバー
    右に行くほど透明度が高くなります。

* セーブ
    現在の分割されたウィンドウの情報をファイルに保存します。

* ロード
    選択したファイルをロードし、分割ウィンドウに適用させます。
    
<img src="https://github.com/oigami/MMDUtility/wiki/images/viewsplit/open_view_split_window.png" width="697" height="217" alt="" />


# <a name="ic_pallete"> 補間曲線パレット </a>

# <a name="auto_save"> 自動保存（バックアップ）機能 </a>

