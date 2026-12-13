# FG1 / Run 2 Half Height CoB 端子対応（暫定）

**Run 3の結線指示・通電手順ではない。** Run 2公開基板のU102（ボンドランド）からU101（コネクタ）への対応を、FG1の72開口の位置・辺内順序、設計資料と参照ネットリストに照らして整理した。KiCadのネット割り当ては確認済み。FG1内部からコネクタまでの全端子導通、実装時のダイ向き、Run 3のボンド図と接合方式は未確認。

- U101の取付用パッド（MP）は端子欄から除外した。PCBネット名はRun 2標準基板での名称。FG1での機能名・信号方向・電圧を示すものではない。例：`/in_0` と `/in_1` はFG1ではELN候補、`/in_3` はAVDD候補。ホストの出力やプル抵抗を標準ネット名だけで設定しない。
- U101.56はFG1 MCLK候補、U102.56はDVSS候補。同じ番号でも別物。FG1 RESET_N候補はU101.55。標準基板のCLK/RST（U101.8/7）はFG1の割り当て未確認。
- 標準基板単体ではAVSS候補とDVSS共通GNDは別ネット。 FG1のダイ内ではP型基板を共有し、LVSでは両者をAVSSにまとめる。基板上で配線が別でも電気的な絶縁を意味しない。ダイ内の金属配線の短絡や接地インピーダンスを測った結果ではない。通電前に実基板で電源電圧、戻り経路、端子方向、通電順序を確認する。人体接続やESD耐性の確認資料ではない。
- 「資料照合」はFG1の対応候補を示す。「未確認」はNCとしての使用を承認するものではない。

- 11/28版仕様のBD-01／BD-07・SP-13とチップ参照回路では、DVDDは3.3 V指定。AVDD_CLKはAVDDからチップ内の直列抵抗で分けた電源で、独立した外部5 V端子ではない。AVDDの個体別調整値は評価条件であり、そのまま初回通電の設定値にはしない。

対象GDS SHA-256: `0f9eb2aa3348e70a1d754afca45be95ff6d285a4f04cedc169b530bf81989680`  
参照：[wafer.space Run 2 Half Height CoB](https://github.com/wafer-space/chip-on-board-wire-bonded-pcbs/blob/main/run-2/README.md#1x0p5-cob--mezzanine-1x0p5) / [KiCad PCB（固定版）](https://github.com/wafer-space/chip-on-board-wire-bonded-pcbs/blob/5cb466897372ac6c9df03142287858c1c8b1c9a7/run-2/1x0p5-cob/mezzanine-1x0p5.kicad_pcb#L3922)

| U102ランド | ダイの辺 | Run 2 PCBネット | U101端子 | FG1信号候補 | FG1対応 |
|---|---|---|---|---|---|
| U102.1 | SOUTH | `/clk` | U101.8 | 未確認 | 未確認 |
| U102.2 | SOUTH | `/rst_n` | U101.7 | 未確認 | 未確認 |
| U102.3 | SOUTH | `/bidir_0` | U101.6 | 未確認 | 未確認 |
| U102.4 | SOUTH | `/bidir_1` | U101.5 | 未確認 | 未確認 |
| U102.5 | SOUTH | `GND` | U101.10, U101.18, U101.25, U101.45, U101.53, U101.61 | DVSS | 資料照合 |
| U102.6 | SOUTH | `VDD_CORE_1` | U101.11 | DVDD | 資料照合 |
| U102.7 | SOUTH | `/bidir_2` | U101.4 | 未確認 | 未確認 |
| U102.8 | SOUTH | `/bidir_3` | U101.3 | 未確認 | 未確認 |
| U102.9 | SOUTH | `/bidir_4` | U101.2 | 未確認 | 未確認 |
| U102.10 | SOUTH | `/bidir_5` | U101.1 | 未確認 | 未確認 |
| U102.11 | SOUTH | `/bidir_6` | U101.70 | 未確認 | 未確認 |
| U102.12 | SOUTH | `/bidir_7` | U101.69 | 未確認 | 未確認 |
| U102.13 | SOUTH | `/bidir_8` | U101.68 | 未確認 | 未確認 |
| U102.14 | SOUTH | `/bidir_9` | U101.67 | 未確認 | 未確認 |
| U102.15 | SOUTH | `/bidir_10` | U101.66 | 未確認 | 未確認 |
| U102.16 | SOUTH | `/bidir_11` | U101.65 | 未確認 | 未確認 |
| U102.17 | SOUTH | `/bidir_12` | U101.64 | 未確認 | 未確認 |
| U102.18 | SOUTH | `/bidir_13` | U101.63 | 未確認 | 未確認 |
| U102.19 | SOUTH | `GND` | U101.10, U101.18, U101.25, U101.45, U101.53, U101.61 | DVSS | 資料照合 |
| U102.20 | SOUTH | `VDD_IO_0` | U101.62 | DVDD | 資料照合 |
| U102.21 | SOUTH | `/bidir_14` | U101.60 | 未確認 | 未確認 |
| U102.22 | SOUTH | `/bidir_15` | U101.59 | 未確認 | 未確認 |
| U102.23 | SOUTH | `/bidir_16` | U101.58 | 未確認 | 未確認 |
| U102.24 | SOUTH | `/bidir_17` | U101.57 | 未確認 | 未確認 |
| U102.25 | EAST | `GND` | U101.10, U101.18, U101.25, U101.45, U101.53, U101.61 | DVSS | 資料照合 |
| U102.26 | EAST | `PWR_AUX_0` | U101.54 | DVDD | 資料照合 |
| U102.27 | EAST | `/bidir_18` | U101.56 | MCLK_PAD | 資料照合 |
| U102.28 | EAST | `/bidir_19` | U101.55 | RESET_N_PAD | 資料照合 |
| U102.29 | EAST | `/bidir_20` | U101.52 | SCLK_PAD | 資料照合 |
| U102.30 | EAST | `/bidir_21` | U101.51 | CS_N_PAD | 資料照合 |
| U102.31 | EAST | `/bidir_22` | U101.50 | MOSI_PAD | 資料照合 |
| U102.32 | EAST | `/bidir_23` | U101.49 | MISO_PAD | 資料照合 |
| U102.33 | EAST | `/bidir_24` | U101.48 | DRDY_N_PAD | 資料照合 |
| U102.34 | EAST | `/bidir_25` | U101.47 | RAW_DATA_PAD | 資料照合 |
| U102.35 | EAST | `GND` | U101.10, U101.18, U101.25, U101.45, U101.53, U101.61 | DVSS | 資料照合 |
| U102.36 | EAST | `VDD_IO_1` | U101.44 | DVDD | 資料照合 |
| U102.37 | NORTH | `/bidir_26` | U101.43 | RAW_CLK_PAD | 資料照合 |
| U102.38 | NORTH | `/bidir_27` | U101.42 | 未確認 | 未確認 |
| U102.39 | NORTH | `/bidir_28` | U101.41 | 未確認 | 未確認 |
| U102.40 | NORTH | `/bidir_29` | U101.40 | 未確認 | 未確認 |
| U102.41 | NORTH | `VDD_CORE_0` | U101.46 | DVDD | 資料照合 |
| U102.42 | NORTH | `GND` | U101.10, U101.18, U101.25, U101.45, U101.53, U101.61 | DVSS | 資料照合 |
| U102.43 | NORTH | `/bidir_30` | U101.39 | 未確認 | 未確認 |
| U102.44 | NORTH | `/bidir_31` | U101.38 | 未確認 | 未確認 |
| U102.45 | NORTH | `/bidir_32` | U101.37 | 未確認 | 未確認 |
| U102.46 | NORTH | `/bidir_33` | U101.36 | 未確認 | 未確認 |
| U102.47 | NORTH | `/bidir_34` | U101.35 | 未確認 | 未確認 |
| U102.48 | NORTH | `/bidir_35` | U101.34 | 未確認 | 未確認 |
| U102.49 | NORTH | `/bidir_36` | U101.33 | 未確認 | 未確認 |
| U102.50 | NORTH | `/bidir_37` | U101.32 | 未確認 | 未確認 |
| U102.51 | NORTH | `/bidir_38` | U101.31 | 未確認 | 未確認 |
| U102.52 | NORTH | `/bidir_39` | U101.30 | 未確認 | 未確認 |
| U102.53 | NORTH | `/bidir_40` | U101.29 | AVSS | 資料照合 |
| U102.54 | NORTH | `/bidir_41` | U101.28 | AVDD | 資料照合 |
| U102.55 | NORTH | `VDD_IO_2` | U101.24 | DVDD | 資料照合 |
| U102.56 | NORTH | `GND` | U101.10, U101.18, U101.25, U101.45, U101.53, U101.61 | DVSS | 資料照合 |
| U102.57 | NORTH | `/bidir_42` | U101.27 | VREFN_PAD | 資料照合 |
| U102.58 | NORTH | `/bidir_43` | U101.26 | VREFP_PAD | 資料照合 |
| U102.59 | NORTH | `/bidir_44` | U101.23 | VCM | 資料照合 |
| U102.60 | NORTH | `/bidir_45` | U101.22 | ATP | 資料照合 |
| U102.61 | WEST | `PWR_AUX_1` | U101.19 | DVDD | 資料照合 |
| U102.62 | WEST | `GND` | U101.10, U101.18, U101.25, U101.45, U101.53, U101.61 | DVSS | 資料照合 |
| U102.63 | WEST | `/an_0` | U101.21 | AVDD | 資料照合 |
| U102.64 | WEST | `/an_1` | U101.20 | AVSS | 資料照合 |
| U102.65 | WEST | `/an_2` | U101.17 | ELP | 資料照合 |
| U102.66 | WEST | `/an_3` | U101.16 | ELP | 資料照合 |
| U102.67 | WEST | `/in_0` | U101.15 | ELN | 資料照合 |
| U102.68 | WEST | `/in_1` | U101.14 | ELN | 資料照合 |
| U102.69 | WEST | `/in_2` | U101.13 | AVSS | 資料照合 |
| U102.70 | WEST | `/in_3` | U101.12 | AVDD | 資料照合 |
| U102.71 | WEST | `VDD_IO_3` | U101.9 | DVDD | 資料照合 |
| U102.72 | WEST | `GND` | U101.10, U101.18, U101.25, U101.45, U101.53, U101.61 | DVSS | 資料照合 |


## 追加確認：開口周辺の金属間隔（FG1）
[GF180MCU PDK §9.2](https://gf180mcu-pdk.readthedocs.io/en/latest/physical_verification/design_manual/drm_09_2.html) の PAD.19a/b を対象に、KLayoutで72開口の周囲を幾何学的に確認した（0.15 min.）。M5では全72開口で、開口から6 µm未満に、パッドのM5と局所的につながっていない別のM5図形は見つからなかった。M3・M4ではパッドセル外の図形が6 µm未満に無かった。M1・M2では全72開口でパッドセル外の近接図形が在り、M1の最短は3.540 µmだった。
M1・M2の図形が規則上のパッド金属か、パッド以外の回路金属かは未分類のため、この結果だけでは違反を確定しない。PAD.19aはウェッジ接合（CUPなし）向けの指針で、Run 3の実際の接合方式と適用値は未確認。これはPAD.19bの幾何学的スクリーニングであり、組立承認・正式なルール合格ではない。

