This page is cloned from [Kagoshima University](https://mwg.sci.kagoshima-u.ac.jp/wiki/pages/Y3s2f441h/PolariS_Reduction_Scheme.html)

# 1. 用意するもの
## 1.1 Script
* Basic functions in GitHub: [https://github.com/kamenoseiji/PolaR](https://github.com/kamenoseiji/PolaR)
  ```
  git clone https://github.com/kamenoseiji/PolaR.git と打つとインストールされる。
  インストール後に最新版にアップデートするには、git pull と打つ。
  ```
* C programs
   ```
   いくつかのプログラムはC言語で書かれている（主に高速化のため）。これらをコンパイルしてインストールする必要がある。
   PolaRディレクトリにある Makefile を編集して、ローカル環境に合わせる。
      BINDIR : コンパイル後の実行ファイルを格納するディレクトリ。書き込み権を設定し、実行パスを通しておくこと。
      CCOMPL : C compiler を指定する。gccとか。
   make all install と打って、コンパイル・インストールする。
   ```
* Procedure Script : 観測結果に合わせて編集する。reductionの履歴にもなる。

## 1.2 Dataset
ファイル名のうち、先頭の YYYYDOYHHMMSS の部分（e.g. 2014107033610 ) をprefixと呼ぶ。
* PolariSが出力するファイル
   ```
   Pファイル（ビット分布）：e.g. 2014107033610.P.01
   Aファイル（パワースペクトル）：e.g. 2014107033610.A.01
   Cファイル（クロススペクトル）：e.g. 2014107033610.C.01
   ```
* SAM45ロギング (e.g. SAM45.TMC1.np32802.proj5.20140417103636)
* 以後のファイルは処理において生成される中間ファイル。リダクション開始時には存在しない。
   ```
   Thresh (e.g. 2014107010610.Thresh.Rdata) : A/D変換器の閾値
   Scan pattern and Tsys (e.g. 2014107033610.scan.Rdata) … ScanPattern.R が生成する。
   WG (e.g. 2014107010610.WG.Rdata)
   BP (e.g. 2014107010610.BP.Rdata)
   Dterm (e.g. 2014107040319.Dterm.Rdata)
   SPEC (e.g. TMC1_SPEC.Rdata)
   ```

# 2. 基本的な手順
PolaRのディレクトリが ~/Programs/PolaR にあると仮定する。それ以外のpathにある場合は適宜読み替える。
1. 時刻ずれの調整 (観測時にPolariSの時刻調整がずれていた場合のみ）
   ```
   PolariTimeShift [file name] [Shift]
   e.g. PolariTimeShift 2015110055219.C.00 -10
   ```

   ファイル名の prefix と、ファイル内のヘッダー部分の時刻が、Shiftで指定した秒数だけ修正される。

1. Threshファイルの生成
   ```
   Rscript ~/Programs/PolaR/ADCThresh.R [prefix]
   e.g. Rscript ~/Programs/PolaR/ADCThresh.R 2015114034120
   ```

   [prefix].Thresh.Rdata というファイルが生成される。以下、これを Thresh ファイルとして用いる。

1. delay calibration data (WGファイル) の生成
   ```
   PolariBunch [file name] [BUNCH] [Start PP] [End PP]
   e.g. PolariBunch 2014107010610.C.00 16 0 1799
   ```

   処理時間短縮のために、分光点数を削減 (bunching) したCファイルを作っておく。

   bunchingされた結果は、上記の例では 2014107010610.C.00B というファイルに格納される。

1. Wire Grid挿入時刻を調べる [WGScan]
   ```
   Rscript ~/Programs/PolaR/WGScan.R [prefix list]
   e.g. Rscript WGScan.R 2015114014120 2015114021120 2015114024120 2015114031120 2015114034120 2015114041120 2015114044120 2015114051120 2015114054120 2015114061120 2015114064120 2015114071120 2015114074120 2015114081120 2015114084120
   ```

   [prefix[1]].XP.Rdata と [prefix[1].WG.pdf というファイルができる。これらは、毎秒の相互相関振幅と位相を記録したもの。WGを挿入しているタイミングでは相互相関振幅が有意に大きくなる。その閾値をpdfを参照して決める。

1. Bandpass tableの作成 [WGBP]
   ```
   Rscript ~/Programs/PolaR/WGBP.R [thresh_L] [thresh_H] [gap thresh] [prefix list]
   e.g. Rscript WGBP.R 75 100 120 2015114014120 2015114021120 2015114024120 2015114031120 2015114034120 2015114041120 2015114044120 2015114051120 2015114054120 2015114061120 2015114064120 2015114071120 2015114074120 2015114081120 2015114084120
   ```

   [thresh_L], [thresh_H] はWGScanの結果を参照して、Wire Gridが挿入されていると判断できる相互相関の振幅範囲を与える。thresh_L < 相互相関振幅 < thresh_Hとなる範囲を有効とする。

   [gap thresh] は、Wire Gridのスキャンを同定するための時間間隔 (秒)。[gap thresh]以内のWGのデータは同一のWire Gridスキャンと判定する。通常の観測では60程度。

   結果、[prefix[1]].BP.Rdata というファイルができる。

   生成したBP.RdataをPDFファイルにプロットするには PlotBP.R を用いる。
   ```
   Rscript ~/Programs/PolaR/PlotBP.R [BP.Rdata]
   e.g. Rscript ~/PolaR/PlotBP.R 2016106013230.BP.Rdata
   ```

   [prefix].BP.pdf というPDFファイルができる。

   ![Bandpass Plot](https://github.com/PolarisWorks/DataReduction/blob/master/2016106013230.BP.png)

1. Delay cal table の作成 [WGdelay]
   ```
   Rscript ~/Programs/PolaR/WGdelay.R [prefix list]
   e.g. Rscript WGdelay.R 2015114014120 2015114021120 2015114024120 2015114031120 2015114034120 2015114041120 2015114044120 2015114051120 2015114054120 2015114061120 2015114064120 2015114071120 2015114074120 2015114081120 2015114084120
   ```

   実行後、[prefix[1]].WG.Rdata というファイルができる。また、[prefix[1]].delay.pdf というPDFに帯域通過特性とdelay, phaseの時間変動がプロットされるので確認しておく。

1. Scan table and Tsys tableの生成
   ```
   Rscript ~/Programs/PolaR/ScanPattern.R [Thresh file] [SAM45 Logging List]
   e.g. Rscript ScanPattern.R 2015114034120.Thresh.Rdata SAM45.OMC2.as708fn.proj2.20150424125820 SAM45.OMC2.as708fn.proj2.20150424132159 SAM45.OMC2.as708fn.proj2.20150424135800 SAM45.OMC2.as708fn.proj2.20150424143449 SAM45.OMC2.as708fn.proj2.20150424151401 SAM45.OMC2.as708fn.proj2.20150424154513 SAM45.OMC2.as708fn.proj2.20150424172756 SAM45.OMC2.as708fn.proj2.20150424175156
   ```
   SAM45 ロギングファイルを参照して、天体のスキャンパターン, total power, Tsysの時系列値をデータフレームに収める。

   実行後、[prefix[1]].Scan.Rdata というファイルができる。また、[prefix[1]].tsys.pdf というPDFにTsysの値がプロットされるので確認しておく。なお、SAM45 Logging List は時系列順にファイルを並べる必要がある。

1. Cross/power spectraをscan segment毎に積分
   ```
   Rscript ~/Programs/PolaR/SpecInteg.R [Scan.Rdata]
   e.g. Rscript SpecInteg.R 2015114020844.Scan.Rdata
   ```

   scan segmentとは連続した時間区分。ON, OFF, SKY, Rなど。Scan tableを参照してPolariSファイルのデータを積分し、Rdataに出力する。

   PolariS Aファイル, Cファイルが存在するディレクトリで実行する必要がある。
   実行結果として prefix[1]].SPEC.Rdata ができる。

1. D-term補正テーブルの作成
   ```
   Rscript ~/Programs/PolaR/DtermUnpol.R [Scan.Rdata] [SPEC.Rdata] [WG.Rdata] [BP.Rdata]
   e.g. Rscript ~/Programs/PolaR/DtermUnpol.R 2015114071043.Scan.Rdata 2015114071119.SPEC.Rdata 2015114014120.WG.Rdata 2015114014120.BP.Rdata
   ```

   無偏波天体 (惑星など) の観測を用いてD-termの値を求める。
   実行結果、[prefix].Dterm.Rdata ができる。

   無偏波天体スキャンが複数あるとき、それぞれ生成されたD-term補正テーブルを結合する。
   ```
   Rscript ~/PolaR/combineD.R [Dterm file list]
   ```
   実行結果、[prefix].Dcomb.Rdata ができる。

1. Stokes Parameterの算出
   連続波源 (continuum)のI, Q, U, V を算出する
   ```
   Rscript ContStokes.R [Scan.Rdata] [SPEC.Rdata] [Dterm.Rdata] [BP.Rdata] [WG.Rdata]
   ```

   スペクトル線 (line)のI, Q, U, V を算出する
   ```
   Rscript ~/Programs/PolaR/StokesSpec.R -S[Smoothing Window] -D[D-term file] -o[dAZ0] -O[dEL0] -b[dAZ1] -B[dEL1] -v[velocity gradient RA] -V[velocity gradient DEC] -p[PA range min] -P[PA range max] [Scan.Rdata] [SPEC.Rdata] [BP.Rdata] [WG.Rdata]
   e.g. Rscript ~/Programs/PolaR/StokesSpec.R -S64 -D2015074035321.Dcomb.Rdata -b-2.04 -B-0.39 -o-0.41 -O-1.25 -v152 -V115 -p-180 -P180 2015074040644.Scan.Rdata 2015074040721.SPEC.Rdata 2015074030852.WG.Rdata 2015074030852.BP.Rdata
   ```
   ビームスクイントの補正量は[このページ](https://github.com/PolarisWorks/DataReduction/wiki/NML-Tau-Grid-Scan-for-Beam-Squint)を参考にして得る。-b-2.04 -B-0.39 -o-0.41 -O-1.25 となる。velocity gradientの単位は Hz/arcsec。

1. Stokes Spectrumのプロット・Zeeman shiftの算出
   ```
   Rscript ~/Programs/PolaR/PlotZeeman.R -l[line start] -L[line end] -p[plot start] -P[plot end] -I[IF number] -M[Line name] -S[source name] [STOKES.Rdata]
   e.g. Rscript ~/Programs/PolaR/PlotZeeman.R -l1.73 -L1.87 -p1.5 -P2.0 -I2 -STMC-1 -MCCS 2015074040644.STOKES.Rdata
   ```

1. (optional) RHCP - LHCP間のbeam squint計測
   ```
   Rscript ~/Programs/PolaR/PlotZeeman.R -S[SPEC.Rdata] -s[Scan.Rdata] -D[D-term file] -B[BP.Rdata] -W[WG.Rdata] -T[Thresh.Rdata] -l[line start frequency] -L[line end frequency]
   e.g. Rscript ~/Programs/PolaR/PolBeam.R -S2016106050611.SPEC.Rdata -s2016106050539.Scan.Rdata -D2016106022608.Dterm.Rdata -B2016106013230.BP.Rdata -W2016106013230.WG.Rdata -T2016106013230.Thresh.Rdata -l0.9 -L2.8
   ```
   line start/end frequency : baseband frequency in MHz