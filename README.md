# weburbs-tutorial

Step-by-step tutorial for WebURBS, the web interface to TUM's urbs energy-system optimisation model. Build a solar-battery village microgrid, run it, read and compare results. Tested on a live WebURBS instance.

**Start here: [WebURBS Tutorial](TUTORIAL.md)**

## What's in the tutorial

1. [Overview](TUTORIAL.md#1-overview): what WebURBS and urbs are, and what you will be able to do by the end
2. [Key concepts](TUTORIAL.md#2-key-concepts): sites, commodities, processes, storage, demand and SupIm, and how commodity types behave
3. [Getting access](TUTORIAL.md#3-getting-access-and-finding-your-way-around): registering, approval and a tour of the interface
4. [Walkthrough](TUTORIAL.md#4-walkthrough-a-solar-battery-village-microgrid): building a solar-battery-diesel village microgrid step by step
5. [Running a simulation](TUTORIAL.md#5-running-a-simulation): solver choice, reports, test runs and run history
6. [Reading and comparing results](TUTORIAL.md#6-reading-and-comparing-results): the results page, the expected base case, and comparing scenarios
7. [Advanced mode features](TUTORIAL.md#7-advanced-mode-features): transmission, DSM, market prices and time-varying efficiency
8. [Importing and exporting](TUTORIAL.md#8-importing-exporting-and-reusing-projects): Excel and `.urbs` files, duplicates and example projects
9. [Troubleshooting and exercises](TUTORIAL.md#9-troubleshooting-and-exercises): common errors and their fixes, plus seven exercises

## Example project

[`examples/village-microgrid.urbs`](examples/village-microgrid.urbs) is the finished base case from the walkthrough: one site near Polokwane, 40 households, PV, a diesel generator and a lithium-ion battery, built with the standard WebURBS presets. Import it with **Create from Config**, then click **Query SupIm** → **Solar** once to fetch the solar profile for the site (it is left out of the file).

## Who it is for

Students and researchers using a hosted WebURBS instance. You need an account on an instance, but no Python or urbs installation. The walkthrough takes about 20 minutes plus solver time.

## Related projects

- [urbs](https://github.com/tum-ens/urbs): the optimisation model
- [WebURBS](https://github.com/tum-ens/weburbs): the web front-end

## License

© 2026 KJN. This tutorial is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). See [LICENSE](LICENSE).
