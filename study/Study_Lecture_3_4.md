# Study Notes — Lectures 3 & 4
### Disaster Management and Preparedness (Y23 Batch, MME Dept.)
> Instructor: Anita Nehra (Ph.D., MRSC) | Date: Sep 18, 2026

---

## Per-Slide Summaries

### Unit Recap and Entry into Unit 2
Lectures 3–4 move from Unit 1's definitions into **Unit 2: Types, Trends, Causes and Consequences of Disasters**, starting with **Geological Disasters**: earthquakes, landslides, tsunamis, and mining-related hazards. The overarching question is always the same: did the geological process cause the disaster, or did something else (exposure, vulnerability, inadequate capacity) turn a hazard into a disaster?

### Geological Disasters — Overview
Geological disasters include **earthquakes, landslides, tsunamis, mining disasters, and volcanic eruptions** (though volcanic eruptions are noted as *not occurring in Indian regions*). The unifying concept: a hazard such as a magnitude 6 earthquake causes little disruption in an uninhabited region but enormous losses in a densely populated city — same shaking, vastly different outcomes.

### Earthquakes — Definition and Mechanics
An earthquake is **a sudden release of accumulated energy within the Earth's crust** (USGS definition). The sequence is: **Tectonic movement → Fault rupture → Seismic waves → Ground shaking.** The point underground where rupture starts is the **focus (or hypocenter)**; the point on the surface directly above it is the **epicenter** — usually where shaking is strongest. Energy radiates as **seismic waves (mechanical waves)** in all directions.

### Tectonic Setting and Plate Tectonics
The Earth's lithosphere consists of **large rigid plates** (tectonic plates) that float on the semi-fluid, slowly-flowing **mantle (asthenosphere)**. Heat from Earth's interior drives **convection currents** in the mantle that drag the plates along — typically a few centimetres per year (roughly the rate fingernails grow). **India's tectonic context:** The **Indo-Australian Plate** (some geologists treat Indian and Australian portions as separate sub-plates) has been colliding with the **Eurasian Plate** to the north for ~50 million years — this built the **Himalayas** and continues to push them higher a few mm/year while generating enormous stored strain. The **Burma Microplate** to the east is relevant to seismicity in India's northeast.

### Primary and Secondary Consequences of Earthquakes
**Direct consequences:** Ground shaking, building/bridge/dam collapse, ground rupture along fault lines, **liquefaction** (saturated soil temporarily loses strength and behaves like liquid, causing structures to sink/tilt), landslides and rockfalls, tsunamis (when rupture is offshore). **Secondary categories:** Human/social (deaths, displacement, psychological trauma, disruption to healthcare/education), Economic (direct damage, indirect losses, reconstruction costs, GDP contraction, insurance strain), Infrastructure & technology (power grids, water/sewage, telecom, fiber-optic, transport), Environmental (altered rivers, landslide-dammed lakes, changed groundwater, ecosystem disruption).

### Causes of Earthquakes Beyond Tectonics
Earthquakes can also be triggered by: **Volcanic activity** (magma forcing through crust creates swarms of localized quakes); **Human-induced (anthropogenic) causes** — injection of wastewater underground (linked to fracking), filling large reservoirs (weight on fault lines), large-scale mining collapses; **Meteorite impacts and underground nuclear explosions** generating localized seismic waves.

### India's Seismic Zoning (BIS — Bureau of Indian Standards)
India was historically divided into **4 seismic zones** (II to V):
- **Zone II:** Least hazard-prone
- **Zone III**
- **Zone IV**
- **Zone V:** Most hazard-prone

A **new Zone VI** has been introduced (most recent framework), bringing the **entire Himalayan arc** into the highest-risk category, mandating stricter construction and earthquake-proofing standards.

### India's Seismicity Trends and Data
India's **National Centre for Seismology** recorded **3,907 earthquakes** between 2020 and June 2026. Annual counts stayed consistently above **500 each year** (2020–2025), except 2022. **2023 had the highest count**, followed by 2024, then 2020. Number of seismic observatories rose from ~80 (2014) to **168 by February 2025**. **Regional hotspot:** Assam had the most quakes in 2025, followed by Sikkim; **Guwahati and Siliguri** were the cities with the most recorded activity — the **Northeast remains India's most seismically active zone.** Notable event: M6.4 Assam earthquake on **28 April 2021**.

### Early Warning Systems (Earthquake)
Earthquake early warning (EEW) detects the **first-arriving seismic P-waves** and rapidly estimates location, magnitude, and expected shaking, providing seconds to tens of seconds of warning **before the stronger S-waves and surface waves arrive**. Key point: EEW **detects after rupture has started, not before** — it exploits the time difference between wave arrivals. Applied in engineering projects: **Structural Health Monitoring (SHM)** using Arduino/Raspberry Pi + MEMS accelerometers, IoT crack/tilt sensors, wireless sensor networks. Also: **base isolation** (rubber bearings, sliding friction pendulum systems), **tuned mass dampers (TMDs)**, shake table testing, smart materials (self-healing concrete, FRP retrofitting, Shape Memory Alloys/SMAs).

### Case Study: 2001 Bhuj Earthquake
Policy consequence: The earthquake exposed gaps in India's seismic building code (first published in 1967). Bhuj was not considered earthquake-prone before 2001 — structures were not built to seismic standards even though a national code existed. This led to the **2002 BIS revision** reclassifying seismic zones and **elevating the Rann of Kutch to Zone V.** Together with the 1999 Odisha super cyclone, Bhuj was a **major catalyst for the Disaster Management Act, 2005**, creating NDMA, NDRF, and State DMAs. Original damage estimated at $3–5.5 billion; total rebuilding costs ran even higher. Gujarat's post-Bhuj reconstruction used an **owner-driven** model (households given funds + technical support) rather than top-down contractor approach — cited as a widely-referenced success for speed and community ownership.

The Guy Carpenter report projected up to **$100 billion** in losses from a repeat earthquake today — illustrating that exposure grows faster than hazard mitigation unless deliberately addressed.

### Case Study: 1993 Latur (Killari) Earthquake
On **September 30, 1993**, a magnitude **6.4 earthquake** struck **Latur and Osmanabad districts, Maharashtra**. It exposed the dangers of traditional/unreinforced masonry construction in regions perceived as low-risk.

### Seismic Design Codes
- **IS 1893** — India's seismic design code. Parts: Part 1 (General/buildings), Part 2 (Liquid retaining tanks), Part 3 (Bridges and retaining walls), Part 4 (Industrial structures/stack-like), Part 5 (Dams and embankments).
- **IBC / ASCE 7** — USA
- **Eurocode 8** — EU
- **UBC** — Older US standard, largely superseded by IBC

### Tsunamis — Definition and Mechanism
Sequence: **Undersea earthquake → Seafloor displacement → Water displacement → Tsunami → Coastal inundation.** Tsunami risk depends strongly on the **location and mechanism of the tsunami source**, not simply on being a coastal state. High-risk Indian coasts come from two zones:
1. **Andaman–Sumatra–Java subduction zone:** Andaman & Nicobar Islands, Tamil Nadu, Andhra Pradesh, Odisha, Kerala.
2. **Makran Subduction Zone:** Gujarat, Maharashtra, Goa, Karnataka, Kerala.

### Historical Tsunami Events (India)
(Per INCOIS — Indian National Centre for Ocean Information Services):
- **1762:** Bay of Bengal earthquake
- **1881:** M7.8 near Car Nicobar
- **1883:** Krakatau volcanic eruption (~2 m reported at Chennai)
- **1941:** M8.1 Andaman earthquake
- **1945:** M8.1 Makran earthquake (west coast)
- **26 December 2004:** 2004 Indian Ocean tsunami — Andaman & Nicobar Islands + Tamil Nadu + AP + Kerala. This exposed weaknesses in tsunami awareness, coastal preparedness, warning dissemination, evacuation planning, and community-level preparedness.

### Indian Tsunami Early Warning System (ITEWS)
- Established **October 2007** at **INCOIS, Hyderabad**.
- India became the **5th country globally** with an advanced tsunami warning system (after USA, Japan, Chile, Australia).
- Detection-to-alert time improved to **10 minutes** using seismological stations, bottom pressure recorders, and tidal gauges across the Indian Ocean basin.
- Global sea-level monitoring stations grew from **just 1 in 2004** to over **14,000 today**.
- Recent test: **29–30 July 2025:** M8.8 earthquake off Russia's Kamchatka (one of the largest this century) — INCOIS assessed and issued "No tsunami threat to India." Same day, M6.3–6.6 near Nicobar also ruled safe.
- **19 September 2025:** M7.8 Kamchatka quake — regional alerts triggered, no impact on India.

### Tsunami Consequences (2004 Indian Ocean)
Cascade model: environmental damage → economic damage → social damage. Key figures:
- ~16,000 deaths in India; 9,000+ foreign tourists killed
- Over **$1.8 billion** economic losses (India)
- 230,000+ homes damaged across 1,089 affected villages
- ~35,000 livestock lost
- ~22,000 hectares of cropped agricultural land damaged
- Severe damage to fishing communities, roads, bridges, ports
- Saltwater contamination of farmland; damage to coastal ecosystems
- Long-term rehabilitation and resettlement programs required

### Landslides and Mass Movements
**Classification by material:**
- **Rock** — intact, firm rock mass before failure
- **Debris** — coarse material, 20–80% particles >2 mm
- **Earth** — fine material, 80%+ particles <2 mm

**Classification by movement type:**
- **Falls** — rapid free-fall, bouncing, or rolling
- **Topples** — rapid forward rotation about a pivot point
- **Slides** — movement along distinct surfaces: rotational (slumps, curved failure plane) and translational (planar surface)
- **Flows** — fluid-like movement down slope (mudflows, debris flows, rock avalanches)

**India-specific dominant types:**
- **Western Ghats (Kerala):** Debris flows (40% of Kerala lies on Western Ghats' west-facing scarps — shallow landslides and debris flows are most common).
- **Himalayan region (Darjeeling/NE):** Landslides are a perennial monsoon problem; roads and railways frequently closed.
- **Mizoram/NE India (GSI-documented):** Mix of debris slides, translational slides on dipping shale beds, rockslides, quarry collapses, retaining-wall failures.

### Historical Landslide Events in India (Table)
| Year | Location | Trigger | Impact |
|---|---|---|---|
| 1948 | Guwahati, Assam | Heavy rainfall | ~500 deaths |
| 1968 | Darjeeling, WB | Flood-triggered | 1,000+ deaths; 60 km highway split into 91 parts |
| 1998 | Malpa, Uttarakhand | Heavy rain, unstable slopes | 250–380 deaths; entire village destroyed |
| 2011 | Shillong, Meghalaya | Heavy rainfall | 20+ deaths |
| 2013 | Kedarnath, Uttarakhand | Cloudburst + GLOF | 5,700+ deaths — India's worst recorded landslide/flood disaster |
| 2014 | Malin, Maharashtra | Heavy rainfall | 151 deaths; 40+ houses buried |
| 2018 | Kerala (statewide) | Extreme monsoon rainfall | Compounded the broader 2018 Kerala floods |
| 2019 | Kottayam/Puthumpala, Kerala | Excessive rainfall/soil erosion | Multiple deaths (recurring Western Ghats pattern) |
| 2020 | Pettimudi, Kerala | Continuous rain | 80 deaths |
| 2024 | Wayanad, Kerala | Extreme rainfall | 420 deaths, 397 injured, 47 missing, ₹1,200 crore damage, ~10,000 displaced |
| 2025 | Dharali/Kheer Gad, Uttarakhand | Cloudburst | Significant casualties + infrastructure loss |
| 2025 | Kishtwar, J&K | Cloudburst | Significant casualties; remote terrain rescue challenges |

Pattern: **5 of last 6 events** are from Western Ghats (Kerala) or NW Himalaya. Regional distribution: **66.5% NW Himalaya, 14.7% Western Ghats.** Kedarnath 2013: multi-hazard (cloudburst + GLOF + steep terrain + high pilgrim footfall = extreme exposure). India's worst recorded landslide/flood disaster.

### Mitigation and Preparedness for Geological Disasters
| Category | Examples |
|---|---|
| Structural/engineering | Retaining walls, soil nailing, deep drainage tunnels, check dams |
| Non-structural/planning | Hazard zonation maps, land-use restrictions, eco-sensitive area rules |
| Technological/EWS | Rainfall-threshold alert systems, AI sensors, satellite monitoring |
| Institutional/social | NDMA strategy, GSI-state MoUs, community awareness training |

### Early Warning Systems (Summary Table)
| Disaster | What is measured | Main instruments | Scale/unit |
|---|---|---|---|
| Earthquake | Ground motion, seismic-wave amplitude, energy released | Seismometer/seismograph, accelerometer, seismic network | Moment Magnitude (Mw); MMI for observed shaking; Richter/ML for wave amplitude |
| Tsunami | Wave height, sea-level change, run-up, inundation distance, arrival time | Tide gauges, DART buoys, ocean-bottom pressure sensors, GNSS, satellite altimetry | Metres (m) for wave height/run-up |
| Landslide | Displacement, velocity, volume, area, slope deformation | GNSS/GPS, inclinometers, extensometers, Total Station, LiDAR, UAV/drone, InSAR, photogrammetry | mm, cm, m; velocity in mm/day or m/day |
| Mining seismicity | Ground vibration, seismic waves | Seismometers, geophones, microseismic monitoring | Mw/ML; PPV (mm/s); frequency (Hz) |
| Mine subsidence | Vertical/horizontal displacement | GNSS, precise levelling, Total Station, InSAR, LiDAR | mm, cm, m or mm/year |

**Key instrument definitions:**
- **DART buoys:** Deep-ocean Assessment and Reporting of Tsunamis
- **GNSS:** Global Navigation Satellite Systems
- **LiDAR:** Light Detection and Ranging
- **InSAR:** Interferometric Synthetic Aperture Radar
- **Extensometer:** measures changes in the length of an object
- **Total Station:** combines electronic transit theodolite (angles) + electronic distance meter (EDM) → 3D coordinates
- **Inundation:** horizontal distance floodwater/tsunami penetrates inland from shoreline
- **Vibrating Wire Piezometer (VWP):** sensitive sensor measuring pore water pressure in soil/rock

### Early Warning System Chains
- **Earthquake EWS:** Rupture detected → P-wave analysis → magnitude/location estimated → alert before S-waves arrive (seconds to tens of seconds of lead time).
- **Tsunami EWS:** Undersea earthquake → Seismic detection → Earthquake analysis → Tsunami assessment → Ocean sensors confirm/measure wave → Warning issued → Evacuation.
- **Landslide EWS:** Rainfall/ground deformation → Sensors → Data analysis → Threshold exceeded → Warning → Evacuation.

---

## Last-Minute Notes

- **Geological disasters (India):** Earthquake, landslide, tsunami, mining. Volcanic eruption = NOT in Indian regions.
- **Earthquake definition (USGS):** Sudden release of accumulated energy within Earth's crust.
- **Sequence:** Tectonic movement → Fault rupture → Seismic waves → Ground shaking.
- **Focus (hypocenter):** Underground rupture point. **Epicenter:** Surface point directly above focus. Strongest shaking usually at epicenter.
- **Seismic waves = mechanical waves.**
- **P-waves:** Arrive first, used for early warning (EEW). **S-waves and surface waves:** Arrive later, cause most damage.
- **Lithosphere** = large rigid tectonic plates. **Asthenosphere** = semi-fluid mantle beneath.
- **Convection currents** in mantle drive plate movement (few cm/year — rate of fingernail growth).
- **Indo-Australian Plate** colliding with **Eurasian Plate** for ~50 million years → built Himalayas.
- **Burma Microplate:** Relevant to NE India seismicity.
- **BIS Seismic Zones:** Zone II (least) → Zone V (most). New **Zone VI** introduced for entire Himalayan arc (highest risk, strictest codes).
- **National Centre for Seismology:** 3,907 earthquakes (2020 – June 2026). >500/year each year except 2022. 2023 = highest count. Observatories: 80 (2014) → 168 (Feb 2025).
- **Assam** = most seismically active Indian region in 2025. **Guwahati and Siliguri** = most active cities.
- **M6.4 Assam earthquake: 28 April 2021.**
- **Bhuj earthquake 2001:** Catalyst (with 1999 Odisha cyclone) for **Disaster Management Act, 2005.** Led to **2002 BIS revision** (Kutch reclassified to Zone V). Code existed since 1967 but wasn't applied. Owner-driven reconstruction model — households given funds + technical support. Projected repeat loss: **$100 billion** (Guy Carpenter). Original damage: $3–5.5 billion.
- **Latur (Killari) earthquake: September 30, 1993, M6.4, Latur and Osmanabad, Maharashtra.**
- **IS 1893:** India's seismic design code. 5 parts (buildings, tanks, bridges, industrial structures, dams). IBC/ASCE 7 = USA. Eurocode 8 = EU.
- **Liquefaction:** Saturated soil temporarily behaves like liquid → structures sink/tilt.
- **Anthropogenic earthquake causes:** Fracking (wastewater injection), filling large reservoirs (weight on faults), large-scale mining collapses.
- **ITEWS (Indian Tsunami Early Warning System):** Established October 2007 at **INCOIS, Hyderabad.** India = **5th country** globally (after USA, Japan, Chile, Australia). Detection-to-alert = **10 minutes.** Sea-level monitoring stations: 1 in 2004 → **14,000+ today.**
- **2004 Indian Ocean Tsunami (Dec 26):** ~16,000 deaths (India), 9,000+ foreign tourists. $1.8 billion+ economic loss. 230,000+ homes, 1,089 villages, 35,000 livestock, 22,000 hectares farmland.
- **29–30 July 2025:** M8.8 Kamchatka earthquake — INCOIS: "No tsunami threat to India."
- **April 29:** International Day in Memory of Victims of Earthquakes (UN General Assembly, April 2025).
- **Tsunami risk:** Determined by SOURCE location and mechanism, not just being coastal.
- **Andaman–Sumatra–Java subduction zone:** Threatens east coast + Andaman & Nicobar.
- **Makran Subduction Zone:** Threatens west coast (Gujarat, Maharashtra, Goa, Karnataka, Kerala).
- **Landslide classification by material:** Rock, Debris (20–80% >2mm), Earth (80%+ <2mm).
- **Landslide classification by movement:** Falls, Topples, Slides (Rotational/Translational), Flows.
- **Kedarnath 2013:** 5,700+ deaths. India's worst landslide/flood disaster. Cloudburst + GLOF + steep terrain + high pilgrim footfall.
- **Wayanad 2024:** 420 deaths, 397 injured, 47 missing, ₹1,200 crore, ~10,000 displaced. Channelized debris flow.
- **Kerala:** 40% of state on Western Ghats west-facing scarps → debris flows are dominant type.
- **NW Himalaya = 66.5%** of Indian landslides. **Western Ghats = 14.7%.**
- **5 of last 6 events** are from Western Ghats (Kerala) or NW Himalaya.
- **DART buoys:** Deep-ocean Assessment and Reporting of Tsunamis (tsunami detection).
- **LiDAR:** Light Detection and Ranging.
- **InSAR:** Interferometric Synthetic Aperture Radar (landslide monitoring).
- **Extensometer:** measures change in length of an object.
- **Total Station:** theodolite + EDM → 3D coordinates.
- **VWP (Vibrating Wire Piezometer):** pore water pressure measurement in soil/rock.
- **MMI:** Modified Mercalli Intensity (observed shaking). **Mw:** Moment Magnitude. **ML/Richter:** Local Magnitude (seismic-wave amplitude). **PPV:** Peak Particle Velocity (mining blasts, mm/s).
- **EEW:** Detects earthquake AFTER rupture starts — uses P-wave vs S-wave time difference (seconds to tens of seconds warning).
- **Mitigation for geological disasters:** Retaining walls, soil nailing, check dams (structural); zonation maps, land-use rules (non-structural); rainfall-threshold alerts, AI sensors, satellite monitoring (tech); NDMA strategy, GSI-state MoUs, awareness (institutional).
- **GSI:** Geological Survey of India.
- **INCOIS:** Indian National Centre for Ocean Information Services.

---

## Practice MCQs

**Instructions:** Choose the single best answer (A–D) for each question.

---

**Q1.** The point underground where earthquake rupture originates is called the:

A) Epicenter  
B) Hypocenter / Focus  
C) Seismic node  
D) Fault scarp  

---

**Q2.** Which seismic zone in India is designated as the MOST hazard-prone in the original four-zone BIS framework?

A) Zone II  
B) Zone III  
C) Zone IV  
D) Zone V  

---

**Q3.** India's National Centre for Seismology recorded how many earthquakes between 2020 and June 2026?

A) 1,200  
B) 2,500  
C) 3,907  
D) 5,100  

---

**Q4.** The 2001 Bhuj earthquake led to which of the following policy outcomes?

A) Creation of INCOIS and ITEWS  
B) The 2002 BIS revision reclassifying Kutch to Zone V and later the DM Act 2005  
C) Introduction of Zone VI across the Himalayan arc  
D) Establishment of the National Centre for Seismology  

---

**Q5.** The Indian Tsunami Early Warning System (ITEWS) was established at:

A) NDMA headquarters, New Delhi  
B) GSI, Kolkata  
C) INCOIS, Hyderabad  
D) IMD, Pune  

---

**Q6.** India was the ___ country globally to establish an advanced tsunami warning system (after USA, Japan, Chile, and Australia):

A) 3rd  
B) 4th  
C) 5th  
D) 7th  

---

**Q7.** The 2004 Indian Ocean tsunami caused approximately how many deaths in India?

A) 2,500  
B) 7,000  
C) 16,000  
D) 50,000  

---

**Q8.** Which phenomenon describes saturated soil temporarily losing strength and behaving like a liquid during an earthquake?

A) Surface rupture  
B) Liquefaction  
C) Subsidence  
D) Toppling  

---

**Q9.** The Kedarnath disaster (2013) was India's worst recorded landslide/flood event. Its death toll was approximately:

A) 1,200  
B) 2,800  
C) 4,000  
D) 5,700  

---

**Q10.** DART buoys are primarily used for monitoring:

A) Rainfall thresholds for landslide warnings  
B) Pore water pressure in soil slopes  
C) Deep-ocean wave activity for tsunami detection  
D) Ground subsidence in mining areas  

---

**Q11.** Which classification correctly describes a landslide where 80%+ of particles are smaller than 2 mm?

A) Rock  
B) Debris  
C) Earth  
D) Flow  

---

**Q12.** Which region of India was recorded as having the MOST earthquakes in 2025?

A) Gujarat  
B) Maharashtra  
C) Assam  
D) Himachal Pradesh  

---

**Q13.** Earthquake Early Warning (EEW) systems work by:

A) Predicting earthquakes before they occur using GPS data  
B) Detecting P-waves after rupture starts and providing warning before stronger S-waves arrive  
C) Sending satellites to detect fault movement before rupture  
D) Measuring volcanic gas emissions before ground shaking  

---

**Q14.** InSAR stands for:

A) Indian Satellite Remote Sensing  
B) Interferometric Synthetic Aperture Radar  
C) International Seismic Assessment and Reporting  
D) Integrated Sensor Array for Risk  

---

**Q15.** The Wayanad landslide disaster (July 30, 2024) caused what level of economic damage?

A) ₹200 crore  
B) ₹500 crore  
C) ₹1,200 crore  
D) ₹5,000 crore  

---

**Q16.** Which of the following is NOT a consequence category of earthquakes listed in the lectures?

A) Human/social consequences  
B) Economic consequences  
C) Agricultural drought consequences  
D) Infrastructure and technology consequences  

---

**Q17.** What percentage of Kerala lies on the Western Ghats' west-facing scarps, making debris flows its dominant landslide type?

A) 20%  
B) 30%  
C) 40%  
D) 55%  

---

**Q18.** India's seismic observatories grew from approximately ___ in 2014 to ___ by February 2025:

A) 40 to 100  
B) 80 to 168  
C) 100 to 200  
D) 60 to 150  

---

**Q19.** The 1993 Latur (Killari) earthquake struck on:

A) January 26, 1993  
B) March 15, 1993  
C) September 30, 1993  
D) December 26, 1993  

---

**Q20.** Which movement type involves rapid forward rotation of a rock or soil unit about a pivot point?

A) Fall  
B) Slide  
C) Flow  
D) Topple  

---

### Assertion–Reason / True–False Items

**Q21 (Assertion–Reason):**
**Assertion (A):** The 2004 Indian Ocean tsunami exposed severe weaknesses in India's coastal preparedness and warning dissemination.
**Reason (R):** At the time of the 2004 tsunami, India had no tsunami early warning system; ITEWS was only established in October 2007.

A) Both A and R are true, and R is the correct explanation of A  
B) Both A and R are true, but R is NOT the correct explanation of A  
C) A is true, R is false  
D) A is false, R is true  

---

**Q22 (Assertion–Reason):**
**Assertion (A):** Bhuj (2001) was not considered earthquake-prone before the disaster, yet it experienced a catastrophic intraplate earthquake.
**Reason (R):** "Low seismic risk" zones can still produce major intraplate earthquakes, and seismic zoning needs continuous revision as new fault data emerges.

A) Both A and R are true, and R is the correct explanation of A  
B) Both A and R are true, but R is NOT the correct explanation of A  
C) A is true, R is false  
D) A is false, R is true  

---

**Q23 (True/False):**
State whether each statement is TRUE or FALSE:

i. Volcanic eruptions are a significant geological disaster type in Indian regions.  
ii. IS 1893 is India's seismic design code.  
iii. The Kedarnath disaster (2013) was triggered only by a landslide, with no other hazards involved.  
iv. The P-wave arrives before the S-wave during an earthquake.  
v. INCOIS is the Indian National Centre for Ocean Information Services.

A) i-T, ii-T, iii-T, iv-T, v-T  
B) i-F, ii-T, iii-F, iv-T, v-T  
C) i-T, ii-F, iii-T, iv-F, v-T  
D) i-F, ii-T, iii-T, iv-T, v-F  

---

**Q24 (Assertion–Reason):**
**Assertion (A):** Gujarat's post-Bhuj reconstruction is cited as a model for disaster reconstruction.
**Reason (R):** It used an owner-driven model where affected households were given funds and technical support to rebuild their own homes, improving speed and community ownership of safer construction.

A) Both A and R are true, and R is the correct explanation of A  
B) Both A and R are true, but R is NOT the correct explanation of A  
C) A is true, R is false  
D) A is false, R is true  

---

**Q25 (Statement-Based MCQ):**
Which of the following statements about landslide classification is CORRECT?

A) A "debris" landslide has 80%+ particles smaller than 2 mm  
B) A "fall" involves movement along a distinct planar failure surface  
C) An "earth" landslide has 80%+ particles smaller than 2 mm  
D) A "flow" always involves intact rock mass that hasn't yet failed  

---

### Answer Key

| Q | Ans | Explanation |
|---|---|---|
| 1 | B | Focus/Hypocenter = underground rupture start point. Epicenter = surface point above focus. |
| 2 | D | Zone V = most hazard-prone in the original BIS 4-zone framework (II–V). |
| 3 | C | National Centre for Seismology: 3,907 earthquakes between 2020 and June 2026. |
| 4 | B | Bhuj led to the 2002 BIS revision (Kutch to Zone V) and was a catalyst for DM Act 2005. |
| 5 | C | ITEWS is at INCOIS, Hyderabad. |
| 6 | C | India was the 5th country globally (after USA, Japan, Chile, Australia). |
| 7 | C | ~16,000 deaths in India from the 2004 Indian Ocean tsunami. |
| 8 | B | Liquefaction = saturated soil losing strength during shaking, behaving like liquid. |
| 9 | D | Kedarnath 2013: 5,700+ deaths — India's worst recorded landslide/flood disaster. |
| 10 | C | DART = Deep-ocean Assessment and Reporting of Tsunamis — detects tsunami waves. |
| 11 | C | Earth = fine material, 80%+ particles <2 mm. Debris = coarse (20–80% >2 mm). |
| 12 | C | Assam was the Indian region with the most earthquakes in 2025. |
| 13 | B | EEW detects P-waves after rupture begins; warning issued before stronger S-waves arrive. |
| 14 | B | InSAR = Interferometric Synthetic Aperture Radar (satellite-based slope/displacement monitoring). |
| 15 | C | Wayanad 2024: ₹1,200 crore damage. |
| 16 | C | Agricultural drought is not listed as an earthquake consequence category; the 5 categories are physical, human/social, economic, infrastructure/technology, environmental. |
| 17 | C | 40% of Kerala lies on the Western Ghats' west-facing scarps. |
| 18 | B | Observatories: ~80 (2014) → 168 (February 2025). |
| 19 | C | Latur (Killari) earthquake: September 30, 1993. |
| 20 | D | Topple = rapid forward rotation about a pivot point. |
| 21 | A | Both are true; R correctly explains A — no warning system existed in 2004. |
| 22 | A | Both are true; R correctly explains A — intraplate earthquakes occur in "low-risk" zones; maps need revision. |
| 23 | B | i-F (volcanoes NOT significant in Indian regions); ii-T; iii-F (Kedarnath = cloudburst + GLOF + landslide, multi-hazard); iv-T; v-T. |
| 24 | A | Both are true; R correctly explains why Gujarat's model is widely cited. |
| 25 | C | Earth = 80%+ particles <2 mm. Debris = 20–80% >2 mm. Falls/Topples/Flows have distinct definitions. |
