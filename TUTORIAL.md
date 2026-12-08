# WebURBS Tutorial: From First Project to Results

2026-12-04 · KJN

## 1. Overview

WebURBS lets you build an energy-system model in the browser, run it on the urbs optimizer, and read the results as charts. You never touch Python or the urbs Excel file directly.

[urbs](https://github.com/tum-ens/urbs) is the linear optimisation model from TUM's Chair of Renewable and Sustainable Energy Systems (ENS). Given demand time series, it finds the cheapest mix of generation, storage and transmission to meet them. [WebURBS](https://github.com/tum-ens/weburbs) is its web front-end: a Vue.js app, a Django backend that stores your projects, and an optimizer service that runs urbs with GLPK or Gurobi.

This tutorial is written for students and researchers using a hosted WebURBS instance. It follows the code on the `master` branch as of commit `f6e0293` (2026-11-24), and every step was checked on a live WebURBS instance on 2026-12-04, with the solver runs repeated on 2026-12-07. Labels may drift in later versions.

**What you will be able to do by the end:**

- Build a single-site model with solar, a battery and a diesel backup
- Run it, read cost and dispatch results, and find out why a model is infeasible
- Compare several scenarios side by side
- Move models in and out of WebURBS as Excel or `.urbs` config files

```mermaid
flowchart TD
    A["1. Create project"] --> B["2. Add site + coordinates"]
    B --> C["3. Configure demand"]
    C --> D["4. Add processes + storage"]
    D --> E["5. Simulate"]
    E --> F["6. Read + compare results"]
    F -. "next scenario: duplicate, change one input" .-> D
```

Steps 1 to 5 build one scenario; every further scenario is a copy with one input changed, read side by side in Compare Results.

## 2. Key concepts

Every WebURBS model is the same urbs model: a set of **sites**, each with **commodities** that flow through **processes** and **storage**, solved hour by hour over one year (8,760 time steps) for the lowest total cost.

| Concept | What it is | Example from the default data |
| --- | --- | --- |
| Site | A location with coordinates and usable area | A village, a district, a country node |
| Commodity | Anything that flows: energy, fuel, emissions, water | Elec (MWh), Diesel (l), CO2 (tonnes) |
| Process | A converter: commodities in, commodities out | Photovoltaics: Solar in, Elec out |
| Storage | Stores one commodity over time | Lithium-ion Battery on Elec |
| Demand | An hourly profile that must be met | "Food_Restaurant" load profile |
| SupIm | Hourly availability (0 to 1) of a renewable resource | Solar or Wind capacity factor |
| Transmission | A link moving a commodity between two sites | Power line from site A to site B |

**Commodity types decide how a commodity behaves.** Picking the wrong type is the most common modelling mistake.

| Type | Meaning in the model | Needs |
| --- | --- | --- |
| SupIm | Renewable resource, limited by an hourly profile | A SupIm time series |
| Demand | Must be supplied every hour | A demand time series |
| Stock | Can be bought at a fixed price (fuels) | Price, optional limits |
| Env | Emission or by-product, can be capped | Optional limit, e.g. CO2 |
| Buy / Sell | Traded at an hourly market price | Buy/sell price series (advanced) |

**Units matter.** Each commodity has a capacity unit (e.g. MWh) and a rate unit (e.g. MW). The default data uses MWh, MW and tonnes. Keep a project consistent so that costs per unit of capacity line up.

**Process cost fields** follow urbs: investment cost per unit of capacity, fixed cost per year, variable cost per unit of output, plus WACC and depreciation period, which annualise the investment.

## 3. Getting access and finding your way around

You need an approved account before you can create projects. Approval is manual, so register a day before you need it.

1. Open your WebURBS instance (ask your course or chair for the address). The start page shows only **Login**: click it.
2. On the login page, click **Create today!** and enter a username, e-mail and password.
3. Click the verification link sent to your e-mail.
4. Wait for an administrator to approve the account, then **Sign In**.

Forgot your password? Use **Forgot password?** on the login page.

**The interface has three parts:**

- **Header** with the menu button (opens the sidebar on small screens) and **Logout**.
- **Sidebar** with **Home**, the open project's pages, **Energy Diagram**, **Delete Project**, the **Advanced mode** switch, **Docs** (built-in help and version history) and **Compare Results**.
- **Main area** showing the page you picked.

Inside a project the sidebar lists, in order: Global, Sites, Commodities, Demand, SupIm, Processes, Storage, Transmission, DSM, BuySellPrice, TimeVarEff and Simulation. Entries shown in orange appear only in **Advanced mode** (Commodities, SupIm, Transmission, DSM, BuySellPrice, TimeVarEff). Advanced mode is on by default; turning it off gives beginners a shorter menu and a one-click **Simulate** button.

## 4. Walkthrough: a solar-battery village microgrid

In this exercise you size PV, a battery and a diesel backup for a small off-grid village, and let urbs pick the cheapest mix. Expect about 20 minutes plus solver time.

**Shortcut:** to skip the build, download [`examples/village-microgrid.urbs`](examples/village-microgrid.urbs) from this repository and import it with **Create from Config** (section 8). The file holds the finished base case without its solar profile, so after importing, open **SupIm**, click **Query SupIm**, choose **Solar** and click **Query** once. Wait until the chart shows a full year of data: the simulation fails with `('Village', 'Solar')` until it does. Then continue with section 5.

Each page ends with a green next-step button (**Demand >>**, **Processes >>**, **Storage >>**, **Simulation >>**) that takes you to the next step in this order.

### Step 1: Create the project

1. On **Home**, click **Create Project**.
2. Name it `village-microgrid` and add a one-line description, e.g. "PV + battery + diesel, base case".
3. Click **Create**. You land on the new project's **Sites** page.

The arrow beside **Create Project** also offers **Create from Excel**, **Create from Config** and **Load Default** (section 8).

### Step 2: Global limits (optional)

The **Advanced** panel on the create form (and later the **Global** page) holds a **CO2 Limit** and a **Cost limit** for the whole model. They default to 150,000,000 t and 35,000,000,000 €, which never bind for a village. Leave them for the base case; you will tighten the CO2 limit in exercise 3.

### Step 3: Add a site

1. In **New Site**, enter the name `Village`.
2. Enter coordinates in degrees, minutes and seconds. The fields are masked: type the hemisphere letter, then the digits, and the symbols fill in. For a site near Polokwane, type `S2354000000` for latitude (shows `S23°54'00.000''`) and `E02927000000` for longitude (`E029°27'00.000''`). Plain decimals such as `-23.9` are silently rejected. Clicking the map instead fills both fields for you.
3. Optionally open **Advanced** and set **Area**, the land available to area-hungry processes such as PV.
4. Click **Create**, then **Demand >>**.

The coordinates matter: WebURBS uses them to fetch solar and wind profiles from [Renewables.ninja](https://www.renewables.ninja/). After saving, the form may display the seconds as `53'60.000''` instead of `54'00.000''`; that is a display rounding quirk and the stored value is correct.

A new site automatically gets the commodity **Elec** and two helper processes: **Curtailpower** (throws away surplus electricity at no cost) and **Slack power plant** (supplies any shortfall at an absurd cost, about 1 billion € per MW). The slack plant keeps the model solvable; if it shows output in your results, your system cannot meet demand any other way.

### Step 4: Define the demand

1. The **Demand** page shows `Village` with the **Elec** commodity and "No Demand configured".
2. Click **Configure**. In **Select a default**, pick a profile and click **Add**. `Middle Consumption Estimate` is a household profile; there are also profiles for schools, clinics, churches, shops and machines.
3. Set the quantity next to each profile (e.g. 40 households). Quantities multiply the profile.
4. Click **Save**. A bar chart of monthly totals appears; **Group values** switches to other groupings.

Your own data: **Upload** accepts a `.json` or `.xlsx` file with exactly 8,760 hourly values. The dialog also links to the RAMP tool for building a custom profile.

### Step 5: Add generation

1. Open **Processes** and click **Add Preset**. The dialog closes after each pick, so open it once per process.
2. Add **Photovoltaics**, then **Diesel generator**.

Adding a process also adds its commodities. Photovoltaics brings **Solar**, and WebURBS starts downloading the solar profile for your site in the background. Diesel generator brings **Diesel** (a Stock commodity bought per litre) and **CO2** (an Env commodity).

> **Do not click Query SupIm while the solar profile is loading.** The download takes up to a minute. Until it finishes, the **SupIm** page shows Solar with "No SupIm configured" and an active **Query SupIm** button. Clicking it then saves a second copy of the profile, and the project breaks: the SupIm page stays empty and every simulation fails with "Server Error (500)". Wait and reload instead; once the chart appears, **Query SupIm** greys out.

Click a process card to edit it. The form shows installed, minimum and maximum capacity (MW; -1 means unlimited), investment cost (€/MW), annual fixed cost (€/MW/a) and variable cost (€/MWh); **Advanced** adds WACC, depreciation, minimum load, gradients and the in/out ratios. The preset diesel generator turns 1 litre into 0.3 units of electricity and 2.68 units of CO2, at a variable cost of 10,000 €/MWh.

### Step 6: Add storage

1. Open **Storage**, click **Add Preset** and pick **Lithium-ion Battery** (stores Elec, 90% charge and discharge efficiency, 20-year life).
2. Click the card to check its energy-to-power ratio, initial content and self-discharge.

### Step 7: Check the model before you run it

1. Open **SupIm** and confirm the Solar chart shows twelve monthly bars.
2. Click **Energy Diagram** in the sidebar. It opens a **Sites Map**; click your site's marker to show the **Energy System Diagram** below it. Commodities are vertical lines, processes are boxes and storage units are cylinders. Look for a process whose input nothing supplies, or a demand nothing produces.

Your model is complete: one site, one demand, three real supply options (PV, battery, diesel) plus the two helpers. Continue with section 5 to run it.

## 5. Running a simulation

Open **Simulation** and start a run. With Advanced mode off, **Simulate** starts it straight away with the defaults. With Advanced mode on, **Configure simulation** first opens these options:

| Option | Choices | When to change it |
| --- | --- | --- |
| Solver | **Gurobi** (default), **GLPK** | GLPK is free and always available but much slower on large models; use it if the instance has no Gurobi licence |
| Report | **No report**, **Report**, **With timeseries** | Pick a report to download an Excel (`.xlsx`) result file |
| Timeseries commodity types | Demand, Buy, Sell, Env | Only with "With timeseries": which commodity types get hourly sheets |
| h5 | **No h5**, **Generate h5** | Generate to get the raw urbs result file for your own Python analysis |
| Limited timestep range (test run) | From / To (0 to 8,760) | Run one week (e.g. 0 to 168) to test a new model in seconds before the full year |

**Which solver to pick.** Use **Gurobi**, the default; it is the faster solver. On 2026-12-07 it solved the village model's full year in about 13 seconds. **GLPK** needs no licence and makes a good fallback; it solved the same model in about 30 seconds, with identical results. If a run stops at *Running optimization* with "Solver (gurobi) did not exit normally", the server's Gurobi licence is missing or expired. Run again with GLPK and tell whoever runs the instance.

Click **Simulate** in the popover. A progress panel walks through three stages: **Building Pyomo model**, **Running optimization**, **Preparing result dashboard**. You can leave the page; the run continues on the server. **Stop** cancels a running job.

With a report selected, a fourth stage, **Saving Excel file**, appears before the dashboard. When the run finishes, the results open on the same page and an **XLSX** download button appears.

Every run is saved. Pick earlier runs from **Select a simulation**; the icon beside each shows its status: optimal, infeasible, error or cancelled. Use **Change name** to label runs (e.g. `base`, `co2-cap-50%`) so you can tell them apart in Compare Results.

In Advanced mode, **Configuration** shows the exact input sent to the optimizer (copyable), and **Logs** shows the solver output.

## 6. Reading and comparing results

Start with three questions: what did the system cost, what did urbs build, and did the slack plant run? If slack output is above zero, fix the model before reading anything else.

### The results page

Select a finished run on **Simulation**. The page shows:

- **Costs**: total system cost and CO2, split into Invest, Fixed, Fuel, Variable, Purchase and Environmental (all in €, annualised).
- **Levelised cost** of electricity (or heat) per unit delivered and per unit consumed, plus total energy produced and consumed.
- **Show Results For**: switch between **Electricity** and **Heat**. **Display Units** switches between MW and tonnes and kW and kg; small systems read better in kW.
- **Per site**: installed capacity for each process and storage, and a production chart for the commodity you pick in **Select Commodity for Production View**. Tick **Group values** to see daily or weekly totals instead of 8,760 hourly points.
- **Transmission Flows** (multi-site models): pick a link in **Select Transmission** to see its hourly flow.
- Downloads: **XLSX** for the Excel report and **h5** for the raw urbs output, when you asked for them.

Further down are cost tables: **Electricity technology annual cost breakdown** (energy and each cost category per technology, plus a stacked cost chart), **Process annual cost breakdown** and **Electricity storage annual cost breakdown**. Inside each site's panel you also get **Storage cycles per year** and an hourly balance chart of Elec showing PV output, curtailment, storage charging and discharging, and demand.

**What the base case should look like.** In our checks on 2026-12-04 (GLPK) and 2026-12-07 (Gurobi), with the presets above, 40 households and the Polokwane coordinates, urbs built:

| Result | Value |
| --- | --- |
| Photovoltaics | 0.04 MW (40 kW) |
| Lithium-ion Battery | 0.06 MWh (60 kWh), 223 full cycles a year |
| Diesel generator | 0 MW |
| Slack power plant | 0 MW (demand fully met) |
| Total annual cost | 6,663 €, all investment |
| Energy produced / consumed | 74.1 MWh / 27.8 MWh |
| LCOE per delivered / per consumed | 90 €/MWh / 240 €/MWh |

Diesel is never chosen because the preset charges 10,000 €/MWh to run it, and more than half the PV output is curtailed, which is why cost per consumed MWh is far above cost per delivered MWh. Your numbers will differ with other coordinates, profiles or presets. Switch **Display Units** to **kW & kg**: at MW scale the capacities round to 0.04 and 0.06.

### Comparing scenarios

**Compare Results** (bottom of the sidebar) compares up to 6 **projects**, each using its most recent optimal run. To compare scenarios, make one project per scenario: duplicate the base project on **Home**, change one thing, and simulate.

It draws side by side:

- Cost breakdown by category
- Installed capacity per process and per storage
- Storage full cycles per year
- Annual production per process
- Levelised cost, as **LCOE consumed (per demand)** or **LCOE generated (per delivered)**, in €/MWh or €/kWh, for electricity or heat

## 7. Advanced mode features

These pages map onto the remaining urbs input sheets. Turn on **Advanced mode** to see them.

| Page | What it models | What you enter |
| --- | --- | --- |
| Commodities | Full control over every commodity per site | **Add Preset** or **Add Custom**: name, type, price, max total use, max use per hour, rate and capacity units |
| SupIm | Renewable availability profiles | **Query SupIm** (Renewables.ninja, Solar or Wind at the site's coordinates), **Upload** your own, or **Download** |
| Transmission | Links that move a commodity between two sites | **Add transmission**: from/to site, commodity, type (HVAC or pipe), efficiency, costs, capacity bounds, WACC, depreciation; for HVAC also reactance, base voltage and angle limit |
| DSM | Demand-side management: shifting load in time | Commodity, delay time (h), recovery time (h), efficiency, max shift up and down |
| BuySellPrice | Hourly market prices for Buy and Sell commodities | An hourly price series per commodity |
| TimeVarEff | Hourly efficiency factor for a process (e.g. temperature effects on PV) | **Upload** an 8,760-value series per process |

Uploaded time series must be one JSON list of exactly 8,760 numbers, e.g. `[0, 0, 0.02, 0.11, …]`.

**Grid connection example.** To let the microgrid buy from a grid: add the process **Grid Buy** (brings the Buy commodity **Grid Electricity**), then set its hourly price on **BuySellPrice**. To sell surplus, add a Sell commodity such as **Grid Sell** and a process that turns Elec into it.

**Multi-site example.** Create two sites, then add a transmission for Elec between them. Results gain a **Transmission Flows** chart.

## 8. Importing, exporting and reusing projects

Every project can leave WebURBS as a file and come back in, so you can share models, keep versions, or move between WebURBS and desktop urbs.

| Action | Where | Result |
| --- | --- | --- |
| Duplicate a project | Project card on **Home** | A copy to change for a new scenario |
| Download as config | Project card on **Home** | A `.urbs` file (JSON) with the whole model |
| Download as Excel | Project card on **Home** | An `.xlsx` in the urbs input format, runnable in desktop urbs |
| Create from Excel | Arrow on **Create Project** | A new project from an urbs input workbook; give it a title and upload |
| Create from Config | Arrow on **Create Project** | A new project from a `.urbs` file, uploaded or pasted |
| Load Default | Arrow on **Create Project** | A ready-made example, such as the single-year example model |

**Tip for courses:** an instructor can hand out one `.urbs` file; each student imports it with **Create from Config** and starts from the same model. The base case from section 4 is in this repository as [`examples/village-microgrid.urbs`](examples/village-microgrid.urbs). A `.urbs` file does not store the project description, so imported projects start with an empty one.

The preset processes, commodities, storage and demand profiles you see under **Add Preset** come from the instance's default data. Whoever runs the instance can change them.

## 9. Troubleshooting and exercises

### When something goes wrong

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Run marked **infeasible** | Constraints contradict each other, e.g. a CO2 limit no mix can meet, or capacity upper bounds too low | Click **Show ILP file**. WebURBS computes the conflicting constraints (the IIS) and shows `model.ilp`; the constraint names point to the process, commodity or limit at fault |
| Costs in the billions | The **Slack power plant** is running | Demand cannot be met by real options: raise capacity bounds, add storage, or check the demand scale |
| PV builds nothing | No SupIm profile, or a site at 0°, 0° (open sea) | Check **SupIm**; correct the site's coordinates; **Query SupIm** again, but only if no chart appears after a few minutes and a page reload |
| Upload rejected | File is not one list of exactly 8,760 numbers | Remove headers and extra rows; save as a JSON list |
| Full-year run takes very long | Large model on GLPK | Test with **Limited timestep range** (0 to 168) first; use Gurobi if available |
| Run fails with an error | Solver or server problem | Open **Logs** (Advanced mode) and send them to whoever runs the instance |
| Cannot sign in after registering | E-mail not verified, or not yet approved | Click the verification link; wait for admin approval |
| "Simulation could not be started" with Server Error (500); SupIm page empty | Two solar profiles saved for one commodity, after clicking Query SupIm while the automatic download was still running | The page cannot delete the duplicate. Ask the instance admin to remove one profile, or start a fresh project and wait for the automatic download |
| Fails at Building Pyomo model: `'base_voltage'` | A transmission line with reactance above zero (DC power flow), which the optimizer cannot yet read; a fix has been proposed upstream | Set the line's reactance to 0 to use the transport model |
| Fails at Building Pyomo model: `('Village', 'Solar')` (your site and commodity names) | No solar profile for that site, usually after importing a `.urbs` file such as the example project | Open **SupIm**, click **Query SupIm**, choose **Solar**, **Query** once, and wait for the chart before running again. "SupIm added" appears even if the download failed, so check the chart |
| Fails at Running optimization: "Solver (gurobi) did not exit normally" | No usable Gurobi licence on the server | Configure simulation, choose GLPK, run again |
| Latitude or longitude field stays empty | Decimal degrees typed into the degrees-minutes-seconds mask | Type the hemisphere letter then digits (S2354000000), or click the map |

### Exercises

- [ ] **1. Base case.** Build and run the microgrid from section 4. Record total cost, PV and battery capacity, curtailed energy and whether the slack plant ran.
- [ ] **2. Realistic diesel.** Duplicate the project and set the diesel generator's variable cost to about 300 €/MWh. Does diesel enter the mix, and how do PV and battery sizes change?
- [ ] **3. CO2 cap.** Duplicate the project from exercise 2, set the **CO2 Limit** on **Global** to half its emissions, and run. Compared with exercise 2, how much does total cost rise, and how many tonnes of CO2 are saved? Divide the first by the second to get the cost of each tonne avoided (€/t).
- [ ] **4. Cheaper batteries.** Halve the battery's investment cost. How much curtailment disappears?
- [ ] **5. Wind.** Add **Wind park** and compare. Does a mix of wind and solar need less storage?
- [ ] **6. Compare.** Open **Compare Results**, select all your projects, and explain the cost breakdown and LCOE differences in three sentences.
- [ ] **7. Two villages.** Add a second site 20 km away with a different demand and connect the sites with an Elec transmission. Set its reactance to 0: DC power flow (reactance above zero) does not work yet. Is it cheaper to share one PV plant?

## Sources

- [tum-ens/weburbs on GitHub](https://github.com/tum-ens/weburbs): README, `docs/Config.md` and frontend/backend source, commit `f6e0293`
- [tum-ens/urbs on GitHub](https://github.com/tum-ens/urbs) and [urbs documentation](https://urbs.readthedocs.io/)
- [WebURBS instance at Wits](https://www.eie.wits.ac.za/weburbs): walkthrough, simulations and results checked live, 2026-12-04 and 2026-12-07

---

© 2026 KJN. This tutorial is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0).
