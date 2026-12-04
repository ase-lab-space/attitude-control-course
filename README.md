# 姿勢制御の基礎（ASE-Lab. Campus）

宇宙機の姿勢制御勉強会で使うノートブックです。題材は東京大学・JAXAの超小型深宇宙探査機 PROCYON。

| 回 | ノートブック | 内容 |
|---|---|---|
| 第1回 | [01_1軸の運動](notebooks/01_1軸の運動.ipynb)（[Colabで開く](https://colab.research.google.com/github/ase-lab-space/attitude-control-course/blob/main/notebooks/01_1軸の運動.ipynb)） | 1軸の運動方程式とシミュレーション |
| 第1回 | [02_PD制御](notebooks/02_PD制御.ipynb)（[Colabで開く](https://colab.research.google.com/github/ase-lab-space/attitude-control-course/blob/main/notebooks/02_PD制御.ipynb)） | PD制御とゲインの決め方 |
| 第1回 | [03_ホイールの限界](notebooks/03_ホイールの限界.ipynb)（[Colabで開く](https://colab.research.google.com/github/ase-lab-space/attitude-control-course/blob/main/notebooks/03_ホイールの限界.ipynb)） | リアクションホイールのトルクの限界 |

## 動かし方
- Google Colab：上の「Colabで開く」から開き、メニューの「ランタイム → すべてのセルを実行」
- 手元：`pip install numpy matplotlib jupyter` のあと `jupyter notebook`

## 出典
ASE-Lab. Campus「姿勢制御の基礎」で使用。数値は S. Ikari et al., "Attitude Determination and Control System for the PROCYON Micro-Spacecraft," Trans. JSASS, 60(3), 2017 にもとづく。慣性モーメントは外形と質量からの推定値。
