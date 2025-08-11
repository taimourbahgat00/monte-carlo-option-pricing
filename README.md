Monte Carlo Option Pricing with Antithetic Variates
This project implements a Monte Carlo simulation to price a European call option using antithetic variates for variance reduction.
It compares the Monte Carlo result with the Black–Scholes analytical formula and computes the main option Greeks.
Interactive sliders (via ipywidgets) allow real-time exploration of parameter changes.

Features
Monte Carlo pricing of European call options

Variance reduction using antithetic variates

Black–Scholes closed-form solution

Greeks computation: Delta, Gamma, Vega, Theta, Rho

Interactive sliders for live parameter tuning

Histogram of terminal stock prices

Sample price path visualization

Installation
Clone the repository:

bash
Copy code
git clone https://github.com/taimourbahgat00/monte-carlo-option-pricing.git
cd monte-carlo-option-pricing
Install dependencies:

bash
Copy code
pip install -r requirements.txt
Usage
Run the Jupyter Notebook:

bash
Copy code
jupyter notebook monte_carlo_option_pricing.ipynb
Adjust parameters with the interactive sliders:

S0 : Initial stock price

sigma : Volatility

K : Strike price

T : Time to maturity (in years)

r : Risk-free interest rate

M : Number of time steps

N_paths : Number of simulated paths

Example Output
Monte Carlo price vs. Black–Scholes price

Computed Greeks: Delta, Gamma, Vega, Theta, Rho

Histogram of terminal stock prices

Stock price paths over time

Background
Black–Scholes formula for European call option price:

mathematica
Copy code
C = S0 * N(d1) - K * exp(-r * T) * N(d2)
where:

r
Copy code
d1 = [ ln(S0/K) + (r + 0.5 * sigma^2) * T ] / (sigma * sqrt(T))
d2 = d1 - sigma * sqrt(T)
N(x) = Cumulative distribution function (CDF) of the standard normal distribution
phi(x) = Probability density function (PDF) of the standard normal distribution
Greeks Formulas
Delta = N(d1)

Gamma = φ(d1) / (S0 * σ * √T)

Vega = S0 * √T * φ(d1)

Theta = - (S0 * φ(d1) * σ) / (2√T) - rK e^(-rT) N(d2)

Rho = K T e^(-rT) N(d2)

Academic Relevance
This project is valuable for:

Finance students learning option pricing and risk management

Physics students studying stochastic processes and simulations

Researchers interested in variance reduction techniques in Monte Carlo simulations

Concepts demonstrated:

Stochastic process simulation (Geometric Brownian Motion)

Antithetic variates for variance reduction

Comparison of numerical and analytical pricing methods

Sensitivity analysis via Greeks