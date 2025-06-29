This section demonstrates how to use the **e-Hydrogen Cost Optimizer** with real-world data, specifically tailored to reflect planned projects in Saudi Arabia. To run the application for this case, input the provided values corresponding to renewable energy capacities, electrolyzer types, and hydrogen demand projections from the selected project. These values represent a close-to-realistic scenario based on the Kingdom's ambitious renewable energy targets and hydrogen production goals. By running the application with this dataset, users can explore insights such as cost structures, optimal system configurations, and performance metrics under local conditions. This example serves as a guide for users to adapt the tool to other regional projects or scenarios. 
|     Parameter    |     Value    |     Units   / Comments    |
|---|---|---|
|     Location    |     Duba   [27.35 , 35.70]    |     Decimal   coordinates [Longitude, Latitude]    |
|     Simulation Lifetime    |     30    |     years    |
|     Hydrogen   Demand    |     600000    |     kg   H2 / day    |
|     Hydrogen Utilization Ratio    |     99    |     %    |
|     Return   Rate / WACC    |     5    |     %    |
|     Photovoltaics (PV)    |     “Saudi Arabia 2023”    |          |
|     Wind   Turbines    |     “Onshore-Other   Asia 2023”    |          |
|     Storage    |     “LFP 2019 (60MW)-4h”    |          |
|     Water   Desalination    |     “Saudi   Arabia 2023”    |          |
|     Electrolyzer Parameters    |     “PEM Low Cost High Efficiency-2020”    |          |
|     Hydrogen   Storage    |     “Aboveground   tanks-35bar”    |          |

When running the **e-Hydrogen Cost Optimizer** with these input values, the optimizer shows a value of **2.89 \$/kg H₂** for a scenario that guarantees a **daily demand**, and **2.67 \$/kg H₂** for a scenario that guarantees a **yearly demand**.

If the user wants to understand more about the different results given for the same scenario, the **results table** can provide some useful insights.
<div align="center">
  <table>
    <tr>
      <td><img src="wiki_images/daily.png" width="300" alt="Daily scenario"></td>
      <td><img src="wiki_images/yearly.png" width="300" alt="Yearly scenario"></td>
    </tr>
    <tr>
      <td align="center"><em>Daily demand scenario</em></td>
      <td align="center"><em>Yearly demand scenario</em></td>
    </tr>
  </table>
</div>

When the **e-Hydrogen Cost Optimizer** optimizes to guarantee a daily demand, it takes into account the worst day in terms of electricity production by solar PV and wind turbines. Therefore, the whole system usually is oversized to compensate for this minimal electricity input (i.e., hydrogen storage). On the other hand, when it optimizes to guarantee a yearly demand, the system can produce the hydrogen whenever it has available ‘good’ electricity production from solar PV and wind turbines. This variation can be seen in the Renewables Analysis tab. 

> Continue by reading the [MILP Formulation](MILP-Formulation) section to understand how the optimization works in detail.
