# 配布ファイル

- FG1.gds.gz：既公開のFG1と同一。製造承認を意味しない。
- gzip SHA-256: 516dcba1829c522b5b68e6343b207d7a6e66a90da871b589b35d99b508965a95
- 展開後 GDS SHA-256: 0f9eb2aa3348e70a1d754afca45be95ff6d285a4f04cedc169b530bf81989680
- CoB_Run2_provisional.md：Run 2の暫定ボンド対応表。Run 3では未確認。
- 工程検証用のFG2 GDSは含めていない。
- [wafer.space precheck 1.8.1](https://github.com/wafer-space/gf180mcu-precheck/blob/1.8.1/precheck.py#L462-L494)でこの名前のFG1を照合する例：`python3 precheck.py --input FG1.gds.gz --top chip_top --slot 1x0p5 --cob`。ログの入力SHA-256は圧縮ファイルの値。展開・ID刻印後のSHA-256とは区別する。これは旧版の実行記録やRun 3の公式受理を示さない。
