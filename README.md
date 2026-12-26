# Cloudbound
Experimentation with the free tools available to me, now that engineers are rarely writing code by hand anymore.

I sent a single-shot prompt* to ChatGPT, asking for an HTML+JavaScript+CSS game, and gave an outline of the premise, aesthetic, and gameplay. This is what it came up with!

Try it here: https://radhikar-01.github.io/Cloudbound/index.html

*I did have ChatGPT debug its first iteration, and the initial creation was developed for ChatGPT's own environment, so the version you see here was a second iteration created to be playable from my laptop. Now it's on GitHub! 

## Learnings:
With just a basic premise, the agent came up with its own name for the game. 
I did not suggest the riddles nor the answers, it came up with those as well (from what I can tell, they are just standard riddles that can be easily found online). 
The agent also self-generated the color palette, though I did indicate that I wanted the sky to darken into nightfall.
The agent chose the "creatures" on its own, though I had given examples like bird, angel, and pegasus.
The "ending" sequence with the phoenix came from my own imagination, and was part of my prompt.
I asked the agent for a game where part of the charm was identifying where the creatures may be hidden amongst the clouds. Somewhere along the way, something was lost, and the creatures are always hidden behind the same cloud. This was a miss!
I also asked the agent to make a star cursor that could be dragged around. The assumption was that the start would interact with the clouds to have them disappear, but instead the code is written such that the star serves no purpose, and the clouds are interacted with via cursor. This was another miss!

Of course, these misses may have been caught had I used a better prompt, or gone through literally any iteration. I chose not to because I was curious what could happen out-of-the-box. Overall, I was impressed with the results!
