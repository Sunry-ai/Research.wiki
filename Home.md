Welcome to the Research wiki!

## ここでこの研究の目的・手法を説明します。

**データ収集プロセスの手法とアプローチ：私は各複雑な整数解決問題にランダムな乱数random seedを設定し、そのrandom seedに基づいて各ノードをランダムにHeuristic（ヒューリスティック）を使用するかどうかに設定します。Heuristic（ヒューリスティック）を使用したnodeに対して、そのnodeがHeuristic（ヒューリスティック）を使用する場合と使用しない場合のXデータと対応するYラベルを収集します。**

**Xデータ：各nodeに対して、以下のデータをXデータとして収集します。**  

| データ名 Name of data | データの説明 Clarification |
| --- | --- |
| 変数の名前 | --- |
| 上限(Upper Bound)| --- |
| 下限(Lower Bound) | --- |
| グローバル上限(Global Upper Bound) | --- |
| グローバル下限(Global Lower Bound) | --- |
| fixed variables | At each node of the branch and bound tree those with integer value or those with equal lower and upper bound |
| このノードの最適解答（Best Solution) | --- |

### Heuristicの有効性
easy-sampleフォルダ内の[markshare_4_0]と[gen-ip002]の文書を、Heuristicの有効性と、各ノードにおけるHeuristicの使用頻度を変えることに成功したかどうかをテストするためのデータとして使用しました。
#### Heuristicの有効性検証

**検証中に使われたHeuristicーRINS：**

　　緩和誘導近傍探索 (RINS) は、現在の暫定解の近傍を探索して、新しいより良好な暫定解の発見を試みるHeuristicです。 近傍は、現在の暫定解、および分枝カット・ノードの現在の分数解によって決まります。 近傍は別の MIP (subMIP と呼びます) として定式化および探索されます。subMIP の最適化は、探索ツリー内で探索されるノードの数を制限することによって短縮されます。

  [self.model.setIntParam("heuristics/rins/freq",3)]、これはSCIP(Solving Constraint Integer Programs)モデルのRinsヒューリスティックの頻度を3に設定することを意味します。このコードはSCIPモデルのパラメータを設定することによってRins Heuristicの呼び出し頻度を変更するものです。 freqが小さいほど、より頻繁に実行されます。 例えば、freq=1 はHeuristicがノードごとに1回実行されることを意味します。 このコードはSCIPモデルのパラメータを設定することにより、Rins Heuristicの動作を制御します。  

**検証中に使われたコード：**  
  
1.Heuristicの有効性-[test-Heuristics.py]  
2.Heuristicの使用頻度を変える-[test-Heuristics-freq-change.py]  
  

**検証結果** 　
[markshare_4_0]の実験結果：  
![image](https://github.com/Sunry-ai/Research/assets/58518647/1460bae2-e4b9-44cd-b4fd-b6b5410ce30e)  
[gen-ip002]の実験結果：  
![image](https://github.com/Sunry-ai/Research/assets/58518647/b5abb68f-ee04-4815-857e-0ad4828d5d71)  

通常、整数値が小さいほどヒューリスティックの呼び出し頻度は高くなり、整数値が大きいほどヒューリスティックの呼び出し頻度は低くなる。 ヒューリスティックは、整数計画問題を解く際に、探索時間と探索品質のバランスをとるために使用される。