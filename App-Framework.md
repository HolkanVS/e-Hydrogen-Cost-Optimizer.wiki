The figure below illustrates the internal structure and data flow of the e-Hydrogen Cost Optimizer application. It is divided into four main stages, each representing a core functional layer of the tool:

## e-Hydrogen Cost Optimizer Architecture
<div align="center">

<img src="wiki_images\FlowDiagram-04.png" alt="e-Hydrogen Cost Optimizat Architecture"/>
</div>


### 1. Data Input and Preprocessing

The application begins by gathering and preparing the required data inputs:

- **User-defined parameters** are entered through the graphical user interface, including location and system settings.
- **[Renewables.ninja](https://www.renewables.ninja/)** provides time-series data for solar and wind capacity factors based on the user's location. This external source enables realistic simulation of renewable generation patterns.

This stage ensures that the necessary technical and environmental context is established for accurate modeling.

### 2. Optimization Engine

This represents the core optimization process, powered by:

- **[Pyomo](https://www.pyomo.org/)**, a Python-based algebraic modeling language used to define the mixed-integer linear programming (MILP) problem.
- **[HiGHS](https://highs.dev/#top)**, the solver responsible for computing the optimal solution to the MILP problem.

In this step, the application determines the most cost-effective configuration and operation of energy system components (PV, wind, batteries, electrolyzers, hydrogen storage) to meet the user's hydrogen demand objectives.

### 3. Environmental Assessment and Results

This stage includes both environmental impact analysis:

- **[Brightway](https://docs.brightway.dev/en/latest/)** and the **[ecoinvent](https://ecoinvent.org/)** database are used to perform a life cycle assessment (LCA) of the optimized system, calculating environmental indicators such as Global Warming Potential.

### 4. Visualization and Interpretation

While presenting results, the application offers a set of interactive visualization tools designed to help users intuitively explore and interpret both the optimization outcomes and the environmental impact assessments. These include:

- Time-series graphs of system operation
- Distribution analysis of the Levelized Cost of Hydrogen (LCOH)
- Renewable energy production boxplots
- Life Cycle Impact sankey diagrams

These graphical representations are accessible through the application’s interface, allowing users to gain quick and intuitive insights into system behavior and performance.

Furthermore
- The results are stored in structured output files:
  - An `.xlsx` file containing the techno-economic results
  - A `.csv` file containing environmental impact results

These outputs enable users to review, interpret, and export detailed data for reporting, visualization, or further analysis.These files can be found in the `_internal/modelOutputs/` folder of the app folder. 

> Continue reading the [Page-by-Page Features](Page‐by‐Page-Features) to learn how to use the app.
