I learned programming while at CCRI for their general studies major and then URI for my BS in Computer Science. The most common language used in these classes was Java. URI didn't believe in teaching specific languages though, they believed in teaching the tenants of iterative, functional, logical, and object orientated languages. Therefore URI would often use multiple languages for a single class so I also worked with C, C++, C#, Lisp, Scheme, Racket, ProLog, PHP, and Ruby. Most importantly URI believed that CS graduates would need to know how to teach themselves in the workforce, which is exactly what I had to do working at EMC. On the job I learned SQL, Bash, Perl, Python, and Javascript.

## Dungeon Master Companion

One project I worked on at URI was an application to help run a game called Dungeons and Dragons. D&D has a reputation for involving a lot of math, dice, and graph paper. Over the years, in order to manage this, I've used everything from Excel to Photoshop. I've also developed companion programs in a number of languages (including TI Basic for my graphing calculator).

Most often the first and most effective step is Dice management. Looking through my old school code I seem to have two variants:
1. [Dice](https://github.com/lawodis/School/blob/master/Dice.java), which is thoroughly commented and likely what I submitted
2. [Die](https://github.com/lawodis/School/blob/master/Die.java), which implements a [Roller](https://github.com/lawodis/School/blob/master/Roller.java) interface and is likely part of some refactor after the fact

This provides the basic building block for something like the [Combat Controller](https://github.com/lawodis/School/blob/master/CombatController.java) I wrote in order to manage characters encounters with enemies. Any time a player attempts an action in D&D with a percent chance of failure then a dice is necessary, often several dice rolled multiple times. This is of course perfectly modeled to be automated.

