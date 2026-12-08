---
id: kt:logistic-regression
type: Algorithm
title: Logistic regression
aliases: [logit model, logit regression, logistic classifier, multinomial logistic regression, softmax regression]
domain: ml-foundations
summary: >-
  A linear probabilistic classifier that passes a weighted sum of input features through the logistic (sigmoid)
  function, or the softmax for several classes, to estimate class probabilities; it is fit by maximum likelihood,
  which is equivalent to minimising a convex cross-entropy loss.
maturity: foundational
broader: [kt:supervised-learning, kt:generalized-linear-model]
related: [kt:perceptron, kt:artificial-neural-network, kt:conditional-random-field]
relations:
  - {predicate: trainedWith, object: kt:stochastic-gradient-descent}
  - {predicate: contrastsWith, object: kt:naive-bayes}
  - {predicate: alternativeTo, object: kt:support-vector-machine}
sources:
  - id: s1
    title: "Speech and Language Processing (3rd ed. draft), Chapter 4: Logistic Regression and Text Classification"
    publisher: Stanford University (Jurafsky and Martin), draft of August 24, 2025
    url: https://web.stanford.edu/~jurafsky/slp3/old_aug25/4.pdf
    type: textbook
    accessed: 2026-12-08
  - id: s2
    title: "On Discriminative vs. Generative Classifiers: A comparison of logistic regression and naive Bayes"
    publisher: NIPS 14, 2001 (Ng and Jordan)
    url: https://papers.nips.cc/paper/2001/hash/7b7a53e239400a13bd6be6c91c4f6c4e-Abstract.html
    type: peer-reviewed
    accessed: 2026-12-08
  - id: s3
    title: "Logistic Regression (15.097 Prediction: Machine Learning and Statistics, lecture notes)"
    publisher: MIT OpenCourseWare, Spring 2012 (Cynthia Rudin)
    url: https://www.ocw.mit.edu/courses/15-097-prediction-machine-learning-and-statistics-spring-2012/6cf16fe0e60b5eaafb91b5a00f62559c_MIT15_097S12_lec09.pdf
    type: academic
    accessed: 2026-12-08
  - id: s4
    title: "Lecture Notes #26: Logistic Regression"
    publisher: Stanford CS109 (Lisa Yan and Jerry Cain), November 2020
    url: https://web.stanford.edu/class/archive/cs/cs109/cs109.1212/lectureNotes/LN26_logistic_regression.pdf
    type: academic
    accessed: 2026-12-08
  - id: s5
    title: "The early origins of the logit model"
    publisher: Studies in History and Philosophy of Biological and Biomedical Sciences 35(4), 613–626 (2004), PhilPapers record
    url: https://philpapers.org/rec/JCRTEO
    type: peer-reviewed
    accessed: 2026-12-08
  - id: s6
    title: "sklearn.linear_model.LogisticRegression"
    publisher: scikit-learn 1.9.1 documentation
    url: https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html
    type: official-docs
    accessed: 2026-12-08
created: 2026-12-08
---

# Logistic regression

Logistic regression is a supervised classification method that models the probability of a class as a squashed linear function of the input features. A weight vector and bias produce a real-valued score z = w·x + b, and the sigmoid σ(z) = 1/(1 + e^(−z)), also called the logistic function, maps that score to a probability between 0 and 1; the function gives the method its name.[^s1] Despite the word "regression", it is used as a classifier: a standard rule predicts the positive class when P(y = 1 | x) exceeds 0.5, the decision boundary.[^s1] The raw score z is called the logit, because it equals the log-odds ln(p/(1 − p)), so the model is equivalently a statement that the log-odds of the outcome are linear in the features.[^s1][^s3]

## Origin

The logistic curve predates its use as a classifier by more than a century. It was probably first devised in 1838 by the Belgian mathematician Pierre-François Verhulst as a model of population growth, and he named it in 1845; it was then rediscovered several times over the next eighty years.[^s5] Verhulst built it at the suggestion of his teacher Adolphe Quetelet, who saw that unchecked exponential growth produced impossible population figures.[^s3] Raymond Pearl and Lowell Reed reinvented the curve in 1920 for US population growth, and their work drove its broad acceptance, while Yule later restored recognition of Verhulst's priority.[^s3][^s5] Joseph Berkson of the Mayo Clinic brought the function into bio-assay as a replacement for the normal distribution function, a dispute with the probit approach that, according to MIT lecture notes, lasted into the 1960s.[^s3][^s5]

## How it works

For n labelled examples, the parameters are chosen by maximum likelihood. With ŷ = σ(w·x + b), the negative log-likelihood of one example is the cross-entropy loss L = −[y log ŷ + (1 − y) log(1 − ŷ)].[^s1] Its gradient has a simple form: the derivative of the log-likelihood with respect to weight j is the sum over examples of (y − σ(θᵀx)) multiplied by feature x_j, so each update pushes weights in proportion to the prediction error.[^s4] There is no need for elaborate search, because the loss is convex and so has at most one minimum; gradient-based optimisers, including stochastic gradient descent, reach the global optimum.[^s1][^s3][^s4]

For K > 2 classes, multinomial logistic regression keeps a separate weight vector per class, stacks them in a matrix W, and replaces the sigmoid with the softmax: ŷ = softmax(Wx + b).[^s1] Coefficients are read on the log-odds scale, which is one reason the model remains a standard analytic tool in the social and natural sciences as well as a machine-learning baseline.[^s1]

## Evidence and limitations

Logistic regression is the canonical discriminative classifier: it models P(y | x) directly rather than the joint distribution. Ng and Jordan's NIPS 2001 analysis compared it with its generative counterpart, naive Bayes, and found two regimes: the discriminative model attains lower asymptotic error, but the generative model can approach its own, higher, asymptotic error much faster as training data grows.[^s2] In practice this means naive Bayes can win on very small datasets and logistic regression on larger ones.[^s2]

The model's main limitation is linearity: its decision boundary is a hyperplane in feature space, so nonlinear structure must be supplied through engineered features or kernels, or learned by a deeper model.[^s1][^s3] Large weights can also overfit, which is why implementations regularise by default. As of scikit-learn 1.9.1 (accessed December 2026), `LogisticRegression` applies an L2 penalty by default with inverse strength C = 1.0, uses the `lbfgs` solver by default, offers `liblinear`, `newton-cg`, `newton-cholesky`, `sag` and `saga`, and optimises the multinomial loss for three or more classes with every solver except `liblinear`.[^s6]

## In practice

Logistic regression is a common first baseline for text classification, credit and medical risk scores, and any task where calibrated probabilities and inspectable coefficients matter.[^s1][^s6] Its building block also lives inside deep learning: word2vec-style training and the output layers of classifiers apply a sigmoid or softmax to a linear score, and a neural network can be viewed as logistic-regression units stacked in layers.[^s1]

## Connections

Logistic regression is a core method of **supervised learning** and a member of the **generalized linear model** family, using the logit link to tie a linear predictor to a Bernoulli or categorical outcome.[^s1][^s3] It is usually trained with **stochastic gradient descent** or quasi-Newton solvers on a convex cross-entropy objective.[^s1][^s6] It contrasts with **naive Bayes**, the generative classifier studied alongside it by Ng and Jordan,[^s2] and is an alternative to the margin-based **support vector machine** for linear classification. A **perceptron** uses the same linear score but a hard threshold, and the **artificial neural network** stacks many such units;[^s1] the linear-chain **conditional random field** generalises the same log-linear form to structured sequence outputs.

## Sources
[^s1]: Jurafsky and Martin, *Speech and Language Processing* (3rd ed. draft), Ch. 4 "Logistic Regression and Text Classification", Aug 2025. https://web.stanford.edu/~jurafsky/slp3/old_aug25/4.pdf (accessed 2026-12-08)
[^s2]: Ng and Jordan, "On Discriminative vs. Generative Classifiers: A comparison of logistic regression and naive Bayes", NIPS 2001. https://papers.nips.cc/paper/2001/hash/7b7a53e239400a13bd6be6c91c4f6c4e-Abstract.html (accessed 2026-12-08)
[^s3]: Rudin, "Logistic Regression", MIT 15.097 lecture notes, Spring 2012. https://www.ocw.mit.edu/courses/15-097-prediction-machine-learning-and-statistics-spring-2012/6cf16fe0e60b5eaafb91b5a00f62559c_MIT15_097S12_lec09.pdf (accessed 2026-12-08)
[^s4]: Yan and Cain, "Logistic Regression", Stanford CS109 Lecture Notes #26, 2020. https://web.stanford.edu/class/archive/cs/cs109/cs109.1212/lectureNotes/LN26_logistic_regression.pdf (accessed 2026-12-08)
[^s5]: "The early origins of the logit model", *Studies in History and Philosophy of Biological and Biomedical Sciences* 35(4), 2004. https://philpapers.org/rec/JCRTEO (accessed 2026-12-08)
[^s6]: scikit-learn 1.9.1 documentation, `sklearn.linear_model.LogisticRegression`. https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html (accessed 2026-12-08)
