# SpectraForge

Web Audio API と HTML5 Canvas だけで作った、単一ファイルのリアルタイム FFT スペクトラムアナライザーです。

## 使い方

`index.html` をブラウザで開き、**START MIC** を押してマイク利用を許可してください。マイクが使えない場合は **DEMO SOUND** で、内蔵のスイープ・和音・ノイズを解析できます。

## 主な機能

- Smooth Curve / LED Bars / Mirror / Waterfall の4表示モード
- 512〜8192のFFTサイズ、時間スムージング、表示感度
- 対数・線形の周波数スケールと4色テーマ
- 周波数・音名・dB値を表示するホバー計測
- 最大ピークの表示とピークホールド
- 最大5秒のWAV録音とダウンロード（ブラウザ内に新しい順で最大10件を保持）

外部ライブラリやビルド手順は不要です。

## Podmanでホストする

リポジトリのルートで、次を実行します。

```sh
podman build -f container/Containerfile -t spectraforge .
podman run --rm -p 8080:80 spectraforge
```

ブラウザで `http://localhost:8080` を開いてください。マイクの利用許可が必要になるため、`file://` で直接開く場合よりも確実にマイク入力を使えます。

macOSでPodmanを初めて使う場合だけ、事前に以下を実行します。

```sh
podman machine init
podman machine start
```
