<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Aprendizado-Profundo">Português</a></p>

*Representations, differentiation and training dynamics*

## Compositional models

A neural network composes parameterized transformations. An affine layer applies a weight matrix W and bias b to a representation h, followed by a nonlinear activation φ. Without nonlinearities, a composition of affine layers is still affine. Depth allows hierarchical representations and parameter sharing, but does not guarantee better generalization. Output activations and losses must match the task: a linear output for unrestricted regression, sigmoid for a binary probability model, and softmax for mutually exclusive categorical outputs are common choices.

$$
h_{l+1}=\phi(W_lh_l+b_l)
$$

**Where:**

- $h_l$ is the input to layer $l$ and $h_{l+1}$ is its output.
- The layer multiplies the input by the weight matrix $W_l$, adds the bias vector $b_l$ and applies the activation function $\phi$.

Backpropagation applies the chain rule to compute derivatives efficiently through the computational graph. It computes gradients; an optimizer uses them to update parameters. Mini-batch gradients approximate the full empirical gradient, with variability influenced by the sampling procedure. Initialization, activation scaling, normalization and residual connections affect gradient propagation. A small training loss does not establish useful representations or performance beyond the training distribution.

## Architectural inductive biases

Convolution shares local filters across spatial positions; recurrence reuses a state transition over ordered inputs. Attention computes a weighted combination of values using scores derived from queries and keys. Scaled dot-product attention divides by the square root of key dimension dₖ, then applies row-wise softmax. Without positional information or other structure, self-attention alone does not encode sequence order. Masks can restrict which positions are visible. When predicting the third token from the first two, a causal mask prevents access to the target token and later tokens in the prediction context. Otherwise the training objective could reward access to information unavailable at generation time.

$$
\mathrm{Attention}(Q,K,V)=\mathrm{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

**Where:**

- $Q$, $K$ and $V$ hold queries, keys and values.
- $K^T$ is the transpose of the key matrix.
- $d_k$ is the number of components per key.
- Softmax turns each row of scaled scores into weights for combining the values.

Transfer learning reuses representations learned on a source task or distribution; fine-tuning adapts parameters. Negative transfer remains possible when domains differ. Regularization, dropout, data augmentation and early stopping alter training or model selection; early stopping requires a validation signal distinct from the final test. Compare with simpler baselines and account for computational resources and variability across training runs.

## Worked example: a gradient step

For one synthetic scalar observation x=2, y=1, let the model predict wx, and let L=(wx−y)²/2. At w=0.25 the prediction is 0.5, the loss is 0.125 and the gradient is (wx−y)x=−1. The optimizer uses that gradient and a learning rate of 0.1 to update the weight to w=0.35, yielding prediction 0.7 and loss 0.045. The loss decreases on this example; no claim about generalization follows. For deep nonconvex networks, the same local rule does not guarantee descent for arbitrary step sizes or global optimality.

## Trace a gradient through depth

In a scalar chain with ten successive local derivatives of 0.5, the gradient multiplier is 1/1,024. With derivatives of 2 it becomes 1,024. A residual connection adds a direct path for the gradient. Inspect layer-wise norms before attributing slow training to the optimizer. In a network with several paths, contributions can reinforce or cancel each other.

Continue with [Generative AI and Large Language Models](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Generative-AI-and-Large-Language-Models).

## Related articles

- [Mathematical Foundations](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Mathematical-Foundations)
- [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation)
- [Computer Vision](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Computer-Vision)
- [Natural Language Processing](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Natural-Language-Processing)

## Study materials

- **Technical guide** · [06_backpropagation_mlp_xor.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/07_deep_learning/reference_materials/06_backpropagation_mlp_xor.pdf)
- **Practice notebook** · [06_backpropagation_mlp_xor.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/07_deep_learning/06_backpropagation_mlp_xor.ipynb)

## References

- Prince, S. J. D. (2023). *Understanding Deep Learning*. MIT Press. [mitpress.mit.edu](https://mitpress.mit.edu/9780262048644/understanding-deep-learning/)
- Deisenroth, M. P.; Faisal, A. A.; Ong, C. S. (2020). *Mathematics for Machine Learning*. Cambridge University Press. [DOI](https://doi.org/10.1017/9781108679930)

[↑ Back to top](#wiki-top)
