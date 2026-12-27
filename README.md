# ame-uzume

Read, set, mute and watch the volume, and choose audio outputs (PulseAudio/PipeWire).

音量を読む・変える・消音・見張る・出力先を選ぶ小さなコマンド(Odin。wpctl・pactl の代わり)。

- 動くところ: PulseAudio か PipeWire(pipewire-pulse)のある Linux・FreeBSD
- 1 つのことだけをして、標準入出力でやりとりします(Unix の考え方)。どのデスクトップ・スクリプト・バーからも使えます。[SeoritsuOS](https://github.com/TatsuyaM2667/SeoritsuOS)(旧名 ame-shell)から切り出したもので、SeoritsuOS は要りません。

## 使い方

```text
ame-uzume: 音量を読む / 変える / 見張る・出力先と入力先を選ぶ(wpctl・pactl の代わり)。
名前は天岩戸の前で舞い、音を鳴らした芸能の神、天宇受売命(あめのうずめ)から。

  ame-uzume                  今の音量を 1 行(「45」、消音なら「45 muted」)
  ame-uzume set 40 | +5 | -5 音量を変える(0〜100。100 は超えない: 耳とスピーカーを守る)
  ame-uzume mute [on|off]    消音を切り替える(on / off で決め打ち)
  ame-uzume restore          最後に set / mute した音量に戻す(ログインのとき)
  ame-uzume watch            今の音量を 1 行、その後は変わるたびに 1 行(終わらない)
  ame-uzume guard            Bluetooth で聴いている間、ほかの出力先を消音しておく(切れても漏れない。終わらない。guard.odin)
  ame-uzume list sinks       出力先の一覧(名前<TAB>説明<TAB>既定なら *)。sources で入力先
  ame-uzume use sink 名前    既定の出力先にし、流れている音も移す(source で入力先)
  ame-uzume list cards       音のカードの一覧 / ame-uzume profile カード プロファイル  カードのプロファイルを変える

相手は既定の出力(@DEFAULT_SINK@)。PulseAudio の口(PipeWire なら pipewire-pulse)に libpulse で話す。
libpulse は実行時に読む(ヘッダも -dev パッケージも要らない。無ければ 1 で終わる)。
set / mute した値は $XDG_STATE_HOME/ame-shell/volume に「45 0」の形で覚える。
終了コード: 0 できた / 1 音の口につながらない・変えられない / 2 使い方の誤り
```

## 入れ方

Arch Linux(AUR):

```sh
yay -S ame-uzume-git
```

ほかの OS(ソースから):

```sh
git clone https://github.com/TatsuyaM2667/ame-uzume.git && cd ame-uzume
sh build.sh   # ./ame-uzume
odin test .
install -Dm755 ame-uzume ~/.local/bin/ame-uzume   # FreeBSD では install -m755
```

- 作るのに要るもの: Odin dev-2026-11a 以降(libpulse などは実行時に読むので、開発用のパッケージは要らない)
- 実行に要るもの: `libpulse`

## このリポジトリについて

正本は SeoritsuOS の `odin/ame-uzume/main.odin` です。このリポジトリは `scripts/split-repos.sh` が生成して同期しています。直したいところがあれば SeoritsuOS の方へお願いします。

ライセンス: GPL-3.0(SeoritsuOS と同じ)
