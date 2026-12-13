# 空間掠食者—獵物模擬器｜波與螺旋

Live: https://kavalan-whisky.github.io/spatial-predator-prey/

Spatial predator–prey reaction–diffusion simulator (zh-Hant UI, single-file, no dependencies).

## Features
- Logistic prey + Lotka–Volterra predation + diffusion for both species, producing travelling waves and spiral phase patterns
- Controls: prey birth rate, predator death rate, predation rate, prey/predator movement (diffusion) rates
- Population-total chart showing lagged oscillations; paint prey/predators/refuges with brush (touch + mouse)
- Refuge/habitat patches (predation efficiency 15% inside), preset refuge patches
- Events: drought, predator removal, reintroduction; extinction/recovery detection with event log
- Spiral initial condition button; pause/play, reset, speed control

## How it works
`∂P/∂t = rP(1−P/K) − aPH/(1+ahP) + D_prey∇²P`, `∂H/∂t = e·aPH/(1+ahP) − mH + D_pred∇²H` (Rosenzweig–MacArthur, Holling type-II) on a 72×72 periodic grid, explicit Euler (dt=0.04). A well-mixed RK4 version is exposed for comparison/testing.

## Caveats
Continuous-density PDE (not individual-based), movement approximated as diffusion, no age structure or demographic stochasticity, illustrative parameters. Educational use only; not for conservation/management decisions.
