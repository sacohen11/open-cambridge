# Car-free Harvard Square

**A traffic scenario to discuss, not a City plan.** Draft, December 25, 2026.

Could the middle of Harvard Square close to cars, and could the streets around it cope? A first-pass model built from public data suggests **rerouting may be possible, but at least four constraints need to be addressed first**. The full-area option with buses in the tunnel is estimated to add 2.6–2.9 minutes of network-wide driving time per diverted vehicle (including delay to other drivers), not a measured delay for each individual driver.

1. **Rework the turnaround beside the Old Burying Ground.** It would have to carry about 1,235 vehicles in the morning peak hour. The busiest hour the City's sensor recorded there this fall was 968.
2. **Send the last southbound buses through the MBTA tunnel** that already runs under the Square.
3. **Protect the small streets west of the Square,** Hawthorn Street above all.
4. **Resolve the state-numbered route and freight network.** The closure intersects Route 2A and the posted JFK Street truck corridor; a lawful replacement must be identified and approved before implementation.

This is good enough to help decide what to test. It is not good enough to decide what to build.

![Map of Harvard Square. The closed area is yellow, streets that gain traffic are red, streets that lose traffic are blue, and the bus route is black, dashed where it runs in the tunnel.](scenario.jpg)

*Modeled change in weekday morning peak traffic. Wider lines mean bigger changes.*

## What would close

- **Massachusetts Avenue and Peabody Street** from Dunster Street to just south of the turnaround at Garden Street
- **Brattle Street** from Massachusetts Avenue to Brattle Square
- **JFK Street** from Massachusetts Avenue to Mount Auburn Street, beside Winthrop Square

That is about 1.9 acres of roadway. Emergency vehicles would keep access, and shops would need a delivery window.

The turnaround itself has to stay open. It feeds the eastbound Cambridge Street underpass. Closing it too raises the average delay to four or five minutes and overloads Mount Auburn Street.

## Where the cars go

The model estimates that about 1,400 to 1,900 vehicles pass through the Square in a peak hour today. The model sends most of them to Memorial Drive, Mason Street, Quincy Street and Broadway. This is a general-traffic estimate, not a truck assignment. Memorial Drive is not available to commercial trucks; see the separate freight constraint below.

| Weekday morning peak, vehicles per hour in one direction | Today | Scenario | Rough limit | |
| --- | ---: | ---: | ---: | --- |
| Hawthorn Street, southbound | 295 | 435 | 350 | Over |
| Turnaround at Garden Street, into Peabody Street | 955 | 1,235 | 1,100 | Over |
| Plympton Street near the river, northbound | 460 | 620 | 600 | At its limit |
| Ash Street, northbound | 195 | 325 | 350 | Nearly full, and over in the evening |
| Mason Street, eastbound | 510 | 645 | 700 | Nearly full |
| Memorial Drive west of JFK Street, northbound | 415 | 675 | 1,700 | Has room |

The limits are rules of thumb, not signal studies. [All streets, both peaks and the other options](flows.csv).

## Where the trucks go (unresolved)

The proposed closure crosses both directions of **Massachusetts Route 2A**, including city-maintained segments of Massachusetts Avenue, Peabody Street and Brattle Street, as recorded in the [MassDOT road inventory](https://services1.arcgis.com/hGdibHYSPO59RG1h/arcgis/rest/services/MassDOTRoads_gdb/FeatureServer/0). JFK Street is also a [posted Cambridge truck route](https://www.cambridgema.gov/transportation/sustainabletransportation/trucks/truckrestrictedstreetslist) connecting Harvard Square to North Harvard Street in Brighton. Local street ownership does not remove the state route designation.

The [2026 Massachusetts MUTCD amendments](https://www.mass.gov/doc/massachusetts-amendments-to-the-11th-edition-of-the-manual-on-uniform-traffic-control-devices-2026/download), section 2B.45 paragraphs 12A–12J, require MassDOT approval of heavy commercial vehicle exclusions and explicitly exclude numbered routes from the ordinary exclusion process (12H). The study requirements include classified traffic counts, a suitable alternative, roadway geometry, traffic control and enforcement; local delivery access must be considered. See also [M.G.L. c. 85, § 2](https://malegislature.gov/Laws/GeneralLaws/PartI/TitleXIV/Chapter85/Section2).

**Recommended next step:** Cambridge should work with [MassDOT Highway District 6](https://www.mass.gov/locations/highway-district-6-office) to assess a formal Route 2A realignment in both directions around the proposed pedestrian area, or another expressly approved legal mechanism. The parallel Mount Auburn segment is already part of the eastbound alignment; merely moving the route there would not resolve both directions. A replacement through-truck corridor also needs to be identified. The existing signed River Street/Western Avenue connection between the Massachusetts Turnpike and Central Square is one candidate connection to investigate for freight originating south of the river, not an approved detour for all JFK Street traffic. Continuing routes around the Square, local restrictions and capacity would need to be checked; Boston coordination may be necessary. Do **not** route commercial trucks onto Memorial Drive, Storrow Drive or Soldiers Field Road ([DCR restrictions](https://www.mass.gov/info-details/alert-for-fifa-tourists-and-travelers-on-dcr-river-road-height-restrictions)).

A follow-up freight analysis should separately count and assign heavy commercial vehicles by direction and time of day; check all applicable truck and height restrictions, pavement and clearances, truck turning movements, queues and bus interactions; and provide controlled access for deliveries, utilities and emergency vehicles. A time-limited delivery window cannot substitute for a lawful through-freight alternative. No replacement alignment has been validated or approved, and the present traffic estimates do not establish truck-route feasibility.

## Where the buses go

The southbound tunnel starts in Flagstaff Park and comes out on Mount Auburn Street, just past Brattle Square. On December 13, 2026, [the MBTA moved the outbound 71 and 73 into it](https://www.mbta.com/service-changes/winter-2027-service-changes), using buses with doors on both sides. Three routes still drive south through the Square: the 66, 86 and 109. That is about 270 trips a weekday and 16 in the morning peak hour.

- **66 and 86.** The tunnel platform is on the left, so riders can't board there until these routes get two-sided buses. Until then the first pickup could be the existing stop on Eliot Street at Bennett Street.
- **109.** The turn from Cambridge Street into the tunnel is almost a U-turn. The bus could circle the Common first, about 0.6 miles longer.
- **Bennett Street** would be kept for buses, so diverted cars don't block the tunnel mouth. The hotel and garage there would still need access.
- **68 and 69.** These run north past the T, about 70 trips a day. They would have to loop back by Dunster and Mount Auburn Streets.

The tunnel's southbound level would go from about 28 to 44 buses in the peak hour. Its northbound level already handles about 40. Only the MBTA can say whether there is room. The fallback is a bus lane through the plaza.

## How this fits with City work

In January 2026 the City Council [voted 9 to 0](https://cambridgerecord.org/items/por-2026-17.html) to ask for pilot projects in 2026 and to consider closing a section of Brattle Street, with two-way traffic on JFK Street. In March the City [dropped its planned pedestrianization study](https://cambridgerecord.org/items/cma-2026-75.html). It said staff would start a high-level analysis of JFK and Brattle Streets, and that truck turns are one of the challenges.

This scenario covers a larger area. Its estimate for the Brattle Street block alone: traffic elsewhere hardly changes, but the new southbound lane on JFK Street would carry about 785 vehicles in the morning peak hour, roughly all one lane can take. Truck turns are not modeled here.

## A way to test it

1. **Count first.** Hawthorn, Ash and Mason Streets have no recent public counts that we could find. Separate out heavy commercial vehicles and measure the existing truck corridors.
2. **Resolve freight routing.** Consult MassDOT and Cambridge about the Route 2A alignment and a lawful replacement for JFK Street through-trucks; assess turning movements, capacity and local access before a closure pilot.
3. **Try the buses.** Run the 66, 86 and 109 through the tunnel before closing anything.
4. **Close on summer weekends,** and count the same streets again.
5. **Consider weekdays** only if the turnaround and the small streets hold up.

## Open questions

- Which piece is worth testing first: the Brattle Street block, the bus change or a weekend closure?
- Can the City share signal timings for the turnaround, and any newer counts?
- Who at the MBTA can say whether the tunnel has room?
- What Route 2A realignment or other approval path would MassDOT consider, and which existing truck corridors can accommodate diversion from JFK Street?

## How far to trust it

**Measured.** Street layout and one-way rules. A City sensor at Massachusetts Avenue and Garden Street. In all, 47 traffic counts, 35 of them from 2022 to 2026. MBTA trips from the June 2026 schedule, adjusted for the December change.

**Estimated.** Every number in the Scenario column, and the "today" figure on any street without a count.

**Known weak spots**

- The model comes within about 5% of a typical count it was fitted to. When recent counts were hidden from it, it missed them by about 25%. Expect errors at least that large on streets with no recent count, including Hawthorn.
- The sensor's northbound readings are erratic. That is why the total through the Square is a range.
- The 12 older counts were cut by 30%, because traffic fell 20 to 38% at the four places with both old and new counts.
- Signals, queues, walking and cycling are not modeled. Trucks are not routed separately; the general-traffic flows cannot be treated as feasible legal truck routes.
- The figures assume every driver still makes the trip. If 15% of the trips through the Square stopped, total driving time in the area would end slightly below today's.

## Sources and files

- Scenario ID: `car-free-harvard-square-1`. Place: Harvard Square and the streets within about 2 km. Main observation period: September 14 to October 30, 2026.
- [flows.csv](flows.csv) has modeled traffic by street, option and peak. The Scenario column above is `outline_buses_in_tunnel`. [counts.csv](counts.csv) has the counts used and what the model gives at each one.
- Buildings, streets and trees come from Open Cambridge at commit `7ff3d5c`, snapshot `cambridge-2026-12-23`. The road network is from [Overture Maps](https://overturemaps.org), December 2026, © OpenStreetMap contributors.
- Counts come from [City traffic sensors](https://data.cambridgema.gov/d/jwtp-n65u) (September and October 2026), the [Mount Auburn Street](https://www.cambridgema.gov/-/media/Files/Traffic/2019innermtauburnproject/mountauburnstreet_postimplementationanalysis.pdf) (2022), [Garden Street](https://www.cambridgema.gov/-/media/files/traffic/2022/gardenst/postinstallationdata/033023gardenstreetsafetyimprovementprojcetlocaltrafficanalysis.pdf) (2023) and [Quincy and Kirkland](https://www.cambridgema.gov/-/media/Files/Traffic/2025projects/quincykirkland/Data/240365cambridgetmc.pdf) (2024) studies, an [older City table](https://www.cambridgema.gov/~/media/files/traffic/atr_4_6_15.pdf) and the MassDOT road inventory.
- Freight and numbered-route constraints checked December 25, 2026 against the MassDOT road inventory, Cambridge truck route list, January 2026 Massachusetts MUTCD amendments section 2B.45 (pp. 2-11–2-12), M.G.L. c. 85 § 2 and DCR river-road restrictions linked above. Road inventory fields checked: ROUTE_SYSTEM, ROUTE_NUMBER, JURISDICTN, TRUCK_RTE and T_EXC_TYPE for the Harvard Square area. Inventory designations are not route approvals or field surveys.
- The model and this summary were made with Claude, an AI assistant. A separate arithmetic check with ChatGPT independently reproduced the 4.9% in-sample median error and approximately 25% median held-out error from the exported figures, and corroborated several City sensor counts. The package does not include executable assignment/calibration code, origin–destination matrices or unrounded full model outputs; the scenario delay estimate has not been independently rerun. No traffic engineer has reviewed them.

The map is an AI-assisted scenario illustration by the contributor, derived from the Open Cambridge scene at the cited snapshot, public Overture/OSM road data, and modeled flows. Color and route overlays are estimates, not evidence of actual traffic or a confirmed bus alignment. Credit: Cambridge parcel atlas contributors (MIT license), Overture Maps and © OpenStreetMap contributors.
