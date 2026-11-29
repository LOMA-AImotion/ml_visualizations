# Machine Learning Visualizations

Interactive visualizations for teaching machine learning concepts, developed at AImotion Bavaria (Technische Hochschule Ingolstadt).

## 📐 Mathematical Basics

Foundational mathematical concepts for machine learning and optimization:

- [Convexity Explorer](https://loma-aimotion.github.io/ml_visualizations/convexity_interactive.html) - Interactive exploration of convexity of loss functions
- [Univariate Chain Rule](https://loma-aimotion.github.io/ml_visualizations/chain_rule_univariate_interactive.html) - The chain rule for o = sin(x²) as two nodes in a chain: drag along any plot to move x and see how the local derivatives multiply
- [Chain Rule Explorer](https://loma-aimotion.github.io/ml_visualizations/chain_rule_interactive.html) - The chain rule on a computational graph: values flow forward, gradients flow backward, and every node multiplies the incoming gradient by its own local derivative

## 📊 Probability Theory

Interactive demonstrations of fundamental probability distributions and concepts:

- [Bernoulli Distribution](https://loma-aimotion.github.io/ml_visualizations/bernoulli-plotly.html) - Interactive Bernoulli distribution visualization
- [Bernoulli Distribution (Bar Chart)](https://loma-aimotion.github.io/ml_visualizations/bernoulli-bar.html) - Alternative bar chart representation
- [Bernoulli Likelihood](https://loma-aimotion.github.io/ml_visualizations/bernoulli-llhood_plotly.html) - Likelihood function visualization
- [Bayesian Bernoulli](https://loma-aimotion.github.io/ml_visualizations/bayesian-bernoulli.html) - Bayesian inference with Bernoulli trials
- [Binomial Distribution](https://loma-aimotion.github.io/ml_visualizations/binomial-dist.html) - Interactive binomial distribution
- [Discrete Uniform Distribution](https://loma-aimotion.github.io/ml_visualizations/discrete-uniform.html) - Discrete uniform distribution visualization
- [Continuous Uniform Distribution](https://loma-aimotion.github.io/ml_visualizations/continuous-uniform.html) - Continuous uniform distribution
- [Parametric Distributions](https://loma-aimotion.github.io/ml_visualizations/parametric-dist-plotly.html) - Exploration of parametric distribution families
- [Entropy and Cross-Entropy](https://loma-aimotion.github.io/ml_visualizations/entropy_interactive.html) - How surprised are we? Compare a true distribution with a model to see entropy, cross-entropy and KL divergence, and draw samples to watch cross-entropy emerge as the model's average loss

## 📈 Statistics

Visualizations for statistical inference and sampling concepts:

- [Sampling Distribution](https://loma-aimotion.github.io/ml_visualizations/sampling-plotly.html) - Interactive sampling demonstration
- [Sampling with Confidence Intervals](https://loma-aimotion.github.io/ml_visualizations/sampling-plotly_CI.html) - Confidence interval construction
- [Sampling (Unknown Variance)](https://loma-aimotion.github.io/ml_visualizations/sampling-plotly_unknown_variance.html) - Sampling when population variance is unknown
- [Central Limit Theorem](https://loma-aimotion.github.io/ml_visualizations/central_limit_theorem.html) - Interactive demonstration of the CLT


## 📉 Basic Machine Learning

Linear and logistic regression, their loss functions and training:

- [Squared Error Explorer](https://loma-aimotion.github.io/ml_visualizations/linreg_loss_interactive.html) - Drag a regression line and see the squared errors, SSE, MSE and RMSE of linear regression
- [Gradient Descent Explorer](https://loma-aimotion.github.io/ml_visualizations/linreg_gradient_interactive.html) - From squared errors to the loss landscape: follow each data point's contribution to the gradient and watch gradient descent move across a rotatable 3D loss surface
- [Logistic Regression 2D Explorer](https://loma-aimotion.github.io/ml_visualizations/logreg_2d_interactive.html) - Rotatable 3D view of the plane w⊤x, its sigmoid surface and class regions; adjust weights or train with gradient descent and watch cross-entropy loss and accuracy
- [Squared Error vs Likelihood](https://loma-aimotion.github.io/ml_visualizations/logreg_likelihood_interactive.html) - Why logistic regression uses maximum likelihood instead of squared error: compare both losses per data point, along one weight, and under gradient descent
- [Likelihood Explorer 3D](https://loma-aimotion.github.io/ml_visualizations/likelihood_3d_interactive.html) - How likely is the observed data under the model? Rotatable sigmoid surface with per-point probability bars for the observed labels; maximise the likelihood with gradient ascent
- [Logistic Regression 2D](https://loma-aimotion.github.io/ml_visualizations/log_reg2d.html) - Two-dimensional logistic regression
- [Logistic Regression (Bokeh)](https://loma-aimotion.github.io/ml_visualizations/log_reg_bokeh.html) - Interactive logistic regression with Bokeh
- [Logistic Regression with Gradient](https://loma-aimotion.github.io/ml_visualizations/log_reg_bokeh_gradient.html) - Gradient descent for logistic regression
- [Logistic Regression Video](https://loma-aimotion.github.io/ml_visualizations/log_reg_video.html) - Animated logistic regression training


## 🧠 Neural Networks

Interactive demonstrations of neural network training and optimization:

- [Computational Graph Composer](https://loma-aimotion.github.io/ml_visualizations/comp_graph_composer.html) - Automatic differentiation by hand: type a formula or build a computational graph from nodes, then step through the forward and backward pass on the tape, with matching code for the blog post's Tape classes and for plain PyTorch
- [Shallow Neural Network](https://loma-aimotion.github.io/ml_visualizations/shallow_neural_network.html) - Basic neural network architecture visualization
- [Shallow Neural Network with Gradient Descent](https://loma-aimotion.github.io/ml_visualizations/shallow_neural_network_grad_descent.html) - Training visualization with gradient descent
- [MLP Hidden Layer 2D](https://loma-aimotion.github.io/ml_visualizations/mlp_2d_interactive.html) - Multi-layer perceptron as stacked logistic regressions: every hidden neuron is one logistic regression, and the output neuron combines them into a non-linear decision boundary
- [One-Hidden-Layer Network 1D](https://loma-aimotion.github.io/ml_visualizations/nn_1d_adaptivity_interactive.html) - A network with one hidden layer learns a function from noisy points via gradient descent; change dataset, noise and number of units during training and watch it adapt from its current state (German)
- [MLP Running Example](https://loma-aimotion.github.io/ml_visualizations/mlp_running_example.html) - The data example for a worked backpropagation walkthrough: a 2-2-1 network with sigmoid units and binary cross-entropy, trained on 60 points where class 1 lies inside a wedge, shown from three angles


## 🤖 Deep Learning

Advanced deep learning visualizations and concepts:

- [Dot Product Visualization](https://loma-aimotion.github.io/ml_visualizations/dl/dot_product_viz.html) - Interactive dot product and vector operations
- [Word2Vec Visualization](https://loma-aimotion.github.io/ml_visualizations/dl/word2vec_visualization.html) - Word embeddings and semantic relationships
- [Blueking](https://loma-aimotion.github.io/ml_visualizations/dl/blueking.html) - Deep learning demonstration

## 🎮 Reinforcement Learning

Materials for understanding reinforcement learning fundamentals:

- [Bellman Equations](https://loma-aimotion.github.io/ml_visualizations/rl/bellman.pdf) - Foundational concepts in dynamic programming and RL
- [Policy Gradient Theorem](https://loma-aimotion.github.io/ml_visualizations/rl/policy_gradient.pdf) - Mathematical derivation of policy gradients

## 🛠️ Additional Resources

- [Convolution Demo](https://loma-aimotion.github.io/ml_visualizations/convolution_demo.xlsx) - Excel-based convolution demonstration

## 📝 About

These visualizations are designed for teaching machine learning, probability theory, and statistics courses at Technische Hochschule Ingolstadt. All interactive visualizations use modern web technologies (Plotly, Bokeh) for responsive, educational experiences.

## 🙏 Acknowledgments

This teaching material was developed at Technische Hochschule Ingolstadt and supported by [Hightech Agenda Bayern](https://www.hightechagenda.de/).

---

**Repository**: [LOMA-AImotion/ml_visualizations](https://github.com/LOMA-AImotion/ml_visualizations)  
**Institution**: AImotion Bavaria, Technische Hochschule Ingolstadt
