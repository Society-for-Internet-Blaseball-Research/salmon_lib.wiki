Computational Flow, Formulas & Other Notes

- Population Ageing
- Natural ocean mortality
- Preterminal (ocean) fishing mortality
    - legal harvest
    - incidental mortality (shakers and cnrs)
- maturation
- terminal fishing mortality
    - legal harvest
    - incidental mortality (shakers and CNRs)
- adult escapement (ages 3, 4, 5)
- pre-spawning mortality (IDL)
- spawning escapement
- production of progeny in the next year



#### Population Ageing
    - just a straight up Age+1?

#### Population then goes through ocean mortality:
    - how many fish survive the ocean
    - `Ocean Run for stock s, age a = Cohort(s,a) * Ocean Survival Rate(a)`

#### Then pre-terminal mortality / maturation
    - Stocks mature at ages two through five and begin their return migration tothe spawning grounds. Maturation rates are stock and age specific. The maturefish in each cohort are called the terminal run.
    - note that maturation rates can be year dependent!
    - basically, how many fish are viable for spawning
    - `Terminal Run for stock s, age a = (OceanRun(s,a) - PreTerminalMortality(s,a)) * Maturation Rate(s,a)`

#### Adult Escapement:
    - Terminal run fish must pass two obstacles before reaching the spawning grounds: (1) terminal fisheries; and (2) river obstructions, such as dams. Fishpassing all terminal fisheries are called the adult escapement. The age two fishreturning to the river are not considered reproductively viable, and are notincluded in the adult escapement for each stock.
    - basically, how many fish survive the journey to where they can be spawners
    - `Adult Escapement for stock s = Sum the results of this formula, from ages 3-5: (TerminalRun(s,age) - TerminalMortality(s,age))`

#### Pre-Spawning Mortality:
    - Three stocks, all from the Columbia River system (Upriver Brights, SpringCreek, and Lyons Ferry), are assessed pre-spawning mortality (also called“Inter-Dam Losses”). 
    - how many fish survive the dams in the way to where they can be spawners
    - `Spawners for stock s = AdultEscapement(s) * PreSpawningSurvivalRate(s)`

woo this is how you get how many fish are making new fish
now, how many fish do they make:

#### Hatchery Production:
    - `Age One Fish for stock s, in the next year =  Spawners(s,current year) * (EvScalar to the power of HatcheryProduction Parameter for stock s)`
    - TheHatchProd(s) parameter is given in exponential form because theanalogous productivity term in the Ricker function for natural stocks isrepresented in exponential form
    - If Spawners(s,y) is greater than the average hatchery production for the base period, excess spawners are transferred into terminal catch

This assumes hatchery production is maintained at the average 1979-1981 level, unless... we inputted some enhancement formulas.. haha... jk..
In such cases, the first step inmodeling changes in enhancement activities (which are input as changes insmolt production) is to compute the increased (or decreased) number ofspawners required to meet the new smolt production goal:
(For folks who are but AgeOneFish(s,year+1) in the world of salmon, "smolt" is a stage in the life of salmon where they start to adapt to life in salt water.)

so, welcome to how we do it if we're not following the base period, a.k.a, "cursedly"

(frankly, you should look this one up on Crisp2 Manual, page 104: there are some cool graphs.)
#### Enhancements:
    - `EnhancementSpawners for stock s = (Smolts(s) * SmoltSurvivalRates(s)) / (EvScalar(s) to the power of EnhancementProductionEfficiency(s))`
    - Smolts(s) is change in smolt production for stock s!
    - EnhancementSpawners is the number of spawners that are required to produce Smolts(s)
    - Smolt Survival Rate is the smolt to "age on" survival rate.
    - "If the number of spawners exceeds the number required for both baseand enhanced production, the excess spawners are added to the terminal catch"

#### Term clarification here:
recruitment is the process where new individuals are added to the population, by birth, maturation or immigration.

#### now this, folks, is where the math gets weird
`Recruits = Spawners * EvScalar to the power of (ProductivityParameter * (1 - Spawners / Capacity Parameter))`

Now, we don't actually have the capacity parameter.
We have the ProductivityParameter, and an estimate of the optimum number of spawners for each stock.
Then, the Capacity paramater can be estimated like so:
`CapacityParameter = OptimumSpawners / (0.5 - 0.07 * ProductivityParameter)`

So then we calculate Abundances for start of the year, for ages 3,4,5:
`Abd for stock s and age a = Abd(s,a-1) * SurvivalRate(s,a-1) * (1 - MaturationRate(s,a-1))`
`Recruits for stock s and age a = Abd(s,a) * SurvivalRate(s,a) * MaturationRate(s,a)`

Now, uh, the age one fish? well uh
The model relates spawners to AgeOneFish by computing a constant scaling factor called ReactAtAgeOne. This value is computed by setting Abd(stock,age 1) equal to one, and recursively computing Abd(stock,age) using eq (4.10) and summing Recruits (stock,age) for ages two through five
eq 4.10 is the Recruits for stock s, age a formula shown above.

Here's the formula:

`RectAtAgeOne for stock s = Sum Recruits(s,age) from age 2 to 5`
(If maturation rates vary by year, new RectAtAgeOne parameters have to be computed each year.)
Then, you can get the AgeOneFish.
`AgeOneFish for stock s = Recruits(s,age) / RectAtAgeOne(s)`

#### Supplementation

The model allows for enhancement of natural stocks (also calledsupplementation) in which a portion of the natural spawners are removed fo rhatchery production. The number of spawners removed may not exceed amaximum allowable percentage of the adult spawners.

- `MaxBrood for stock s = MaxEnhancementProportion(s) * Spawners(s)`
- MaxBrood is the maximum number of spawners that can be removed for the supplementation of stock s.
