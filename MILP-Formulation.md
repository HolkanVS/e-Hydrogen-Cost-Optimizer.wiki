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
HS^{cost} = HS^{Cap}(c^{HS} + \sum_{\substack{t = 0}}^n\frac{o^{HS}}{(1+r)^t})
\end{equation}
```
```math
\begin{equation}
BS^{cost} = BS^{Cap}(\sum_{\substack{j = 0}}^ {\frac{n}{n^{BS}}}(\frac{c^{BS}}{(1+r)^{j \cdot n^{BS}}}) + \sum_{\substack{t = 0}}^n\frac{o^{BS}}{(1+r)^t})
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
    E^{Demand}_t  = e^{EY} EY^{Gen}_{i,t} + \frac{BS^{Store}_t}{\theta^{BSstore}}, \quad \quad \forall t \in T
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
Constraints fro hydrogen storage operation:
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

- **T**: Set of timesteps *t* that the model will optimize for (hourly)

## Parameters

- **d**: Demand for end fuel (hydrogen in this case) in total simulation period (yearly demand).
- **θᵗʷ**: Capacity factor of wind energy source at timestep *t*.
- **θᵗˢ**: Capacity factor of solar energy source at timestep *t*.
- **θᴴˢˢᵗᵒʳᵉ**: Efficiency of storing hydrogen.
- **θᴮˢˢᵗᵒʳᵉ**: Efficiency of storing energy in battery.
- **θᴴˢᵈᵉᵖˡᵒʸ**: Efficiency of deploying hydrogen from storage.
- **θᴮˢᵈᵉᵖˡᵒʸ**: Efficiency of deploying energy from battery.
- **cʷ**, **cˢ**, **cᴱʸ**: CAPEX costs for wind, solar, and electrolyzer.
- **cᴴˢ**, **cᴮˢ**: CAPEX costs for hydrogen and battery storage.
- **oʷ**, **oˢ**, **oᴱʸ**: Fixed OPEX costs for wind, solar, and electrolyzer.
- **oᴴˢ**, **oᴮˢ**: Fixed OPEX costs for hydrogen and battery storage.
- **oᴱʸ**: Variable OPEX cost for electrolyzer.
- **eᴱʸ**: Energy usage per unit (MWh) output of H₂ in electrolyzer (kg).
- **sᴱʸ**: Stack size capacity for electrolyzer (MW).
- **n**: Plant lifetime (years), often 20–30 years.
- **nᴿᴱ**: Renewable technology lifetime (years).
- **nᴱʸ**: Electrolyzer lifetime (years).
- **nᴮˢ**: Battery lifetime (years).
- **r**: Discount rate on an annual basis.
- **uᴮˢ**: Upper bound of battery energy level (0–1).
- **mᴮˢ**: Lower bound of battery energy level (0–1).
- **BSᴰᵘʳᵃᵗⁱᵒⁿ**: Maximum discharge time for battery (hours).
- **maxBSᴾᶜᵃᵖ**: Maximum battery power capacity to build (MW).
- **maxHSᶜᵃᵖ**: Maximum hydrogen storage capacity to build (kg).

## Decision Variables

- **Wᶜᵃᵖ**, **Sᶜᵃᵖ**: Total nameplate wind and solar capacity to build (MW).
- **EYᶜᵃᵖ**: Total number of model stacks to build (integer).
- **BSᶜᵃᵖ**: Total battery power capacity to build (MW).
- **BSᴱᶜᵃᵖ**: Total battery energy capacity to build (MWh).
- **BSᴾᶜᵃᵖ**: Total battery power capacity to build (MW).
- **HSᶜᵃᵖ**: Total hydrogen storage capacity to build (kg).
- **EYᴳᵉⁿₜ**: Amount of H₂ produced from stacks of electrolyzer at timestep *t*.
- **HSˢᵗᵒʳᵉₜ**, **BSˢᵗᵒʳᵉₜ**: Amount of hydrogen and energy stored at timestep *t*.
- **HSᴬᵛᵃⁱˡₜ**, **BSᴬᵛᵃⁱˡₜ**: Amount of hydrogen and energy available in storage at timestep *t*.
- **HSᴰᵉᵖˡₜ**, **BSᴰᵉᵖˡₜ**: Amount of hydrogen and energy deployed at timestep *t*.
