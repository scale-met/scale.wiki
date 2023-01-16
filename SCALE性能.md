* 計算リソース計算表
  [scale_resource_estimation_v2.xlsx](uploads/00a974a32fb13d31ec4c8a5d0ef1e3cb/scale_resource_estimation_v2.xlsx)

* ストロングスケール性能調査 (2015/08/24)
[scale_strongscaling_estimation.xlsx](uploads/a57f6d420c814e75d0a62fb4b330b635/scale_strongscaling_estimation.xlsx)

* 環境・バージョン別ベンチマーク測定
   * scale-les/test/framework/benchmark/005m の実行時間比較
   * run 概要: 128x32x32 / node (2x3 nodes)
   * Main Loopの時間 6pe 平均

> % grep MAIN_Main_Loop LOG.pe0000* | ruby -e 'sum=0.0; STDIN.read.split("\n").each{|l| sum +=l.split[5].to_f}; printf "%.2f\n", sum/6' 



| マシン名 | CPU 概要                     | 使用演算器数   | 6PE peak (TB時) [GF] | 実行時間 [s] | 計測日時 | バージョン | 計測者 |
| ---     | ---                          | ---           | ---            | ---      | ---        | ---   | ---           |
| hibuna  | Haswell E5-2670v3 12core     | 6core         | 221          | 71.94    | 2016/02/08 | 4.3.1 | 西澤 |
| marco   | Sandy Bridge E5-4640 8core   | 6core         | 115 (134)     | 108.71   | 2016/02/08 | 4.3.1 | 西澤 |
| FX10    | SPARC64 IXfx 1.65GHz 16core  | 16core x 6cpu | 1265         | 11.49    | 2016/02/08 | 4.3.1 | 西澤 |
| K       | SPARC64 VIIIfx 2.0GHz 8core  | 8core x 6cpu  | 768          | 12.59    | 2016/02/08 | 4.3.1 | 西澤 |
| FX100   | SPARC64 XIfx 1.975GHz 16core | 16core x 6cmg | 3034         | 9.17     | 2016/04/20 | 4.3.3 | 西澤 |
| FUGAKU  | A64FX 2.0GHz 48+2core        | 12core x 6cmg  | 4608         | 3.92     | 2020/09/15 | 5.4.0alpha | 西澤 |
| Oakbridge-CX | CascadeLake Platinum 8280 28x2core | 6core | 518.4     | 23.04    | 2020/09/17 | 5.4.0alpha | 西澤 |
| FUGAKU  | A64FX 2.0GHz 48+2core        | 12core x 6cmg  | 4608         | 2.66     | 2021/02/18 | 5.4.2+feature/opt | 西澤 |
| demekin | Broadwell E5-4650v4 14x4core | 6core | 211.2 (268.8)  | 41.48 | 2022/03/10 | 5.4.4 | 西澤 |
| tosakin | Ice Lake Gold 6342 24x2core | 6core | 537.6 (672)  | 22.18 | 2022/03/10 | 5.4.4 | 西澤 |
