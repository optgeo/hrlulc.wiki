- このプロジェクトは、　UNVT のサブプロジェクトであるところの Adopt Geodata (optgeo) project のさらにサブプロジェクトである、 Earth observation x Vector tiles (EV) project のプロトタイプとしての機能を果たす可能性がある。

# ソースデータ
HRLULC 10m resolution map of Japan (2018-2020) ver.21.03 を使用している。ダウンサンプルしたプロダクトも含め、地上画素寸法は次のものがある。

- 10m
- 50m
- 100m
- 250m
- 500m

オリジナルバージョンは 10m で、low resolution version (50m - 500m) は、 majority filter でサウンサンプルしたものであるとのこと。

# クレジットの書き方
```
Credit: High-Resolution Land Use and Land Cover (HRLULC) Map Products (JAXA)
```
# カラーテーブル
10m GSD のデータによれば、次の12カテゴリから構成されている。

- 1: rgb(0, 0, 100) water, 水域
- 2: rgb(255, 0, 0) urban, 都市
- 3: rgb(0, 128, 255) rice paddy, 水田
- 4: rgb(255, 193, 191) crops, 畑地
- 5: rgb(255, 255, 0) grassland, FIXME
- 6: rgb(128, 255, 0) DBF (FIXME), FIXME
- 7: rgb(0, 255, 128) DNF (FIXME), FIXME
- 8: rgb(86, 172, 0) EBF (FIXME), FIXME
- 9: rgb(0, 172, 86) ENF (FIXME), FIXME
- 10: rgb(128, 100, 0) bare land, FIXME
- 11: rgb(217, 240, 5) bamboo, FIXME
- 12: rgb(161, 41, 119) solar panel, FIXME

この部分については、[module.js](https://github.com/optgeo/hrlulc/blob/43289625f34164398cb127d38932e80603ac3dbd/docs/module.js#L44)でも実装している。

なお、次の設定もされている。

- 0: unclassified, 未分類
- 255: no data, データなし

# 気付き
- 10m データは分量が多いので、タスクを　5つほどに分割する方が良いかも知れない。ただし、1ファイルの処理に28時間ほどかかったりする場合もある。

# See also
- [高解像度土地利用土地被覆図ホームページ](https://www.eorc.jaxa.jp/ALOS/lulc/lulc_jindex.htm)
