This section provides a detailed description of the mathematical model used by the **e-Hydrogen Cost Optimizer** to achieve the best total system cost. This model employs Mixed-Integer Linear Programming (MILP) to balance the complex interactions between renewable energy generation, storage systems, and hydrogen production. By defining variables such as system capacities, energy flows, and hydrogen production rates, the MILP framework identifies cost-optimal solutions while adhering to operational and technical constraints. This section serves as a comprehensive reference for users who wish to understand the underlying optimization process and its role in producing accurate and actionable insights. 

This model is adapted and modified from ​[[1]](https://doi.org/10.1016/j.ijhydene.2023.12.075)​. 

The levelized cost of hydrogen (LCOH) is computed as:

```math
\begin{equation}
    LCOH=\frac{\text{Total Lifetime Costs}}{\text{Total Lifetime H} _2 \text{ Production}}=\frac{CAPEX+\sum_{n}^{N}\frac{OPEX}{(1+r)^n}+\sum_{n}^{N}\frac{Water Cost}{(1+r)^n}}{\sum_{n}^{N}\frac{H_{prod}}{(1+r)^n}}
\end{equation}
```

Due to the nature of the LCOH formula (i.e., a fractional function) it cannot be optimized by linear programming. Hence, the numerator becomes the objective function to minimize in the optimization model. 

# Objective Function

$$
\min \text{Total Lifetime Costs}
$$  
$$
\begin{equation}
\min \quad W^{cost} + S^{cost} + EY^{cost}  + HS^{cost} + BS^{cost}
\end{equation}
$$

The water cost is not included in the objective function because it does not have any decision variables to optimize, while the rest of the Total Lifetime Cost terms do.

Where:

```math
\begin{equation}
W^{cost} = W^{Cap}(\sum_{\substack{j = 0}}^{\frac{n}{n^{RE}}}(\frac{c^{W}}{(1+r)^{j \cdot n^{RE}}}) + \sum_{\substack{t = 0}}^n\frac{o^{W}}{(1+r)^t})
\end{equation}
```
```math
\begin{equation}
S^{cost} = S^{Cap}(\sum_{\substack{j = 0}}^ {\frac{n}{n^{RE}}}(\frac{c^{S}}{(1+r)^{j \cdot n^{RE}}}) + \sum_{\substack{t = 0}}^n\frac{o^{S}}{(1+r)^t} )
\end{equation}
```
```math
\begin{equation}
EY^{cost} = s^{EY}_{i}EY^{Cap}(\sum_{\substack{j = 0}}^ {\frac{n}{n^{EY}}}(\frac{c^{EY}}{(1+r)^{j \cdot n^{EY}}}) + \sum_{\substack{t = 0}}^n\frac{o^{EY}}{(1+r)^t})
\end{equation}
```
```math
\begin{equation}
BS^{cost} = \sum_{\substack{j = 0}}^ {\frac{n}{n^{BS}}}(BS^{PCap}\frac{c^{BS_{power}}}{(1+r)^{j \cdot n^{BS}}}+BS^{ECap}\frac{c^{BS_{energy}}}{(1+r)^{j \cdot n^{BS}}}+) + BS^{PCap} \sum_{\substack{t = 0}}^n\frac{o^{BS_{power}}}{(1+r)^t})
\end{equation}
```
```math
\begin{equation}
HS^{cost} = HS^{Cap}(c^{HS} + \sum_{\substack{t = 0}}^n\frac{o^{HS}}{(1+r)^t})
\end{equation}
```


# Constraints
General constraints for the whole system:
```math
\begin{equation}
    E^{Demand}_t = E^{Gen}_t, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
    E^{Demand}_t  = e^{EY} EY^{Gen}_{t} + \frac{BS^{Store}_t}{\theta^{BSstore}}, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
    E^{Gen}_t = \theta^{Wind}_t W^{Cap} + \theta^{Solar}_t S^{Cap}+ BS^{Deploy}_t, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
   \sum_{\substack{t = 0}}^{T}(EY^{Gen}_t-HS^{Store}_t+HS^{Deploy}_t)=d, \quad \quad \forall t \in T
\end{equation}
```
Constraints for the electrolyzer operation:
```math
\begin{equation}
    EY^{Gen}_t\leq \frac{s^{EY}}{e^{EY}}EY^{Cap}, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
    e^{EY} EY^{Gen}_{t} \geq BS^{Deploy}, \quad \quad \forall t \in T
\end{equation}
```

Constraints for battery operation:
```math
\begin{equation}
    BS^{Avail}_t = BS^{Avail}_{t-1} + BS^{Store}_{t-1} - \frac{BS^{Deploy}_{t-1}}{\theta^{BSdeploy}}, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
    BS^{ECap} \leq BS^{Duration} BS^{Cap}, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
    BS^{Avail}_t \leq u^{BS} BS^{ECap}, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
    BS^{Avail}_t \geq m^{BS} BS^{ECap}, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
    BS^{Store}_t \leq BS^{ECap}-BS^{Avail}_t, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
    BS^{Store}_t +\frac{BS^{Deploy}_{t-1}}{\theta^{BSdeploy}}\leq BS^{Cap}, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
    BS^{Store}_t \leq \theta^{Wind}_t W^{Cap} + \theta^{Solar}_t S^{Cap}, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
    BS^{PCap}\leq maxBS^{PCap}, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
    \frac{BS^{Deploy}_{t}}{\theta^{BSdeploy}}\leq BS^{Avail}, \quad \quad \forall t \in T
\end{equation}
```
Constraints for hydrogen storage operation:
```math
\begin{equation}
    HS^{Avail}_t = HS^{Avail}_{t-1} + HS^{Store}_{t-1} - \frac{HS^{Deploy}_{t-1}}{\theta^{HSdeploy}}, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
    HS^{Avail}_t \leq HS^{Cap}, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
    HS^{Store}_t \leq HS^{Cap}-HS^{Avail}_t, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
    \frac{HS^{Deploy}_{t}}{\theta^{HSdeploy}}\leq HS^{Avail}, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
    HS^{Store}_t\leq EY^{Gen}_t, \quad \quad \forall t \in T
\end{equation}
```
```math
\begin{equation}
    HS^{Cap}\leq maxHS^{PCap}, \quad \quad \forall t \in T
\end{equation}
```
## Sets
$T$ : Set of timesteps $t$ that the model will optimize for (hourly).

## Parameters
$\theta^{W}_{t}$ : Wind energy source capacity factor at the timestep $t$.
 
$\theta^{S}_{t}$ : Solar energy source capacity factor at timestep $t$.

$\theta^{HSstore}$ : Efficiency of storing hydrogen.

$\theta^{BSstore}$ : Efficiency of storing energy in battery.

$\theta^{HSdeploy}$ : Efficiency of deploying hydrogen from storage.

$\theta^{BSdeploy}$ : Efficiency of deploying energy from battery.

$BS^{Duration}$ : Maximum discharge time for battery (hours).

$c^{BS_{power}}$ : CAPEX for battery storage power capacity (\$/kW).

$c^{BS_{energy}}$ : CAPEX for battery storage energy capacity (\$/kWh).

$c^{EY}$ : CAPEX for electrolyzer capacity (\$/ kW).

$c^{HS}$ : CAPEX for hydrogen storage (\$/kg).

$c^S$ : CAPEX for solar PV power capacity (\$/ kW).
 
$c^W$ : CAPEX for wind turbines power capacity (\$/ kW).

$d$ : Demand for hydrogen in total simulation period (kg H $_2$ /year).

$e^{EY}$: Energy efficiency of electrolyzer (kWh/kg H $_2$ ).

$m^{BS}$: Lower limit (minimum) of battery energy level (0-1).

$maxBS^{PCap}$: Maximum battery power capacity (MW).

$maxHS^{Cap}$: Maximum hydrogen storage capacity (kg).

$n$: System lifetime (years).

$n^{RE}$: Renewable technology lifetime (years).

$n^{EY}$: Electrolyzer lifetime (years).

$n^{BS}$: Battery lifetime (years).

$o^{BS_{power}}$ : OPEX for battery storage power capacity (\$/ kW year). 

$o^{EY}$ : OPEX for electrolyzer capacity (\$/ kW year).

$o^{HS}$ : OPEX for hydrogen storage (\$/ kg year).

$o^S$ : OPEX for solar PV power capacity (\$/ kW year). 

$o^W$ : OPEX for wind turbines power capacity (\$/ kW year).

$r$: Discount rate on an annual basis (0-1).

$s^{EY}$: Stack size capacity for electrolyzer (kW).

$u^{BS}$: Upper limit of battery energy level (0-1).

## Decision Variables
$BS^{ECap}$ : Total battery energy capacity to build (kWh).

$BS^{PCap}$ : Total battery power capacity to build (kW).

$BS^{Store}_t$ : Amount of energy stored in battery at timestep $t$ (kWh).
 
$BS^{Avail}_t$: Amount of energy available in battery at timestep $t$ (kWh).

$BS^{Deploy}_t$: Amount of energy deployed from battery at timestep $t$ (kWh).

$EY^{Gen}_{t}$ : Amount of H$_2$ produced from stacks of electrolyzer at timestep $t$ (kg).

$EY^{Cap}$ : Total number of model stacks to build (integer).

$HS^{Cap}$ : Total hydrogen storage capacity to build (kg).

$HS^{Store}_t$ : Amount of hydrogen stored at timestep $t$ (kg).

$HS^{Avail}_t$ : Amount of hydrogen available in storage at timestep $t$ (kg).
 
$HS^{Deploy}_t$ : Amount of hydrogen deployed from storage at timestep $t$ (kg).

$S^{Cap}$ : Total nameplate solar PV capacity to build (kW).

$W^{Cap}$ : Total nameplate wind turbine capacity to build (kW).