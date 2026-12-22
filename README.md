# Learning reinforcement learning with Slay the Spire 2

[Read the interactive article](https://zellux.github.io/sts2/) · [Read the single-page edition](https://zellux.github.io/sts2/single.html)

Can an agent learn to build a deck that beats the final boss while surviving long enough to get there? This Chinese-language article follows two approaches to playing the Ironclad. One splits combat and strategic decisions between two models. The other trains one model to play the entire run.

## What to explore

- [Why did the clear rate dip while final boss wins improved?](https://zellux.github.io/sts2/#story-act-rates) See how often the agent reached the fight and how often it won once it got there.
- [Can the model recognize lethal damage?](https://zellux.github.io/sts2/#story-position) Change the relic, model checkpoint, or card order and inspect the first move.
- [How far does training on Ascension 0 carry over?](https://zellux.github.io/sts2/#story-f8-ascension) Compare all 11 difficulty levels with search disabled.

## Results in context

The end-to-end v8.5 model at round 100 cleared 2,393 of 4,096 Ascension 0 runs (58.42%) without search. In a separate evaluation using 1,000 fresh starts per difficulty, the same model cleared 610 runs at Ascension 0, 533 at Ascension 3, and 3 at Ascension 10. It received no training or fine-tuning on higher difficulties.

This repository hosts the article and its interactive figures. Game screenshots are linked from the [official Steam listing](https://store.steampowered.com/app/2868840/Slay_the_Spire_2/). The experiments use the [Spireborn simulator](https://github.com/ullnorse/spireborn).
