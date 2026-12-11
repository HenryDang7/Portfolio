[Insert Hero-Shot of 3 ARES]
# Optimizing ARES Combat Robot Weapon
Over the course of about four months, I worked on optimizing and manufacturing the ARES Egg Beater Weapon as a part of the [MIT Combat Robotics Club](https://web.mit.edu/combatrobotics/www/index.html). This processes involved a lot of research and application of foundational principles ranging from statics to material science of S7 tool steel. It was also a great documentation exercise as I plan to streamline the manufacturing process for new members of the club learning CNC machining.
# Summary
Before continuing into all of the *boring* details about this project, let's do a quick stimulating overview! If you want to know more about my thought process(es) behind my work, you can view the detailed sections [below](#the-challenge)!

Starting in May of 2026, I optimized the design of the ARES beater to reduce the maximum stress seen by ~20% while only trading off ~4% of the weapon's mass moment of inertia (MOI). While reducing the MOI can be seen as a negative change since that means we get to store less energy at max speed, it also meant that our spin-ups are faster *(which we concluded to be more advantageous for fights)*.
[Insert FEA Tests of Before and After]

Using this simple FEA simulation as validation *(the load values are calculated using an estimate of the max force over the dynamic period of impact)*, the next step was to streamline the manufacturing process. While we did try to outsource the part *(which has been the norm for the previous year)*, the cheapest price to do so at the time was around $1,000 *(accounting for tariffs, hardness validation, and different manufacturing operations)*.

Even though it would have been easy to just outsource the part and have it ready within a month, I believed that there was merit to manufacturing it ourselves; namely, it teaches a lot of cool fabrication principles and allowed me to showcase the **awesomeness** of combat robotics to new members *(It also was a tenth of the price :D)*!

With that in mind, I started the arduous process of a 12-hour, four operation CNC program, trying to reduce datum error wherever I can—which taught me a lot of machining principles.
[Insert GIFs and Images of CNC Machining]

Once the initial shape was done, the next thing to do was to heat treat the part! The tool steel stock we bought came annealed *(soft at around 200 HB)*, and needed to be hardened to reach maximum impact-strength. Now, I'm kind of a noob when it comes to anything materials related, so this process took a lot of research and validation from people who did know a lot about materials *(yay networking!)*.

That being said, we eventually settled on a process that involves austenitizing the beater, quenching it, and then running it through two tempering cycles to make sure all of the converted martensite is stable—targeting ~48 HRC or lower so that the part plastically yields instead of cracking if it fails.
[Insert GIFs and Images of Hardening]

After the hardening process, I took the beater to the [MIT Breakerspace](https://dmse.mit.edu/education/dmse-breakerspace) to verify the that the internal hardness was within spec *(after, of course, learning how to use the instruments there)*. Speaking of which, the breakerspace is such an amazing materials exploration lab for general and curious students; would highly recommend!
[Insert Images of Hardness Testing]

Finally, I took the part back to the CNC mill to do some post-hardening machining. This is *(arguably)* the easiest way to ensure that the locating/precise geometric features do not warp during the hardening process *(at least more than 0.001", which is expected for S7)*.
[Insert Images of Post-Hardening Machining]

Oh, did I mention that I had to make **two** of them? Yeah, it wasn't a fun semester *(jk, I learned a LOT)*; on the bright side, the second one was **twice** as fast to produce and, in my opinion, was higher quality. I guess the second time is always better :)
[Insert Image of Two Beaters]

Okay, now with that brief overview, let's go more into detail; if you want to see results and fruits of my labor, feel free to scroll down to the end!
# The Challenge
The reason why I emphasize "optimizing" is because ARES, the 30lb combat robot, already has a heavy-hitting weapon. However, during our March competition in 2026, we had matches that broke two beaters back-to-back.
[Insert GIF of Termigator Fight (NE 0:44)](https://brettzone.nhrl.io/brettZone/v2/f/W-4?tournamentID=nhrl_apr26_30lb&bot=ares)
[Insert GIF of Synthesis30 Fight (SW 1:10)](https://brettzone.nhrl.io/brettZone/v2/f/W-6?tournamentID=nhrl_apr26_30lb&bot=ares)

Post competition, we analyzed the beater and reviewed the footage where both of them broke; the fight against Termigator seemed warranted *(i.e. the upside down collision meant that both bots' weapons nearly transferred all of their energy)*, however, something seemed off about the fight against Synthesis30...
# Investigating Further
Upon closer inspection of the broken beater on the ride home, the grain structure near the fracture indicates that the part was not through hardened correctly; there are non-uniform tessellations, which mean that some regions are harder/more brittle than others. While hardness is not a primary measurement we care about for impacts, it is a really good proxy for toughness—especially for the type of tool steel that we use. That being said though, we couldn't conclude that the uneven hardness was the only cause for the fractures.
[Insert Close-Up of Fracture]

In the match against Termigator, the collision that broke the beater is, no doubt, one of the heaviest hits ARES has ever seen. The energy exhibited by the impact is estimated to be in the magnitude of ~7,000 Joules *(Roughly calculated by doubling the amount of energy that the ARES beater stores on average)*. For context, this is slightly more energy than a bowling ball being dropped from a 30-story building. At those energies, minor manufacturing defects, while still having some effect, can be overshadowed by geometric weaknesses.

Taking a look at a quick and simple FEA analysis *(Using 400kN as a static load to see the distribution)*, which cover all sorts of impact along the edge of the beater, we can see that a lot of the predicted stress is concentrated near the front two fillets, which roughly match with the real-life fractures. This tells me that our very simple model has some real-life accuracy despite being very rudimentary.
# Optimization
## Requirements and Constraints
Using the FEA model as a baseline test *(Looking back, I think that a dynamic FEA simulation would be a more accurate model since I wouldn't have to estimate a static load)*, I went through countless iterations attempting to distribute the stress seen in that region throughout the rest of the part. Going back to statics *(thank you [2.001](https://meche.mit.edu/featured-classes/mechanics-and-materials-i))*, I know that internal stresses propagate throughout the material, but tend to gather in material discontinuities *(i.e. sharp corners where material abruptly stops)*. One way to reduce this concentration is to *smooth* out the discontinuity *(i.e. introducing a fillet or enlarging the fillet)*.

For this part, however, the design choice wasn't as easy as just increasing the original fillet radius as there are other constraints to account for. Speaking to the rest of the ARES sub-team, we all agreed that our priorities were to maintain the same weight, effective volume envelope when spun, and rake angle. That being said, there were other parameters that were more flexible; namely, the mass moment of inertia *(MOI)* was an interesting one. Lowering this meant faster spin-up times *($\tau = I\alpha$)* at the cost of lowering maximum total energy stored at full spin-up.

However, reviewing more match footage shows that there are rare instances where we have the chance to spin up to max and deliver a hit to our opponent. More often than not, ARES delivers back-to-back hits, meaning that a faster spin-up is advantageous. Either way, we would like to prioritize those three properties while deviations in others were acceptable.

On a similar note, our choice of material will stay the same as before: AISI S7 tool steel. The S7 alloy family of steels is renowned for its toughness and impact-resistance; you can usually find this steel in a lot of industrial impact tooling such as dies and stamps. I find it really fascinating that the only thing that distinguishes this alloy of steels is its element composition. When researching this family, I concluded that there are four main elements that contribute to its impact-resistance:
* **0.45% - 0.55% Carbon** -> Allows the steel to be hardened
* **0.20% - 1.00% Silicon** -> Contributes to elastic strength and absorption
* **1.30% - 1.80% Molybdenum** -> Refines grain size throughout the steel *(hardness uniformity)*
* **3.00% - 3.50% Chromium** -> Adds wear resistance *(pairs well with Silicon)*

There are many other elements present to help with the hardening process of the alloy; the elements listed above were the ones that stuck out to me.
## Design Approach
But, what did this mean in terms of actual geometry change? Instead of modifying part dimensions arbitrarily until specs were met, I employed a different method. My approach assumes that a parametric feature *(i.e. a fillet)* can be assigned a value that represents its effectiveness at reducing stress.

For documentation purposes, we can define $C = \frac{\Delta\sigma}{\Delta d}$ where $\Delta\sigma$ is the change in stress seen at the extreme and $\Delta d$ is the change in parameter. This means that a more negative $C$ value would indicate a greater ratio of reduced stress vs change in dimension, which I proportionally correlated to an increase in mass. In other words, it gave me a measurement to quantify how much a change deviates from the current design and what its effect on stress seen is.

Though this metric is flawed in that (1) it assumes perfect material conditions and (2) it assumes that all $\Delta d$ results in the same $\Delta m$ *(change in mass)*, it was a quick way for me to compare changes to the original beater and rank them based on "effectiveness" *(at least when using small $\Delta d$ so that flaw #2 is minimized)*.

Using this approach, I went through relevant dimensions and ranked each one based on this $C$ value using a $\Delta d$ of 0.1". After each iteration, I would redo this calculation and ranking. Eventually, changing the front fillets proved to be less effective than adding more material near the bore *(i.e. there was a more optimal change at some fillet radius, $d$)*.

After about 30 iterations, I settled on a design that reduced the max stress seen by about 20% compared to the original. I stopped at ~30 iterations because most parameters started getting similar $C$ values *(i.e. changing any dimensions would have the same effect as another)*, which indicated that we've reached a local minimum *(like performing a gradient descent)*.

Once the front was optimized *(and verified)*, the back needed some modifications for rebalancing the center of mass to be coaxial with the two bores. I opted to shift geometry further away from the bores to maximize change in MOI per unit of mass *(scaling with $r^2$)*, employing the same method described previously. Since a lot of the changes weren't adding weight and instead redistributing them, this also meant that weight was used more effectively for MOI *(thus, meaning a decrease in weight was possible!)*.

This approach of changing parameters based on output sensitivity helped me guide my design optimizations instead of spending hours validating trial and error with FEA. It also ensured that the parts I did change were meaningful and reduced the risk of impacting other properties. I later learned that this method is actually a real approach used in industry *(often called FEA Sensitivity Analysis)* since it can be computed hundreds of times per second with any modern hardware.

In the end, I was able to reduce the simulated max stress from ~3.66 GPa to ~2.95 GPa when using 400kN as a static load—around a 19.3% decrease. Looking at the other notable properties of the beater, we can also observe some more changes:
* The total weight went from 6.93 lbs to 6.81 lbs *(~1.8% decrease)*
* MOI about the bores went from 28.45 in$^2$ lb to 27.53 in$^2$ lb *(~3.2% decrease)*
* Volume envelope when spun stayed the same
* Rake angle stayed the same

Though, at such small percentages *(<5%)*, it is unlikely that these properties will change much in real life. My reasoning for this is because deviations at around 2% can be attributed to the manufacturing process and/or dimension error stack-up. Plus, this beater is going to see major chipping and removal of material just by being used in such high-impact environments. That being said, I was pretty happy with these results and presented my findings in a critical design review *(CDR)* to the rest of the ARES sub team.

With confirmation and tons of support from others, it was time to move on to the manufacturing stage!
# Manufacturing
## Approach
Now I'm not going to lie, this beater's geometry is a pretty complex one *(but that's how all egg beaters are like!)*. When initially brainstorming of manufacturing processes, two popular ones stuck out: wire EDM *([electrical discharge](https://en.wikipedia.org/wiki/Electrical_discharge_machining))* and CNC machining *([milling](https://www.hubs.com/knowledge-base/what-is-cnc-milling))*. Both are notable since they can both hold tight tolerances for metal if done right. However, I opted with entirely CNC milling it on a 3-axis HAAS VF2 over wire EDM because (1) it was more accessible and (2) was possible for a new machinist like myself *(due to the geometry discussed later)*.

That being said, wire EDM into CNC machining would also be a viable option for the shape since most of the material can be removed from three EDM set ups *(one top pocket and two profile/bore sides)*. However, what I didn't know was that wire EDM is insanely expensive and slow for the volume of our part *(~5" thick cuts mean that the feed rate is ~4" per hour. When paired with normal rates of about $100 per hour, this process can be really expensive)*.
## Roughing Process
Luckily for us, the design of beater was optimized for milling *(using [DFM](https://en.wikipedia.org/wiki/Design_for_manufacturability) principles)*. Namely, the part includes three flat, perpendicular sides, which makes work-holding for different set ups simple. This is because the common machine vise has two true surfaces *(the fixed jaw and the bed)*, meaning that it can fully constrain such perfect geometries in 3D space.
### Stock
In order for us to leverage these surfaces, we have to ensure that the stock we use is also true/square. We bought two blocks of S7 tool steel in the smallest size possible that can accommodate our part dimensions. This ended up being a 3" x 6" x 6" block of S7 tool steel from [KeyMetals](https://keymetals.com/tool_steel/S7_Tool_Steel_Flat.html) since our part occupies 2.6" x 5.25" x 5.75".

We then squared the stock in a manual mill using [awesome techniques from machinists](https://youtu.be/tW8HNAlUXxU?si=IiA_zrlv5ytf0bAR). Once this is done, we can continue to the CNC milling process!
[Insert Image of Squared Stock]
### CNC Milling
Our approach for CNC milling is very simple: have one datum to reference for each operation. Given the geometries of our beater, we can have our general shape within four operations *(two for the bores and two for the top and bottom profiles)*. We are suppressing the critical geometries *(i.e. having the bores and locating features coaxial)* for post-hardening since the part will warp a small amount after the quenching process *(this is natural for most steels)*. 

Since this was my first time CNC machining more than two operations, I wanted to make sure that we had one true datum so that (1) error between each set-up was reduced and (2) if something were to go wrong during the first three operations, I would still have that datum point to recover the remaining toolpaths. This would also mean that the final operation is the one that removes that datum **forever**.

Moving on to tool selection, I wanted to use as few tools as possible in order to reduce set up time. This is because I planned to complete each operation throughout multiple days; more tools would add time, complexity, and increase risk since the machine shop I had access to was not always stocked with every tool imaginable *(i.e. breaking a specific end mill would mean re-programming to accommodate for a different tool with different parameters)*.

That being said, there were some geometries that required smaller end mills *(i.e 1/4" radius fillets)*; these were non-negotiable. Nevertheless, I chose to remove most of the material with a 5/8" diameter, 1.25" flute length flat endmill and finish the smaller features using a 7/16" flat and 9/16" ball end mill. I chose these sizes based on the largest diameter carbide tooling that was available in the machine shop at the time, making sure that they can accommodate our features.

The main reason why I chose the largest arbitrary sizes is because of tool deflection. When cutting steel with a carbide end mill *(we use carbide because it is harder than high speed steel and would cut better)*, tool deflection can affect tool load, chatter, and surface finish—overall increasing the manufacturing time. I knew larger diameter tooling would translate to less deflection by about $r^4$, where $r$ is the tool diameter, since we can model deflection like a cantilevered beam: $\delta_{max} = \frac{FL^3}{3EI}$, where $I = \frac{1}{4} \pi r^4$ *(assuming other parameters are kept constant and our tool is a perfect circular cross section, which it is not)*. While not perfectly exact, this model gives us a good perspective/comparison of how much tool deflection can scale with $r$ *(a lot!)*.

I won't bore you on exact CNC milling parameters I used for our operations in this write-up, but if you would like to know more, reach out to me! I made a very long internal document solely for the manufacturing process. What I will say is I learned that S7 tool steel benefits a lot from high-speed machining techniques, meaning that you can achieve a higher material removal rate from lowering radial depth of cut and increasing feed rate. With that out of the way, here are some photos of the machining process! If you take a close look, you may even see the datum corner I chose marked with a black sharpie.
[Insert a LOT of CNC Machining Photos]

You may also see those chips *(or "bite marks")* on one side of the top. This was 100% a mistake on my end since I did not know about the doglegging phenomenon when using the CNC's built in "Rapids" speeds. This just means that the quickest path between two points is not always a straight line; the x-axis motor got there before the y-axis motor, resulting in an unpredictable path.

While the bite mark does introduce a new stress concentration, it was far away enough from the main stress point that I was able to file it down *(introducing a small fillet)* and then continue with the rest of the process—not worrying too much about scrapping the part. There was also an attempted FEA validation for this mistake, but those results suggested that the part would have failed before reaching the bite.

Finally after all of that trouble *(it took ~12 hours including set up and machining time)*, it's time to move on to hardening!
## Hardening
As I mentioned in the summary, I actually have no background or experience with anything material science-y related. I've always just chosen materials arbitrarily and hope that they worked, but recently, I am learning about how to spec the right materials for the right purpose.

For this part, since it is going into combat a lot and needs to withstand a lot of hits, 
## Verifying Hardness
Make sure to sand off the surface of the part to remove the small oxidized layer. This is usually softer since the loss of carbon correlates to a softer alloy.

# Future Steps
In the future, some things I would like to try are
* Hardening to 54 HRC (theoretical local max toughness)
* Optimizing geometry using dynamics FEA as a baseline
* Fully redesign beater *(including pulley interfaces)*