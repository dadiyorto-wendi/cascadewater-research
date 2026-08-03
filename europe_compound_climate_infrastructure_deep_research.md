# Europe’s Compound Heat–Drought–Wildfire and Critical-Infrastructure Risk

## Deep research synthesis, with a framework for measuring convergence, seasonal shift and resource stress

**Evidence cutoff:** 3 August 2026  
**Geographic scope:** Europe, including EU and closely connected non-EU electricity, river-basin and civil-protection systems  
**Companion documents:** [Europe decision summary](./europe_compound_climate_infrastructure_summary.md) · [Global deep-research synthesis](./climate_compound_extremes_deep_research.md)

> **Live-event caution.** The July–August 2026 heat, drought, wildfire and Danube energy emergency was still evolving at the cutoff. This document time-stamps operational claims. Rapid attribution studies for the 2026 fires and drought are not yet peer-reviewed; they are presented as provisional evidence, not final estimates.
>
> **Correction to a common headline shorthand.** Hungary’s Paks nuclear station had not completely shut down by the end of 3 August. Successive reactor/turbine reductions had cut output from roughly 2,000 MW to 240 MW—about an 88% reduction—but the final turbine was still operating and a full station shutdown had temporarily been avoided. Romania’s Cernavodă Unit 1, by contrast, was disconnected in a controlled shutdown on 28 July. A controlled production shutdown or environmental derating is not a nuclear accident and does not imply loss of reactor safety.

---

## How to read this report

This document is organised **answer first**. Sections 1–3 address critical infrastructure, seasonal shift and resource magnification; Sections 4–7 synthesise the European hazard evidence and the current Danube case; Sections 8–9 provide the quantification and modelling framework. Readers needing only the main conclusions and actions can use the separate [Europe decision summary](./europe_compound_climate_infrastructure_summary.md).

## 1. Critical-infrastructure vulnerability

### 1.1 Service-level vulnerability matrix

| Critical service | Compound stressor | Direct failure or degradation | Important cascade | Minimum operational indicators | Priority resilience tests |
|---|---|---|---|---|---|
| **Drinking-water abstraction and treatment** | Low flow/groundwater + heat + algal growth; then fire ash/sediment or post-fire rain | Intake unavailable; poor raw-water quality; treatment rate or chemical stocks insufficient | Water restrictions affect hospitals, cooling, industry and firefighting | Source level/flow/temperature; turbidity; treatment headroom; storage hours; backup power/fuel; population unserved | Alternate sources; raw-water-quality shock; islanded power; multi-day chemical/logistics interruption |
| **Water distribution and hydrants** | Peak domestic demand + numerous structure fires + pipe damage + pump outage | Pressure and fire-flow fall; tanks drain faster than replenishment | Lower suppression effectiveness increases building loss, which further raises fire-flow demand | Pressure at critical nodes; L/s available at residual-pressure threshold; tank trajectory; pump status; simultaneous hydrants | Hydraulic fire-flow simulation with multiple ignitions, feeder loss and pipe breaks—not only a static design-fire check |
| **Wildland firefighting water** | Low rivers/reservoirs + restricted access + wind/visibility + concurrent incidents | Longer refill cycles; sources too shallow; aircraft unable to scoop; hose relay and tanker demand rise | Fewer effective drops/lines per hour allow escape and increase crew exposure | Accessible source volume; refill/turnaround minutes; drop accuracy; mission aborts; water delivered per contained perimeter | Source closure and high-wind scenario; alternative fill points; portable storage; cross-border aviation logistics |
| **Nuclear and thermal electricity** | Warm and low rivers + high air temperature + environmental limits | Efficiency loss, derating or controlled unit shutdown | Supply falls as cooling demand rises; imports and reserves increase; pumps/transport may be curtailed | Intake margin; river temperature/flow; discharge-limit margin; available MW; safety heat-sink status; outage duration | Basin–plant–market co-simulation; multiple unit outage; alternative cooling and demand-response storylines |
| **Hydropower and reservoirs** | Low inflow + irrigation/environmental releases + high demand; fire sediment later | Lower firm energy and flexibility; head/efficiency loss; sediment burden | Less evening flexibility makes thermal outage or low wind/solar more consequential | Storage by energy equivalent; inflow ensemble; environmental minimum; dispatch headroom; sediment/turbidity | Multi-purpose reservoir optimisation under correlated energy/water/fire demand |
| **Transmission and distribution grids** | Heat-reduced line/transformer rating + fire/smoke + vegetation contact + peak demand | Line trips, equipment damage, sag/rating restrictions, preventive disconnection | Power loss disables pumps, telecoms, rail, cooling and healthcare; restoration access may be blocked | Dynamic line rating; N-1 margin; feeder exposure; reserve/voltage; restoration access; customer criticality | Fire-weather contingency analysis with common-cause corridors and dependence on telecom/fuel/road access |
| **Cross-border electricity market** | Correlated heat, drought and generation outages across bidding zones | Import headroom and reserve-sharing shrink; price separation and redispatch grow | Industrial/rail curtailment and political export pressure; cascading contingency risk | Net transfer capacity; flow-based domain; simultaneous import needs; reserve sharing; LOLE/EENS; congestion cost | Pan-European chronological adequacy model preserving weather correlation, outages and network constraints |
| **Telecommunications and digital control** | Grid outage + tower heat + burned fibre/access road + overloaded public network | Loss of cell sites, telemetry, dispatch and public warning | Operators lose visibility/control; pump and grid restoration slows; evacuation information fails | Battery/fuel runtime; route diversity; site temperature; traffic load; telemetry coverage | Multi-feeder outage plus blocked refuelling; satellite/radio fallback and manual operation |
| **Road, rail and inland navigation** | Fire/smoke/heat + low river + power restriction | Closures, rail speed/power limits, reduced vessel draft; evacuation routes cut | Freight shifts modes while emergency traffic rises; fuel, crews and components arrive late | Route capacity; closure probability; draft; detour time; electric-traction availability | Multi-modal network rerouting under simultaneous river, rail and road constraints |
| **Hospitals, care and cooling shelters** | Heat illness + smoke + evacuation + power/water stress | Patient surge; cooling/filtration load; staff absence; water and oxygen/logistics demand | Overload transfers patients across regions while roads and communications are impaired | Bed/staff surge capacity; indoor temperature/PM₂.₅; backup hours; water/day; referral travel time | Heat–smoke–evacuation mass-casualty drill with utility outages |
| **Emergency response and civil protection** | Multiple fires + heat exposure + smoke + extended season | Crew/aircraft/command saturation; fatigue; accidents; maintenance backlog | Slower initial attack increases escaped fires and future resource demand | Qualified crew-hours; aircraft mission-hours; duty/rest; travel; maintenance; queue length; near misses | Synchronous multi-country incident portfolio, including aircraft unavailable because of wind or maintenance |
| **Agriculture, food and industry** | Irrigation demand + heat stress + water/power restrictions + transport delays | Yield/livestock loss; process curtailment; refrigeration and cold-chain risk | Competes with municipal, ecological, cooling and firefighting water; economic loss crosses borders | Water allocation, soil moisture, livestock heat index, curtailed MWh/m³, inventory days | Basin allocation plus power/transport interruption; distributional analysis of who is curtailed first |

The [European Climate Risk Assessment](https://www.eea.europa.eu/en/analysis/publications/european-climate-risk-assessment) identifies 36 major risks spanning energy, water, infrastructure, food, health, ecosystems and finance. The matrix above makes their dependencies explicit. Under the [Critical Entities Resilience Directive](https://eur-lex.europa.eu/eli/dir/2022/2557/oj/eng), national and operator risk assessments should include all hazards, climate effects, cross-sector dependencies and cascading impacts. The practical test is whether these dependencies appear in shared scenarios and exercises, not only in policy language.

### 1.2 Firefighting water: availability is a chain, not a stock

For suppression, **usable water** is the minimum capacity across a delivery chain:

$$
Q_{\mathrm{effective}}(t)
= \min\!\left\{
Q_{\mathrm{source}},
Q_{\mathrm{abstraction}},
Q_{\mathrm{treatment/refill}},
Q_{\mathrm{transport}},
Q_{\mathrm{pump/network}},
Q_{\mathrm{safe\ application}}
\right\}.
$$

A full reservoir does not help if access is blocked; a nearby sea does not help an aircraft grounded by gale-force wind; a functioning hydrant does not help if a feeder outage stops its booster pump; and high theoretical pipe flow is unsafe if it collapses residual pressure needed elsewhere. This chain separates four often-confused water problems:

1. **Basin scarcity:** river, reservoir or groundwater storage is low over weeks to seasons.
2. **Local source access:** the water is too shallow, turbid, distant, environmentally restricted or physically inaccessible to the relevant vehicle or aircraft.
3. **Transport and refill capacity:** tanker travel, hose relays, scoop/drop cycles, landing, refuelling and airspace coordination constrain litres delivered per hour.
4. **Distribution hydraulics:** simultaneous hydrant demand, leaks/pipe breaks, drained tanks, pump capacity and power availability determine pressure at the point of use.

#### Wildland and aerial suppression

The 2026 Greek fires provide a concrete failure mode: gale-force winds reportedly prevented some aircraft from safely collecting water from the sea, even though water volume was not scarce. Two people died after a firefighting helicopter crashed, underlining that aviation capacity is safety-constrained rather than a freely scalable water pump. Where roads were cut, evacuation by sea was required. The operative metrics are therefore:

- mission-ready aircraft by type, base and crew;
- safe flying/scooping windows by wind, visibility, wave state and daylight/night capability;
- water or retardant payload, cycle time, abort rate and litres delivered per mission-hour;
- refill-site depth, access, congestion and distance to the fire;
- maintenance hours, spare parts, fuel and relief crews;
- effectiveness at the fire edge, which depends on timing, accuracy, intensity and ground follow-up.

Aircraft rarely replace ground containment. Drops that are delayed, dispersed by wind or not supported by crews may have low marginal effect. A resource dashboard should track **effective delivered water per unit of active perimeter**, not just aircraft dispatched.

#### Urban and wildland–urban distribution

A hydraulic model should be run as an extended-period simulation, not a single peak-flow calculation. At each pressure-dependent demand node $i$:

$$
Q_i^{\mathrm{delivered}}(t)
=Q_i^{\mathrm{requested}}(t)\,
g\!\left(P_i(t)\right).
$$

where $g(P)$ falls below one when pressure is insufficient. Scenarios should combine ordinary heatwave demand, multiple structure ignitions, hydrant/fire-service withdrawals, tank depletion, a pump or feeder failure, pipe damage and operator access constraints. Report:

- hours below the minimum residual pressure;
- unmet fire-flow volume and number of affected hydrants;
- minimum tank level and time to refill;
- households, hospitals and shelters losing potable service;
- marginal benefit of portable tanks, gravity-fed zones, generator-backed pumps or sectionalisation.

These analyses must remain locally calibrated. A wildland fire may primarily use mobile sources and aircraft; an urban conflagration may overwhelm a pressurised distribution network; some communities rely on small reservoirs or wells. “The drought caused hydrants to fail” should never be assumed without hydraulic and operational evidence.

#### Competition and allocation

During a heat–drought–fire emergency, water demand can rise for households, hospitals, cooling centres, agriculture, ecosystems, industry, hydropower operations and firefighting while source reliability falls. Thermoelectric cooling is especially important in withdrawal statistics: JRC estimated that EU energy production withdrew about 56.2 billion m³ of freshwater in 2022, around 23% of total abstraction ([JRC, *Water–Energy Nexus in Europe*, 2025](https://publications.jrc.ec.europa.eu/repository/bitstream/JRC141080/JRC141080_01.pdf)). **Withdrawal is not consumption**: much cooling water is returned, often warmer. Allocation models must represent both quantities and return-flow quality/temperature rather than adding all withdrawals as permanent depletion.

### 1.3 Electricity: a common weather state can attack supply and demand

Heat–drought–fire conditions can act on the power system in opposing directions:

| Side | Climate mechanism | System effect |
|---|---|---|
| Demand | Air-conditioning, refrigeration, water pumping and treatment increase | Higher peak and ramp; local distribution overload |
| Demand | Heat reduces some industrial activity; emergency conservation or curtailment | Partially offsets load but creates economic/service cost |
| Nuclear/thermal supply | Warm/low river, hotter condenser inlet, environmental limit | Efficiency loss, derating or controlled outage |
| Hydropower | Low inflow/storage and competing water releases | Less energy and flexible peak capacity |
| Solar | High irradiance helps energy; heat reduces module efficiency; evening output falls | Strong daytime contribution but steep evening replacement need |
| Wind | Weather-regime dependent; fire smoke is generally a secondary issue relative to wind/lines | Can offset or compound the shortfall depending on region and hour |
| Grid | Heat reduces conductor/transformer capability; fire/smoke/vegetation damages or trips assets | Lower transfer capacity when imports are most valuable |
| Operations | Fire closes access; smoke/heat endanger field workers; telecoms fail | Slower restoration and reduced situational awareness |

In France, RTE estimates that each additional degree Celsius during extreme summer heat can raise electricity demand by roughly 0.7–1 GW depending on the hour ([RTE](https://www.rte-france.com/actualites/canicule-securite-approvisionnement-electricite-appelle-aucune-vigilance-particuliere)). In June 2026, EDF shut the 1.3 GW Golfech Unit 2 as the Garonne approached an environmental downstream-temperature criterion, while the system operator still judged national supply secure ([*Le Monde*, 24 June 2026](https://www.lemonde.fr/en/economy/article/2026/06/24/heatwave-in-france-spells-uncertainty-for-several-edf-nuclear-reactors-but-rte-says-the-overall-grid-is-secure_6754812_19.html)). The paired facts show why a unit-level outage and a system-level adequacy assessment can both be true.

Longer-term evidence supports joint modelling. A basin-level study of 1,326 thermal power plants and 818 river basins found that water-constrained vulnerable basins could increase from 47 to 54 by 2030, concentrated substantially in the Mediterranean and parts of France, Germany and Poland ([Behrens et al., *Nature Energy*, 2017](https://doi.org/10.1038/nenergy.2017.114)). A coupled Great Britain hydroclimate–water–power-market model estimated that freshwater capacity unavailable on 99th-percentile scarcity days rose from 40% in the baseline to 46% and 52% in its near- and far-future cases ([Byers et al., *Nature Communications*, 2020](https://www.nature.com/articles/s41467-020-16012-2)). The numeric results are study-specific; the transferable method is chronological coupling of hydrology, plant availability, demand and network/market response.

### 1.4 Transport, telecommunications and response access

Infrastructure resilience cannot be reduced to whether an asset remains electrically intact:

- **River freight:** shallow draft reduces vessel payload and can shift bulk goods to already constrained rail and road networks.
- **Rail:** heat can impose speed restrictions; traction power can be curtailed in an emergency; smoke and fire close routes. Hungary’s peak-hour electric freight restriction illustrates energy–transport coupling.
- **Roads:** fire and smoke block evacuation and crew access; heat degrades pavement and vehicles; tourist traffic changes demand precisely during Mediterranean fire season.
- **Telecommunications:** base-station batteries may cover only a limited outage; refuelling can fail when roads are closed; burned fibre can remove backhaul even when a tower has power.
- **Digital control:** water, power and transport operators increasingly depend on remote telemetry, GNSS, mobile data and cloud services. Loss of observability can force slower manual operation.

Each critical site should be represented as a dependency graph with feeder, backup runtime, communications routes, access roads, fuel delivery, water supply and named operator skills. “Backup generator present” is not sufficient if the generator cannot start in heat, fuel cannot arrive, cooling fails or the control link is lost.

### 1.5 Human capacity is itself critical infrastructure

Heat, smoke and long operations reduce the effective capacity of firefighters, utility crews, medical staff, pilots, dispatchers and volunteers. The European Agency for Safety and Health at Work identifies heat exhaustion, burns, toxic exposure, accidents and psychological strain among climate-related emergency-service risks; heat and fatigue can impair concentration and judgement ([EU-OSHA](https://osha.europa.eu/en/themes/climate-change-and-occupational-safety-and-health)).

Nominal headcount therefore overstates availability. A useful effective-capacity equation is:

$$
K_{\mathrm{human}}(t)
=\sum_j
\mathrm{qualified\ hours}_{j,t}\,
a_{j,t}\,p_{j,t}.
$$

where $a$ is availability after duty/rest, travel, illness and competing assignments, and $p$ is a performance factor reflecting heat, smoke, protective equipment and task conditions. Both should be transparently estimated rather than used to justify unsafe duty extensions.

The EU prepared its largest wildfire response for summer 2026, with 777 firefighters from 14 countries pre-positioned and a rescEU aerial fleet of 22 aircraft and five helicopters ([European Commission, 2 June 2026](https://civil-protection-humanitarian-aid.ec.europa.eu/news-stories/news/eu-deploys-largest-ever-wildfire-response-2026-summer-2026-06-02_en)). France and Spain activated the Union Civil Protection Mechanism on 24 July ([European Commission, 27 July 2026](https://civil-protection-humanitarian-aid.ec.europa.eu/news-stories/news/eu-sends-planes-and-firefighters-wildfires-ravage-france-and-spain-2026-07-27_en)). This capacity is a major resilience asset, but simultaneous requests are not independent: a country lending resources today may need them tomorrow, travel consumes time, aircraft types are not interchangeable and host-country command/logistics must absorb the deployment.

### 1.6 The cascade continues after the flame front

Severe fire removes canopy and litter, can create water-repellent soil, destabilises slopes and leaves ash, nutrients, metals and debris. Subsequent rainfall can generate flash flooding, debris flows, reservoir sedimentation and a raw-water-quality pulse. The sequence can close roads and intakes after firefighting mobilisation has ended.

A complete European fire-risk register should therefore retain a burned catchment as an active hazard zone for months to years and link it to:

- rainfall intensity–duration thresholds and slope/debris-flow susceptibility;
- drinking-water intake location, treatment technology and storage buffer;
- reservoir sediment and hydropower operations;
- road, rail, bridge and culvert exposure;
- contamination monitoring and public-health communication.

This is a temporally compounding event: the first hazard changes landscape sensitivity to the second. Treating the fire as “closed” at containment understates infrastructure loss.

---

## 2. Why seasonal shift is an infrastructure problem

### 2.1 The climate season and the preparedness season can diverge

~~~mermaid
gantt
    title Illustrative calendar mismatch—not a forecast for every country
    dateFormat  YYYY-MM-DD
    axisFormat  %b
    section Historical planning
    Aircraft maintenance / training :2026-01-01, 2026-04-15
    Main wildfire roster            :2026-06-15, 2026-09-15
    Fuel treatment windows          :2026-03-01, 2026-06-01
    section Climate-sensitive demand
    Earlier spring fire weather     :2026-03-15, 2026-06-15
    Irrigation and reservoir draw   :2026-05-01, 2026-09-30
    Heat / cooling / low river flow :2026-06-01, 2026-10-01
    Later autumn fire weather       :2026-09-01, 2026-11-15
    section Other systems
    Tourism peak                    :2026-06-15, 2026-09-15
    Thermal-unit maintenance window :2026-04-01, 2026-07-01
    Winter reservoir / snow recharge:2026-10-15, 2027-03-31
~~~

The diagram is a generic stress-test calendar, not a pan-European schedule. Its purpose is to expose overlaps that an annual average conceals. The 2025 EU record—with more than 100,000 ha burned before the end of March—shows that early demand is already operationally plausible. Projected longer fire-weather seasons and region-specific antecedent lead times imply six kinds of mismatch:

1. **Staffing mismatch:** seasonal contracts, volunteer availability, training and leave remain based on historical dates.
2. **Fleet mismatch:** aircraft and vehicles are leased, maintained or transferred between hemispheres and countries on fixed calendars.
3. **Fuel-management mismatch:** the safe weather window for prescribed burning or mechanical work narrows when spring dries earlier and autumn fire weather persists.
4. **Water–energy mismatch:** fire demand increasingly overlaps irrigation, tourist populations, river low flow, cooling load and thermal-generation constraints.
5. **Maintenance mismatch:** power, water and transport outages scheduled for the former shoulder season can coincide with extreme demand.
6. **Recovery mismatch:** shorter intervals between seasons reduce crew rest, equipment repair, ecological recovery, reservoir recharge and financial replenishment.

Snow is part of this calendar. Low snowpack and earlier melt can reduce late-summer Alpine and downstream flow while dry winters or springs enable unusual mountain and higher-latitude fires. A winter snow deficit can therefore be an early warning for a summer water–energy–fire portfolio, even when no heatwave has occurred yet.

### 2.2 How to measure seasonal shift

For hazard $h$, region $r$, and year $y$, define the first and last qualifying event dates:

$$
\begin{aligned}
S_{h,r,y} &= \min\{t:I_{h,r}(t)=1\},\\
E_{h,r,y} &= \max\{t:I_{h,r}(t)=1\},\\
L_{h,r,y} &= E_{h,r,y}-S_{h,r,y}+1.
\end{aligned}
$$

Use circular statistics for dates crossing year-end and robust rules to prevent one isolated noisy day defining the entire season. Report:

- trend and distribution of onset $S$, cessation $E$ and length $L$;
- number of hazard-days outside the official roster or aircraft-contract window;
- overlap days with irrigation/tourism peaks, low-flow periods and scheduled maintenance;
- length of the longest hazard-free recovery interval;
- shift in latitude/elevation and the share occurring in historically low-capability regions.

A direct institutional-mismatch metric is:

$$
M_{h,r,y}
=\frac{\displaystyle\sum_t I_{h,r}(t)\,[1-R_r(t)]}
       {\displaystyle\sum_t I_{h,r}(t)}.
$$

where $R_r(t)=1$ when the specified response roster/capacity is active. $M=0.2$ means 20% of qualifying hazard-days fell outside that preparedness window. This is a calendar mismatch—not a measure of disaster loss—and should be calculated separately for crews, aviation, water storage, health capacity and maintenance.

### 2.3 Detecting a real shift rather than weather noise

- Use at least a multidecadal reference period where data quality permits, and document changes in satellite, station and reporting coverage.
- Fit onset/cessation trends with quantile or distributional regression; include change-point tests rather than assuming a linear trend.
- Bootstrap years in season-preserving blocks to retain autocorrelation.
- Compare multiple thresholds and report sensitivity; avoid choosing a threshold after seeing the trend.
- Separate **fire weather**, **ignitions**, **fires**, **burned area** and **response deployments**. Surveillance improvements can inflate recorded incident counts while climate changes the weather distribution.
- Use climate-model ensembles and large ensembles for attribution/projection; use observations to validate seasonality and operational impact.

---

## 3. Why compound events magnify water, human and energy needs

### 3.1 Additive demand can create non-linear loss

Suppose independent plans reserve capacity for a heatwave, drought and wildfire. Simply adding their average needs is unsafe because the joint event changes both demand and supply:

- heat raises household water and electricity demand and reduces outdoor work endurance;
- drought lowers source water, hydropower and accessible refill points;
- wildfire adds acute high-rate water demand, damages electricity/telecom assets and blocks transport;
- smoke adds health and filtration load, grounds aviation under poor visibility and reduces solar generation in some local cases;
- simultaneous fires cause competition for the same specialised personnel and aircraft.

For resource $q$, define demand $D_q(t)$, available effective capacity $A_q(t)$, shortage $S_q(t)$ and saturation ratio:

$$
\begin{aligned}
S_q(t) &= \max\!\left[0,D_q(t)-A_q(t)\right],\\
\mathrm{RSI}_q(t) &= \frac{D_q(t)}{A_q(t)}.
\end{aligned}
$$

Then compute resource-shortage hours or volume:

$$
\mathrm{RHD}_q
=\sum_t S_q(t)\,\Delta t.
$$

Units must remain physical: m³ or L/s for water, qualified person-hours for staff, mission-hours or effective drop-litres for aircraft, MW/MWh for electricity, beds or patient-hours for health. 

When $\mathrm{RSI}>1$, a shortfall is explicit. Values approaching one are also dangerous where demand arrives stochastically. In a simplified service queue with $m$ equivalent teams, incident-arrival rate $\lambda$ and mean service time $E[T]$:

$$
\rho=\frac{\lambda\,\mathbb{E}[T]}{m}.
$$

Waiting time rises non-linearly as utilisation $\rho$ approaches one. Compound events raise $\lambda$, lengthen $T$ through travel and difficult suppression, and reduce $m$ through heat, smoke, duty limits and maintenance. This explains why a 20% increase in incidents can cause far more than a 20% delay.

### 3.2 Shared-resource examples

| Joint condition | Water magnification | Human-resource magnification | Energy magnification |
|---|---|---|---|
| **Heat + drought** | Household/irrigation demand rises as source yield and river assimilative capacity fall | Heat-health calls rise; safe outdoor work periods shrink | Cooling demand rises while hydro and thermal efficiency/availability may fall |
| **Drought + multiple fires** | Numerous refill points and hydrants draw simultaneously from depleted sources | Initial-attack queues grow; incidents last longer; mutual aid is retained locally | Pumps, treatment and command posts add load; fire threatens lines |
| **Heat + fire + smoke** | Cooling centres/hospitals and suppression require reliable water | Fire crews, ambulance and hospitals experience coincident surge; PPE adds heat strain | Cooling/filtration load rises; restoration work slows; local grid outages increase generator fuel demand |
| **Low river + nuclear/thermal derating + low hydro** | Environmental, energy, municipal and ecological allocations become coupled | More operators, market coordinators and repair crews work extended emergencies | Replacement energy, reserves, imports and demand response all rise together |
| **Fire + later intense rain** | High raw-water turbidity and treatment demand follow suppression demand | New flood/debris response begins before fire recovery finishes | Pumping/treatment load rises; damaged access/grid slows restoration |
| **Several countries simultaneously affected** | Mobile tanks/retardant and specialised equipment compete across borders | Aircraft, crews and incident command cannot be counted independently by country | Import demand is correlated; spare generation and interconnector headroom are shared |

### 3.3 Quantifying magnification rather than merely co-occurrence

Run matched factorial simulations using the same exposure and system state:

$$
\mathcal{I}_{AB}
=L_{AB}-L_A-L_B+L_0.
$$

where $L_0$ is baseline loss, $L_A$ and $L_B$ are losses with each stressor separately, and $L_{AB}$ is joint loss. A positive $\mathcal{I}_{AB}$ indicates super-additive interaction under that scenario. An intuitive but less stable ratio is:

$$
\mathrm{AF}_{AB}
=\frac{L_{AB}-L_0}
       {(L_A-L_0)+(L_B-L_0)}.
$$

$\mathrm{AF}>1$ indicates amplification beyond the sum of individual excess losses. If a denominator is small or negative, report absolute interaction instead. For three or more drivers, use a full factorial design or Shapley decomposition to allocate marginal contributions without privileging the order in which hazards are added.

“Loss” should be a transparent vector—unserved MWh, unmet water volume, person-hours delayed, mortality, outage-hours and economic cost—because a weighted composite can conceal distributional trade-offs. A scenario can reduce total economic loss yet leave a hospital or disadvantaged settlement without an essential service.

---

## 4. Evidence synthesis: fifteen connected findings

1. **Europe is experiencing a connected risk system, not three separate hazards.** Persistent heat increases atmospheric moisture demand; rainfall deficits and early snow loss reduce soil moisture, river flow and groundwater recharge; drought dries fuels; fire damages power, water, transport and telecommunications; and smoke and heat raise health and workforce demand. The same heat–drought state can simultaneously increase electricity demand while reducing hydropower and constraining river-cooled thermal generation.

2. **The decisive quantity is often concurrence at a bottleneck, not the worst value of one climate variable.** A moderate drought, a heatwave, two power-unit outages and several simultaneous fires may be manageable separately but critical when they draw on the same river, reserve margin, aircraft fleet or cross-border interconnector. Compound-risk analysis therefore has to measure overlap, sequence, spatial correlation and recovery time—not merely count hazards.

3. **European wildfire seasons are becoming longer, more geographically extensive and less compatible with historical preparedness calendars.** A European projection study estimated an average fire-weather-season extension of about 10 days at 2°C global warming, with northern countries experiencing around 30% more days requiring fire assistance and southern countries around 8% more ([El Garroussi et al., *npj Climate and Atmospheric Science*, 2024](https://www.nature.com/articles/s41612-024-00575-8)). This describes fire weather, not guaranteed fires or burned area.

4. **Spatial synchrony can exhaust mutual aid.** Climate change added a median 14.8% (4.8–25.6% range) to Europe’s annual maximum area under synchronous extreme fire weather over the past decade. In the observed spatially correlated climate, a day with at least 13% of European land under extreme Fire Weather Index conditions was estimated to be 56 times as likely as in a counterfactual that removed spatial correlation ([Gauthier & Bevacqua, *npj Natural Hazards*, 2026](https://www.nature.com/articles/s44304-026-00201-y)). That 56-fold figure quantifies correlation, not the anthropogenic climate-change contribution.

5. **Antecedent pathways differ across Europe and timescales.** Drought and vapour-pressure deficit dominate many fire preconditions, but southern and central regions often retain seasonal memory, whereas northern European and French preconditions can develop over days to weeks. Some spring-fire signals in southern/eastern Europe emerge more than 270 days beforehand; summer preconditions commonly persist for more than 90 days ([Miller, Touma & Brunner, *Communications Earth & Environment*, 2025](https://www.nature.com/articles/s43247-025-02955-1)). A single one-month drought index is therefore an inadequate continental trigger.

6. **The 2025 EU fire season demonstrated early and simultaneous demand.** EU-27 fires burned 1,079,538 ha—the highest annual total in the European Forest Fire Information System record beginning in 2006 and nearly twice the 2006–2024 average. More than 100,000 ha had already burned by the end of March; during the August heatwave, 22 very large fires burned simultaneously in Portugal and Spain ([European Commission Joint Research Centre, 2026](https://joint-research-centre.ec.europa.eu/jrc-news-and-updates/2025-was-eus-most-destructive-wildfire-season-record-2026-03-31_en)).

7. **The 2026 Danube event exposes a water–energy–transport cascade.** Exceptionally low and warm river conditions sharply reduced Paks output, forced Cernavodă Unit 1 offline, cut output at a major Serbian hydropower plant to about 20%, and limited cargo loads. Hungary used imports, renewables, demand conservation and peak-hour restrictions—including restrictions on electric freight trains—to preserve system balance ([Associated Press, 3 August 2026](https://apnews.com/article/danube-drought-energy-crisis-hungary-romania-serbia-229e089c30821889548354d7da289084)).

8. **Interconnection is both resilience and a risk-sharing channel.** Imports can replace lost domestic generation, but only if neighbouring systems have spare dispatchable capacity, transmission headroom and uncorrelated weather. Correlated heat raises demand across borders; regional drought reduces hydro and river-cooled generation together; fire or maintenance can reduce network capacity. The likely first effects abroad are higher exports, prices, congestion, redispatch and reserve use—not necessarily blackouts.

9. **Nuclear-water risk has several distinct mechanisms.** Low level or flow can impair intake access and condenser operation; warm water reduces thermal efficiency; environmental discharge-temperature limits can require derating; and site-specific combinations can lead to controlled shutdown. These are production and environmental constraints. Safety-related decay-heat removal remains mandatory after shutdown and uses much less heat rejection than full-power operation, backed by safety systems and reserves.

10. **“Water for firefighting” is a delivery problem as well as a volume problem.** Relevant variables include litres per second at the fire edge, residual network pressure, tank and reservoir levels, refill turnaround, access to rivers or sea, aircraft wind limits, pump power and competing public-health/ecological requirements. Annual basin water availability can look sufficient while hydrants, tanks or aerial assets fail at the required place and hour.

11. **Human and aviation capacity behave like queues.** When incidents become spatially correlated, arrivals exceed the number of suitably trained crews, aircraft, mechanics, air-traffic slots and incident commanders. Utilisation near 100% produces non-linear waiting times; heat, smoke, fatigue and travel reduce effective rather than nominal capacity. Europe’s mutual-aid system is therefore sensitive to the covariance of national demand.

12. **Seasonal shift creates an institutional compound event.** Earlier spring fires, later autumn fires and higher-latitude extremes can collide with prescribed-burning windows, aircraft maintenance, seasonal contracts, holidays and tourism, agricultural irrigation and harvest, nuclear maintenance, low-river-flow periods and heat-related cooling demand. A shorter quiet season also reduces time for recovery, training, fuel treatment and reservoir recharge.

13. **A useful measurement system needs four clocks.** Track (i) meteorological overlap in hours/days; (ii) hydrological and ecological memory over weeks/months; (iii) infrastructure outage and repair time; and (iv) workforce recovery and mutual-aid mobilisation. Hazards count as operationally compound when their separation is shorter than the relevant system’s recovery time.

14. **Quantification should link climate to services.** Alongside joint return periods, report water-volume and pressure deficits, crew-hours unavailable, aircraft mission-hours, electricity reserve margin, import headroom, loss-of-load expectation, energy not served, treatment capacity, travel time and population-weighted outage-hours. A vector of service outcomes is more transparent than one opaque “resilience score.”

15. **Europe has the data and institutions to implement this.** Copernicus EFFIS and EFAS, the European Drought Observatory, ERA5/C3S, ENTSO-E’s Transparency Platform, national water and nuclear regulators, health surveillance and the Union Civil Protection Mechanism can be joined through the all-hazards and cross-sector logic of the Critical Entities Resilience Directive. The missing step is often interoperable, time-aligned operational data and joint stress testing rather than another isolated hazard map.

---

## 5. What is compounding in Europe?

### 5.1 The causal network

~~~mermaid
flowchart TD
    W["Anthropogenic warming"] --> H["More intense heat / higher evaporative demand"]
    P["Persistent circulation + rainfall deficit"] --> D["Meteorological drought"]
    SN["Low snowpack / earlier melt"] --> HF["Reduced warm-season river flow"]
    H --> SM["Soil and vegetation moisture loss"]
    D --> SM
    D --> HF
    H --> RW["Warmer rivers and reservoirs"]
    SM --> FD["Dry fine and live fuels"]
    WV["Wind / dry thunderstorms"] --> FW["Extreme fire behaviour"]
    FD --> FW
    IG["Ignition"] --> FW

    H --> CD["Cooling demand + heat-health demand"]
    HF --> HY["Lower hydropower / navigation capacity"]
    HF --> TC["Cooling-water intake constraints"]
    RW --> TC
    TC --> DER["Thermal / nuclear derating or controlled shutdown"]
    HY --> GAP["Electricity supply gap"]
    DER --> GAP
    CD --> GAP

    FW --> FI["Fire impacts on feeders, substations, roads, telecoms"]
    FI --> WP["Pump / warning / access degradation"]
    WP --> FW
    FW --> ER["High demand for crews, aircraft and water"]
    HF --> ER
    H --> ER

    GAP --> IM["Imports, storage, redispatch and demand response"]
    IM --> CB["Cross-border congestion, prices and reserve sharing"]
    CB --> NI["Consequences in neighbouring systems"]

    FW --> BC["Burned catchment"]
    BR["Later intense rain"] --> PF["Post-fire flood, debris and contamination"]
    BC --> PF
    PF --> WT["Water treatment, roads and reservoirs stressed"]
~~~

The arrows distinguish two concepts:

- A **compound hazard** is a combination or sequence of physical drivers—for example drought followed by heat and wind, or simultaneous heat and low river flow.
- A **cascade** begins when an impact in one system becomes a driver in another—for example a power outage disabling water pumps, or burned catchments causing treatment failure after rain.

Co-occurrence does not prove causal interaction. Conversely, two events need not overlap meteorologically to compound: a drought can leave fuel, river and reservoir memory that persists into a later heatwave.

### 5.2 Europe is not one fire–drought regime

| European setting | Dominant compound pathways | Typical infrastructure sensitivities | Monitoring implication |
|---|---|---|---|
| **Mediterranean and Iberia** | Long dry season; heat + low humidity + wind; wet-season biomass growth followed by curing; multi-year water deficits | Municipal and agricultural water competition, tourist-season exposure, long transmission corridors, reservoir/hydropower stress, civil-protection saturation | Combine seasonal soil/fuel indices, live-fuel moisture, reservoir trajectories, wind regimes, ignitions and visitor population |
| **France and central Europe** | Heat + flash or seasonal drought; low/warm rivers; episodic wind; forest–agriculture mosaic | River-cooled nuclear/thermal plants, inland navigation, municipal water, rail and interconnectors | Couple catchment flow/temperature forecasts to generation schedules, demand and cross-border capacity |
| **Danube and south-east Europe** | Basin-wide rainfall deficit + heat + low flow; wildfire and agricultural drought; correlated hydro/thermal constraints | Nuclear cooling, hydropower, freight navigation, irrigation and regional electricity imports | Treat the transboundary basin and synchronous regional power system as the unit of analysis |
| **Alpine and mountain regions** | Snow deficit/early melt; slope fuel drying; heat; later intense rain on burned terrain | Hydropower seasonality, mountain roads/rail, tourism, debris flow, source-water sediment | Link snow storage, melt timing, reservoir operation, fire susceptibility and post-fire rainfall thresholds |
| **Northern and Atlantic Europe** | Short intense hot–dry episodes; peat/forest fires; episodic winter or spring fire weather | Regions with less specialised wildfire capacity, peat smoke, remote power/telecom, mutual-aid travel | Use submonthly triggers and avoid assuming the historical Mediterranean calendar |
| **Wildland–urban interface across Europe** | Fire weather + ignition + continuous vegetation + exposed settlement | Evacuation roads, distribution grids, drinking-water pressure, healthcare, telecoms | Add building, population, road-network, pipe-network and feeder topology to hazard maps |

The continental evidence supports this differentiation. Miller, Touma and Brunner found that drought and atmospheric dryness are widespread preconditions but that their lead times and seasonal pathways vary substantially within Europe. A wet preceding season can also increase biomass and later fire potential; the July 2026 Spain rapid assessment reported January rainfall roughly 175% above usual, followed by severe drying—an instructive wet-to-dry fuel sequence ([World Weather Attribution, 2026](https://www.worldweatherattribution.org/climate-change-increases-likelihood-of-compounding-drivers-of-severe-wildfire-conditions-in-france-and-spain/)).

### 5.3 A concise risk formulation

For an infrastructure service, a useful conceptual model is:

$$
\mathrm{Risk}
=f\!\left(
\begin{array}{c}
\mathrm{joint\ hazard},\ \mathrm{exposure},\ \mathrm{component\ fragility},\\
\mathrm{network\ dependencies},\ \mathrm{response\ capacity},\
\mathrm{recovery\ memory}
\end{array}
\right).
$$

The formulation matters because a Fire Weather Index map does not represent ignition, suppression capacity, asset exposure or outage consequences. Likewise, a nuclear unit’s rated power does not show whether replacement supply can traverse the European grid during a regional heatwave.

---

## 6. Recent European evidence: what the sequence shows

### 6.1 Event chronology

| Period | Compound event and evidence | Infrastructure or resource lesson |
|---|---|---|
| **2018** | Northern and central European heat and drought combined with widespread fires; the Danube reached major low-water constraints | Fire risk can spread beyond Mediterranean capacity assumptions; rivers jointly support power, freight, ecology and water supply |
| **2022** | Europe’s severe heat and drought reduced river discharge, hydropower and cooling-water availability across multiple countries ([JRC, 2022 drought assessment](https://publications.jrc.ec.europa.eu/repository/handle/JRC130493)) | Generation portfolios can lose hydro and thermoelectric availability while cooling demand rises—a directionally adverse portfolio correlation |
| **2023** | Severe fires, heat and floods occurred across the Mediterranean, including Greece; evacuation and tourism systems were stressed | The same seasonal workforce, transport and civil-protection resources face overlapping local populations and visitor peaks |
| **2025** | EU-27 record of 1,079,538 ha burned; >100,000 ha by end-March; 22 simultaneous very large fires in Portugal and Spain in August; 39% of burned land was in Natura 2000 areas ([JRC, 2026](https://joint-research-centre.ec.europa.eu/jrc-news-and-updates/2025-was-eus-most-destructive-wildfire-season-record-2026-03-31_en)) | Early-season demand and spatial concurrence challenge seasonal rosters and mutual aid; ecosystem loss also degrades long-term water and erosion regulation |
| **Spring–summer 2026 drought** | By mid-July, European Drought Observatory alerts had expanded through parts of France and southern Germany into Switzerland, Austria, Czechia, Slovakia, Hungary, Romania and Serbia ([EDO, current situation](https://joint-research-centre.ec.europa.eu/european-and-global-drought-observatories/current-drought-situation-europe_en)) | A spatially coherent drought can correlate fire, irrigation, navigation, hydropower and cooling-water demand across national borders |
| **July 2026 western fires** | Rapid attribution found the defined seven-day severity event more likely and more intense in France and Spain in today’s climate; provisional observational estimates imply at least a doubling in France and a much larger increase in Spain ([WWA, 2026](https://www.worldweatherattribution.org/climate-change-increases-likelihood-of-compounding-drivers-of-severe-wildfire-conditions-in-france-and-spain/)) | Attribution of fire-weather severity is not attribution of every ignition or loss; operationally, simultaneous countries draw on the same European pool |
| **July–August 2026 Greece** | Hundreds of firefighters and numerous aircraft worked fires under gale-force winds; at times wind prevented aircraft from safely collecting seawater, roads were cut and coastal evacuation by sea was needed ([AP, 2 August](https://apnews.com/article/726b55a6fe6c51de1fb086b437eb28de); [AP, 3 August](https://apnews.com/article/65e96b9346f28b32ac00cb7c27129bb4)) | The existence of seawater does not guarantee deliverable aerial water; wind, visibility, turnaround, crew safety, landing/refuelling and access are binding constraints |
| **July–August 2026 Danube** | Low and warm water coincided with major nuclear, hydro and navigation constraints in Hungary, Romania and Serbia | A basin-scale hydrological anomaly can create a cross-border energy and logistics event without physically damaging a power plant |

The chronology should not be read as a homogeneous upward annual sequence. Burned area has high interannual variability and is strongly affected by ignitions, vegetation, suppression and land management. The robust conclusion is narrower: Europe is seeing more opportunities for hazards and resource demands to overlap in time and space, while individual annual outcomes remain variable.

### 6.2 Climate-change evidence and its limits

| Finding | Best-supported interpretation | Important limit |
|---|---|---|
| Human-caused warming increases heat intensity and atmospheric evaporative demand | It accelerates soil and fuel drying and increases cooling/health demand | Local precipitation and circulation trends are more heterogeneous |
| 2026 rapid drought assessment estimated April–June western European soil drought at about 1-in-5 and roughly five times as likely; January–June eastern drought at about 1-in-15 and roughly 11 times as likely | Strong early evidence that temperature-driven evaporative demand amplified the drought footprint ([WWA, 2026](https://www.worldweatherattribution.org/increasingly-hot-europe-faces-more-severe-droughts-and-growing-challenges-for-water-and-land-management/)) | Rapid analysis; definitions, model ensemble and uncertainty must accompany the headline ratios |
| 2026 rapid fire assessment found defined seven-day Daily Severity Rating around 46% higher in France and 42% higher in Spain than in a climate 1.4°C cooler | Warming materially intensified the atmospheric component of suppression difficulty | Observations-only rapid analysis; DSR is not burned area, infrastructure damage or mortality |
| At 2°C warming, modeled European fire-weather seasons lengthen on average by about 10 days | Seasonal resource calendars are likely to face longer demand windows | Projection depends on emissions, models, threshold and region; it is not a prediction of ten extra fire days everywhere |
| Emerging compound drought–heat hotspots include northern France, southern Germany, Switzerland, southern Ireland and the western Black Sea region ([Böhnisch et al., *Earth’s Future*, 2024](https://doi.org/10.1029/2024EF004916)) | Adaptation cannot remain confined to the traditional Mediterranean risk map | Hotspots vary with event definition and warming level |

---

## 7. The 2026 Danube water–energy case

### 7.1 Time-stamped operational facts

| System | Status at or before 3 August 2026 | What is established | What should **not** be inferred |
|---|---|---|---|
| **Paks, Hungary** | Output fell from about 2,000 MW normally to 240 MW by 3 August after successive reductions; final turbine still running | MVM reported heat-related reductions in June/July and a low-level reduction beginning 27 July. The Hungarian regulator stated that an earlier environmental-temperature derating did not affect nuclear safety ([MVM, 27 July](https://atomeromu.mvm.hu/hu-HU/Rolunk/Hirek/20260727_vizallas); [HAEA, 19 July](https://www.haea.hu/web/v3/OAHPortal.nsf/web?OpenAgent=&article=news&uid=5E765B6E99EE31E1C1258E39005134F4); [AP, 3 August](https://apnews.com/article/danube-drought-energy-crisis-hungary-romania-serbia-229e089c30821889548354d7da289084)) | Do not report a completed full-station shutdown as of the cutoff; do not equate controlled output reduction with an accident |
| **Cernavodă, Romania** | Unit 1 disconnected in a controlled shutdown on 28 July; station at about half normal two-unit capacity | Operator market notice confirms the controlled shutdown; contemporaneous reporting links the wider emergency to very low Danube flow ([Bucharest Stock Exchange notice](https://m.bvb.ro/FinancialInstruments/SelectedData/NewsItem/SNN-Oprirea-controlata-a-Unitatii-1-CNE-Cernavoda/5327A); [AP, 3 August](https://apnews.com/article/danube-drought-energy-crisis-hungary-romania-serbia-229e089c30821889548354d7da289084)) | Do not infer a radiological emergency or permanent closure |
| **Romanian Danube flow** | About 1,500 m³/s on 3 August, less than one-third of the July average cited in reporting | Flow magnitude and emergency water-management actions show an exceptional operational constraint | A basin-wide flow number alone does not determine intake availability; channel geometry, local level, temperature and licence conditions matter |
| **Serbian hydropower** | A major Danube hydropower plant reportedly operating at about 20% capacity | Regional drought reduced another source that might otherwise offset thermoelectric losses | Do not generalise this snapshot to all Serbian or Balkan generation |
| **Danube freight** | Cargo vessels carried roughly 50% less weight in affected reaches | Low water reduced logistics capacity at the same time energy systems were strained | Reduced river load does not directly quantify rail or road substitution capacity |
| **Hungarian balancing response** | Regional imports and renewables; public/industrial conservation; peak restrictions; electric freight-train limits; about 700 MW demand reduction reported for the preceding day | Demand flexibility and interconnection prevented a generation loss from becoming an immediate loss-of-load event | Avoid claiming that imports remove all risk: availability, price, congestion and neighbouring conditions remain time-dependent |

At Paks, the difference between approximately 2,000 MW and 240 MW is about **1.76 GW**, an 88% reduction relative to the cited normal output. This is a snapshot estimate, not an energy-loss total. The energy not produced depends on the full hourly outage/derating trajectory.

Paks usually supplies about half of Hungary’s domestic electricity generation and roughly one-third of consumption, so the lost output was nationally material ([IAEA Country Nuclear Power Profile: Hungary](https://cnpp.iaea.org/public/countries/HU/profile/highlights); [AP, 3 August 2026](https://apnews.com/article/danube-drought-energy-crisis-hungary-romania-serbia-229e089c30821889548354d7da289084)). Hungary’s response illustrates the correct system boundary: plant availability, national load, renewable output, storage/flexible generation, interconnectors and emergency demand response must be evaluated together.

### 7.2 Why a river can constrain a nuclear or thermal plant

~~~mermaid
flowchart LR
    LF["Low river level / flow"] --> IA["Intake access, pump head and available cooling flow"]
    HT["High river temperature"] --> CE["Lower condenser efficiency"]
    LF --> ED["Less dilution / ecological assimilative capacity"]
    HT --> TL["Discharge-temperature or downstream-temperature limit"]
    IA --> DR["Derating or controlled shutdown"]
    CE --> DR
    ED --> DR
    TL --> DR
    DR --> DH["Full-power heat rejection falls sharply"]
    DR --> DC["Decay heat remains"]
    DC --> SS["Safety heat sink + redundant/backup systems still required"]
~~~

Four mechanisms should be kept separate:

1. **Hydraulic intake constraint.** Low stage can reduce submergence, increase debris/sediment problems, affect pump head or leave too little reliable water at the intake. This is site- and design-specific.
2. **Thermal efficiency.** A steam-cycle plant rejects waste heat through its condenser. Warmer cooling water reduces the temperature gradient and can lower efficiency or achievable output.
3. **Environmental regulation.** A plant can be required to reduce output to keep river temperature or thermal discharge within ecological limits. MVM reported that when the Danube exceeded 25°C, compliance measurements were taken 500 m downstream and the receiving-water limit was 30°C; June reductions were made under these rules ([MVM, 29 June 2026](https://atomeromu.mvm.hu/hu-HU/Rolunk/Hirek/20260629_Uzemiesemeny)).
4. **Nuclear safety heat removal.** After fission stops, decay heat must still be removed. The required heat sink is much smaller than at full power but remains safety-critical and is supported by engineered redundancy, emergency systems and regulatory requirements. A controlled shutdown is a protective operating state, not evidence that these systems failed.

The same thermodynamic and environmental issues affect many river-cooled fossil and biomass steam plants; they are not unique to nuclear energy. Cooling design changes the water metric:

| Cooling configuration | Water withdrawal | Consumptive loss | Drought/heat trade-off |
|---|---:|---:|---|
| **Once-through river cooling** | High | Usually relatively low because most water is returned | Sensitive to intake level, available flow and thermal-discharge constraints |
| **Recirculating wet towers** | Lower | Higher fraction lost by evaporation | Reduces withdrawal but can increase consumption and still loses efficiency in hot weather |
| **Dry or hybrid cooling** | Very low water need | Low | Higher capital cost; lower efficiency/output penalty during very hot air temperatures |
| **Coastal cooling** | Large seawater access | Site-specific | Less river-flow exposure but vulnerable to coastal hazards, marine constraints and warm-water/ecological limits |

Nuclearelectrica reports licensed average process-water flow for Cernavodă’s two units of about 6.86 million m³/day (79.44 m³/s), with a licensed maximum of about 9.33 million m³/day (108 m³/s), and notes drought-related restrictions ([2024 sustainability report](https://nuclearelectrica.ro/ir/wp-content/uploads/sites/3/2025/05/SNN-Raport-de-sustenabilitate_2024_draft-de-lucru-FINAL-CLEAN-10.03-v3-FARA-WATERMARK_EN-2.pdf)). At the reported 1,500 m³/s Danube flow, these flows equal roughly 5.3% and 7.2%, respectively. **These are illustrative withdrawal/process-flow ratios, not consumptive-use shares and not proof of the shutdown mechanism.** Returned flow, local channel allocation, intake elevation, temperature and environmental requirements determine the actual constraint.

### 7.3 How the Hungarian event can affect other European countries

The transmission path is economic and operational before it is physical damage:

~~~mermaid
flowchart LR
    PK["~1.76 GW Paks output reduction"] --> HU["Hungarian net-load gap"]
    HU --> DR["Domestic demand response / redispatch"]
    HU --> IMP["Higher import requirement"]
    CN["Cernavodă Unit 1 offline"] --> RO["Romanian replacement need"]
    SH["Serbian hydro reduction"] --> RS["Serbian replacement need"]
    HEAT["Regional heat: higher cooling load"] --> HU
    HEAT --> RO
    HEAT --> RS
    IMP --> NET["Central and south-east European network"]
    RO --> NET
    RS --> NET
    NET --> EXP["More generation/export from neighbours where available"]
    NET --> CONG["Interconnector congestion / redispatch"]
    NET --> PR["Wholesale and balancing-price spillovers"]
    NET --> RES["Shared reserve activation"]
    CONG --> CURT["Industrial, transport or voluntary demand reduction"]
    LOW["Correlated drought or outages abroad"] --> EXP
    LOW --> CONG
~~~

Potentially affected countries include physically and commercially connected central and south-east European systems—Austria, Slovakia, Croatia, Slovenia, Romania, Serbia and, through the meshed grid and market coupling, a wider region. The size and direction of effect vary hourly. The defensible chain is:

- Hungary’s reduced production increases its net import requirement after domestic balancing actions.
- Additional imports use transmission capacity and cause exporters to dispatch marginal generation, storage or reserves.
- If Romania and Serbia simultaneously need replacement energy, available regional surplus and transfer headroom shrink.
- Congestion separates bidding zones; the effect can appear as higher prices or redispatch costs even while every customer remains supplied.
- If heat drives synchronous evening demand after solar output falls, the required ramp becomes steeper.
- A further generator, line or interconnector outage can then have greater marginal impact because reserves and transfer margins have already been used.

The EU Agency for the Cooperation of Energy Regulators has already identified limited cross-border capacity and insufficient flexible resources as contributors to south-east European evening price spikes, especially during the solar-downramp/high-demand period ([ACER cross-zonal capacity monitoring, 2026](https://www.acer.europa.eu/monitoring/MMR/crosszonal-electricity-trade-capacities-2026)). The Danube case is therefore a compound stress layered onto a known network condition.

ENTSO-E’s pre-season 2026 outlook found no general systemic adequacy risk for most of Europe, while noting residual risks in weakly connected areas ([ENTSO-E Summer Outlook, 29 May 2026](https://www.entsoe.eu/news/2026/05/29/entso-e-releases-2026-summer-outlook-report/)). That is not inconsistent with the August measures: adequacy can be preserved through imports, high-cost dispatch and demand response while a system still experiences material stress. **“No involuntary load shedding” is a vital outcome, but not a complete measure of climate resilience.**

### 7.4 A counterfactual stress test for the Danube case

Operators should replay the observed hourly weather, flows and outages under a set of controlled counterfactuals:

| Run | Change from observed case | Question answered |
|---|---|---|
| A | Observed 2026 conditions | What service, cost and reserve outcomes actually occurred? |
| B | Restore Paks to full availability | What was Paks’ marginal contribution to price, reserves, flows and curtailment? |
| C | Restore Paks and Cernavodă Unit 1 | How much came from correlated nuclear/cooling constraints? |
| D | Also restore Serbian hydro | What was the total hydrological generation component? |
| E | Observed generation but historical-normal temperature/load | How much came from heat-driven demand? |
| F | Observed case plus loss of the most critical interconnector or generator | Was N-1 security robust under compound conditions? |
| G | Observed case with reduced solar/wind or smoke/fire line outage | How close was the system to a higher-impact tail? |
| H | Observed case with earlier conservation and storage reservation | Which low-regret actions reduce expected unserved energy and cost? |

Outputs should include hourly flows, congestion rent, redispatch, reserve activation, storage state of charge, wholesale/balancing prices, emissions, industrial/transport curtailment, loss-of-load probability and energy not served. The comparison is more informative than attributing every market movement to Paks alone.

---

## 8. How to quantify whether hazards are occurring closer together

### 8.1 Start with an operational event catalogue

The answer is **yes, temporal convergence can be counted**, but only after defining an event in a way that matters to the service being protected. The minimum catalogue records:

| Field | Example | Why it matters |
|---|---|---|
| Hazard and variable | Heat: daily maximum temperature; drought: river discharge; fire weather: FWI | Avoids mixing fundamentally different event definitions |
| Spatial unit | Catchment, EFFIS cell, municipality, bidding zone, plant intake | Compounding is scale-dependent |
| Threshold | Local calendar-day 95th percentile; regulatory temperature limit; plant-specific intake level | Climate percentile and engineering limit answer different questions |
| Persistence | At least three hot days; five low-flow days; two extreme-FWI days | Prevents noisy single observations becoming events |
| Start/end and peak | UTC timestamps plus local operational day | Required to calculate overlap and lag; avoids daylight-saving errors |
| Severity/footprint | Degree-days, flow deficit, FWI-days, burned area | Two events with equal duration may impose very different demand |
| System state | Reservoir/tank storage, units/lines in maintenance, crews available | The same hazard has different impacts under different initial conditions |
| Impact/service | MW unavailable, L/s unmet, crew-hours, patients, outage-hours | Connects climate concurrence to consequence |
| Evidence status | Observed, modelled, operator-confirmed, provisional news | Prevents uncertain event data being treated as audited fact |

A reproducible indicator for hazard $h$, region $r$, time step $t$ is:

$$
I_{h,r}(t)
=\mathbf{1}\!\left\{
\begin{array}{l}
X_{h,r}(t)\ \mathrm{crosses\ threshold}\ u_{h,r}(t),\\
\mathrm{and\ the\ persistence\ rules\ are\ met}
\end{array}
\right\}.
$$

Thresholds should include two parallel views:

- **Climatological thresholds** such as a local seasonal 90th/95th percentile, useful for comparing regions and trends.
- **Impact or operating thresholds** such as a river stage, downstream temperature, hydrant residual pressure, FWI class, crew-utilisation level or grid reserve requirement, useful for decisions.

Using only percentiles can label an event “extreme” without infrastructure consequences. Using only fixed engineering thresholds can hide a changing climate distribution and can become obsolete after adaptation. Both are needed.

Events should be **declustered**: consecutive qualifying hours/days separated by less than a defined quiet interval are one episode. Otherwise a ten-day heatwave is counted as ten independent events and statistical significance is overstated.

### 8.2 Strict concurrency: are hazards active at the same time?

The instantaneous hazard count is:

$$
C_r(t)=\sum_{h=1}^{H} I_{h,r}(t).
$$

A $k$-fold compound state exists when $C_r(t)\ge k$. For a specified set of hazards $\mathcal H$, total overlap time is:

$$
T_{\cap,r}
=\sum_t
\left(\prod_{h\in\mathcal H} I_{h,r}(t)\right)\Delta t.
$$

For two event sets $A$ and $B$, the Jaccard overlap is:

$$
J(A,B)=\frac{\lvert A\cap B\rvert}{\lvert A\cup B\rvert}.
$$

Report at least: number of joint episodes, joint hours/days, maximum uninterrupted overlap, annual/seasonal trend and the proportion of each hazard’s duration that overlaps the other. A symmetric $J$ should be accompanied by directional conditional probabilities:

$$
P(B\mid A)=\frac{\lvert A\cap B\rvert}{\lvert A\rvert},
\qquad
P(A\mid B)=\frac{\lvert A\cap B\rvert}{\lvert B\rvert}.
$$

The distinction is useful: nearly every very-low-flow day might occur during heat, while only a small share of all hot days have very low flow.

### 8.3 Temporal proximity: do impacts overlap before recovery?

Exact simultaneity is too restrictive for systems with memory. For event $a$ ending at $e_a$ and event $b$ starting at $s_b$, define the non-overlap gap:

$$
g_{a\rightarrow b}=\max\!\left(0,s_b-e_a\right).
$$

The pair is operationally compound when:

$$
g_{a\rightarrow b}\le \tau_{a\rightarrow b}.
$$

where $\tau$ is a pre-declared impact/recovery-memory window. Direction matters: drought before heat can dry fuel, whereas heat followed by drought may encode a different process. A closeness score is:

$$
K_{a\rightarrow b}
=\max\!\left(
0,\,
1-\frac{g_{a\rightarrow b}}{\tau_{a\rightarrow b}}
\right).
$$

with $K=1$ for overlap and $K=0$ once the recovery window has elapsed.

~~~mermaid
timeline
    title Why event separation must be compared with system memory
    Day 0 to 10 : Heatwave and high electricity demand
    Day 5 to 25 : Very low river flow and warm cooling water
    Day 8 to 18 : Extreme fire weather and multiple incidents
    Day 10 to 28 : Paks/Cernavodă-related generation replacement and reserve use
    Day 18 to 35 : Crew rest, aircraft maintenance and tank replenishment
    Day 30 onward : Burned-catchment contamination/debris sensitivity persists
~~~

The dates in this diagram are illustrative, not a reconstruction of 2026. It shows why heat and fire can stop overlapping meteorologically while their infrastructure impacts continue to interact.

#### Choosing the window $\tau$

Do not select $\tau$ because it maximises a result. Derive it from process knowledge and test a range:

| System memory | Plausible order of magnitude for sensitivity analysis | Empirical basis to estimate locally |
|---|---|---|
| Acute heat exposure and grid balancing | Hours to several days | Hourly load, reserves, hospital calls and temperature–response curves |
| Crew rest, aircraft turnaround and initial-attack redeployment | Hours to days | Duty records, travel, maintenance and mobilisation logs |
| Municipal tank refill, treatment recovery, emergency-fuel replenishment | Hours to days | SCADA, tank/pump curves, fuel contracts and outage exercises |
| Reservoir drawdown and river/groundwater drought | Weeks to seasons | Hydrological recession and storage trajectories |
| Soil and dead/live-fuel moisture memory | Days to seasons | Fuel-moisture observations and region/season-specific precondition studies |
| Power-unit outage, planned maintenance and reserve replenishment | Days to months | REMIT/operator outage records and maintenance schedules |
| Burned-catchment erosion and raw-water-quality sensitivity | Months to years | Burn severity, rainfall, sediment/turbidity and treatment records |

These are not universal safety standards. A named operator and service owner should validate each window.

#### Event coincidence analysis

The directed coincidence rate is:

$$
r_{A\rightarrow B}(\tau)
=\frac{1}{N_A}
\sum_{a\in A}
\mathbf{1}\!\left\{
\exists\,b\in B:\ 0\le s_b-e_a\le\tau
\right\}.
$$

Event coincidence analysis can identify direction, lag and changes through time ([Donges et al., *European Physical Journal Special Topics*, 2016 preprint](https://arxiv.org/abs/1508.03534)). Report both trigger and precursor rates, because many $A$ events may be followed by $B$, while they account for only a small share of all $B$ events.

Declare the matching rule as well: nearest subsequent event, any event in the window, or a one-to-one assignment. Otherwise, one long drought can be matched repeatedly to many heat/fire episodes and the result may answer a different question than intended.

To test whether hazards are **getting closer**, calculate by decade or rolling window:

- median and lower quantiles of $g_{A\rightarrow B}$;
- fraction of pairs with $g\le\tau$;
- event-coincidence rate and maximum annual joint count;
- time from one service’s recovery to the next demand peak;
- a trend in the full gap distribution, not just the mean.

Use Theil–Sen/quantile regression or a survival/time-to-event model, with uncertainty from block bootstrap. A decreasing median gap is not sufficient if event frequencies changed: model the rate and separation jointly.

### 8.4 The counterfactual is essential

Heat, drought and fire weather all have strong seasonality and persistence. Randomly shuffling individual days would destroy that structure and make ordinary summer clustering look extraordinary. A null model should preserve, as appropriate:

- each variable’s seasonal cycle;
- serial autocorrelation and event duration;
- long-term trend or analyse detrended anomalies separately;
- missing-data pattern;
- spatial correlation when testing temporal dependence, or temporal structure when testing spatial dependence.

Useful nulls include year/block permutation, circular seasonal shifts, phase-randomised surrogates and model-based simulations from a fitted nonstationary multivariate distribution. State precisely what dependence is removed. A p-value from a shuffled catalogue does not show physical causality; it shows that the measured concurrence is inconsistent with that chosen independence structure.

Multiple thresholds, regions, hazards and lags create multiple-testing risk. Pre-register primary definitions where possible, control false discovery or emphasise effect size and uncertainty rather than selecting only significant combinations.

### 8.5 Spatial concurrence: are multiple regions demanding the same resource?

For a gridded hazard such as extreme FWI, calculate affected area:

$$
A_h(t)=\sum_r a_r I_{h,r}(t).
$$

and the number of countries, civil-protection regions or electricity zones above threshold. A resource-weighted version is more decision-relevant:

$$
A_h^{(w)}(t)=\sum_r w_r a_r I_{h,r}(t).
$$

where $w_r$ represents exposed population, expected incident demand, interconnector criticality or scarcity of local response capacity. Keep the weight visible; an area-only metric can overemphasise sparsely populated land, while a population-only metric can omit ecological and transmission-corridor risk.

Gauthier and Bevacqua’s European analysis is an instructive implementation: they compared observed spatially correlated fire-weather fields with spatially shuffled counterparts and found that a day with at least 13% of Europe under extreme FWI was 56 times as likely under the observed dependence structure. The operational extension is to translate affected area into a joint distribution of fire starts, escaped fires, aircraft requests and travel times.

For cross-border energy, replace geographic area with a network metric:

$$
N_{\mathrm{import\text{-}stressed}}(t)
=\sum_z
\mathbf{1}\!\left\{
R_z^{\mathrm{import}}(t)>H_z^{\mathrm{import}}(t)
\right\}.
$$

Here $R_z^{\mathrm{import}}(t)$ is zone $z$'s net import requirement and $H_z^{\mathrm{import}}(t)$ is its available import headroom. Simulate flows on the actual flow-based transmission domain. Neighbouring countries’ energy balances cannot be added as if interconnector constraints did not exist.

### 8.6 Joint probability: AND, OR and conditional return periods

For hazards $X$ and $Y$, three probabilities answer different questions:

- **AND:** $P(X>x, Y>y)$—both thresholds exceeded, useful for strict compounding.
- **OR:** $P(X>x \;\text{or}\; Y>y)$—at least one threatens a shared asset.
- **Conditional:** $P(Y>y\mid X>x)$—how one hazard changes the chance of another.

Their return periods are not interchangeable. Fit dependence with copulas, multivariate peaks-over-threshold models, spatial extremes or conditional extremes where data support them. Climate nonstationarity can enter marginal parameters and dependence as functions of global mean temperature, circulation indices, soil moisture or time. Short observational records make very long joint return periods unstable; large climate-model ensembles and physically plausible storylines should supplement rather than disguise that uncertainty.

Bias correction of climate simulations must preserve cross-variable, temporal and spatial dependence. Correcting temperature, rainfall, wind and humidity independently can create impossible compound-event combinations or erase synchrony.

### 8.7 Recovery and service loss: when has the first event really ended?

Asset repair is not the same as service recovery. For service $s(t)$ relative to a baseline $s_0(t)$, calculate the resilience deficit:

$$
R_s
=\int_{t_0}^{t_1}
\left[
1-\min\!\left(1,\frac{s(t)}{s_0(t)}\right)
\right]\,dt.
$$

Report the minimum service level, time to initial restoration, time to full recovery and the population or critical customers affected. Examples include customer-hours without power, population-hours without safe water, patient-hours above safe indoor temperature and train-tonne-hours unavailable.

Two events are impact-compound if the second begins before service, reserves, staff readiness or environmental capacity has recovered—even when their meteorological footprints do not overlap. This definition is often more useful for infrastructure planning than a fixed meteorological lag.

### 8.8 A practical metric set for Europe

| Question | Primary metric | Companion metric | Common mistake avoided |
|---|---|---|---|
| Are heat, low flow and fire weather overlapping? | Joint episode count and $T_\cap$ | $P(B\mid A)$, maximum duration, severity integral | Counting each day as an independent event |
| Are different hazards getting closer? | Inter-event gap distribution and fraction $g\le\tau$ | Directional coincidence rate with block-bootstrap null | Choosing a lag after looking at results |
| Is the season moving? | Onset, cessation, length and outside-roster fraction $M$ | Longest recovery window; latitude/elevation shift | Inferring change from one record year |
| Are fires becoming more simultaneous? | Max affected area/country count | Resource-weighted synchrony; spatial-correlation amplification | Treating national incidents as independent |
| Is water adequate for firefighting? | Pressure-dependent unmet L/s or delivered m³/h | Tank trajectory, refill turnaround, source/access closure | Using annual basin volume alone |
| Are responders saturated? | Qualified demand/available crew-hours; queue $\rho$ | Travel, fatigue, maintenance and waiting-time distribution | Equating nominal headcount with effective capacity |
| Is the grid stressed? | Hourly firm margin and import headroom | LOLE, expected energy not served, reserves, congestion, price | Treating installed MW as available energy |
| Did hazards amplify one another? | Factorial interaction $\mathcal I_{AB}$ | Service-specific amplification factor and Shapley contributions | Calling all co-occurrence “synergy” |
| Has infrastructure recovered? | Service-deficit integral $R_s$ | Time to partial/full restoration; critical users affected | Closing the event when weather or fire ends |

### 8.9 Minimum reproducible workflow

1. Declare the service decision: for example, “Can the Danube power region preserve supply and reserves during simultaneous low flow and heat?”
2. Fix spatial units, time resolution, season, thresholds, persistence and declustering rules before analysing trends.
3. Build a versioned event table with start/end/severity, source and quality flag.
4. Join hazard events to time-varying infrastructure states—maintenance, storage, crew rosters, network topology and demand.
5. Compute strict overlap, directed gaps, seasonal mismatch and spatial synchrony.
6. Compare with a null preserving seasonality and autocorrelation; quantify uncertainty and threshold sensitivity.
7. Run process/network models to translate coincidence into physical service outcomes.
8. Use factorial counterfactuals to isolate interactions and adaptation benefits.
9. Validate hindcasts against observed outages, fire deployments, water-pressure/treatment events and market response.
10. Publish definitions, code/version, missing-data treatment and a machine-readable event catalogue, while aggregating security-sensitive infrastructure details.

---

## 9. Modelling architecture: from climate fields to cascading service risk

### 9.1 A five-layer model stack

~~~mermaid
flowchart TD
    O["Observations and reanalysis<br/>weather, soil, snow, rivers, fire, smoke"] --> H["Layer 1: Hazard-event catalogue<br/>thresholds, duration, footprint, sequence"]
    C["Climate ensembles / storylines"] --> H
    H --> J["Layer 2: Joint-hazard model<br/>copulas, conditional extremes, event coincidence, spatial synchrony"]
    AS["Asset and network state<br/>plants, pipes, grid, roads, telecom, hospitals"] --> P["Layer 3: Process models<br/>hydrology, fuels/fire, hydraulics, plant cooling, demand"]
    J --> P
    P --> N["Layer 4: Interdependent-network simulation<br/>power-water-transport-telecom-health-civil protection"]
    R["Resource calendars<br/>crews, aircraft, storage, maintenance, reserves"] --> N
    N --> S["Service outcomes<br/>unmet water, EENS, delays, outage-hours, health, cost"]
    S --> CF["Layer 5: Counterfactuals and adaptation portfolios<br/>factorial tests, attribution, robust decisions"]
    CF --> D["Triggers, investments and exercises"]
    D --> AS
    D --> R
~~~

No single model should try to represent all layers at maximum detail. The value comes from consistent time stamps, boundary conditions and service outputs. For example, a hydrological ensemble supplies river level/temperature to a plant-availability model; that model supplies hourly deratings to a unit-commitment and flow-based grid model; resulting local outages feed pump, telecom and hospital models; response demand enters a crew/aircraft queue.

### 9.2 Recommended methods by question

| Research or planning question | Suitable methods | Key advance over a single-hazard map |
|---|---|---|
| How does warming alter hot–dry dependence? | Nonstationary copulas, conditional extremes, large ensembles, causal/physical diagnostics | Allows dependence and marginal distributions to change |
| What preconditions a European fire? | Multi-timescale SPEI/soil/fuel moisture, VPD, antecedent snow/rain/vegetation, explainable ML constrained by mechanism | Represents wet-to-dry fuel growth and region-specific lead time |
| Where are mutual-aid requests simultaneous? | Spatial extreme models, event synchronisation, correlated ignition/escape model, resource-location optimisation | Preserves continental weather correlation and travel |
| Can river-cooled generation and grid demand be balanced? | Catchment hydrology + water temperature + plant physics/licences + chronological unit commitment/dispatch + flow-based grid | Couples climate supply loss, demand, imports and regulation |
| Will hydrant/fire water be delivered? | Pressure-driven extended-period hydraulic model + pump/feeder failures + stochastic fire-flow nodes | Represents pressure, tank depletion and electricity dependencies |
| How do cascades propagate? | Network-of-networks, system dynamics, Bayesian networks, agent-based response/evacuation, co-simulation | Allows service loss to become a driver elsewhere |
| Which adaptation is robust? | Stress-test storylines, robust decision-making, dynamic adaptive pathways, multi-objective optimisation | Evaluates portfolios across deep uncertainty and distributional outcomes |

Temporally compounding energy drought deserves special treatment. Van der Most and colleagues used about 1,600 simulated years per country for five European systems and showed that hydropower changes the temporal clustering of energy-drought risk ([*Nature Energy*, 2024](https://www.nature.com/articles/s41560-024-01640-5)). The planning lesson is that storage and hydro cannot be represented by independent average capacity factors; sequence and state of charge/storage matter.

### 9.3 Data that can support a European implementation

| Data layer | European source | Use | Important caveat |
|---|---|---|---|
| Weather/reanalysis and climate | Copernicus Climate Change Service ERA5/ERA5-Land; E-OBS; national services; EURO-CORDEX/CMIP ensembles | Heat, humidity, wind, precipitation, snow, attribution/projection | Reanalysis/model resolution may miss local wind, convection and urban heat |
| Drought/river forecasting | [European Drought Observatory](https://joint-research-centre.ec.europa.eu/european-and-global-drought-observatories/current-drought-situation-europe_en); [EFAS](https://european-flood.emergency.copernicus.eu/react/european-flood-awareness-system-efas); national gauges | Soil moisture, low flow, drought indicators, forecast ensembles | Check model/gauge bias, reservoir regulation and local channel geometry |
| Fire weather and burned area | [EFFIS data and services](https://forest-fire.emergency.copernicus.eu/applications/data-and-services); national incident systems; Sentinel | FWI components, active fires, perimeter, burned area | FWI is potential, not fire; reporting/satellite detection changes over time |
| Water abstraction and quality | [EEA water abstraction](https://www.eea.europa.eu/en/analysis/indicators/water-abstraction-by-source-and/water-abstraction-by-source); basin authorities; utilities | Competing demand, source/treatment/distribution performance | Annual national data are too coarse for emergency hydraulics; withdrawal ≠ consumption |
| Electricity | [ENTSO-E Transparency Platform](https://www.entsoe.eu/data/transparency-platform/); ERAA; REMIT; TSOs; generators/regulators | Load, generation, unit unavailability, flows, reserves, prices | Data gaps/revisions; market zones are not physical nodes; security constraints limit detail |
| Nuclear operation and water | Plant operators, environmental agencies and nuclear regulators; IAEA PRIS/CNPP | Derating mechanism, intake/discharge thresholds, availability and safety context | Regulatory and production data must not be conflated; site designs differ |
| Response resources | EU Emergency Response Coordination Centre/UCPM; national fire services; aviation logs | Requests, deployments, travel, mission hours, duty/rest, queueing | Dispatch count is not effective suppression; records may not be harmonised |
| Infrastructure and exposure | Operators; Member State CER assessments; OpenStreetMap/Copernicus; Eurostat | Dependency topology, critical users, population/economic exposure | Detailed topology is security-sensitive and often incomplete |
| Health and workforce | EuroMOMO, national health/occupational systems, air-quality networks and Copernicus Atmosphere Service | Heat/smoke outcomes, staff absence and exposure | Mortality attribution has lags; smoke source apportionment and exposure vary |

All event times should be retained in UTC with a local-time field. Hourly joins across power markets, river observations and incident logs are vulnerable to daylight-saving changes, reporting lags and retrospective revisions. Maintain raw, quality-controlled and analysis-ready layers separately.

### 9.4 Validation and uncertainty

Validation must operate at each link:

- **Hazard:** reproduce observed heat, flow, fuel moisture, FWI, wind and spatial dependence—not just marginal means.
- **Component:** compare predicted deratings, pump performance, line outages and treatment limits with operator records.
- **Network:** hindcast flows, pressure, reserves, congestion, restoration and response queues.
- **Impact:** compare unserved services, delay, health burden and cost, recognising reporting bias.
- **Decision:** test whether an alert would have led to a feasible action with sufficient lead time.

Propagate ensembles through the chain. Avoid multiplying point estimates of hazard, failure and cascade probability as though independent. Report parameter, scenario, model-structure and deep uncertainty separately. For rare compound events, calibrated storylines can be more decision-useful than a false-precision return period.

---

## 10. European stress tests and decision triggers

### 10.1 A minimum compound-event scenario set

| Storyline | Hazard sequence and infrastructure state | Primary systems tested | Decision-relevant outputs |
|---|---|---|---|
| **Observed 2026 Danube replay** | Observed heat, flow, temperature, Paks/Cernavodă/hydro availability, demand and network state | Nuclear/thermal, hydro, grid, freight and river ecology | Plant MW/MWh loss, import flows/headroom, reserves, congestion, prices, transport curtailment and emissions |
| **Danube plus regional evening scarcity** | 2026 low flow + three-day heatwave + low wind + solar evening ramp + one critical interconnector unavailable | Central/south-east European adequacy | LOLE/EENS, N-1 compliance, storage depletion, reserve sharing, critical-load curtailment |
| **Synchronous west–south-east fire demand** | France/Spain and Greece/Balkans request aviation and crews in the same 72 hours | UCPM/rescEU and national civil protection | Queue and mobilisation time, uncovered incidents, duty/rest compliance, mission-hour shortfall |
| **Early spring fire season** | Extreme fire weather begins 6–10 weeks before full roster while aircraft undergo maintenance and reservoirs have not been operationally allocated for fire | Fire services, aviation, water, tourism/land management | Outside-roster hazard days, containment probability, maintenance deferral and refill logistics |
| **Wildland–urban fire plus utility outage** | Heatwave peak demand + multiple ignitions + substation/feeder loss + pump and telecom dependence + one evacuation road cut | Distribution water/power, telecom, emergency health and transport | Pressure deficit, population outage-hours, warning coverage, evacuation time, backup runtime and fire spread |
| **Fire-to-intense-rain sequence** | Severe burn in a drinking-water catchment followed weeks later by short-duration extreme rainfall | Water treatment, reservoirs, roads/rail and health | Turbidity/sediment load, treatment exceedance, alternative-source days, debris-flow closures and recovery cost |
| **Long season/no recovery** | Spring fire wave, summer heat–drought and autumn fires separated by intervals shorter than crew/fleet/ecosystem recovery | Human resources, maintenance, finance and mutual aid | Cumulative qualified-hour deficit, fatigue/near misses, deferred maintenance, attrition and budget depletion |

Each storyline should be run with adaptations switched on and off, and with at least one plausible “failure of the backup”—for example a generator that cannot be refuelled, an interconnector unavailable, a scoop site closed by wind, or a communication route lost. This tests independence claims embedded in resilience plans.

### 10.2 A shared operating dashboard

A European or basin situation room does not need one synthetic red–amber–green score. It needs a small set of linked trajectories:

| Domain | Current state | 3–14 day forecast/ensemble | Trigger example |
|---|---|---|---|
| Heat/fire weather | Percentile, FWI components, wind, fuel moisture and active incidents | Probability, duration and spatial footprint | Joint extreme-fire-weather area and expected initial-attack demand exceed available response |
| Hydrology/water | River level/flow/temp, reservoir and groundwater, treatment/tank storage | Low-flow and temperature ensemble; withdrawals/releases | Plant or intake margin crosses operator-defined lead-time threshold; tank cannot recover before peak demand |
| Electricity | Unit availability, load, renewables, storage, reserves and flows | Chronological adequacy and net-load forecast | Firm margin or import headroom below reserve/N-1 requirement in several connected zones |
| Response | Qualified crews, aircraft by type, duty/rest, maintenance and requests | Incident-arrival and mission-window forecast | Queue utilisation or uncovered-region probability above agreed limit |
| Health/critical users | Heat/smoke exposure, hospital demand, care facilities and outages | Heat-health and smoke ensemble | Backup power/water runtime shorter than forecast restoration; surge capacity exceeded |
| Recovery | Repairs, replenishment, burned catchments and deferred work | Time-to-recovery distribution and rainfall thresholds | Next hazard’s probability rises before service/readiness recovers |

Numerical triggers must be operator- and jurisdiction-specific. The important design rules are: use forecasts probabilistically; show dependencies and forecast age; display both demand and effective capacity; and attach a pre-agreed action to every trigger.

---

## 11. What Europe should do

### 11.1 Immediate operational priorities

1. **Maintain a Danube water–energy common operating picture.** Basin authorities, TSOs, plant operators, regulators and civil protection should share hourly river level/flow/temperature, plant availability, hydro storage/output, demand, imports, reserve headroom and navigation constraints. Public communication should distinguish environmental derating, controlled shutdown and nuclear safety.
2. **Protect critical water and power services before general curtailment.** Map hospitals, care homes, drinking-water pumps/treatment, telecoms, shelters and emergency bases to their feeders, backup runtime, fuel routes and minimum water requirements. Test islanded/manual operation.
3. **Pre-position against the forecast portfolio, not yesterday’s incident map.** Allocate crews, aircraft and mobile water based on forecast spatial concurrence, travel and safe mission windows; retain a regional reserve for new ignitions rather than committing every asset.
4. **Use early, targeted demand flexibility.** Voluntary conservation, industrial contracts, storage scheduling and transport measures can protect reserves, but quantify service/economic impacts and avoid shifting risk to healthcare, water or evacuation logistics.
5. **Track responder safety as a capacity limit.** Enforce rest and heat/smoke protections, monitor qualified—not nominal—hours and plan relief rotations across a longer season.
6. **Prepare for the next hazard now.** Map severe burn areas, protect intakes, stage turbidity monitoring and treatment chemicals, inspect culverts/slopes and establish rainfall/debris-flow triggers before storms arrive.

### 11.2 Measures for the next one to three years

| Actor | Priority action | Measure of completion |
|---|---|---|
| **National governments/CER authorities** | Require multi-sector compound stress tests and publish aggregate findings/action plans | All critical sectors tested against common storylines; dependencies and funded remedies registered |
| **TSOs/DSOs and energy regulators** | Add low/warm-water correlated unit outages, wildfire corridors, heat demand and import correlation to adequacy/network assessments | Chronological, flow-constrained LOLE/EENS and N-1 results with adaptation cases |
| **Nuclear/thermal operators and basin regulators** | Update site-specific climate, intake, discharge and alternative-cooling assessments; coordinate environmental and supply-security triggers | Audited margins across flow/temperature ensembles; clear rule for temporary exemptions and ecological monitoring |
| **Water utilities/fire services** | Run pressure-driven multiple-fire-flow models with feeder/pipe failures; verify field flow and alternative refill points | Unmet flow/pressure quantified; mobile storage, generators and source access exercised |
| **Civil protection/UCPM** | Optimise base/pre-positioning and mutual aid under correlated demand; share interoperable deployment and mission data | Response-time and uncovered-demand distributions improve under multi-country stress tests |
| **Health/social care** | Combine heat, smoke, evacuation and utility-outage plans; identify medically dependent households | Facilities maintain safe indoor conditions and water/energy service through tested outage duration |
| **Transport/telecom operators** | Map cross-sector dependencies and common corridors; extend diverse backup and restoration access | Critical nodes survive loss of primary feeder/backhaul/access route for required duration |
| **Research/data agencies** | Create a versioned European compound-event and service-impact catalogue | Reproducible event definitions, quality flags and APIs spanning hazards, infrastructure states and outcomes |

### 11.3 Structural adaptation to 2030 and beyond

- **Reduce the common-mode electricity risk:** diversify flexibility by technology, geography and timescale; expand efficient interconnection where robust; strengthen grid corridors and distribution systems against heat/fire; deploy storage and demand response; and reduce cooling demand through building efficiency and passive cooling.
- **Adapt cooling-water systems site by site:** options include intake modification, improved heat exchangers, wet/dry hybrid cooling, reclaimed water, operational flexibility and better forecasting. Evaluate energy penalty, water consumption, ecological impact, cost and new hazards; no cooling technology is universally superior.
- **Build basin-level water resilience:** integrate municipal, agricultural, ecological, navigation, energy and firefighting needs; reduce leakage and inefficient demand; protect recharge/catchments; and use drought allocations that remain workable under simultaneous heat and fire.
- **Create fire-resilient landscapes and settlements:** fuel treatment suited to ecology, prescribed fire where safe, ignition prevention, defensible space, building codes/retrofits and evacuation/access planning. Suppression capacity alone cannot offset continually rising exposure and extreme fire weather.
- **Make seasonal institutions adaptive:** contracts, rosters, maintenance and cross-border fleet movement should respond to forecast risk and observed shifts rather than fixed dates. Protect a genuine recovery and training period.
- **Design for graceful degradation:** critical services should retain minimum function under loss of one feeder, intake, communication route, transport corridor or external supplier, with manual fallback and tested restoration priorities.

### 11.4 Trade-offs that must remain visible

| Adaptation | Benefit | Possible trade-off or maladaptation | Safeguard |
|---|---|---|---|
| Temporary relaxation of thermal-discharge limits | Preserves electricity during acute scarcity | Adds heat stress to aquatic ecosystems during low/warm flow | Time-limited, transparent threshold, ecological monitoring, cumulative-basin assessment and demand alternatives |
| Wet cooling towers | Reduces river withdrawal and discharge-temperature exposure | Increases evaporative consumption; plume and hot-air efficiency effects | Basin water budget using consumption and seasonal scarcity, not annual withdrawal alone |
| More reservoirs/storage | Buffers drought and supports multiple uses | Ecological/social impacts, evaporation, sediment, competing operating objectives | Basin-wide multi-objective appraisal and climate-robust operating rules |
| More firefighting aircraft | Improves rapid attack in suitable conditions | High cost; weather/visibility limits; possible diversion from prevention and ground capacity | Measure effective mission outcomes; balance prevention, ground crews, water logistics and aviation |
| More interconnection/import reliance | Shares diversity and reserves | Correlated regional scarcity and congestion can transmit prices/stress | Flow-based stress tests, domestic flexibility and transparent reserve-sharing rules |
| Preventive grid disconnection | Reduces ignition/electrocution risk | Removes power from pumps, telecoms, cooling and medical equipment | Sectionalisation, targeted switching, microgrids/backup and critical-customer support |
| Blanket water restriction | Conserves source volume | Can impair hygiene, cooling, vulnerable households or firefighting preparation | Tiered allocation by essential service, equity and local hydraulic need |

---

## 12. Evidence confidence, interpretation and remaining research gaps

### 12.1 Confidence register

| Conclusion | Confidence | Basis |
|---|---|---|
| European warming intensifies heat and atmospheric evaporative demand, strengthening many hot–dry/fire-weather conditions | **High** | Physical mechanism, observations, assessments and multiple attribution studies |
| Antecedent controls and lead times differ markedly by European region and season | **High** | Peer-reviewed multi-region process analysis; physically consistent |
| Spatially synchronous extreme fire weather is materially more likely because European weather fields are correlated, and warming has increased its footprint | **Medium–high** | Peer-reviewed spatial analysis; threshold and model choices remain important |
| European fire-weather seasons will generally lengthen with additional warming | **High for direction; medium for local magnitude** | Multi-model projections; local ignitions, fuels and management govern actual fire |
| The 2026 drought/fire-weather likelihood and intensity ratios reported here | **Provisional** | Rapid attribution, not yet peer-reviewed; useful but subject to revision |
| Low/warm Danube conditions contributed to major Paks/Cernavodă/hydropower constraints by the cutoff | **High for operational occurrence; mechanism detail site-specific** | Operator/regulator notices and contemporaneous reporting |
| Paks had completely shut by 3 August | **False at cutoff** | Output was about 240 MW and complete shutdown had temporarily been avoided |
| Paks reductions necessarily caused blackouts elsewhere in Europe | **Unsupported** | Cross-border effects require hourly counterfactual network/market analysis; imports and demand response preserved balance at cutoff |
| Compound hazards magnify service loss beyond additive single-hazard loss | **Mechanistically strong; magnitude case-specific** | Network/queue/nonlinear process theory; requires factorial simulation or empirical attribution per system |
| Hazards are “getting closer” everywhere in Europe | **Not yet a defensible blanket claim** | Must be tested by region, hazard definition, lag and system memory with season-preserving nulls |

### 12.2 Research gaps with the highest decision value

1. **Open, harmonised impact catalogues:** Europe has strong hazard data but sparse interoperable records linking exact events to plant derating, water pressure, treatment exceedance, crew/aircraft use, telecom loss and health-service outcomes.
2. **Operational water for fire:** basin models, municipal hydraulics and wildfire aviation logistics are rarely joined, and proprietary/security constraints limit validation.
3. **Effective human capacity:** duty/rest, qualification, travel, heat/smoke exposure, fatigue and maintenance data are needed to replace nominal counts.
4. **Cross-border multi-sector counterfactuals:** quantify how much the 2026 Danube constraints altered flows, prices, reserves, emissions, freight and curtailment in each country while controlling for load and renewables.
5. **Changing dependence:** determine whether climate change alters not only marginal heat/drought/fire-weather severity but also their temporal and spatial dependence, including circulation-regime uncertainty.
6. **Seasonal institutional mismatch:** link changing hazard onset/cessation to actual contracts, maintenance, prescribed-burning windows, tourism and reservoir rules.
7. **Post-fire European water impacts:** build catchment-to-treatment datasets across Mediterranean, Alpine and northern regimes, including multi-year recovery.
8. **Distributional resilience:** measure who loses water, power, mobility, cooling and clean air, not only aggregate economic cost.

### 12.3 Interpretation rules

- **FWI or DSR is fire weather, not a fire forecast or damage estimate.** Ignition, vegetation, suppression, exposure and vulnerability remain necessary.
- **Burned area is not the whole impact.** Smoke, mortality, critical habitat, evacuation and infrastructure can be severe in a smaller footprint.
- **Withdrawal is not consumption.** Record return flow, temperature and timing.
- **Derating/shutdown is not a safety failure.** Separate production, environmental compliance and safety-system status.
- **Interconnection is not unlimited capacity.** Use a chronological flow-based network model.
- **Coincidence is not causation or synergy.** Demonstrate physical linkage or estimate an interaction with counterfactuals.
- **Historical return periods are not automatically stationary.** State baseline period, covariates and warming level.
- **Current-event values are snapshots.** Update the catalogue as operators and authorities publish final data.

---

## 13. Selected evidence and sources

### Peer-reviewed compound-event, fire and energy research

- [Zscheischler et al., “A typology of compound weather and climate events,” *Nature Reviews Earth & Environment* (2020)](https://www.nature.com/articles/s43017-020-0060-z) — framework for multivariate, preconditioned, temporal and spatial compounding.
- [Miller, Touma & Brunner, “Compounding preconditions of wildfires vary in time and space within Europe,” *Communications Earth & Environment* (2025)](https://www.nature.com/articles/s43247-025-02955-1) — regional and seasonal lead-time analysis.
- [Gauthier & Bevacqua, European synchronous fire-weather analysis, *npj Natural Hazards* (2026)](https://www.nature.com/articles/s44304-026-00201-y) — spatial dependence and climate contribution to concurrent extreme FWI.
- [El Garroussi et al., European fire-weather-season projections, *npj Climate and Atmospheric Science* (2024)](https://www.nature.com/articles/s41612-024-00575-8) — changes in season length and assistance needs.
- [Böhnisch et al., European compound drought–heat hotspots, *Earth’s Future* (2024)](https://doi.org/10.1029/2024EF004916) — emerging regional risk at higher warming levels.
- [van der Most et al., “Temporally compounding energy droughts in European electricity systems with hydropower,” *Nature Energy* (2024)](https://www.nature.com/articles/s41560-024-01640-5) — sequence, storage and energy drought.
- [Behrens et al., “Climate change and the vulnerability of electricity generation to water stress in the European Union,” *Nature Energy* (2017)](https://doi.org/10.1038/nenergy.2017.114) — basin-scale thermal-generation water exposure.
- [Byers et al., coupled hydroclimate–water–power-market modelling for Great Britain, *Nature Communications* (2020)](https://www.nature.com/articles/s41467-020-16012-2) — chronological translation of water scarcity into capacity and price effects.
- [Donges et al., event coincidence analysis methodology (2016 preprint)](https://arxiv.org/abs/1508.03534) — lagged, directional event relationships and significance testing.

### European assessments, monitoring and policy

- [European Environment Agency, European Climate Risk Assessment](https://www.eea.europa.eu/en/analysis/publications/european-climate-risk-assessment) — 36 systemic European climate risks.
- [JRC, European Drought Risk Atlas](https://publications.jrc.ec.europa.eu/repository/handle/JRC135215) — interconnected drought consequences and loss modelling.
- [European Drought Observatory, current drought situation](https://joint-research-centre.ec.europa.eu/european-and-global-drought-observatories/current-drought-situation-europe_en) — monitored 2026 drought conditions and Low-Flow Index.
- [JRC, 2025 EU wildfire-season assessment](https://joint-research-centre.ec.europa.eu/jrc-news-and-updates/2025-was-eus-most-destructive-wildfire-season-record-2026-03-31_en) — burned area, early season and simultaneous fires.
- [EFFIS data and services](https://forest-fire.emergency.copernicus.eu/applications/data-and-services) and [EFAS](https://european-flood.emergency.copernicus.eu/react/european-flood-awareness-system-efas) — fire-weather/burned-area and hydrological monitoring.
- [Directive (EU) 2022/2557 on the resilience of critical entities](https://eur-lex.europa.eu/eli/dir/2022/2557/oj/eng) — all-hazards and cross-sector resilience obligations.
- [ENTSO-E 2026 Summer Outlook](https://www.entsoe.eu/news/2026/05/29/entso-e-releases-2026-summer-outlook-report/), [European Resource Adequacy Assessment](https://www.entsoe.eu/eraa/) and [Transparency Platform](https://www.entsoe.eu/data/transparency-platform/) — seasonal and long-term adequacy and operational data.
- [ACER cross-zonal electricity trade-capacity monitoring (2026)](https://www.acer.europa.eu/monitoring/MMR/crosszonal-electricity-trade-capacities-2026) — south-east European flexibility, price and interconnector context.
- [EU-OSHA, climate change and occupational safety and health](https://osha.europa.eu/en/themes/climate-change-and-occupational-safety-and-health) — heat/smoke and emergency-worker risks.

### 2026 operator, regulator and current-event evidence

- [MVM Paks, low Danube level and Unit 1 reduction, 27 July](https://atomeromu.mvm.hu/hu-HU/Rolunk/Hirek/20260727_vizallas); [thermal-discharge conditions, 29 June](https://atomeromu.mvm.hu/hu-HU/Rolunk/Hirek/20260629_Uzemiesemeny) — first-party plant notices.
- [Hungarian Atomic Energy Authority, 19 July](https://www.haea.hu/web/v3/OAHPortal.nsf/web?OpenAgent=&article=news&uid=5E765B6E99EE31E1C1258E39005134F4) — safety context for temperature-related derating.
- [Bucharest Stock Exchange/Nuclearelectrica notice, Cernavodă Unit 1 controlled shutdown](https://m.bvb.ro/FinancialInstruments/SelectedData/NewsItem/SNN-Oprirea-controlata-a-Unitatii-1-CNE-Cernavoda/5327A) and [Nuclearelectrica 2024 sustainability report](https://nuclearelectrica.ro/ir/wp-content/uploads/sites/3/2025/05/SNN-Raport-de-sustenabilitate_2024_draft-de-lucru-FINAL-CLEAN-10.03-v3-FARA-WATERMARK_EN-2.pdf) — outage and water-use context.
- [Associated Press, Danube energy emergency, 3 August 2026](https://apnews.com/article/danube-drought-energy-crisis-hungary-romania-serbia-229e089c30821889548354d7da289084) — time-stamped regional snapshot for Paks, Cernavodă, Serbian hydro, freight and demand response.
- [Associated Press, Greece fires, 2 August 2026](https://apnews.com/article/726b55a6fe6c51de1fb086b437eb28de) — aircraft/wind, road access, sea evacuation and response snapshot.
- [European Commission, 2026 rescEU/UCPM wildfire preparedness](https://civil-protection-humanitarian-aid.ec.europa.eu/news-stories/news/eu-deploys-largest-ever-wildfire-response-2026-summer-2026-06-02_en) — pre-positioned crews and aerial capacity.
- [World Weather Attribution, 2026 European drought](https://www.worldweatherattribution.org/increasingly-hot-europe-faces-more-severe-droughts-and-growing-challenges-for-water-and-land-management/) and [France/Spain fire-weather drivers](https://www.worldweatherattribution.org/climate-change-increases-likelihood-of-compounding-drivers-of-severe-wildfire-conditions-in-france-and-spain/) — rapid, non-peer-reviewed attribution; estimates are provisional.

---

## Bottom line

Europe’s emerging risk is not simply “more heat,” “more drought” or “more wildfire.” It is the increasing possibility that a shared climate state stresses **the same water, electricity, transport, health and civil-protection resources at the same time, across connected countries, before those systems recover**. The 2026 Danube episode makes the architecture visible: low and warm water reduced several generation sources and freight capacity, heat raised demand, Hungary leaned on imports and demand response, and neighbouring systems faced their own replacement needs. Interconnection helped—but its headroom became part of the scarce resource.

The quantification is feasible. Count exact overlap, directional inter-event gaps, seasonal-calendar mismatch, spatially correlated demand, physical resource-hour deficits and the area under service loss. Test significance against counterfactuals that preserve seasonality and persistence; test causality and amplification with process models and factorial scenarios. This moves European adaptation from a collection of hazard maps to a measurable programme for preserving essential services under compound and cascading extremes.
