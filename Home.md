# Welcome to the FakeUI <sup><sup>(Speeds version)</sup></sup> wiki!

## Symbols
 - ${{\textsf{\color{red} < DEV >\}}}\$ - Stuff meant for the internal workings, could be used but not intended to

## **Bools**
- ${{\textsf{\color{#DC322F}boolean\}}}\$ ``onFight`` - If the fight is hovered over or in any stage of usage (ex. the in the fight minigame isFight is true)
- ${{\textsf{\color{#DC322F}boolean\}}}\$ ``onAct`` - Same, but the act version
- ${{\textsf{\color{#DC322F}boolean\}}}\$ ``onItem`` - Same, but the item version
- ${{\textsf{\color{#DC322F}boolean\}}}\$ ``onMercy`` - Same, but the mercy version
- ${{\textsf{\color{red} < DEV >\}}}\$ ${{\textsf{\color{darkgray}boolean\ \color{gray}fightBlocked\}}}\$ - Used internally for blocked movement logic
- ${{\textsf{\color{red} < DEV >\}}}\$ ${{\textsf{\color{darkgray}boolean\ \color{gray}actBlocked\}}}\$ - Used internally for blocked movement logic
- ${{\textsf{\color{red} < DEV >\}}}\$ ${{\textsf{\color{darkgray}boolean\ \color{gray}itemBlocked\}}}\$ - Used internally for blocked movement logic
- ${{\textsf{\color{red} < DEV >\}}}\$ ${{\textsf{\color{darkgray}boolean\ \color{gray}mercylocked\}}}\$ - Used internally for blocked movement logic

## **Sprites**
- ${{\textsf{\color{#2FEEDC}sprite\}}}\$ ``sprFgBL`` - Black overlay on top of the old FIGHT button
- ${{\textsf{\color{#2FEEDC}sprite\}}}\$ ``sprAcBL`` - Black overlay on top of the old ACT button
- ${{\textsf{\color{#2FEEDC}sprite\}}}\$ ``sprItBL`` - Black overlay on top of the old ITEM button
- ${{\textsf{\color{#2FEEDC}sprite\}}}\$ ``sprMrBL`` - Black overlay on top of the old MERCY button
- ${{\textsf{\color{#2FEEDC}sprite\}}}\$ ``sprFg`` - Fake FIGHT button
- ${{\textsf{\color{#2FEEDC}sprite\}}}\$ ``sprAc`` - Fake ACT button
- ${{\textsf{\color{#2FEEDC}sprite\}}}\$ ``sprIt`` - Fake ITEM button
- ${{\textsf{\color{#2FEEDC}sprite\}}}\$ ``sprMr`` - Fake MERCY button
- ${{\textsf{\color{#2FEEDC}sprite\}}}\$ ``sprFg1`` - Fake FIGHT button
- ${{\textsf{\color{#2FEEDC}sprite\}}}\$ ``sprSoul`` - Fake SOUL
- ${{\textsf{\color{red} < DEV >\}}}\$ ${{\textsf{\color{#BFBFBF}sprite\}}}\$ ${{\textsf{\color{gray}sprFg1\}}}$ - Fake FIGHTbutton (hovered over version) * **_NOTE_** - theese automatically move,
- ${{\textsf{\color{red} < DEV >\}}}\$ ${{\textsf{\color{#BFBFBF}sprite\}}}\$ ${{\textsf{\color{gray}sprAc1\}}}$ - Fake ACT button (hovered over version)
- ${{\textsf{\color{red} < DEV >\}}}\$ ${{\textsf{\color{#BFBFBF}sprite\}}}\$ ${{\textsf{\color{gray}sprIt1\}}}$ - Fake ITEM button (hovered over version)
- ${{\textsf{\color{red} < DEV >\}}}\$ ${{\textsf{\color{#BFBFBF}sprite\}}}\$ ${{\textsf{\color{gray}sprMr1\}}}$ - Fake MERCY button (hovered over version)
## **Numbers**
- ${{\textsf{\color{#2AA172}number\}}}\$ ``defFight`` - Default position of the FIGHT button
- ${{\textsf{\color{#2AA172}number\}}}\$ ``defAct`` - Default position of the ACT button
- ${{\textsf{\color{#2AA172}number\}}}\$ ``defItem`` - Default position of the ITEM button
- ${{\textsf{\color{#2AA172}number\}}}\$ ``defMercy`` - Default position of the MERCY button
- ${{\textsf{\color{#2AA172}number\}}}\$ ``soulOffsetX`` - Offset of the soul from the buttons, **CAN** be modified
- ${{\textsf{\color{#2AA172}number\}}}\$ ``soulOffsetY`` - Offset of the soul from the buttons, **CAN** be modified
## **Functions**
- ${{\textsf{\color{#6432A8}function\}}}\$ ``updateFakeUI()`` - Main function, call this in your encounters ``Update()`` function
- ${{\textsf{\color{#6432A8}function\}}}\$ ``BlockFight()`` - Blocks the FIGHT button (place the player using the ``State()`` function somewhere else in the occasion that this is blocked)
- ${{\textsf{\color{#6432A8}function\}}}\$ ``BlockAct()`` - Blocks the ACT button (place the player using the ``State()`` function somewhere else in the occasion that this is blocked)
- ${{\textsf{\color{#6432A8}function\}}}\$ ``BlockItem()`` - Blocks the ITEM button (place the player using the ``State()`` function somewhere else in the occasion that this is blocked)
- ${{\textsf{\color{#6432A8}function\}}}\$ ``BlockMercy()`` - Blocks the MERCY button (place the player using the ``State()`` function somewhere else in the occasion that this is blocked)
- ${{\textsf{\color{red} < DEV >\}}}\$ ${{\textsf{\color{#BFBFBF}function\}}}\$ ${{\textsf{\color{gray}setPosRot()\}}}$ - Internal function, sets the position of the yellow button versions, could be used to update the positions after ``updateFakeUI()``
# **KEEP IN MIND THAT THIS IS A WORK IN PROGRESS** #