1. 現在の進捗

動的難易度調整（DDA）とプレイヤー状態の推定に関する論文を7本精読し、関連する書籍章を1本部分的に読んだ。

2. Affective Game Loopの図の出典

前回提示した図の直接の出典は Yannakakis & Melhart (2023), “Affective Game Computing: A Survey”, Fig. 1 である。
・Sundström, P. (2005). Exploring the Affective Loop. 情動的なインタラクションの概念を定義し、システム設計とユーザー実験を行った学位論文。
・Höök, K. (2008). Affective Loop Experiences – What Are They? 初期の構想を発展させた研究。Sundström の後年の学位論文によれば、最初の構想は Höök による。
・Yannakakis, G. N. & Paiva, A. (2014). Emotion in Games. The Oxford Handbook of Affective Computing, §1.3. ゲームにおける情動の誘発、検出・モデリング、適応・表現の三段階を説明している。
2023年の図では、Sensing が独立した段階となり、Annotation（参照ラベルの取得）も明示されている。2014年の図の転載ではないため、図を引用するときは2023年の文献を、枠組みの背景を説明するときは2014年以前の文献を参照する。

3. 第7本目の論文：第1本目の後続研究

Guo, Z. & Ren, X. (2025). An exploratory study of the relationship between objective game difficulty and subjective game difficulty. International Journal of Human-Computer Studies. DOI: 10.1016/j.ijhcs.2025.103502

・目的：客観的難易度（OGD）と主観的難易度（SGD）の関係を実験で調べる。
・方法：Unityでパズルゲームを制作し、36名から170件のステージ評価を取得。成功・失敗をOGDの指標とし、ステージ終了後の質問紙でSGDなどを評価した。
・結果：OGDとSGDの相関は r = 0.569。成功・失敗だけでは主観的難易度を十分に説明できない。SGDは6要素（ゲームの複雑さ、クリア難易度、プレイ中の難易度、自己の能力評価、プレッシャー、努力）に分けられる。
・OGDとの相関は自己の能力評価で −0.717、プレッシャーで 0.219。状態によってゲーム結果との関連の強さが異なる。
・考察：同じ成功・失敗でも主観的な難易度やプレッシャーは異なり得る。SGDを一つの数値にまとめると、異なる状態の情報が失われる可能性がある。
・限界：OGDを成功・失敗だけで表しており、質問紙はステージ終了後の評価である。詳細な行動ログの限界や生体信号の有効性までは証明していない。実験ゲームは実装されているが、完全なDDAシステムの検証ではない。

4. これまでの文献調査

1 Rethinking Dynamic Difficulty Adjustment for Video Game Design (2024)：
    OGDとSGDを区別し、ゲームの設計目標に応じたDDAを提案。
2 Affective Game Computing: A Survey (2023)：
    情動ゲームループ、情報取得、状態推定、アノテーションなどを整理。
3 Exploring Dynamic Difficulty Adjustment Methods for Video Games (2024)：
    Unity FPSで5種類のDDA条件を比較。楽しさ・享受に有意差はなかった。
4 Adaptive User Modelling in Car Racing Games Using Behavioural and Physiological Data (2017)：
    ゲームログと視線等を利用したユーザーモデル。追加情報の有用性を検討する参考となる。
5 The Arousal Video Game AnnotatIoN (AGAIN) Dataset (2021)：
    プレイ映像を見ながら覚醒度を回顧的に評価する方法。参照ラベルの取得に関する参考。
6 A Framework for Designing Reinforcement Learning Agents with Dynamic Difficulty Adjustment in Single-player Action Video Games (2024)：
    SARSAによるDDA。勝率やプレイ時間を報酬とする場合の課題を考えた。

5. 現時点で考えていること

・どの主観的状態の推定に、ゲームログ以外の情報（視線・EEGなど）が有効なのかを調べたい。計測の負担やコストも考慮する。
・プレッシャーなどの短時間で変化する状態と、自己の能力評価などでは、適切な時間尺度や評価方法が異なる可能性がある。
・主観的状態の参照ラベルをどう取得するか。質問紙や動画を用いた回顧的評価の利用を検討したい。

未完了：Flow理論の後続実証研究、機器の具体的な調査、SGDSの尺度開発論文の精読。研究課題の新規性と実験方法は今後確認する。