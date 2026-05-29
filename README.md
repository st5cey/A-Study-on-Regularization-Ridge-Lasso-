# A-Study-on-Regularization-Ridge-Lasso-
This project explores how model complexity affects machine learning performance and how regularization helps improve generalization.

Using synthetic datasets, I demonstrate:

1. Underfitting — when a model is too simple to capture underlying patterns
2. Overfitting — when a model becomes too complex and memorizes noise
3. Regularization — using Ridge and Lasso regression to control complexity and improve model stability

The goal was to understand how to find the middleground i.e. a model that is neither too simple nor too complex.

Key Concepts Demonstrated

1. Underfitting 

I applied a basic scikit-learn LinearRegression model to a non-linear sine wave dataset. Because linear regression assumes a straight-line relationship, it failed to capture the true underlying pattern.

Takeaway:
A model that is too simple cannot learn meaningful relationships in complex data.

2. Overfitting 

Using PolynomialFeatures with degree 10 created an overly flexible model. The model fit the training data almost perfectly, including random noise, which resulted in unrealistic oscillations and poor generalization.

Takeaway:
A model that is too complex may perform well on training data but fail on unseen data.

3. Ridge Regression 

Ridge Regression was used to penalize large coefficient values. This reduced model complexity by shrinking coefficients, producing a smoother and more stable curve.

Effect:

- Reduced coefficient size
- More stable
- Better generalization

4. Lasso Regression 

Lasso Regression was applied to a 20-feature dataset. Unlike Ridge, Lasso drove irrelevant feature coefficients exactly to zero.

Effect:

- Automatic feature selection
- Simpler, more interpretable models
- Removal of noisy predictors

Key Insights

1. In the overfit polynomial model, coefficients reached values as high as 1.8 × 10⁴. This is a strong indicator of model instability and excessive sensitivity to small variations in data.
2. The regularization strength parameter α (alpha) controls how strongly complexity is penalized.
- Small α → weaker penalty, more flexibility
- Large α → stronger penalty, simpler model
Therefore, choosing the right α is essential for balancing bias and variance.

What I learned

Throughout this project I gained hands on understanding of how overfitting appears in practice, why coefficient size matters, how regularization improves the robustness of a moodel and the practical differences between ridge and lasso regression.

Project goal

This project was built as a practical exploration of regularization techniques and model complexity control in machine learning serving as a foundation for understanding more advanced concepts such as feature engineering and model optimization.
