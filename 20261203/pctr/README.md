# FG1 階層図と検証波形

対象GDS SHA-256: `0f9eb2aa3348e70a1d754afca45be95ff6d285a4f04cedc169b530bf81989680`

最深階層: 7。到達可能なユニークセル: 3,017。PNGは深さ別の累積表示と主要セル詳細。標準・フィル用セルの個別画像は省き、全ての参照関係は [hierarchy.csv](FG1/hierarchy.csv) に収録。表示用に主要描画レイヤーに絞った。レビュー用であり製造データではない。

## チップ全体・階層と主要ブロック

- [01-chip_top-level-01.png](FG1/01-chip_top-level-01.png)：chip_top、表示の最大子階層 1、3932.00 × 2531.00 µm
- [02-chip_top-level-02.png](FG1/02-chip_top-level-02.png)：chip_top、表示の最大子階層 2、3932.00 × 2531.00 µm
- [03-chip_top-level-03.png](FG1/03-chip_top-level-03.png)：chip_top、表示の最大子階層 3、3932.00 × 2531.00 µm
- [04-chip_top-level-04.png](FG1/04-chip_top-level-04.png)：chip_top、表示の最大子階層 4、3932.00 × 2531.00 µm
- [05-chip_top-level-05.png](FG1/05-chip_top-level-05.png)：chip_top、表示の最大子階層 5、3932.00 × 2531.00 µm
- [06-chip_top-level-06.png](FG1/06-chip_top-level-06.png)：chip_top、表示の最大子階層 6、3932.00 × 2531.00 µm
- [07-chip_top-level-07.png](FG1/07-chip_top-level-07.png)：chip_top、表示の最大子階層 7、3932.00 × 2531.00 µm
- [cell-padring.png](FG1/cell-padring.png)：padring、表示の最大子階層 6、3932.00 × 2531.00 µm
- [cell-afe_top.png](FG1/cell-afe_top.png)：afe_top、表示の最大子階層 4、1100.00 × 1447.00 µm
- [cell-adc_top.png](FG1/cell-adc_top.png)：adc_top、表示の最大子階層 4、1210.00 × 1447.00 µm
- [cell-eeg_digital_top.png](FG1/cell-eeg_digital_top.png)：eeg_digital_top、表示の最大子階層 1、440.00 × 900.00 µm
- [cell-eeg_bias.png](FG1/cell-eeg_bias.png)：eeg_bias、表示の最大子階層 2、109.20 × 1092.26 µm
- [cell-eeg_ref.png](FG1/cell-eeg_ref.png)：eeg_ref、表示の最大子階層 1、913.00 × 59.00 µm
- [cell-eeg_testmux.png](FG1/cell-eeg_testmux.png)：eeg_testmux、表示の最大子階層 1、125.50 × 39.96 µm
- [cell-T62_Bondpad_5LM_CUP3.png](FG1/cell-T62_Bondpad_5LM_CUP3.png)：T62_Bondpad_5LM_CUP3、表示の最大子階層 0、68.00 × 65.33 µm

## 日報本文掲載の波形
- [図1　SPIサンプル読出しのCRC異常と再試行](waveform/01-spi-crc-retry.png)
- [図2　入力負荷を接続したAFEのチョップ過渡](waveform/02-afe-adc-load.png)
- [図3　入力スイッチのガード試作比較](waveform/03-afe-tg-comparison.png)
