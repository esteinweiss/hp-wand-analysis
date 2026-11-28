# Does the Wand *Really* Choose the Wizard?

## Introduction

*"The wand chooses the wizard."* — Mr. Ollivander

In Harry Potter, wands are more than tools. They tie characters together. Harry's and Voldemort's wands are "brothers," made with feathers from the same phoenix. Neville struggles with his father's wand until he finally gets one that chooses him. And the Elder Wand, first owned by Antioch Peverell, passes from wizard to wizard through defeat, driving Grindelwald and Voldemort to obsession.

At Hogwarts, the closest thing to data analytics is Arithmancy and Ancient Runes. As a Muggle, I traded dusty tomes for code. Using character data from PotterDB, I set out to see whether the wand really chooses the wizard.

From the first wand at Ollivanders to the final duel, I explored:

- Cores by house
- Woods by house
- Cores by blood status
- Longest and shortest wands
- Wands and survival
- The Elder Wand chain
  
## Data

I pulled character data from the PotterDB API in Python. Of the 466 characters with a known wand, I kept the 253 who are canon.

For each character, I used:

- **Wand:** wood, core, and length
- **House:** Gryffindor, Hufflepuff, Ravenclaw, or Slytherin
- **Blood status:** pure-blood, half-blood, or Muggle-born
- **Birth date**
- **Died / survived**

Some characters had more than one wand, so I gave each wand its own row and dropped any they didn't really own, like stolen, temporary, or former wands.

### Turning Wand Lore into Data

PotterDB stores each wand as one line of text, like `11", Holly, phoenix feather`. To analyze it, I:

- Split the text into separate wood, core, and length columns
- Standardized core names so variations like "phoenix feather" and "phoenix tail feather" match
- Converted length to a number in inches, leaving it blank when it wasn't listed

## Methods

- **Canon filter:** I checked each character's Harry Potter Wiki page and kept anyone from the books, films, *Fantastic Beasts*, *Cursed Child*, or Rowling's Wizarding World writing.
- **Comparisons:** I compared cores by house, blood status, and survival using both counts and shares, since the groups are very different sizes. "Died" means PotterDB lists a death.
- **Elder Wand:** I took the order of masters from the wiki and assigned each one an era based on their birth date.

Full code is in `Wands.ipynb` ([see the step-by-step walkthrough](https://esteinweiss.github.io/hp-wand-analysis/)). Built with `requests`, `pandas`, and `plotnine`.

## Results
### Cores by House

Gryffindor (brave, daring, chivalrous): An even split between unicorn hair and dragon heartstring, plus phoenix feather and the only thestral hair wand, the Elder Wand. This suggests a house whose bravery balances doing the right thing with the power to act boldly, since unicorn hair is the hardest core to turn dark and dragon heartstring is the most powerful.

Hufflepuff (loyal, patient, hardworking): One unicorn hair and one phoenix feather wand, with no dragon heartstring. This suggests a house whose magic comes from steadiness and earned trust rather than raw power, since both cores reward an owner who's consistent and patient.

Ravenclaw (wise, witty, curious): An even split between dragon heartstring and unicorn hair. This suggests a house that loves learning quickly but still values thinking things through, since dragon heartstring learns the fastest and unicorn hair keeps the magic steady.

Slytherin (ambitious, cunning, resourceful): The only house led by dragon heartstring, with a mix of four different cores, including the only basilisk horn wand, a fitting core for the house of the serpent. This suggests a house that sees power as a tool, choosing the strongest core and accepting its temper to get ahead, while staying resourceful enough to use whatever works.

The houses share more than the rivalries suggest: the same few cores show up across every house. With only 2 to 9 canon wands per house, these are patterns worth noting rather than firm conclusions.

<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/60b742e4-f42f-4fe0-abc1-7abfb5cd727e" />

### Woods by House

Willow, ash, and holly were the most common woods, but no wood appeared in more than 5 wands, and most showed up only once or twice. There were 21 different woods compared with just 5 cores, and while cores showed some loose patterns by house, wood showed none at all. That makes sense, since a wand's wood connects to a person's own magic, and no two witches or wizards have the same magic. Your house is something you share, but your wood is yours alone.

<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/acf4552b-af00-4dcf-9450-4a3d1bee193a" />

### Cores by Blood Status

Blood status is one of the biggest dividing lines in Harry Potter, with pure-blood supremacy driving the whole Death Eater ideology. But when I compared wand cores across blood status, the three groups looked surprisingly similar. Unicorn hair made up the largest share in every group, and dragon heartstring, the most powerful core, showed up in all three, including Muggle-borns. The small differences, like pure-bloods having slightly more phoenix feather, come down to a few individual characters rather than a real pattern. The Muggle-born group only has 2 wands, so it can't show much on its own, but it does show that Muggle-borns aren't shut out of powerful cores. Blood status divides the wizarding world, but not its wands.

<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/1b181d0a-d1b9-40cf-8263-549d5d5dfb8d" />

### Longest and Shortest Wands

Longest: Hagrid (16"), Dumbledore (15", the Elder Wand), and Ron (14").

Shortest: Peter Pettigrew (9¼"), Quirinus Quirrell (9"), and Gilderoy Lockhart (9").

Ollivander says unusually short wands choose people whose character is lacking something, and the three shortest fit perfectly: a traitor, a servant of Voldemort, and a fraud. On the other end, he links longer wands to bigger personalities and more dramatic styles of magic. Hagrid's wand matches his size, Dumbledore's is the most powerful wand in existence, and Ron's 14-inch wand is a fitting match for a tall, big-hearted character who grows into his bravery over the series.

<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/288ef831-4409-41e8-9036-fb1681c04306" />

### Does Your Wand Predict Your Fate?

Survived: Mostly dragon heartstring (about 45%), followed by unicorn hair and phoenix feather.

Died: A more even mix of unicorn hair, phoenix feather, and dragon heartstring, plus the Elder Wand's thestral hair.

Survivors leaned toward dragon heartstring, the most powerful core, and Hermione's vine and dragon heartstring wand is the perfect example of a fierce wand that made it through every battle. Unicorn hair, the most loyal core, showed up just as often among those who died as among those who survived. If wands match their owners, that makes sense: Death Eaters were just as loyal to Voldemort as the Order was to Dumbledore, so being loyal said nothing about which side you were on or whether you'd survive. Sirius, Fred, Snape, and Tonks never had their wands described, so some of the biggest losses are missing, but it's fitting that the most powerful core shows up most among those who lived.

<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/ed95c65d-8856-45c2-966d-c38cda0fad8f" />

### The Elder Wand Chain

The Elder Wand changed hands 13 times, from Antioch Peverell to Harry Potter, across every era from Ancient to Modern. Most of its masters won it by defeating, or even killing, the owner before them, since the wand's loyalty goes to whoever beats its current master. The chain ends with Harry, the only master who chose to give up its power.

<img width="2400" height="800" alt="image" src="https://github.com/user-attachments/assets/dfb777f2-ae78-4d9d-9252-6f7ccf95d79b" />

## Prior Incantato: What the Wands Revealed

The wizarding world is obsessed with sorting people. Houses, blood status, and sides of a war all put a label on you before you've done anything. Wands are the one thing that refuses to play along. Across every section, the patterns that should have shown up if those labels mattered mostly didn't: the same few cores appeared in every house, wood was almost completely unique to each person, blood status had little to do with what was inside a wand, and core didn't decide who survived the war. The only patterns that held up came from character, not category. Short wands went to the traitor, the coward, and the fraud, and the most powerful wand ever made answered to whoever earned it, not whoever was born to it.

That's the same argument the books make. Dumbledore tells Harry that our choices show who we are far more than our abilities, and the Sorting Hat spends years warning that the house divisions will tear Hogwarts apart. The data backs them up. The groups the characters fought over didn't decide much about their wands. The person holding it did.

### Limitations

Only canon characters with described wands are included, so most groups have fewer than 10 wands, and one character can shift a whole chart. Major characters like Sirius, Fred, and Snape never had their wands described, so they're missing entirely. Canon status also depends on how the Harry Potter Wiki tags each character, so any gaps there carry over. Finally, every wand was chosen by Rowling to fit its character, so these patterns reflect how she wrote wands, not how wands work.
