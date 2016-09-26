# Profiling MMABC vs MCTS with honest-profiler

Magarena version 1.77

Command:

`make flags="-agentpath:<path>/liblagent.so=interval=7,logPath=<path>/log.hpl" games=10 ai1=MMABC ai2=MCTS 1000.t`

Process generated hpl file with https://github.com/cykl/hprof2flamegraph:

`stackcollapse-hpl --discard-lineno --discard-thread log.hpl > log-folded.txt`
`cat log-folded.txt| sed 's/\(magic.ai.MMAB$MMABWorker.runGame;\)\+/magic.ai.MMAB$MMABWorker.runGame;/g' > log-folded-flatten.txt`
`flamegraph.pl log-folded-flatten.txt > log.svg`

Resulting [flamegraph](http://melvinzh.sdf.org/magarena-flamegraph.svg)

Observations:
  * MagicGame.update takes up 33% of running time