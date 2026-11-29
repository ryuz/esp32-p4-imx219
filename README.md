# IMX219 USB UVC camera

Waveshare ESP32-P4-Core-DEV-KIT と Raspberry Pi Camera Module v2 用の
ESP-IDF プロジェクト。IMX219 の CSI 映像を JPEG 圧縮し、USB UVC の
MJPEG デバイスとして出力する。

## 接続

- カメラ: CSI コネクタ。15 ピンから 22 ピンへの変換ケーブルは配線を確認する。
- USB-Serial/JTAG: 書き込み・ログ用。今回の環境では COM13。
- USB 2.0 HS: 別の MX1.25 4 ピン端子を PC に接続する。UVC 映像はこの端子から出力する。
- カメラ制御 I2C: SDA GPIO7、SCL GPIO8。リセット・パワーダウンは未接続。

## ビルドと書き込み

ESP-IDF 6.1 で ESP32-P4 rev 3.x、32 MB Flash、PSRAM を使用する。
ESP-IDF 環境のターミナルでこのディレクトリから実行する。

```text
idf.py build
idf.py -p COM13 flash monitor
```

書き込みは既存ファームウェアを上書きする。終了は `Ctrl+]`。
設定の既定値を変更した場合、既存の `sdkconfig` は自動的に更新されない。

UVC の設定値は MJPEG 1632x1232、15 fps。これは広告する設定であり、
実効フレームレートや映像出力は実機での確認が必要。
起動ログで `imx219` の検出、`UVC Device Start`、USB の `Mount` を確認し、
Windows のカメラアプリなどで ESP UVC Device を選択する。

## 作業再開メモ（2026-11-29）

### 確認済み

- ESP-IDF 6.1 でビルドし、COM13 経由で書き込み済み。チップは ESP32-P4 rev 3.2。
- カメラケーブルの向きを修正後、起動ログで次を確認した。
  - `detected IMX219, PID=0x0219`
  - `MIPI_2lane_24Minput_RAW10_1632x1232_30fps`
  - `UVC Device Start, Version: 1.2.0`
- Type-C の「USB」は USB-Serial/JTAG（COM13）、「UART」は CH343（COM14）。
  どちらも UVC 用の USB 2.0 HS 接続ではない。

### 未確認・次回の作業

1. USB 2.0 HS 用 MX1.25 4 ピン端子を PC の USB に接続するケーブルを用意する
   （次回、半田付け予定）。作業前に両方の USB ケーブルを抜いて電源を切る。
   ボードの表示と回路図、およびケーブルの配線を照合し、GND・D+・D−・VBUS を
   対応させる。配線色やコネクタの並びだけで判断しない。
2. カメラと COM13 の接続を維持したまま、4 ピン端子を PC に接続して給電し、
   必要なら RST を押す。既存のファームウェアで試せるため、まず再書き込みは不要。
3. ESP-IDF Monitor で `imx219` 検出、`UVC Device Start`、`usbd_uvc: Mount` を確認する。
   Windows のデバイスマネージャーにカメラが現れるか確認する。
4. カメラアプリで ESP UVC Device を開き、実際の映像、色、解像度、フレームレートを
   確認する。現時点では USB の列挙も映像取得も未検証。

初回はカメラケーブルの表裏が逆で I2C アドレス `0x10` へのアクセスが失敗した。
同様のエラーが出る場合は、電源を切ってケーブル両端の向きと接触を確認する。

## 参考

- [Espressif UVC example](https://github.com/espressif/esp-video-components/tree/master/esp_video/examples/uvc)
- [IMX sensor driver](https://components.espressif.com/components/mushbraindave/esp_cam_sensor_imx)
- [Waveshare board documentation](https://docs.waveshare.com/ESP32-P4-Core-DEV-KIT)

`main/uvc_example.c` は Espressif の UVC サンプルを基にしている。
ライセンスは `main/LICENSE.espressif`。
