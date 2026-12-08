[Insert Hero-Shot of 3 ARES]
# Optimizing ARES Combat Robot Weapon
Over the course of about four months, I worked on optimizing and manufacturing the ARES Egg Beater Weapon as a part of the [MIT Combat Robotics Club](https://web.mit.edu/combatrobotics/www/index.html). This processes involved a lot of research and application of foundational principles ranging from statics to material science. It was also a great documentation exercise as I plan to streamline the manufacturing process for new members of the club learning CNC machining.
# Summary
Before continuing into all of the *boring* details about this project, let's do a quick stimulating overview!

Starting in June of 2026, I optimized the ARES beater reduce the maximum stress seen by ~20% while sacrificing ~4% of the weapon's mass moment of inertia. While reducing the MOI can be seen as a negative change since that means we get to store less energy at max speed, it also means that our spin-ups are faster *(which we have seen to be advantageous for multiple fights)*.
[Insert FEA Tests of Before and After ]

Okay, now with that brief overview, let's go more into detail.
# The Challenge
The reason why I emphasize "optimizing" is because ARES, the 30lb combat robot, already has a heavy-hitting weapon. However, during our March competition in 2026, we had matches that broke two beaters back-to-back.
[Insert GIF of Termigator Fight (NE 0:44)](https://brettzone.nhrl.io/brettZone/v2/f/W-4?tournamentID=nhrl_apr26_30lb&bot=ares)
[Insert GIF of Synthesis30 Fight (SW 1:10)](https://brettzone.nhrl.io/brettZone/v2/f/W-6?tournamentID=nhrl_apr26_30lb&bot=ares)

Post competition, we analyzed the beater and reviewed the footage where both of them broke; the fight against Termigator seemed warranted *(i.e. the upside down collision meant that both bots' weapons nearly transferred all of their energy)*, however, something seemed off about the fight against Synthesis30...
# Investigating Further
[Insert Close-Up of Fracture]
Upon closer inspection of the broken beater on the ride home, the grain structure near the fracture indicates that the part was not through hardened correctly; there are non-uniform tessellations, which mean that some regions are harder/more brittle than others. While hardness is not a primary measurement we care about for impacts, it is a really good proxy for toughness—especially for the type of tool steel that we use. That being said though, we couldn't conclude that the uneven hardness was the only cause for the fractures.

In the match against Termigator, the collision that broke the beater is, no doubt, one of the heaviest hits ARES has ever seen. The energy exhibited by the impact is estimated to be in the magnitude of ~7,000 Joules *(Roughly calculated by doubling the amount of energy that the ARES beater stores on average)*. For context, this is comparable to a bowling ball being shot out of a cannon at 100mph. At those energies, minor manufacturing defects, while still having some impact, can be overshadowed by geometric weaknesses.

Taking a look at a quick and simple FEA analysis which cover all sorts of impact along the edge of the beater, we can see that a lot of the predicted stress is concentrated near the front two fillets, which match with the real-life fractures. This tells me that our very simple model has some real-life accuracy despite being very rudimentary.
# Optimization
Using the FEA model as a baseline test *(I haven't learned about explicit dynamic FEA yet)*, I went through countless iterations attempting to spreading the stress seen in that region out. Going back to statics *(thank you [2.001](https://meche.mit.edu/featured-classes/mechanics-and-materials-i))*, I know that internal stresses propagate throughout the material, but tend to gather in material discontinuities *(i.e. sharp corners where material abruptly stops)*. One way to reduce this concentration is to *smooth* out the discontinuity *(i.e. introducing a fillet or enlarging the fillet)*.

For this part, however, the design choice wasn't as easy as just increasing the original fillet radius as there are other constraints to account for. Speaking to the rest of the ARES sub-team, we all agreed that our priorities were to maintain the same weight, volume envelope, and rake angle. That being said, there were other parameters that were more flexible; namely, the mass moment of inertia. Lowering this meant faster spin-up times at the cost of maximum total energy stored at full spin-up. However, reviewing more match footage shows that there are rare instances where we have the chance to spin up to max and deliver a blow to our opponent. 
# Verifying Hardness
Make sure to sand off the surface of the part to remove the small oxidized layer. This is usually softer since the loss of carbon correlates to a softer alloy.

# Future Steps
In the future, some things I would like to try are
* Hardening to 54 HRC (theoretical local max toughness)
* Optimizing geometry using dynamics FEA as a baseline
* Fully redesign beater *(including pulley interfaces)*