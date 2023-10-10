Welcome to the SunRuoyao's Research wiki!

### ここでこの研究の目的・手法を説明します。

**データ収集プロセスの手法とアプローチ：私は各複雑な整数解決問題にランダムな乱数random seedを設定し、そのrandom seedに基づいて各ノードをランダムにHeuristic（ヒューリスティック）を使用するかどうかに設定する。Heuristic（ヒューリスティック）を使用したnodeに対して、そのnodeがHeuristic（ヒューリスティック）を使用する場合と使用しない場合のXデータと対応するYラベルを収集する。**

**Xデータ：各nodeに対して、以下のデータをXデータとして収集する。**  

| データ名 Name of data | データの説明 Clarification |
| --- | --- |
| 変数の名前 | --- |
| 上限(Upper Bound)| --- |
| 下限(Lower Bound) | --- |
| グローバル上限(Global Upper Bound) | --- |
| グローバル下限(Global Lower Bound) | --- |
| 深さ | Retrieve the depth of the current node |

**Yデータ：各nodeに対して、以下のデータをy-labelとして収集する。**  
| データ名 Name of data | データの説明 Clarification |
| --- | --- |  
| 変数の名前 | --- |  
| y_label | 1 if a better solution was found with H else 0 |  

### Heuristicの有効性検証  

easy-sampleフォルダ内の[markshare_4_0]と[gen-ip002]の文書を、Heuristicの有効性と、各ノードにおけるHeuristicの使用頻度を変えることに成功したかどうかをテストするためのデータとして使用した。

**検証中に使われたHeuristicーRINS：**

緩和誘導近傍探索 (RINS) は、現在の暫定解の近傍を探索して、新しいより良好な暫定解の発見を試みるHeuristicである。 近傍は、現在の暫定解、および分枝カット・ノードの現在の分数解によって決まる。 近傍は別の MIP (subMIP と呼びます) として定式化および探索される。subMIP の最適化は、探索ツリー内で探索されるノードの数を制限することによって短縮される。

[self.model.setIntParam("heuristics/rins/freq",3)]、これはSCIP(Solving Constraint Integer Programs)モデルのRinsヒューリスティックの頻度を3に設定することを意味します。このコードはSCIPモデルのパラメータを設定することによってRins Heuristicの呼び出し頻度を変更するものです。 freqが小さいほど、より頻繁に実行される。 例えば、freq=1 はHeuristicがノードごとに1回実行されることを意味します。 このコードはSCIPモデルのパラメータを設定することにより、Rins Heuristicの動作を制御する。  

**検証中に使われたコード**  
  
1.Heuristicの有効性-[test-Heuristics.py]  
2.Heuristicの使用頻度を変える-[test-Heuristics-freq-change.py]  
  

**検証結果ーHeuristicの有効性** 　  
  
[markshare_4_0]の実験結果：  
![image](https://github.com/Sunry-ai/Research/assets/58518647/1460bae2-e4b9-44cd-b4fd-b6b5410ce30e)  
[gen-ip002]の実験結果：  
![image](https://github.com/Sunry-ai/Research/assets/58518647/b5abb68f-ee04-4815-857e-0ad4828d5d71)  
  
**結論ーHeuristicの有効性** 　

通常、整数値が小さいほどHeuristicの呼び出し頻度は高くなり、整数値が大きいほどHeuristicの呼び出し頻度は低くなる。 Heuristicは、整数計画問題を解く際に、探索時間と探索品質のバランスをとるために使用される。このことも、私の研究テーマが有意義であることを証明できた。 適切なノードに適切なヒューリスティック・チューニングの頻度を選択することで、総解答時間が短縮される可能性が高い。　　

**検証結果ーHeuristicの使用頻度を変える** 
  
最初の1000ノードでfreq=3を使用し、このfreqが5になった後、コードの出力により、制定ノードでfreqを変更することに成功した。  

