# GF180 EEG 検証日報 2026-12-06

[Word](report.docx) | [Files](files/MANIFEST.md) | [GDS / waveform](pctr/README.md)

対象は wafer.space Run 3 の CoB Half Height（1x0p5）である。FG2は検証候補、配布GDS・階層図は既公開のFG1である。本日は設計変更も、全体DRC・LVS・ローカルprecheckの再実行もしていない。下表は12/5日報までに確認した同一FG2の結果を引き継ぐ。

検証対象FG2 展開GDS SHA-256: a4ce95a3d42959cfac0ea64e6b5aa974f9c939070fbb0d94ad389c6f32c11a82

## 2 DRCとLVSの判定

| 対象と検証 | 判定 | 確認した結果 | min. |
|---|---|---|---:|
| FG2 全体 KLayout DRC | 合格 | 768ルールIDを実行、違反0件 | 36.00 |
| FG2 全体 Magic／Netgen LVS | 合格 | 51端子、112,655素子、61,276ネットが一意一致 | 100.94 |
| FG2 wafer.space ローカルprecheck | 合格 | CoB Half Slot 17/17工程 | 60.38 |
| Run 3 実装固有照合 | 未実施 | 正式ボンド図と接合方式が未確認 | — |

### 検証方法と判定根拠

同一FG2の既確認結果は合格3、不合格0、未実施1。これは表内の検査の集計であり、電気特性や製造・実装全体の合否ではない。

独立DRCはKLayout 0.30.14、GF180D 5LM 11 kÅで実行し、CUP.2・CUP.3を含む。LVSはMagic抽出とNetgenを用い、独立の参照CDLと照合した。全層XORと固定ラベルが一致する平坦化コピーを使用した。

ローカルprecheckはPC2のwafer.space固定版（8d58ff75、slot 1x0p5、CoB、検査用ID FFFFFFFF）で実施した。内部のMagic DRCとKLayout DRCは違反0件で、15.72 min. と26.91 min. は60.38 min. に含まれる。ローカル合格はRun 3の正式受理を意味しない。

## 3 その他の検証

### STOP中の電極電流と過渡

前日までのFG2抽出モデルでは、DACオフ・差動100 µVの通常STOP時に電極電流が約17.6 nAで、1 nAの設計目標を超えた。位相固定は平均値を改善したが過渡が残り、設計には反映していない。実機ではダミー入力端で差動電圧を校正し、定常電流と再起動の過渡を分けて測る。

### デジタル・アナログ境界のタイミング

公開RTLで、CODE[4:0]の受け側を再確認した。CICと過負荷検出は現フレームのe4、RAWは前フレームの値をe0で取り込む。hold除外の妥当性、THの取り込みと初回のリセット解除は、実配線の遅延を含む候補版の証跡がないため未判定である。

### SPIの並列計測と個別選択

チップID 0xE6は共通である。複数台はホスト側の論理IDとチップ別CS_Nで選択する案を維持する。上流モデルはSTARTが異なる2台で同じSEQとDRDY位相を示したが、実機での同期・連番周回・FIFO余裕は未確認である。チップ側は変更していない。

### 提出前に残る項目

Run 2の公開基板資料と参考テスターで、同じ端子番号に対応する信号名に違いがあった。最終照合は名称ではなく端子番号で行い、通電前に電源・電極の対応を確認する。Run 3の正式ボンド図、ダイ側接合方式、電極端子の二次ESDは未確認。12/9はチップ確認最終、12/12 precheckアップロード、12/15最終提出。

### FG2：STOP位相固定時の過渡波形

![FG2：STOP位相固定時の過渡波形](pctr/waveform/FG2_stop_phase_hold_transient.png)

12/5 日報のFG2抽出モデル波形を再掲。診断用であり、実機測定ではない。

## 参照資料

- [元設計r15m13のデジタル検証記録](https://github.com/Kosei-HATA/First_Tapeout_2026/blob/09fd5526db5ce8880fe954da4c2ad391137d3e8b/first_tapeout_eeg/documentation/gf180_digital_verification_20261024.md)
- [チップSTAのSDC](https://github.com/Kosei-HATA/First_Tapeout_2026/blob/09fd5526db5ce8880fe954da4c2ad391137d3e8b/first_tapeout_eeg/gf180/tapeout/digital/chip_sta/chip_dig.sdc)
- [Run 2 Half Height 基板（参考）](https://github.com/wafer-space/chip-on-board-wire-bonded-pcbs/blob/5cb466897372ac6c9df03142287858c1c8b1c9a7/run-2/1x0p5-cob/mezzanine-1x0p5.kicad_pcb#L3923-L3973)
- [BondTest72の端子表（参考）](https://github.com/szfate/BondTest72-Firmware/blob/main/src/test/pad_map_registry.cpp#L261-L269)
- [前日の日報](https://github.com/ymoriw/FT2026-EEG/blob/14efb7b735ba83d024dd7ab985476ab8770d35a7/20261205/README.md)

## 付録 検証と修正の経緯

[12/2](../20261202/README.md) | [12/3](../20261203/README.md) | [12/4](../20261204/README.md) | [12/5](../20261205/README.md)

### 12/6 09:00 JST

OBJCT : 最終確認前に修正・最適化の候補と再試験範囲を整理する。  
CONSQ : ADC境界、電極保護、CoB、SPIの順で再点検指示案を作成。Codexによる再実行は未確認。  
Yusei: 前日に、さらなる修正・最適化が可能かCodexに再点検を依頼するよう指示。  
Misao: 検証済みFG2を保持する条件と判断基準を添えた指示案を共有した。  

### 12/6 21:20 JST

OBJCT : 初回通電前に電極・電源の端子照合で誤解を避ける。  
CONSQ : Run 2の資料間で名称の違いを確認し、番号で照合する手順を追記。Run 3の実配線への適用は保留。  
Misao: 公開基板と参考テスターの資料を比較。回路編集、実機検証、提出はしていない。  

