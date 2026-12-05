# GF180 EEG 検証日報 2026年12月5日

[Word版](report.docx) ｜ [配布ファイル](files/MANIFEST.md) ｜ [階層図・波形](pctr/README.md)

対象は wafer.space Run 3 の CoB Half Height（1x0p5）である。FG2は検証候補であり、掲載GDSと階層図は既公開のFG1である。FG2のローカルprecheckは、全体DRC・LVSと同じ展開GDSのハッシュで実施した。今回は採用版のレイアウトを変更していない。

検証対象FG2の展開GDS SHA-256: a4ce95a3d42959cfac0ea64e6b5aa974f9c939070fbb0d94ad389c6f32c11a82

## 2. DRC・LVSの判定

| 対象と検証 | 判定 | 根拠 | 実行時間 min. |
|---|---|---|---:|
| FG2 全体 KLayout DRC | 合格 | 768ルールIDを実行、違反0件 | 36.00 |
| FG2 全体 Magic／Netgen LVS | 合格 | 51端子、112,655素子、61,276ネットが一意一致 | 100.94 |
| FG2 wafer.space ローカルprecheck | 合格 | CoB Half Slot 17/17工程 | 60.38 |
| Run 3 実装固有照合 | 未実施 | 正式ボンド図と接合方式が未確認 | — |

同一FG2に対する上表の集計は合格3、不合格0、未実施1である。上表に含めていない電気的な未達・未確認は第3節に記す。

独立DRCはKLayout 0.30.14、GF180D 5LM 11 kÅで実行し、CUP.2・CUP.3を含む。LVSはMagic抽出とNetgenを用い、独立の参照CDLと照合した。全層XORと固定ラベルが一致する平坦化コピーを使用した。

ローカルprecheckはPC2のwafer.space固定版（8d58ff75、slot 1x0p5、CoB、検査用ID FFFFFFFF）で実施した。内部のMagic DRCとKLayout DRCは違反0件で、15.72 min. と26.91 min. は60.38 min. に含まれる。ローカル合格はRun 3の正式受理を意味しない。

## 3. その他の検証

### STOP中の電極電流と過渡

寄生容量を含むFG2のAFE抽出モデル（27 °C、各100 Ω、差動+100 µV、DACオフ、STOP保持125 µs）では、通常STOP中の定常電極電流は最大約17.6 nAであり、1 nAの設計目標を超えた。位相固定を仮定すると約0.071 nAに低下した。切替を同時に行うと停止直後に1.25 µA、16 MCLKずらすと約1.00 µAとなり、再起動側の過渡は各条件で約1.01～1.31 µAであった。位相固定は平均電流への対策候補に留まり、RTL・GDSへは反映していない。

### デジタル・アナログ境界のタイミング

元設計r15m13のチップSTAでは、9コーナーのTHセットアップ余裕の最小値が+4.80 nsであった。元設計のSDCではCODE[4:0]のholdが除外されるため、集計のhold合格を当該経路に適用できない。FG2に対応する最終の経路別データは未確認であり、実配線と受信条件での検証を残す。

### SPIの並列計測と個別選択

現行SPIの0x00は全個体共通の読出し専用ID 0xE6である。複数チップの同期計測とチップ別CS_Nによる読出しは参照モデルで確認したが、共通CSでのID指定通信や実機基板は未確認である。今回の変更案はGDSを変更せずホスト側で論理IDとCSを対応付ける方法であり、チップ側のID割当は別版の検討事項とした。

### 提出前に残る項目

Run 3の正式ボンド図・接合方式、条件付きCUP／PADルール、電極入力の二次ESD、電源順序と実機での初回ADC値を別々に判断する。過去のr12抽出例で得た変換コードはFG2初回サンプルの証明ではない。日程は12/9チップ確認最終、12/12 precheckアップロード、12/15最終提出である。

### FG2：STOP位相固定時の過渡波形

![FG2：STOP位相固定時の過渡波形](pctr/waveform/FG2_stop_phase_hold_transient.png)

寄生容量を含むモデルの同時切替ケース。診断用の仮設定であり、FG2採用機能や実機測定ではない。

## 参照資料

- [元設計r15m13のデジタル検証記録](https://github.com/Kosei-HATA/First_Tapeout_2026/blob/09fd5526db5ce8880fe954da4c2ad391137d3e8b/first_tapeout_eeg/documentation/gf180_digital_verification_20261024.md)
- [チップSTAのSDC](https://github.com/Kosei-HATA/First_Tapeout_2026/blob/09fd5526db5ce8880fe954da4c2ad391137d3e8b/first_tapeout_eeg/gf180/tapeout/digital/chip_sta/chip_dig.sdc)

## 付録  検証と修正の経緯

[12/2](../20261202/README.md)・[12/3](../20261203/README.md)・[12/4](../20261204/README.md)の日報付録

### 12/4 夜～12/5 00:20 JST

OBJCT : 電源・リセット・電極の状態を変え、STOP中の電流と再起動時の過渡を確認する。  
CONSQ : 通常STOPの定常電流が1 nA目標を超え、位相固定で平均は改善したが過渡が残った。設計変更は保留。  
Yusei: 最終仕様と照合し、電源・リセット・電極条件、残留電荷と起動完了の検証を依頼。  
Misao: 抽出モデルで通常STOPと位相固定を比較し、平均値と過渡を分けて評価した。  

### 12/5 01:00～02:00 JST

OBJCT : 全体DRC・LVSに使った同一FG2でCoB Half Slotローカルprecheckを行う。  
CONSQ : PC2の固定版で17/17工程に合格。Run 3の正式図と接合方式は別途確認。  
Yusei: CoB Half Slot設定と所要時間の記録を指定。  
Misao: 既検証のFG2と対象ハッシュを照合し、60.38 min.で完了したことを確認した。  

### 12/5 19:31～19:34 JST

OBJCT : 完全動作までの検証漏れを絞り、並列計測とSPIのID指定を区別する。  
CONSQ : ADC境界の経路別タイミングを優先し、現行チップでのID指定は未対応と確認。ホスト側での論理IDを提案。  
Yusei: 現行設計の追加確認と、8 bit程度のSPI IDを使った複数チップ制御の可否を質問。  
Misao: 既存のタイミング証跡の範囲と未判定経路を整理し、RTL・GDSは変更しなかった。  

