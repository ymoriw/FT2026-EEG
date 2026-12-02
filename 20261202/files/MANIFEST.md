# FG1 成果物マニフェスト

- 対象：CoB Half Slot（1x0p5）、GF180MCU D、トップセル `chip_top`。
- `FG1.gds.gz`：チームのCUP修正を取り込んだ初版の検証済み候補。元バイト列を変更せず収録。42,500,137 bytes。
- 圧縮 SHA-256：`516dcba1829c522b5b68e6343b207d7a6e66a90da871b589b35d99b508965a95`
- 展開後 `FG1.gds`：226,916,188 bytes、SHA-256 `0f9eb2aa3348e70a1d754afca45be95ff6d285a4f04cedc169b530bf81989680`。
- 展開例：`gzip -dc FG1.gds.gz > FG1.gds`。展開後に `sha256sum FG1.gds` で照合する。
- [日報](../README.md) にDRC・LVS・precheckの基準とコマンド条件を記載。ローカルprecheckの再確認例：固定版1.7.3の配布元相当環境で `python3 precheck.py --input FG1.gds --top chip_top --slot 1x0p5 --cob --threads 2`。仮刻印と本番ID、CUP独立DRC、実ボンドの適合は別途確認すること。
- 参考・実験版や内部ログ、未承認の第三者資料は含めない。候補の公開は製造・実装承認を意味しない。
