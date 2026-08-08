# 微分幾何 教材デモ集 / Differential Geometry Demos

曲面の幾何とベクトル解析を、ブラウザ上でインタラクティブに観察するための教材デモ集です。外部ライブラリ・ビルド・サーバを一切必要とせず、各デモは**単一の HTML ファイル**だけで動作します（描画は HTML Canvas 2D API）。

> Interactive, dependency-free web demos for differential geometry and vector calculus — each one a single self-contained HTML file.

## ▶ ライブデモ

**デモ一覧:** https://nagajin.github.io/differential-geometry-demos/

**研究室見学（オープンキャンパス）用の入口:** https://nagajin.github.io/differential-geometry-demos/open-campus.html
— 「曲面上の三角形の面積と内角の和について」の話に合わせて 3 本をスライド順に並べたページ。

| デモ | 内容 | リンク |
|---|---|---|
| 地球の上の最短経路 | 大圏航路と航程線、実在都市の球面三角形 | [great-circle-routes.html](https://nagajin.github.io/differential-geometry-demos/great-circle-routes.html) |
| 曲面の曲率ビジュアライザ | ガウス曲率・平均曲率・主曲率と主方向 | [curvature-visualizer.html](https://nagajin.github.io/differential-geometry-demos/curvature-visualizer.html) |
| 測地線と Gauss–Bonnet の定理 | 測地線三角形と $\iint K\,dA=\Sigma\theta-\pi$ | [gauss-bonnet.html](https://nagajin.github.io/differential-geometry-demos/gauss-bonnet.html) |
| 測地線の広がりとヤコビ場 | 直交する 2 測地線は交わるか／$Y''+R(Y)=0$ | [geodesic-spread.html](https://nagajin.github.io/differential-geometry-demos/geodesic-spread.html) |
| 二等辺三角形の底辺くらべ | 3 空間の余弦定理と $b_s<b_e<b_h$ | [isosceles-base.html](https://nagajin.github.io/differential-geometry-demos/isosceles-base.html) |
| Theorema Egregium（驚異の定理） | カテノイド↔ヘリコイドの等長変形 | [theorema-egregium.html](https://nagajin.github.io/differential-geometry-demos/theorema-egregium.html) |
| 3大積分定理ビジュアライザ | グリーン・ストークス・ガウス発散 | [integral-theorems.html](https://nagajin.github.io/differential-geometry-demos/integral-theorems.html) |

## 収録デモ

### 1. 曲面の曲率ビジュアライザ (`curvature-visualizer.html`)

パラメトリック曲面 $X(u,v)$ のガウス曲率 $K$・平均曲率 $H$・主曲率 $k_1,k_2$ を色で表示し、主曲率方向（曲率線）の場を重ね描きします。

- **収録曲面**: 球面・楕円体・トーラス・鞍面・猿の鞍・カテノイド ($H=0$)
- 表示する量を $K$ / $H$ / $k_1$ / $k_2$ で切替、曲面をクリックすると点の曲率と種類（楕円点／双曲点／放物点／臍点）を表示
- 形状作用素 $S=\mathrm{I}^{-1}\mathrm{I\!I}$ の固有値が主曲率、固有ベクトルが主方向。符号は「凸＝正」（球面で $H>0$）に統一

### 2. 測地線と Gauss–Bonnet の定理 (`gauss-bonnet.html`)

パラメトリック曲面の上に測地線三角形を描き、局所 Gauss–Bonnet の定理

$$\iint_T K\, dA = \big(\theta_A+\theta_B+\theta_C\big) - \pi$$

が成り立つことを数値的に検証します（辺が測地線なので測地的曲率の寄与は 0）。

- **収録曲面**: 球面 ($K>0$)・トーラス ($K$ 混在)・鞍面 ($K<0$)・擬球面 ($K=-1$)・円柱 ($K=0$)
- **2 モード**: 測地線三角形 / 測地線シュート（曲面上の「まっすぐな線」を観察）
- 頂点 A·B·C はドラッグで移動。内角の和（角度超過）と曲率積分を同時に表示し一致を確認
- 測地線は測地線方程式を 4 次 Runge–Kutta で積分、2 点連結は最接近シューティング法

### 3. Theorema Egregium（驚異の定理） (`theorema-egregium.html`)

カテノイドとヘリコイドの**局所等長変形**（associated family）をアニメーションし、ガウスの驚異の定理を可視化します。

- 変形中、ガウス曲率 $K$ と第一基本形式 $\mathrm{I}=(E,F,G)$ は**不変**（内在量）、第二基本形式 $\mathrm{I\!I}=(L,M,N)$ と曲面の形は**変化**（外在量）
- 組合せ $LN-M^2$ が不変なので $K=(LN-M^2)/(EG-F^2)$ も不変。追跡点でこれらを実時間計測
- 途中もすべて極小曲面 ($H=0$)

### 4. 3大積分定理ビジュアライザ (`integral-theorems.html`)

グリーン・ストークス・ガウスの発散定理を、**左辺（境界での積分）と右辺（rot / div の内部積分）を数値計算して一致**させて確かめます。

- **グリーン** (2D): $\oint_{\partial D}(P\,dx+Q\,dy)=\iint_D(\partial_x Q-\partial_y P)\,dA$
- **ストークス** (3D): $\oint_{\partial S}\mathbf{F}\cdot d\mathbf{r}=\iint_S(\mathrm{rot}\,\mathbf{F})\cdot\mathbf{n}\,dA$（半球↔平面円板で**曲面に依らない**ことを確認）
- **ガウス発散** (3D): $\iint_{\partial V}\mathbf{F}\cdot\mathbf{n}\,dA=\iiint_V(\mathrm{div}\,\mathbf{F})\,dV$
- 場（回転場／動径場／混合場／変化場）・領域・サイズを切替、場の矢印と被積分量を可視化
- いずれも一般化ストークスの定理 $\int_{\partial\Omega}\omega=\int_\Omega d\omega$ の特別な場合として提示

### 5. 測地線の広がりとヤコビ場 (`geodesic-spread.html`)

「曲面 $M$ 上のある最短線 $l_0$ に直交する 2 つの最短線 $l_1, l_2$ は交わるか？」を、平面・球面・双曲平面の 3 面同時比較で観察します。

- $l_0$ に沿った **Fermi 座標** $(a,s)$ で 3 空間を統一。球面は「赤道と経線」、双曲平面は双曲面モデルを**ポアンカレ円板**に射影して描画
- $l_1, l_2$ の距離は閉じた式で**厳密**に計算（数値積分なし）：
  $\mathbb{R}^2$ で $D=d$、$S^2(r)$ で $\cos\frac{D}{r}=\cos^2\frac{s}{r}\cos\frac{d}{r}+\sin^2\frac{s}{r}$、$H^2(r)$ で $\cosh\frac{D}{r}=\cosh^2\frac{s}{r}\cosh\frac{d}{r}-\sinh^2\frac{s}{r}$
- これに**ヤコビ場** $Y''+R(Y)=0$ の解 $Y=d,\ d\cos\frac{s}{r},\ d\cosh\frac{s}{r}$ を破線で重ねる。$d$ を小さくすると 2 本が重なり、ヤコビ場が「微小な隔たりの 1 次近似」であることが見える
- 球面では $s=\pi r/2$（北極＝**共役点**）で $Y=0$、すなわち必ず交わる。平面と双曲平面では $Y$ は決して 0 にならない

### 6. 二等辺三角形の底辺くらべ (`isosceles-base.html`)

頂角 $\alpha$・斜辺 $a$ を共通に取った二等辺三角形を $\mathbb{R}^2$, $S^2(1)$, $H^2(1)$ で同時に作り、底辺の長さを比較します。

- 各空間の余弦定理を実数値で表示：$b^2=2a^2(1-\cos\alpha)$、$\cos b=\cos^2 a+\sin^2 a\cos\alpha$、$\cosh b=\cosh^2 a-\sinh^2 a\cos\alpha$
- 半角に直すと 3 式が同じ形にそろう：
  $\dfrac{b_e}{2}=a\sin\dfrac{\alpha}{2}$、$\sin\dfrac{b_s}{2}=\sin a\,\sin\dfrac{\alpha}{2}$、$\sinh\dfrac{b_h}{2}=\sinh a\,\sin\dfrac{\alpha}{2}$。
  $\sin x<x<\sinh x$ より **すべての $\alpha, a$ で $b_s<b_e<b_h$**
- 底角 $\beta$（$\cos\beta=\tan\frac b2\cot a$ / $\tanh\frac b2\coth a$）と内角の和 $\alpha+2\beta$ を表示し、$\pi$ との差がそのまま曲面積（Gauss–Bonnet）になることも確認できる
- 球面は 3D（頂点＝北極、斜辺＝経線）、双曲平面はポアンカレ円板（頂点＝円板の中心）。頂角 $\alpha$ に対する底辺のグラフつき

### 7. 地球の上の最短経路 (`great-circle-routes.html`)

「曲面の上でまっすぐとは何か」を、飛行機の航路という身近な題材で導入するデモ。地球儀とメルカトル図法の地図を並べて表示します（海岸線は描かず、緯線・経線と都市 18 点の略図）。

- **最短経路くらべ**: 大圏航路（球面の測地線）と航程線（等角航路＝メルカトル図で直線になる曲線）の 2 本を同時に描き、長さを比較。東京→ロンドンは 9,559 km に対し 11,294 km（+18.2%）で、最短経路は**北緯 70.9°＝北極圏の中**まで上がる
- **球面三角形**: 実在の 3 都市を最短経路で結び、内角・内角の和・角超過・面積を表示。東京–ロンドン–ニューヨークで内角の和 230.46°、面積 3,574 万 km²（地球全表面の 7.0%）。角超過 (rad) と 面積/$r^2$ が一致することを画面上で検算でき、**系 2（$\alpha+\beta+\gamma=\pi+$ 曲面積$/r^2$）そのもの**になっている
- 航程線は等長緯度 $\psi=\ln\tan(\pi/4+\varphi/2)$ について線形なので解析的に求まる。長さは $R\sqrt{\Delta\varphi^2+q^2\Delta\lambda^2}$、$q=\Delta\varphi/\Delta\psi$
- 日付変更線をまたぐ経路は、経度を連続化したうえで $\pm360°$ ずらした複製を地図矩形でクリップして描画

## 数値解法（共通方針）

- 第一・第二基本形式、Christoffel 記号、$K$・$H$・$\mathrm{rot}$・$\mathrm{div}$ などの微分量はすべて**有限差分**で算出
- 常微分方程式（測地線など）は **4 次 Runge–Kutta 法**で積分
- 各定理は**左辺と右辺を独立に数値計算**し、数値誤差の範囲で一致することを表示

数学的背景は東京理科大学 小池直之先生の講義・研究にもとづいています。

## 関連

平均曲率流シミュレータ（曲線短縮流・曲面の平均曲率流）: https://github.com/nagajin/mean-curvature-flow

## ライセンス

[MIT License](LICENSE) © 2026 長塚 悠仁 (Yuto Nagatsuka)
