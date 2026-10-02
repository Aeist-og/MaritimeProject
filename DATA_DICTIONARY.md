# Data Dictionary and Technical Schema
**Project:** SIH26138 — Green Fleet Optimization Platform  
**Document:** System-Wide Data Dictionary & Variable Catalogue  
**Status:** Approved & Baselined  

---

## 1. Conventions and Physical Standards

The platform enforces strict physical dimensionality and standardized units across all internal modules, APIs, and persisted data:
- **Mass:** Metric tonnes ($\text{t}$ or $\text{MT}$, $1 \text{ t} = 1,000 \text{ kg}$) or kilograms ($\text{kg}$).
- **Time:** Seconds ($\text{s}$) for instantaneous physics; hours ($\text{h}$) for voyage transit; UTC ISO-8601 strings for timestamps.
- **Fuel Flow Rate:** Kilograms per second ($\text{kg/s}$) for instantaneous rate; tonnes per day ($\text{t/day}$) for operational reporting.
- **Speed:** Knots ($\text{kn}$, $1 \text{ kn} = 1 \text{ nmi/h} = 0.514444 \text{ m/s}$).
- **Distance:** Nautical miles ($\text{nmi}$, $1 \text{ nmi} = 1,852 \text{ m}$).
- **Angles:** Degrees ($^\circ$) in $[0, 360)$ clockwise from True North.
- **Energy:** Megajoules ($\text{MJ}$) or Kilowatt-hours ($\text{kWh}$, $1 \text{ kWh} = 3.6 \text{ MJ}$).
- **Emissions:** Grams $\text{CO}_2$ equivalent per Megajoule ($\text{gCO}_2\text{eq}/\text{MJ}$) or metric tonnes $\text{CO}_2$ equivalent ($\text{tCO}_2\text{eq}$).
- **Currency:** United States Dollars ($\text{USD}$).

---

## 2. Vessel Performance and Operational Features

| Variable Name | Field Identifier | Data Type | Units | Valid Domain | Missing Policy | Description & Role |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Vessel Identifier** | `vessel_id` | String | — | Non-empty regex `^V-[A-Z0-9_-]+$` | Forbidden | Unique system identifier for vessel |
| **Vessel Name** | `vessel_name` | String | — | UTF-8 String | Forbidden | Commercial name of ship |
| **Vessel Archetype** | `vessel_type` | Enum | — | `CruiseLarge`, `CruiseSmall`, `OffshoreSupport`, `ContainerSmall`, `ContainerLarge`, `BulkCarrier`, `OilTanker` | Forbidden | Hull and operational classification |
| **Deadweight Tonnage**| `dwt_tonnes` | Float | $\text{t}$ | $[500.0, 400000.0]$ | Set default by type | Total carrying capacity including cargo, fuel, ballast |
| **Displacement** | `displacement_t` | Float | $\text{t}$ | $[800.0, 500000.0]$ | Derived from draft/DWT | Total ship mass displacing water |
| **Design Speed** | `speed_service_kn`| Float | $\text{kn}$ | $[8.0, 26.0]$ | Required | Nominal economic cruising speed |
| **Minimum Safe Speed**| `speed_min_kn` | Float | $\text{kn}$ | $[6.0, 15.0]$ | Default = $0.5 \times V_{design}$ | Speed limit to maintain steerage and prevent engine soot |
| **Maximum Design Speed**| `speed_max_kn` | Float | $\text{kn}$ | $[12.0, 30.0]$ | Default = $1.15 \times V_{design}$ | Maximum continuous engine rating limit |
| **Speed Over Ground** | `sog_knots` | Float | $\text{kn}$ | $[0.0, 35.0]$ | Filtered if $\le 0$ underway | GPS speed over sea bed |
| **Draft Mean** | `draft_m` | Float | $\text{m}$ | $[1.5, 25.0]$ | Median impute | Vertical distance between waterline and ship bottom |
| **Cargo Load Factor** | `load_factor` | Float | Fraction | $[0.0, 1.0]$ | Default = 0.80 | Ratio of actual cargo carried to max deadweight |
| **Compatible Fuels** | `compatible_fuels`| List[Enum]| — | Subset of fuel universe | Forbidden empty | Engine/tank qualified fuel list (e.g. `["VLSFO", "Bio-Methanol"]`) |
| **Shore Power Capable**| `has_shore_power` | Boolean | — | `true` / `false` | Default = `false` | Presence of high-voltage cold ironing switchgear |
| **Auxiliary Hotel Load**| `p_aux_kw` | Float | $\text{kW}$ | $[50.0, 15000.0]$ | Default by ship type | In-port auxiliary electrical generator power demand |

---

## 3. Metocean and Environmental Features

| Variable Name | Field Identifier | Data Type | Units | Valid Domain | Missing Policy | Description & Role |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Significant Wave Height**| `wave_height_m` | Float | $\text{m}$ | $[0.0, 20.0]$ | Impute 0.5m (calm) | Mean height of highest third of waves ($H_s$) |
| **Wave Mean Direction** | `wave_direction_deg` | Float | $^\circ$ | $[0.0, 360.0)$ | Impute 0.0 | Direction waves propagate toward or from (convention True North) |
| **Wave Mean Period** | `wave_period_s` | Float | $\text{s}$ | $[1.0, 30.0]$ | Impute 6.0s | Dominant temporal wave period ($T_m$ or $T_p$) |
| **Wind Speed (10m)** | `wind_speed_knots` | Float | $\text{kn}$ | $[0.0, 100.0]$ | Impute 5.0kn | Atmospheric wind velocity at 10m above sea surface |
| **Wind Direction** | `wind_direction_deg` | Float | $^\circ$ | $[0.0, 360.0)$ | Impute 0.0 | Angle from which wind originates |
| **Ocean Current Speed**| `current_speed_knots`| Float | $\text{kn}$ | $[0.0, 10.0]$ | Impute 0.0 | Surface drift velocity |
| **Current Direction** | `current_direction_deg`| Float | $^\circ$ | $[0.0, 360.0)$ | Impute 0.0 | Direction towards which ocean current flows |
| **Relative Wave Angle**| `rel_wave_angle_deg` | Float | $^\circ$ | $[0.0, 180.0]$ | Computed | $|\theta_{wave} - \theta_{heading}| \pmod{180}$; $0^\circ$=head sea, $180^\circ$=following |
| **Relative Wind Angle**| `rel_wind_angle_deg` | Float | $^\circ$ | $[0.0, 180.0]$ | Computed | Angle between apparent wind and vessel heading |

---

## 4. Route and Voyage Features

| Variable Name | Field Identifier | Data Type | Units | Valid Domain | Missing Policy | Description & Role |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Route Identifier** | `route_id` | String | — | `^R-[A-Z0-9_-]+$` | Forbidden | Unique route identifier |
| **Origin Port Code** | `origin_port` | String | UN/LOCODE| 5-letter code (e.g. `NLRTM`)| Required | Port of departure |
| **Destination Port Code**| `dest_port` | String | UN/LOCODE| 5-letter code (e.g. `SGSIN`)| Required | Port of arrival |
| **Route Distance** | `distance_nmi` | Float | $\text{nmi}$ | $[10.0, 25000.0]$ | Required | Total sailing distance along route waypoints |
| **Cargo Demand** | `cargo_demand_t` | Float | $\text{t}$ | $[100.0, 500000.0]$| Required | Total cargo mass required to be transported |
| **Schedule Deadline** | `deadline_hours` | Float | $\text{h}$ | $[2.0, 2000.0]$ | Required | Maximum allowable elapsed time from departure to berth |
| **Laytime in Port** | `laytime_port_hours`| Float | $\text{h}$ | $[2.0, 120.0]$ | Default = 12.0h | Duration required for cargo loading/unloading at berth |
| **Shore Power Origin**| `shore_power_origin`| Boolean | — | `true` / `false` | Default = `false` | Grid cold-ironing available at departure port |
| **Shore Power Dest** | `shore_power_dest` | Boolean | — | `true` / `false` | Default = `false` | Grid cold-ironing available at arrival port |

---

## 5. Economic and Environmental Parameter Dictionary

| Variable Name | Field Identifier | Data Type | Units | Valid Domain | Baseline Value | Source & Provenance |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **VLSFO Bunker Price** | `price_vlsfo` | Float | $\text{USD/t}$ | $[300.0, 1500.0]$ | 720.00 | Rotterdam Q3 2026 Platts Quote |
| **MGO Bunker Price** | `price_mgo` | Float | $\text{USD/t}$ | $[500.0, 2000.0]$ | 1120.00 | Rotterdam Q3 2026 Platts Quote |
| **LNG Bunker Price** | `price_lng` | Float | $\text{USD/t}$ | $[400.0, 2000.0]$ | 920.00 | Rotterdam Q3 2026 Platts Quote |
| **Bio-Methanol Price** | `price_biomethanol`| Float | $\text{USD/t}$ | $[800.0, 3000.0]$ | 1650.00 | European Alternative Fuel Index |
| **Green Ammonia Price**| `price_greenammonia`| Float | $\text{USD/t}$ | $[1000.0, 4000.0]$| 1750.00 | Projected Renewable PtA Cost |
| **Green H2 Price** | `price_greenh2` | Float | $\text{USD/t}$ | $[3000.0, 12000.0]$| 6200.00 | Electrolytic Liquid Hydrogen |
| **Port Electricity Rate**| `price_shore_kwh` | Float | $\text{USD/kWh}$| $[0.05, 0.80]$ | 0.22 | Industrial High-Voltage Berth Tariff |
| **Carbon Levy / ETS** | `price_carbon_tco2` | Float | $\text{USD/t}$ | $[0.0, 300.0]$ | 85.00 | EU ETS Maritime Compliance Allowance |
| **WtW Factor VLSFO** | `ef_wtw_vlsfo` | Float | $\text{tCO}_2\text{e/t}$| $[3.0, 4.5]$ | 3.747 | IMO MEPC.391(81) LCA Guidelines |
| **WtW Factor MGO** | `ef_wtw_mgo` | Float | $\text{tCO}_2\text{e/t}$| $[3.0, 4.5]$ | 3.881 | IMO MEPC.391(81) LCA Guidelines |
| **WtW Factor Bio-MeOH** | `ef_wtw_biomethanol`| Float | $\text{tCO}_2\text{e/t}$| $[0.1, 1.5]$ | 0.299 | Certified RED II Biomass Pathway |
| **WtW Factor Green NH3**| `ef_wtw_greenammonia`| Float | $\text{tCO}_2\text{e/t}$| $[0.05, 0.5]$ | 0.186 | Renewable Electrolysis Pathway |
| **Shore Power Grid EF** | `ef_shore_kwh` | Float | $\text{kgCO}_2\text{e/kWh}$| $[0.0, 0.8]$ | 0.075 | European Average Grid Baseline |

---

## 6. Output and Performance Target Metrics

| Metric Name | Field Identifier | Data Type | Units | Description & Formula |
| :--- | :--- | :--- | :--- | :--- |
| **Daily Fuel Rate** | `daily_fuel_t_day` | Float | $\text{t/day}$ | Total fuel consumption per 24 hours under steady state |
| **Instantaneous Fuel Mass Flow**| `fuel_flow_kg_s` | Float | $\text{kg/s}$ | $\dot{m}_f = \text{daily\_fuel\_t\_day} / 86.4$ |
| **Voyage Total Fuel Mass** | `voyage_fuel_tonnes`| Float | $\text{t}$ | $\sum_{s} F_{day}(s) \times \left(\frac{D_s}{24 \cdot V_s}\right)$ |
| **Voyage Total OPEX** | `total_opex_usd` | Float | $\text{USD}$ | Fuel Cost + Shore Power Cost + Carbon Penalty |
| **Voyage Lifecycle GHG** | `lifecycle_ghg_tco2e`| Float | $\text{tCO}_2\text{eq}$ | $\sum \text{Fuel}_f \times EF_{wtw, f} + \text{Elec} \times EF_{shore}$ |
| **Elapsed Transit Time** | `transit_time_hours`| Float | $\text{h}$ | $\sum \frac{D_s}{V_s} + T_{port}$ |
| **Hypervolume** | `hypervolume` | Float | Dimensionless | Volume in objective space dominated by Pareto front |
| **Inverted Generational Distance**| `igd` | Float | Dimensionless | Proximity of Pareto front to true optimal reference front |
| **Spacing Metric** | `spacing` | Float | Dimensionless | Standard deviation of distances between neighboring Pareto points |
