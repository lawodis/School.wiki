# [Jack A. Wood](https://www.linkedin.com/in/jack-wood-a6301514a/)

I learned programming while at CCRI for their general studies major and then URI for my BS in Computer Science. The most common language used in these classes was Java. URI didn't believe in teaching specific languages though, they believed in teaching the tenants of iterative, functional, logical, and object orientated languages. Therefore URI would often use multiple languages for a single class so I also worked with C, C++, C#, Lisp, Scheme, Racket, ProLog, PHP, and Ruby. Most importantly URI believed that CS graduates would need to know how to teach themselves in the workforce, which is exactly what I had to do working at EMC. On the job I learned SQL, Bash, Perl, Python, and Javascript.

## Dungeon Master Companion

One project I worked on at URI was an application to help run a game called Dungeons and Dragons. D&D has a reputation for involving a lot of math, dice, and graph paper. Over the years, in order to manage this, I've used everything from Excel to Photoshop. I've also developed companion programs in a number of languages (including TI Basic for my graphing calculator).

Most often the first and most effective step is Dice management. Looking through my old school code I seem to have two variants:
1. [Dice](https://github.com/lawodis/School/blob/master/Dice.java), which is thoroughly commented and likely what I submitted
2. [Die](https://github.com/lawodis/School/blob/master/Die.java), which implements a [Roller](https://github.com/lawodis/School/blob/master/Roller.java) interface and is likely part of some refactor after the fact

This provides the basic building block for something like the [Combat Controller](https://github.com/lawodis/School/blob/master/CombatController.java) I wrote in order to manage players encounters with enemies. Any time a player attempts an action in D&D with a percent chance of failure then a dice is necessary, often several dice rolled multiple times. This is of course perfectly modeled to be automated.

## Poker

Another game I modeled which likely needs far less explanation is Poker.

Like D&D, Poker also has an obvious building block: the [Card](https://github.com/lawodis/School/blob/master/Card.java) (and in this case its [Handler](https://github.com/lawodis/School/blob/master/CardHandler.java) ). These cards of course are arranged in a [Deck](https://github.com/lawodis/School/blob/master/Deck.java) which is shuffled by the [Dealer](https://github.com/lawodis/School/blob/master/Dealer.java) who deals them into each players [Hand](https://github.com/lawodis/School/blob/master/Hand.java).

I even modeled the shuffle method after the way I personally shuffle:

`for(int j = 0, n = FOUR_VALUE; j < n; j++) {`
  `for(int i = 0, m = TWO_VALUE; i < m; i++) {`
    `clumpShuffle();`
  `}`
  `bridgeShuffle();`
`}`

I alternate; some times I mix the cards in clumps:

`public void clumpShuffle() {		`
  `cut();`
  `Cut other = cutOfDeck.getNext();`
  `int here = 0;`
  `for(`
    `Card clump = cutOfDeck.drawFromBottom();`
    `clump != null;`
    `other.setToBottom(clump), clump = cutOfDeck.drawFromBottom()`
  `){}`
  `top = cutOfDeck.top;`
  `cutOfDeck = null;`
`}`

And sometimes I bridge the cards:

`public void bridgeShuffle() {`
  `cut();`
  `for(`
    `Cut current = cutOfDeck;`
    `cutOfDeck.top != null || (cutOfDeck.getNext()).top != null;`
    `current = current.getNext()`
  `) {			`
    `Card bottom;`
    `for(`
      `int i = 0, n = SUITS_IN_A_DECK * SUITS_IN_A_DECK;`
      `i < n && current.top != null;`
      `i++`
    `) {`
      `bottom = current.removeBottom();`
      `add(bottom);`
    `}			`
  `}		`
  `cutOfDeck = null;`
`}`

## Ackermann, Graham, Knuth, and xkcd

Switching gears from Object Oriented iteration to functional recursion. I took a 300 level class that explored what made functional and logical languages stand apart from iterative languages. This deep dive came in handy when I had to learn Javascript on the job at EMC. Functional languages in particular had a lot of applications to my calculus and physics classes, but my favorite application of functional recursion was inspired by a [throw away math joke](xkcd.com/207) on the popular web-comic xkcd. I've modeled all the formulas behind the joke [here](https://github.com/lawodis/School/blob/master/xkcd.rkt), but no computer has enough memory to run 2 of the functions (even when I had access to EMC's server farms much later), which of course plays into the joke.