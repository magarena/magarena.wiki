AI Comparison[](#AI_Comparison)
===============================

To get a sense of the strength of the different AIs in the game, we can play the AIs against each other and compute its Zermelo score. The Zermelo score is base on the Zermelo-Bradley-Terry model which states that given two players P and Q with Zermelo score z<sub>P</sub> and z<sub>Q</sub>, the probability that P wins Q is z<sub>P</sub> / (z<sub>P</sub> + z<sub>Q</sub>) or equivalently the odds that P win Q is z<sub>P</sub>/z<sub>Q</sub>.

The experiment is conducted by selecting two AIs at random and playing ten games between them. The decks used in each game are randomly generated two colors decks. A total of 3250 games were played. The Zermelo scores were computed using Whole History Rating via [https://gist.github.com/melvinzhang/8664214](https://gist.github.com/melvinzhang/8664214)

You can run your own AI vs AI matches on the command line as follows:
```
cd <Magarena directory>
java -cp Magarena.jar magic.DeckStrCal \
  --deck1 <path to .dec file> \
  --ai1 [MMAB|MMABC|MCTS|MCTSC] \
  --str1 [1-8] \
  --deck2 <path to .dec file> \
  --ai2 [MMAB|MMABC|MCTS|MCTSC] \
  --str2 [1-8]
```

where
  * MMAB - minimax
  * MCTS - monte carlo tree search
  * MMABC, MCTSC - variant that knows all hidden information such as library and opponent's hand

Zermelo scores of each AI (strongest to weakest) for Magarena 1.49[](#Zermelo_scores_of_each_AI_(strongest_to_weakest)_for_Magarena_1.)
------------------------------------------------------------------------------------------

Hardware: Intel(R) Core(TM) i5-2400 CPU @ 3.10GHz, 8gb of RAM

 * MCTS = Monty Carlo Tree Search
 * MMAB = Minimax
 * VEGAS = Vegas

### Honest[](#Honest)

  **AI** | **Strength** | **Zermelo score**
  ------ | :----------: | -----------------
  MCTS   | 4            | 1.3712096872986725
  MCTS   | 8            | 1.3690274659373665
  MMAB   | 8            | 0.8614142818944972
  VEGAS  | 4            | 0.8394868188439969
  MMAB   | 4            | 0.8017659328603761
  VEGAS  | 1            | 0.7710367821286667
  MMAB   | 1            | 0.7188462122362228
  MCTS   | 1            | 0.6335058892444095
  VEGAS  | 8            | 0.5254560196814662

### Cheating[](#Cheating)

  **AI**  | **Strength**  | **Zermelo score**
  ------- | :-----------: | -----------------
  MCTS    | 4             | 2.078236518408977
  MCTS    | 8             | 2.037313127582372
  MMAB    | 4             | 1.3583676480049034
  MMAB    | 1             | 1.2559185100330348
  MMAB    | 8             | 1.1302888644245295
  MCTS    | 1             | 1.047001763635331
  VEGAS   | 4             | 0.9113434728881332
  VEGAS   | 1             | 0.8695981516092783
  VEGAS   | 8             | 0.758276300010368

Zermelo scores of each AI (strongest to weakest) for Magarena 1.37[](#Zermelo_scores_of_each_AI_(strongest_to_weakest)_for_Magarena_1.)
---------------------------------------------------------------------------------------------------------------------------------------

![](http://chart.googleapis.com/chart?chxl=0:%7CMCTS-H-1%7CMMAB-H-8%7CVEGAS-H-1%7CMMAB-H-1%7CVEGAS-H-8%7CVEGAS-C-8%7CVEGAS-C-1%7CMCTS-C-1%7CMMAB-C-1%7CMMAB-C-8%7CMCTS-H-8%7CMCTS-C-8%7C&chxt=y&chbh=a&chs=440x220&cht=bhs&chco=4D89F9&chds=0,3.2&chd=t:3.119,1.618,1.235,1.124,1.028,0.975,0.934,0.921,0.816,0.645,0.639,0.535&chtt=Zermelo+score&file=file.png)

  **AI**  | **Honest or Cheating**  | **Strength**  | **Zermelo score**
  ------- | :---------------------: | :-----------: |------------------
  MCTS    | C                       | 8             | 3.1187415091828123
  MCTS    | H                       | 8             | 1.617718151382095
  MMAB    | C                       | 8             | 1.2353221501412641
  MMAB    | C                       | 1             | 1.1239798646974182
  MCTS    | C                       | 1             | 1.0283242978816642
  VEGAS   | C                       | 1             | 0.9747127266504463
  VEGAS   | C                       | 8             | 0.9342522917742245
  VEGAS   | H                       | 8             | 0.9212739492673155
  MMAB    | H                       | 1             | 0.8155139915645464
  VEGAS   | H                       | 1             | 0.644685550086583
  MMAB    | H                       | 8             | 0.6392191503421631
  MCTS    | H                       | 1             | 0.5354257294947136


