# Profiling MMABC vs MCTS with honest-profiler

Setup
  * Magarena version 1.77
  * Linux 4.0.0-2-amd64
  * 4 x Intel(R) Core(TM) i5-4460  CPU @ 3.20GHz

## Generate log file by sampling at regular intervals

`make flags="-agentpath:<path>/liblagent.so=interval=7,logPath=<path>/log.hpl" games=10 ai1=MMABC ai2=MCTS 1000.t`

## Generate flamegraph from log file with https://github.com/cykl/hprof2flamegraph:

`stackcollapse-hpl --discard-lineno --discard-thread log.hpl > log-folded.txt`

`cat log-folded.txt| sed 's/\(magic.ai.MMAB$MMABWorker.runGame;\)\+/magic.ai.MMAB$MMABWorker.runGame;/g' > log-folded-flatten.txt`

`flamegraph.pl log-folded-flatten.txt > log.svg`

## Result (click to interact)
[![flamegraph](http://melvinzh.sdf.org/magarena-flamegraph.png)](http://melvinzh.sdf.org/magarena-flamegraph.svg)

Observations:
  * MagicGame.update takes up 33% of running time