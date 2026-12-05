# FG1 検証日報｜2026年12月3日（JST）

FG1を保持する。現行版の検証結果とFG2の局所試作、未確認のRun 3実装条件を分けて記録する。

提出対象: wafer.space Run 3 / CoB / Half Height 1x0p5。
対象GDS SHA-256: 0f9eb2aa3348e70a1d754afca45be95ff6d285a4f04cedc169b530bf81989680

## 1. 改善・追加確認

FG2はパッド1個のみ試作。開口下Via4は除けたが、Via4数が約75%減り、Via3下層と電流・ESD条件が残った。全72パッドには展開せずFG1を保持。
Run 2 AMM1の公開レチクルとFG1で、72開口すべてのVia3／Via4重なりは同一（各4,872形状・329.3472 µm²）。KLayoutで開口に接するM5外形直下のCOMP・Poly2重なりは0（0.21 min.）。FG1の開口からCOMPまで3.485 µm、Poly2まで10.685〜14.252 µm。周辺離隔とRun 3接合条件は未判定。

階層図: [pctrの索引](pctr/README.md)。GDS本体は変更していない。

## 2. 判定

| 検証 | 判定 | 根拠 | 時間（min.） |
|---|---|---|---:|
| 独立KLayout DRC（CUP有効） | 合格 | 0件 / 768規則ID | 75.60 |
| 全体LVS（Magic＋Netgen） | 合格 | 一意一致、51端子 | 457.95 |
| ローカルCoB Half Height precheck | 合格 | 17/17手順 | 106.55 |
| 内包Magic DRC（参考） | 合格 | 0件 | 33.74 |
| SPI独立仕様照合（参照RTL） | 合格 | 68,766フレーム、不一致0 | 36.02 |
| FG2全体LVS／Run 3正式実装照合 | 未実施 | FG2全体GDS・Run 3確定資料なし | — |

### 検証方法と判定根拠

対象はFG1（旧Test-6-2のCUP.3修正済み版、GF180MCU D／5層金属）。CUP有効のKLayout独立DRCでは実行された768規則IDでマーカー0件。自動収録されない設計ガイドラインの全数確認を意味しない。

Magicで抽出し設計参照をNetgenで照合。51端子・112,655デバイス・61,276ネットの一意一致を確認した。抽出時の警告2件は別に残る。

wafer.space precheck v1.7.3、top=chip_top、1x0p5、CoB、2スレッドでローカル実行。Magic DRCの0件は同じprecheck内の参考値で、独立KLayoutとも公式ポータル判定とも異なる。

Icarus Verilogでr15参照RTLを独立仕様モデルと比較。全128番地×256書込値×CRC有無を既定波形で検査し、全番地の読出し、0〜72クロックの長さ試験、4種類のSCLK条件も別途検査。物理GDSと対応する遅延や実機までは確認していない。

## 3. その他の検証と残課題

Run 2 Half Heightの暫定表を72端子分作成（[暫定端子表](files/CoB_Run2_provisional.md)）。ELPはコネクタ17・16、ELNは15・14、MCLK／RESETは56／55。同基板単体のAVSSとDVSSは別配線だが、FG1はダイ内のP型基板を共有する。Run 3の結線及び接合方式は未確認。

FG1のLVSに使ったMagic抽出を再利用。ELP／ELNは一次保護ダイオードと入力スイッチに直結し、個別の直列抵抗や二次保護素子は特定できなかった。電源断時の逆給電・ラッチアップ・ESD耐性は未確定。実機での耐性や人体接続の安全性を示す結果ではない。

### 図1　SPIサンプル読出しのCRC異常と再試行
![図1　SPIサンプル読出しのCRC異常と再試行](pctr/waveform/01-spi-crc-retry.png)
r15参照RTL、Icarus Verilog、2 MHz公称。CRC異常はホスト側テストベンチに注入。72クロックの中断ではFIFOを保持し、次の64クロックで同じサンプルを返した。常に64クロックで終える試験では、不正と判断したサンプルが既にFIFOから取り出されていた。配置配線後・実機の波形ではない。

### 図2　入力負荷を接続したAFEのチョップ過渡
![図2　入力負荷を接続したAFEのチョップ過渡](pctr/waveform/02-afe-adc-load.png)
MCLK 32.768 MHz、CHOP 128 kHz、27 ℃、各入力10 kΩ。緑の負荷付きモデルで次フレーム先頭の残差は約 +1.994／−6.912 mV。抽出抵抗とゼロスイッチを理想加算点へ接続した簡略負荷で、ADCコード誤差やチップ全体の寄生込み評価ではない。

### 図3　入力スイッチのガード試作比較
![図3　入力スイッチのガード試作比較](pctr/waveform/03-afe-tg-comparison.png)
128 kHz、入力差0、等しい10 kΩ信号源、ADC前のAFEハイブリッドモデル。8サイクル後のチョップ過渡が既存TGより大きいため、r3／r4は採用しなかった。FG1にこれらの試作は含まれない。

### 今後の期限
12/9 チップ確認の最終期限、12/12 precheckアップロード、12/15 最終提出。

### 参照資料

- [Run 2 Half Height基板・回路図](https://github.com/wafer-space/chip-on-board-wire-bonded-pcbs/blob/main/run-2/README.md#1x0p5-cob--mezzanine-1x0p5)
- [Run 2 AMM1公式レイアウト](https://wafer.space/ws-run2/projects/AMM1.html)
- [GF180 PADガイドライン](https://gf180mcu-pdk.readthedocs.io/en/latest/physical_verification/design_manual/drm_09_2.html)
- [GF180 CUP規則](https://gf180mcu-pdk.readthedocs.io/en/latest/physical_verification/design_manual/drm_09_3.html)

## 付録：検証・修正の経緯

[Test5-1の停止から12/2までの経緯](../20261202/README.md)。

### 12/3 00:59〜01:11 JST

OBJCT : FG2への修正を局所試作で評価し、全体検証への移行を判断する。  
CONSQ : 開口下Via4は除けたがビア数が75.4%減少。Via3、電流、ESDが残るため展開と全体LVSを保留。  
Yusei: 問題整理後すぐにFG2をCodexへ依頼し、完了後は長い全体LVSと短い確認を分担するよう指示。  
Misao: 72開口にVia4の重なりを確認し、まず1パッドだけで電気的副作用を調べる方針とした。  
Codex: 1パッド試作で開口下Via4を除去したが、ビアが75.4%減り、Via3と電流・ESD条件が残るため全体展開を保留した。  
Misao: 局所結果とFG2全体GDS未作成を確認し、全体LVSは起動しなかった。  

### 12/3 01:20〜07:28 JST

OBJCT : SPIの異常フレーム・全番地・全値と波形の再現性を照合する。  
CONSQ : 参照RTLの68,766フレームで不一致0。AMM1の開口下ビアは別途確認し、実装承認とは区別。  
Yusei: SPIのビット過不足、全番地・全値、再現波形を仕様モデルで検証できるか質問。  
Misao: 全68,766フレームの照合完了と不一致0、別試験の波形再現性を確認。Run 2 AMM1の採用レチクルにも同じ開口下ビアがあることを別途測定した。  

### 12/3 09:20〜09:50 JST

OBJCT : Run 3のボンド図と接合方式を探し、暫定照合の範囲を決める。  
CONSQ : Run 3固有資料は未確認。Run 2で端子対応を暫定照合し、FG1は変更しなかった。  
Yusei: ボンド図の意味、Run 3の公開情報の有無を質問。無ければRun 2を暫定基準にしてよいと判断。  
Misao: Run 3固有図・実接合法は確認できず、Run 2の照合でELP／ELN、AVSS／DVSS、CLK／RESETの接続差を整理した。暫定資料だけではFG1は変更しない。  

### 12/3 09:51 JST

OBJCT : 日報からGDS階層と重要波形を追えるようにする。  
CONSQ : FG1の階層PNGを日付別pctrに配置し、SPI・AFE波形に検証範囲を記した。  
Yusei: 日付フォルダのpctrに階層別PNGを追加し、判断に重要な波形を本文に掲載するよう指示。  
Misao: FG1の階層深さ別と主要セルのPNGを作成し、SPI・AFEの波形に検証範囲を明記した。  

### 12/3 10:40〜11:10 JST

OBJCT : 計算を重複せず、残る入力保護・タイミング・実装の確認を進める。  
CONSQ : 既存抽出で入力保護と基板共有を確認。接合条件と対象版の遅延資料が揃うまで判定を保留。  
Yusei: 計算資源を無駄にせず、自律的に作業を進めるよう指示。  
Misao: 既存LVS抽出で入力保護と基板共有を確認。パッド近傍にはI/O素子候補があり、接合方式を確定するまで離隔判定を保留。配線遅延資料は11/27版と11/28版の取り違えを避け、FG1対応データを待つ。  

