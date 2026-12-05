# GF180 EEG 検証日報 2026年12月4日

[Word版](report.docx) ｜ [配布ファイル](files/MANIFEST.md) ｜ [階層図・波形](pctr/README.md)

FG2は検証用候補であり、製造提出は保留。対象はwafer.space Run 3、CoB Half Height（1x0p5）。FG2の全体DRC・LVSは合格した。一方、Run 3の接合方式・ボンド図、露出パッド周囲の一部手動ルール、電極端子の二次ESDと実機起動は未確認。添付GDSと階層図は既公開のFG1であり、FG2の結果とは区別する。

検証対象FG2の展開GDS SHA-256: a4ce95a3d42959cfac0ea64e6b5aa974f9c939070fbb0d94ad389c6f32c11a82

## 1. 改善した点

8個のDVDD I/Oで、パッド開口外のM2端部40箇所を各50 nm後退させた。開口からの距離は5.950 µmから6.000 µmとなった。形状差分はレイヤー36/0の2.672 µm²だけで、開口、ビア、デバイス形状、および92個の固定ラベルは変えていない。

修正後に同一候補で全体DRCと全体LVSを実施した。この修正は該当M2端部に限る。wedge接合でCUPが許容されることや、他のパッド周辺金属が全てPAD.19aを満たすことは示していない。FG1は上書きせず、比較用に保持した。

## 2. DRC・LVSの判定

| 対象と検証 | 判定 | 根拠 | 実行時間 min. |
|---|---|---|---:|
| FG2 全体 KLayout DRC | 合格 | 768ルールID実行、マーカー0 | 36.00 |
| FG2 全体 Magic／Netgen LVS | 合格 | 51端子、112,655素子、61,276ネットが一意に一致 | 100.94 |
| FG2 CoB ローカル precheck | 未実施※ | 完了結果なし。Run 3受理とは別 | ― |
| FG2 Magic 単独DRC | 未実施※ | 実行完了未確認。KLayout／LVSとは別 | ― |
| FG1 CoB ローカル precheck | 合格 | 以前のFG1で17/17。Run 3受理ではない | 97.03 |
| FG1 Magic 全体 DRC | 合格 | 上記precheck内、マーカー0 | 33.74 |

表の集計はFG2が合格2・不合格0・未実施（完了証跡なし）2。FG1参考は合格2・不合格0・未実施0（記載した2項目のみ）。※未実施は完了証跡が確認できないもの。集計は版別で、提出判定ではない。

KLayout 0.30.14でGF180D 5LM・11 kÅのdeep全体デッキを実行。CUP.2/.3を含む768のルールIDが実行され、終了コード0と結果DBのマーカー0を確認。実行IDに含まれないCUPや手動ルールを合格扱いにしない。

Magicで抽出し、Netgenで独立したCDLと比較した。初回はメモリ不足（32.79 min.）のため未採点。全レイヤーの形状差0、固定ラベル92個の平坦化コピーに切り替え、抽出時に追加された内部ポート10個を比較対象から除外した手順で一意一致、プロパティ不一致の報告なし。FG1の33.74 min.はprecheckに含まれるMagic 8.3 rev.660の全体DRC。

## 3. その他の検証

### デジタルとレジスタ

起動・レジスタを統合仕様に整理。FG2とFG1で比較した主要7サブツリーは一致（0.37 min.）。参照RTLではレジスタ9,266条件、SEQ 18,432条件／77分岐、SPI 2,004フレーム／33分岐を再照合し、不一致0（SPI 12.62 min.）。以前のFG1は別途68,766フレームを照合。MISO 11条件は未採点で、不合格ではない。対象GDSに紐づくゲート遅延・実MCUのタイミングは未確認。

### 起動判定とアナログ整定

r15参照RTLでは、既定設定・32.768 MHz・理想ADC一定入力のSPI START確定からAFEリセット解除まで5.006 ms、READYと最初のDRDYまで約8.878 ms。電源投入からの時間ではない。STATUS（0x03）bit 3はREADY。CRC有効時の運用はSTATE（0x04）= RUN（6）とFIFO_LEVEL（0x05）> 0で別々に確認する。待ち上限はコマンド受理後 T_WARM + T_REC + T_ELEC + 5 ms。既定は10.25 ms、T_WARMを仮に40 msとすると45.25 ms。参考Pythonホストの10.25 ms固定値は延長設定には連動しない。

### 電極電流と電源順序

FG2のAFE容量寄生抽出、公称27°C・固定電源／基準・DACオフで、差動入力0の平均はELP約−0.043 nA／ELN約+0.030 nA。初期の約3.4 nAはシミュレータ既定のgminによる成分と切り分けた。差動±1 mVの平均の半和はELP約−0.031 nA／ELN約+0.042 nA（各16チョップ周期の2窓。82.61／79.44 min.）。信号極性と共に反転する成分（約0.232／0.226 nA）は漏れと区別した。同じ公称AFEモデルで、共通モード±1 mV・DACオフも検証した。＋側はELP −0.0372／ELN +0.0367 nA（91.03 min.）、−側はELP −0.0491／ELN +0.0238 nA（94.95 min.）。DAC有効・ゼロコード（15 MCLKブランキング）ではELP −0.0222／ELN +0.00885 nA（92.32 min.）。いずれも後半16周期の平均。同条件の補正コード+1ではELP +55.75／ELN −55.76 nA（36.41 min.）となり、両電極とも設計上限1 nAを超えた。−1でも電流の向きが反転し、ELP −55.79／ELN +55.78 nA（23.02 min.）で、両電極とも上限を超えた。基板・PVTは未判定。 設計元の既知制約では、電極1本1 nA以下の要求に対し、オフセットDACの1コードで約56 nAとなる旧版の例を記録している。これはFG2の未完了試験の結果ではないが、DACを使用する条件を適合扱いにはしない。

### 残る判定と締切

Run 3のボンド図・接合方式（wedge、ball、flip-chip）を確認してから、PAD.19a、CUP.1a、CUP.7(c–e)を該当条件で判定する。電極端子の二次ESD、実電源シーケンス、ADC初回コード、基板・PVTは未確認。本報告は人体接続の安全性を示さない。チーム日程は12/9チップ確認最終、12/12 precheck upload、12/15最終提出。別に公開されているRun 3 GDS受付期限（12/16 23:59 AoE＝12/17 20:59 JST）は、チームの締切を延長しない。 ENOBはチーム目標17 bitに対し、設計元のr15仕様は16.5 bitを目標としており、旧r12の16.61 bitはシミュレーション値。FG2の達成は未判定。

### 図1 ウォームリセット後の入力履歴差

![図1 ウォームリセット後の入力履歴差](pctr/waveform/afe_reset_history_comparison.png)

FG2 AFE容量寄生抽出。27°C、固定電源・基準、DACオフ、先行差動±1 mV、リセット101.5625 µs。解除時の履歴による電荷差は約0.000884 fC（絶対残留量ではない）。出力差は再接続付近で最大2.56 µV、250 µs後の最初の完全周期で1.57 µV。81.75／78.82 min.。r15そのものの解除位相・初回ADCコード・ENOBは未検証。

### 図2 VCM容量と整定時間

![図2 VCM容量と整定時間](pctr/waveform/vcm_startup_comparison.png)

公称回路図モデル、基板負荷なし。理想基準が安定してから1.65 V±1 mVまで、10／100／1,000 nFで3.747／37.914／379.585 ms。100 nFでは既定5 msをアナログ整定とみなせない。40 msも公称例で実機保証値ではない。

### 図3 電源順序と逆給電のスクリーニング

![図3 電源順序と逆給電のスクリーニング](pctr/waveform/power_sequence_reverse_feed.png)

簡略パッドモデルの静的1,512条件・過渡356条件と理想RTLリセット96条件を実施。AVDD先行・DVDDハイインピーダンスの仮定では、DVDDが約2.7 Vに上がる例が出た。実基板／実チップの測定や人体接続の安全性試験ではない。

## 参照資料

- [r15デジタル仕様 §10.1](https://github.com/Kosei-HATA/First_Tapeout_2026/blob/09fd5526db5ce8880fe954da4c2ad391137d3e8b/first_tapeout_eeg/documentation/gf180_digital_final_spec_r15_20261130.md#L758-L775)
- [r15参考ホストの待ち上限](https://github.com/Kosei-HATA/First_Tapeout_2026/blob/09fd5526db5ce8880fe954da4c2ad391137d3e8b/first_tapeout_eeg/gf180/tapeout/rtl_r15/tb/host_r15.py#L528-L542)
- [GF180 PADルール](https://gf180mcu-pdk.readthedocs.io/en/latest/physical_verification/design_manual/drm_09_2.html)
- [GF180 CUPルール](https://gf180mcu-pdk.readthedocs.io/en/latest/physical_verification/design_manual/drm_09_3.html)
- [wafer.space Run 3公式日程](https://wafer.space/news/run3-announcement#schedule)
- [Run 2暫定CoB対応表（Run 3では未確認）](files/CoB_Run2_provisional.md)
- [r15のオフセットDAC制約](https://github.com/Kosei-HATA/First_Tapeout_2026/blob/09fd5526db5ce8880fe954da4c2ad391137d3e8b/first_tapeout_eeg/documentation/gf180_chip_final_spec_r15_20261201.md#L850-L859)
- [r15の性能目標と旧版の根拠](https://github.com/Kosei-HATA/First_Tapeout_2026/blob/09fd5526db5ce8880fe954da4c2ad391137d3e8b/first_tapeout_eeg/documentation/gf180_chip_final_spec_r15_20261201.md#L123-L151)

## 付録  検証と修正の経緯

[12/2までの経緯](../20261202/README.md)

### 11/30 18:51～12/2 未明 JST｜Test5-1停止からFG1まで

OBJCT : 仕様が異なる試作の検証を停止し、CUP修正版を検証する。  
CONSQ : FG1候補の全体LVS、CUP有効DRC、ローカルprecheckを確認。公式CoB適合とは分けた。  
Yusei: 仕様乖離を理由にTest5-1の検証停止を指示。Test6に移行し、仕様照合に先立ってCUPを修正するよう依頼。  
Misao: Test5-1を停止し、CUP修正と別版での再検証を優先。照合対象と実行条件を整理した。  
Codex: 修正版候補の全体LVS、CUP有効DRC、CoB Half Slotローカルprecheckを実行。  
Misao: 検査の完了と対象版を確認。Run 3の公式CoB適合とは区別した。  

### 12/3 22:49から12/4 02:41 JST

OBJCT : FG1を保存してFG2を修正し、PC2で全体物理検証する。  
CONSQ : M2端部を修正。独立DRCと全体LVSは合格し、初回メモリ不足は未採点とした。  
Yusei: 浮上した問題を直し、Codexを使ってPC2でDRCとLVSを行うよう指示。  
Codex: FG1を残してFG2のM2端部を修正し、局所チェックを実施。  
Misao: PC2での全体DRCとLVSを照合。初回LVSメモリ不足は未採点とし、形状不変の入力で再実施した合格を確認。  

### 12/4 朝から夜 JST

OBJCT : CoB条件、統合仕様、電源・リセット・電極の起動条件を照合する。  
CONSQ : 問い合わせの英文案と統合仕様を作成。READY、VCM整定、残留電荷を区別して検証し、Run 3実装条件は未確認。  
Yusei: ボンド図とCoB接合方式を直接問い合わせるため、英文案を依頼。レジスタを含む統合仕様と再照合も依頼。  
Misao: 英文案を作成し、仕様と検証の範囲を整理。ボンド図と接合方式は未確認のままであり、問い合わせの送信は行っていない。  
Yusei: 電源・リセット・電極の組合せと、起動時間、リセット後の残留電荷、起動完了フラグを確認したいと質問。  
Misao: 起動フラグを仕様・RTLと照合し、VCM整定、ウォームリセット履歴差、電極電流の検証条件と測定結果を分けて記録。初期のgmin由来の値を実リークから除外。  

