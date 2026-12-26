# Least Squares Estimation

Mathematical notes and Python simulations applying least squares to sensor calibration and robot localization. Both experiments use synthetic data, not physical hardware.

## Problem and goal

Noisy measurements rarely satisfy every model equation exactly. Least squares estimates unknown parameters by minimizing the sum of squared residuals. This project implements the method in two engineering applications and evaluates estimation errors.

## Mathematical foundation

For a linear model $A\theta\approx b$, minimize $J(\theta)=\|b-A\theta\|^2$. Setting the gradient to zero gives $A^TA\hat\theta=A^Tb$. When $A$ has full column rank, the solution is unique. The notebooks solve the normal equations with NumPy. For ill-conditioned problems, QR or SVD-based solvers are preferable.

## Experiments

1. [Ultrasonic sensor calibration](01_sensor_calibration/sensor_calibration.ipynb): estimate scale and bias, correct new readings, evaluate RMSE and stopping decisions.
2. [Range-based robot localization](02_robot_localization/robot_localization.ipynb): estimate 2D position from four anchors, evaluate noise sensitivity and anchor geometry.

## Objectives

- Derive and implement the normal equations.
- Construct measurement matrices for two applications.
- Evaluate estimation accuracy using simulation and plots.

## Running the notebooks

Open either notebook in Google Colab or Jupyter and run cells in order. Dependencies: NumPy and Matplotlib. Figures are saved in each experiment’s `figures/` folder.

## Results and limitations

See each notebook for plots and numerical results. These are synthetic experiments, not evidence of performance on physical hardware.

## Future work

Validate with physical measurements; compare ordinary, weighted and recursive least squares; investigate nonlinear localization and realistic ranging errors.
