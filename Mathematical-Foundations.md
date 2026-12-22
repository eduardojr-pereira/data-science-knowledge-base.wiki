<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Fundamentos-Matem%C3%A1ticos">Português</a></p>

*Linear algebra, calculus and optimization*

## Representation and geometry

A vector represents an ordered sequence of numerical attributes; a matrix represents a linear transformation or an arrangement of observations. In an observation matrix X with n rows and p columns, rows represent observational units and columns represent variables. This representation does not make all columns commensurable: changing a measurement unit may change Euclidean distances, inner products and the relative importance of a variable in a penalty. Centering removes a sample mean; scaling by a positive standard deviation produces dimensionless values, but is undefined for constant variables. Neither operation removes confounding.

To connect vector and matrix notation, take two columns of a matrix as vectors. Test their orthogonality by computing their dot product.

The dot product connects geometry with prediction. Orthogonal vectors have zero dot product; linearly independent columns provide unique coordinates within their span. The rank of a matrix is the dimension of its column space, equivalently its row space. Columns are linearly independent if their only linear combination equal to zero has all coefficients zero.

If rank(X)<p, a nonzero vector v satisfies Xv=0, so β and β+v yield identical fitted values. Thus a rank-deficient design cannot identify all unpenalized least-squares coefficients uniquely; the fitted vector is nonetheless the unique orthogonal projection onto the column space. For example, if the second column is twice the first, only β₁+2β₂ is identified from the fitted values. Full column rank ensures a unique least-squares solution, but not causal identification or good numerical conditioning.

Singular value decomposition (SVD) separates a matrix into orthogonal directions and nonnegative singular values. For centered data, principal component analysis (PCA) uses the right singular vectors to define directions of maximal sample variance. Large variance is not equivalent to relevance for prediction or scientific explanation.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/pca-explained-variance.en.svg" alt="Variance by principal component in Iris" width="720">
</p>

*Figure 1 — The first two axes capture about 96% of the variance. This alone says little about class separation.* [Source](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/iris_species_classification/outputs/figures/pca_explained_variance.json).

## Derivatives and optimization

A derivative measures local sensitivity; a gradient collects partial derivatives of a scalar function. Minimizing a differentiable loss L over unconstrained parameters θ gives the necessary stationarity condition ∇L(θ)=0 at an interior local minimum, not a sufficient condition in general. Gradient descent updates parameters with a positive step size η. For convex differentiable losses, a stationary point is a global minimizer; strict convexity gives at most one minimizer. Nonconvex losses may admit saddles, local minima and flat directions. Conditioning determines sensitivity to perturbations; a theoretically solvable problem can still be numerically unstable.

$$
\theta_{t+1}=\theta_t-\eta\nabla L(\theta_t)
$$

**Where:**

- $t$: iteration index.
- $\theta_t$: current parameter vector.
- $\theta_{t+1}$: updated parameter vector.
- $\eta$: learning rate.
- $L$: loss function.
- $\nabla L(\theta_t)$: gradient of the loss at the current parameters.

On a convex domain, a convex function satisfies L((1−t)a+tb) ≤ (1−t)L(a)+tL(b) for 0≤t≤1. Its graph lies at or below the chord between two points. Strict convexity makes the inequality strict for distinct points and t strictly between zero and one; it does not by itself ensure existence of a minimizer.

## Worked example: least squares

For observations (x,y)=(1,2),(2,3),(3,4), fit a line without intercept as an illustration. The squared loss derivative is 2 Σ xᵢ(xᵢβ−yᵢ); its second derivative is 2 Σ xᵢ²=28, positive. Setting the derivative to zero gives the unique solution below. The fitted line differs from the true affine relationship y=x+1 because the chosen hypothesis class excludes an intercept. Numerical optimization cannot fix a misspecified model.

$$
\hat\beta=\frac{\sum_i x_i y_i}{\sum_i x_i^2}=\frac{20}{14}=\frac{10}{7}
$$

**Where:**

- $\hat\beta$: estimated slope of the line through the origin.
- $i$: observation index.
- $x_i$: predictor of observation i.
- $y_i$: response of observation i.
- $\sum_i$: sum over all three observations.

## When two columns tell the same story

Suppose a regression includes a distance in meters and the same distance in kilometers. The second column is the first divided by 1,000. Increasing the coefficient on meters by one and reducing the coefficient on kilometers by 1,000 leaves every prediction unchanged. The fitted values can be unique even when the coefficients are not. Remove the redundant representation. For nearly dependent columns, inspect singular values and use QR or SVD instead of explicitly inverting the normal equations. For a distance of 1,000 m (1 km), coefficient pairs (1, 0) and (0, 1,000) both contribute 1,000 to the prediction. Which individual coefficient can be identified from these redundant columns alone? Neither.

Continue with [Model Interpretability](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Interpretability).

## Related articles

- [Probability and Statistical Inference](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Probability-and-Statistics)
- [Machine Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Machine-Learning)
- [Deep Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Deep-Learning)

## Study materials

- **Technical guide** · [12_regressao_linear.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/reference_materials/12_regressao_linear.pdf)
- **Practice notebook** · [12_regressao_linear.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/12_regressao_linear.ipynb)

## References

- Deisenroth, M. P.; Faisal, A. A.; Ong, C. S. (2020). *Mathematics for Machine Learning*. Cambridge University Press. [DOI](https://doi.org/10.1017/9781108679930)

[↑ Back to top](#wiki-top)
