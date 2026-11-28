---
title: "If someone hands me a pattern of points, can I tell what generated it?"
description: "This week a colleague gave a talk that got me thinking about an old undergraduate project of mine."
categories: [lessons-in-maths]
---

This week a colleague gave a talk that got me thinking about an old undergraduate project of mine.  His main question was “If someone hands me a pattern of points, can I tell what generated it?”. The methods for doing that were based on the two papers DeepSets and [PointNet](https://stanford.edu/~rqi/pointnet/) by DeepSets (Zaheer et al., 2017) and PointNet (Qi et al., 2017), respectively.

PointNet uses one Multi-Layer Perceptron (MLP) to extract features from each coordinate, e.g. a 3D scan point (x,y,z) , to create a summary table. The summary table output consists of object points (as rows) and object traits, as columns and gives the each tale entry shows how strongly that feature responds to that point. A final pooling layer then takes the strongest clues found across all dots and condenses it into a summary table. Then a second neural network takes the summary and predicts what the object is (such as a chair, car, or airplane).

Deep Sets uses a similar approach for sets of elements. However, it takes instead of taking the strongest (max-pooling) score across the points, it uses sum-pooling layer which adds up the values in each column.

My colleague was trying to use these approaches to learn patterns of different Spatial Point processes such as the Homogeneous Poisson process, Neyman–Scott process, Thomas process, Matérn cluster process, Gauss–Poisson process, Cauchy cluster process. He’d simulated patterns of points from several of the spatial point processes, then trained tree models and neural networks to work backwards. Given a new pattern, could a classifier recognise which model had generated it? And could a regression model estimate the parameters used to produce it?

My colleague was interested in where points occurred. In my undergraduate project, I’d been interested in when events occurred. I was fitting another point process with memory - the Hawkes process, where each arrival raises the rate of further arrivals.  The self-exciting processes can be expressed in this format: if event $$i$$ occurred at location $$x_i$$ and time $$t_i$$, the conditional event rate at $$(x,t)$$ is

<div class="overflow-auto">
\[ \lambda(x,t\mid\mathcal H_{t^-}) = \underbrace{\mu(x,t)}_{\text{background rate}} + \underbrace{\sum_{i:\,t_i&lt;t} g(x-x_i,\,t-t_i)}_{\text{contributions from earlier events}}. \]
</div>

At the time, I was simply trying to do inference on the parameters of a three-parameter-Hawkes process. At the same time, I studied Bayesian methods and learnt about Kalman and Particle filters to do inference, by estimating a hidden state from noisy observations. Both the methods use a transition density $$f(x_t\mid x_{t-1})$$, describing how the state moves, and an observation density $$g(y_t\mid x_t)$$, describing what you might observe at a given state. Then suppose you already have yesterday’s filtering distribution $$p(x_{t-1}\mid y_{1:t-1})$$. Today you do two calculations.

Predict. Average over all possible states yesterday to obtain a distribution for today:

<div class="overflow-auto">
\[ p(x_t\mid y_{1:t-1}) =\int f(x_t\mid x_{t-1})\, p(x_{t-1}\mid y_{1:t-1})\,dx_{t-1}. \]
</div>

Update. Once today’s observation $$y_t$$ arrives, apply Bayes’ rule:

<div class="overflow-auto">
\[ \underbrace{p(x_t\mid y_{1:t})}_{\text{filtered}} \;\propto\; \underbrace{g(y_t\mid x_t)}_{\text{likelihood of today's observation}} \underbrace{p(x_t\mid y_{1:t-1})}_{\text{predicted}}. \]
</div>

In the examples I studied, the hidden state was continuous and observations arrived at discrete times. The Kalman filter computed the filtering distribution exactly in the linear Gaussian case, while a particle filter approximated it using weighted samples.

At the same time, I was also taking classes in time series and Dynamic Asset Pricing. n Time Series, I studied discrete-time models for real-valued data, including AR, MA, ARIMA, SARIMA and VAR models, as well as GARCH models for time-varying volatility. In Dynamic Asset Pricing, I was introduced to Itô calculus and its use in modelling how asset prices evolve in continuous time.

Looking back, I’d come across so many ways to make sense of temporal data, from modelling when events occur to estimating a hidden state as new observations arrive. For my own amusement, I made a little table of the models and methods I’d studied and the questions each one helps answer. Here is my little table summary:

<div class="table-responsive">
  <table class="table table-sm">
    <thead>
      <tr>
        <th scope="col">Time</th>
        <th scope="col">Discrete states</th>
        <th scope="col">Continuous states</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">Discrete time</th>
        <td>Finite-state Markov chains, finite-state hidden Markov models (HMMs), simple random walks, binomial trees, Galton–Watson branching processes</td>
        <td>AR, MA, ARMA, ARIMA, SARIMA, VAR, GARCH, linear Gaussian state-space models, Kalman filtering, sequential Monte Carlo (particle filtering)</td>
      </tr>
      <tr>
        <th scope="row">Continuous time</th>
        <td>Temporal point processes (event counts), including Poisson, Hawkes and renewal processes. Continuous-time Markov chains, birth–death processes, M/M/1 queue-length processes</td>
        <td>Brownian motion, geometric Brownian motion (Black–Scholes), Ornstein–Uhlenbeck, Cox–Ingersoll–Ross (CIR), Heston, Merton jump-diffusion, Kalman–Bucy filtering</td>
      </tr>
    </tbody>
  </table>
</div>

I’ve placed the filtering methods according to the state-space models I studied. But particle filtering, for example, can also be used with discrete hidden states.

Discrete-time, discrete-state models are useful when we track categories at regular intervals, such as a firm’s credit rating each quarter. Discrete-time, continuous-state models suit numerical measurements recorded at regular intervals, such as daily returns or monthly inflation. Continuous-time, discrete-state models are useful when the timing of individual events matters. For example, a Hawkes process can model trade arrivals, with the trade count increasing by one at each arrival. Continuous-time, continuous-state models, such as Itô diffusions, are useful when we want to describe how a quantity like an asset price evolves between observations.

Furthermore, in continuous-time event models, each event has an arrival time $$T_n$$ of the $$n$$th event in a given stream, so we can study the waiting time $$T_n-T_{n-1}$$ between successive events too. For example, a multivariate Hawkes process could help us study how war news and oil trading cluster in time. Suppose we record the exact times of Donald Trump’s posts about the war in Iran, or when news breaks of a Ukrainian missile strike on a Russian oil refinery, and when each Brent crude oil futures trade takes place. Do Trump’s posts tend to come in bursts? After a post or a strike report, do trades start arriving closer together? Using the recent history of social media posts, reports and trades, the multivariate Hawkes model can estimate whether trading picks up after the news arrival and, if so, how long that increase lasts.

In summary, a time series model might help me predict tomorrow’s oil price. A filter might help me estimate how volatile the market is right now. And with a point process, I might ask how many trades occur in the minutes after news of a refinery strike breaks  and whether they arrive in tighter bursts than usual.
