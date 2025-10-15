When you launch the **e-Hydrogen Cost Optimizer**, the application starts with no preloaded input data. The interface displays a *Navigation* sidebar on the left, guiding users through the workflow, and a *Home* page on the right, where initial system setup begins.

The *Navigation* sidebar shows, in order of appearance, the pages that should be filled and explored to get an optimized result for the desired input scenario. The user shall follow the order proposed. In the following sections, each page is described. Moreover, an example case study is provided. 

# Home Page

<div align="center">
<img src="wiki_images\home.png" width="700" alt="Home page"/> 
<p><em>Home page</em></p>
</div>

The *Home* page provides a quick guide for users explaining in brief how the application works, a Location frame and a System Parameters frame.  

In the Location frame, first, the user must set the location of interest in decimal degrees (coordinates).  

After entering the values of latitude and longitude, the user must click “Submit coordinates” to confirm that the location of interest is displayed. The user can zoom in and zoom out the map embedded and can explore the surroundings by dragging the map.  

In the System Parameters frame, the user shall provide all the detailed information about the system that e-hydrogen production supply chain must follow.  

<div align="center">
<img src="wiki_images\FlowDiagram-01_large.png" width="700" alt="System Scope"/> 
<p><em>System scope of e-hydrogen production</em></p>
</div>

Dropdown menus are available in order to facilitate the user entering some values regarding some components (i.e., photovoltaics (PV), wind turbines, and storage technologies). The sources from which these values were obtained are displayed, and each can be clicked to navigate directly to the corresponding reference. 

If the user wants to enter any specific value related to the interested scenario to model, the user can either type in directly or modify a default value set when selecting an option from a dropdown menu.  

# Hydrogen Production Page

The *Hydrogen Production* page lets the user provide the settings related to the cost of water desalination, electrolyzer and hydrogen storage parameters. 

<div align="center">
<img src="wiki_images\hydrogen_production.png" width="700" alt="Hydrogen Production page"/> 
<p><em>Hydrogen Production page </em></p>
</div>

# LCOH Optimization Page
In the *LCOH Optimization* page, there are two main frames: the optimizer and results frame.  

In the optimizer frame, the user can set whether to guarantee an hourly, daily or yearly demand; these demand values are based on the hydrogen demand input set in the *Home* page.  

After the user has decided which kind of optimization should be run, the button “Optimize!” should be clicked.  

If all the input values from the previous pages were correctly entered (no blank spaces or non-numeric characters) then a status of the optimizer is displayed.  

There are three possible statuses: 

- Optimization failed. 
- Optimization in progress… 
- Optimization completed successfully! 

<div align="center">
<img src="wiki_images\optimization.png" width="700" alt="Optimization page"/> 
<p><em>Optimization frame in the LCOH Optimization page </em></p>
</div>

In the Results frame, results from the optimization model are presented. 
First the electricity produced from solar PV and wind turbines are displayed in a kWh/kWp*year format. This data is extracted from the location provided ([renewables.ninja](https://www.renewables.ninja/)).
Then a table containing the decision variables of the model and some other values are displayed.
Finally, a distribution analysis of the levelized cost of hydrogen (LCOH) is presented in a pie chart form. 

<div align="center">
<img src="wiki_images\lcoh_optimization.png" width="700" alt="LCOH Optimization page"/> 
<p><em>LCOH Optimization page </em></p>
</div>

The MILP that was followed by the optimizer is explained in detail in the [MILP formulation](MILP-Formulation) section.

# Explore Time Series Page

The *Explore Time Series* page lets the user observe the hourly system operation. 
There are two main time periods to plot: day or week. It is also required to specify the day the plot should start. Once the user has defined this, when the “Graph” button is pressed a time series graph is displayed. The user can explore further the graph with the tool bar underneath. 

<div align="center">
<img src="wiki_images\explore_time_series.png" width="700" alt="Explore Time Series page"/> 
<p><em>Explore Time Series page </em></p>
</div>

# LCOH Analysis Page
The *LCOH Analysis* page presents a horizontal bar chart where a further distribution analysis is performed of the levelized cost of hydrogen (LCOH) that the optimization obtained as a result.  

The user shall click the “Graph” button in order to get the chart displayed. The user can explore further the graph with the tool bar underneath.  

<div align="center">
<img src="wiki_images\lcoh_analysis.png" width="700" alt="LCOH Analysis page"/> 
<p><em>LCOH Analysis page </em></p>
</div>

# Renewable Analysis Page
The *Renewable Analysis* page allows the user explore the distribution of electricity produced in the location selected of both solar PV and wind turbines. A boxplot is presented containing monthly values for the entire year. 

The user shall click the “Graph” button in order to get the charts displayed. The user can explore further the graph with the tool bar underneath.  

<div align="center">
<img src="wiki_images\renewables_analysis.png" width="700" alt="Renewables Analysis page"/> 
<p><em>Renewables Analysis page </em></p>
</div>

# Life Cycle Assessment Page

The *Life Cycle Assessment* page lets the user assess the environmental performance of the project previously built on the LCOH Optimization page. In the Life Cycle Impact Assessment (LCIA) frame, the user can select the preferred LCIA method to calculate the Climate Change/Global Warming Potential per kilogram of e-hydrogen.

<div align="center">
<img src="wiki_images\lca.png" width="700" alt="Life Cycle Assessement page"/> 
<p><em>Life Cycle Assessment page </em></p>
</div>

> Continue reading the [Results and Output Files](Results-And-Output-Files) section to explore further all results obtained.
