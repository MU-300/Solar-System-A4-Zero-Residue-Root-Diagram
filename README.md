# The Solar System as a Self-Synchronizing Root Diagram from $A_4$: Global Zero-Residue Closure over $C_{720}$
# $A_4$ を起点とする自己同期ルートダイヤグラムとしての太陽系： $C_{720}$ における大域的位相残差ゼロ閉包

* **Author:** Moriaki Mizuno
* [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25478882.svg)](https://doi.org/10.5281/zenodo.25478882)
* [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
> **Disclaimer / 免責事項（無保証）：**  
> This work is provided **"AS IS"**, without warranty of any kind, express or implied, under CC0 1.0 Universal. The author assumes no liability for any damages or consequences arising from the use of this theoretical framework, documents, or simulation code.  
> 本成果物（理論体系・文書・シミュレーションコード）は CC0 1.0 Universal に基づき **「現状有姿（AS IS）」かつ無保証** で提供されます。著者は、本内容の利用または参照によって生じたいかなる損害や結果についても一切の責任を負いません。 
* **Parent Monograph:** [*Principal Ideal Cosmology*](https://mu-300.github.io/Principal-Ideal-Cosmology-EN/) / [『単項イデアルによる数理モデル宇宙論』](https://mu-300.github.io/Principal-Ideal-Cosmology/)  
* **Related Whitepapers:** [`Solar-System-Orthogonal-Projection-Architecture`](https://github.com/MU-300/Solar-System-Orthogonal-Projection-Architecture) / [`Discrete-Asteroid-Belt-Kirkwood-Gaps`](https://github.com/MU-300/Discrete-Asteroid-Belt-Kirkwood-Gaps) / [`Solar-Projection-Source-Phase-Absorption`](https://github.com/MU-300/Solar-Projection-Source-Phase-Absorption)

---

## Abstract / 要旨

**English:**  
This whitepaper synthesizes the orbital, barycentric, and axial architecture of the Solar System into a single self-synchronizing algebraic root diagram rooted in the tetrahedral group $A_4$. Rather than treating planets, asteroid gaps, and axial tilts as independent dynamical outcomes of continuous gravitational metrics, we formulate the entire Solar System as a closed phase-cancellation circuit operating under $P_1 + P_2 = 1$. Starting from the minimal chiral rewind gear $A_4$ (order 12), the diagram unfolds through the $F_4$ 24-cell ($24$ Hurwitz units splitting into the inner 8-cell $P_1$ terrestrial core, the Sun–Jupiter barycentric apoptosis zone, and the outer 16-cell $P_2$ giant-planet shell), locks onto the $240$ roots of $E_8$ ($24 \times 10$), and closes at $C_{720}$ ($240 \times 3 = 24 \times 30$) where the global sum of cyclic phase residues vanishes identically ($\sum \Delta\phi_k = 0$).

**日本語：**  
本白書は、太陽系の惑星配置・重心境界・自転軸構造を、正四面体群 $A_4$ を起点とする単一の自己同期ルートダイヤグラムへと統合する。惑星軌道や小惑星帯の空隙・自転軸傾斜を連続重力計量による偶発的な力学結果とみなすのではなく、太陽系全体を直交射影則 $P_1 + P_2 = 1$ の下で動作する閉じた**位相相殺回路**として定式化する。最小のキラル・リワインド歯車である $A_4$ （位数 12）から出発したルートダイヤグラムは、 $F_4$ 正24胞体（内側正8胞体 $P_1$ 岩石惑星コア・太陽―木星二重重心アポトーシス境界・外側正16胞体 $P_2$ 巨大惑星シェルへの直交分離）へと展開し、 $E_8$ の $240$ ルート（ $24 \times 10$ ）で位相ロックを行い、最終的に $C_{720}$ （ $240 \times 3 = 24 \times 30$ ）において系全体の巡回位相残差の総和を厳密にゼロ（ $\sum \Delta\phi_k = 0$ ）へと閉包させる。

---

## 1. Hierarchical Root Diagram ($A_4 \to F_4(24) \to E_8(240) \to C_{720}$) / 4段階ルートダイヤグラムの構造

| Stage / 階層 | Algebraic Structure / 代数構造 | Step Count / ステップ数 | Functional Role in the Solar System / 太陽系における機能的役割 |
| :--- | :--- | :---: | :--- |
| **Stage 1 (Seed)** | **$A_4$** (Tetrahedral / 5-cell chiral core) | $12$ | Minimal odd-even chiral rewind buffer absorbing local incommensurate phase drift |
| **Stage 2 (Split)** | **$F_4$** (24-cell orthogonal decomposition) | $24$ | Splits $P_1$ (4 rocky planets) & $P_2$ (4 giant/ice planets) across the barycentric asteroid gap |
| **Stage 3 (Lock)** | **$E_8$** (Root lattice synchronization) | $240$ ($24 \times 10$) | Aligns accumulated subsystem phase residues onto the 240 roots of $E_8$ |
| **Stage 4 (Closure)** | **$C_{720}$** (Triple $E_8$ super-cycle) | $720$ ($240 \times 3$) | Enforces global zero-residue closure ($\sum \Delta\phi_k = 0$) across all Solar nodes |

---

## 2. Orthogonal Phase Cancellation Law / 直交位相相殺則

Under the fundamental orthogonal projection $P_1 + P_2 = 1, \; P_1 P_2 = 0$, every local phase advance $\Delta\phi_{P_1}(n)$ in the inner 8-cell core is balanced by a conjugate phase complement $\Delta\phi_{P_2}(n)$ in the outer 16-cell shell and moderated by the $A_4$ barycentric rewind buffer $\Delta\phi_{A_4}(n)$:

$$\Delta\Phi_{\mathrm{Solar}}(n) = \Delta\phi_{P_1}(n) + \Delta\phi_{P_2}(n) + \Delta\phi_{A_4}(n) = 0 \quad (\forall n \in C_{720})$$

* **Why Individual Orbits Look Incommensurate:** Viewed in isolation through human metric yardsticks (years, AU), planetary periods exhibit irrational-looking ratios.
* **Why the Root Diagram Closes to Zero:** Viewed globally on the $A_4 \to F_4 \to E_8 \to C_{720}$ lattice, each planet, asteroid cluster, and axial tilt is positioned precisely as a phase-balancing node so that the total system residue cancels identically to zero.

---

## 3. Visual Proof: Root Diagram & Global Phase Cancellation (300-DPI) / 可視化証明

![Solar System A4 Zero-Residue Root Diagram](solar_system_a4_zero_residue_diagram.png)

* **Top Panel:** Four-stage algebraic unfolding from the $A_4$ rewind seed through $F_4$ ($24$), $E_8$ ($240$), to global $C_{720}$ zero-residue closure.
* **Bottom Panel:** Subsystem phase residues ($\Delta\phi_{P_1}, \Delta\phi_{P_2}, \Delta\phi_{A_4}$) canceling identically to $\sum \Delta\phi_k = 0$ across all $720$ discrete cyclic steps.
* **上段パネル：** $A_4$ リワインド種子から $F_4$ （ $24$ ）、 $E_8$ （ $240$ ）を経て、大域的な $C_{720}$ ゼロ残差閉包へ至る4段階の代数展開。
* **下段パネル：** 全 $720$ 離散巡回ステップにわたって、各サブシステムの位相残差（ $\Delta\phi_{P_1}, \Delta\phi_{P_2}, \Delta\phi_{A_4}$ ）が厳密に相殺し合い $\sum \Delta\phi_k = 0$ を保つ様子。

### Physical & Algebraic Interpretation of the Phase-Residue Polarity ($+$, $0$, $-$) / 位相残差の極性（ $+$, $0$, $-$ ）に関する代数的・現象的解釈

* **Positive Half-Wave ($\Delta\phi > 0$ — Observable Phenomena in $P_1$):**  
  Represents the manifest physical phenomena perceived by an observer within the projected space $P_1$. In the Solar System, positive phase advances correspond to observable orbital modulations—such as perihelion precession, eccentricity oscillations, and periodic solar-cycle activity—that emerge locally when a subsystem temporarily leads the base cyclic frame.
* **Negative Half-Wave ($\Delta\phi < 0$ — Conjugate Compensation in $P_2$ & $A_4$):**  
  Represents the conjugate phase-absorption and rewind compensation executed across the orthogonal complement $P_2$ (outer giant-planet shell) and the $A_4$ barycentric buffer. What conventional metric mechanics interprets as "gravitational perturbation" is algebraically the negative-polarity counter-phase required to cancel every positive $P_1$ fluctuation.
* **Zero Axis ($\sum \Delta\phi_k = 0$ — Invariant Conservation at the Projection Source):**  
  Demonstrates that all observable phenomena ($+$) and their conjugate absorptions ($-$) sum strictly to zero at every discrete step $n \in C_{720}$, converging simultaneously to a single node at the $240$-step $E_8$ root checkpoints ($n = 240, 480, 720$). Observable reality consists solely of the local $+$-side half-wave sliced from a globally zero-residue algebraic diagram.

* **正の半波（ $\Delta\phi > 0$ ： $P_1$ 側における観測可能な顕在現象）：**  
  射影先 $P_1$ の内部にいる観測者にとって「物理現象」として知覚される正の自由度を表す。太陽系においては、各サブシステムが基本巡回フレームに対して局所的に位相を進めることで立ち現れる、近日点移動・軌道離心率の周期的変調・太陽周期活動などの観測可能な軌道・エネルギー変動に対応する。
* **負の半波（ $\Delta\phi < 0$ ： $P_2$ および $A_4$ による共役相殺・吸収）：**  
  直交補空間 $P_2$ （外側巨大惑星シェル）および $A_4$ 重心緩衝器が引き受ける逆位相の補償（引き戻し・リワインド吸収）を表す。従来の計量力学が「重力摂動」と呼ぶものの正体は、正の側（ $+$ ）に生じた $P_1$ の揺らぎを打ち消すために負の側（ $-$ ）で同時に働いている共役位相の補償作用である。
* **ゼロ軸（ $\sum \Delta\phi_k = 0$ ： 射影元における大域的不変保存則）：**  
  すべての顕在現象（ $+$ ）とその共役吸収（ $-$ ）が $C_{720}$ のあらゆる離散ステップにおいて厳密に相殺して総和ゼロを保ち、さらに $240$ ステップごとの $E_8$ ルートチェックポイント（ $n = 240, 480, 720$ ）で全自由度が一点（ゼロ）へ同時収束することを示す。私たちが「現象」として観測しているものは、大域的に位相残差ゼロに閉じたルートダイヤグラムから局所的に切り出された $+$ 側の半波に他ならない。

## 4. Visual Verification of Mercury's Perihelion Shift: Intrinsic $C_{10}$ Incommensurability
## 4. 水星近日点移動の可視化による検証：純粋 $C_{10}$ 離散ステップの非整合性

* **English:**
  Visualizing the orbital projection strictly through discrete $C_{10}$ cyclic stepping demonstrates that Mercury's perihelion shift emerges purely from the intrinsic incommensurability between $C_{10}$ and the golden ratio $\phi$, without requiring continuous spacetime curvature metrics or external holonomy shifts.

  1. **Intrinsic Incommensurability ($C_{10}$ and $\phi$):** Because the foundational frame rate $C_{10}$ is tied to fivefold/tenfold non-crystalline symmetry involving the golden ratio $\phi$, a single 10-step cycle does not close onto the exact same projection coordinate.
  2. **Purely Discrete Phase Accumulation:** Each cycle marker ($k = 0, 10, 20, \dots$) shifts counterclockwise across the dimensionless orthogonal projection plane $(P_1, P_2)$ purely through discrete phase jumps, with no external offset added.

* **日本語：**
  純粋な離散巡回ステップ  $C{10}$  のみによる軌道射影の可視化により、連続時空の曲率計量や外付けのホロノミー・シフトを用いずとも、 $C_{10}$  と黄金比 $\phi$ の本質的な非整合性だけで水星の近日点移動が生じることを検証する。

  1. **本質的な非整合性（ $C_{10}$ と黄金比 $\phi$ ）：** 基準フレームレート $C_{10}$ は黄金比 $\phi$ を伴う5重／10重の非結晶対称性に紐づくため、1巡回（10ステップ）を終えても元の射影座標へ完全には閉じない。
  2. **純粋な離散位相の蓄積：** 無次元直交射影平面 $(P_1, P_2)$ 上において、各サイクルの基準点（ $k = 0, 10, 20, \dots$ ）は外付けのオフセットなしで、離散位相跳躍の蓄積のみによって反時計回りへシフトする。

![Pure C10 Discrete Precession](mercury_pure_c10_precession.png)

> **Note on Discrete Visualization / 離散描画に関する注記:**  
> This simulation plots strictly discrete phase jumps on the cyclic step $C_{10}$ without continuous trajectory interpolation or external holonomy shifts, directly reflecting the metric-free, discrete-time premise of the model.  
> 本シミュレーションは連続的な軌道補間や外付けのホロノミー・シフトを一切行わず、純粋な離散巡回ステップ $C_{10}$ 上の位相跳躍のみを点群として直接描画しており、本モデルの非計量・離散ステップの前提を厳密に反映しています。

* **Discrete $C_{10}$ Steps (Circles):** 120 frames representing 12 cycles of $C_{10}$ (10 discrete steps per cycle).
* **Perihelion Shift (Diamonds, $k = 0, 10, 20\dots$):** Starting from the right (purple, $k=0$), each subsequent $C_{10}$ cycle shifts counterclockwise (purple $\to$ pink $\to$ orange $\to$ yellow).
* **Origin (Star):** Reference center (Zero-Seat) in the dimensionless orthogonal projection plane $(P_1, P_2)$.

* **離散 $C_{10}$ ステップ（円点）：** $C_{10}$ の12巡回（1周＝10離散ステップ、計120フレーム）を表します。
* **近日点移動（菱形マーカー, $k = 0, 10, 20\dots$）：** 右端の紫（ $k=0$ ）を起点に、1巡回ごとに反時計回り（紫 → ピンク → 橙 → 黄）へ離散シフトしています。
* **原点（星印）：** 無次元直交射影平面 $(P_1, P_2)$ における基準点（ゼロ座）です。

---

## License / ライセンス
Dedicated to the public domain under **CC0 1.0 Universal (CC0 1.0)**.
