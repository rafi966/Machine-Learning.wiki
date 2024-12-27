In the Linear regression module, you explored how to construct a model to make continuous numerical predictions, such as the fuel efficiency of a car. But what if you want to build a model to answer questions like "Will it rain today?" or "Is this email spam?" This module introduces a new type of regression model called logistic regression that is designed to predict the probability of a given outcome.

In the Linear regression module, you learned how to create a model for predicting continuous numerical values, like how efficiently a car uses fuel. Now, if you want to predict outcomes that are yes/no or true/false, such as "Will it rain today?" or "Is this email spam?", you can use a different kind of model called logistic regression. This type of regression is specifically designed to estimate the probability of a particular event occurring.

[introduction](https://www.youtube.com/watch?v=72AHKztZN44&embeds_referring_euri=https%3A%2F%2Fdevelopers.google.com%2F&embeds_referring_origin=https%3A%2F%2Fdevelopers.google.com&source_ve_path=Mjg2NjY)


Logistic regression: Calculating a probability with the sigmoid function 

bookmark_border
 

Many problems require a probability estimate as output. [Logistic regression](https://developers.google.com/machine-learning/glossary#logistic_regression) is an extremely efficient mechanism for calculating probabilities. Practically speaking, you can use the returned probability in either of the following two ways:

Applied "as is." For example, if a spam-prediction model takes an email as input and outputs a value of 0.932, this implies a 93.2% probability that the email is spam.

Converted to a [binary category](https://developers.google.com/machine-learning/glossary#binary-classification) such as True or False, Spam or Not Spam.

This module focuses on using logistic regression model output as-is. In the [Classification module](https://developers.google.com/machine-learning/crash-course/classification/index.md), you'll learn how to convert this output into a binary category.

Sigmoid function
You might be wondering how a logistic regression model can ensure its output represents a probability, always outputting a value between 0 and 1. As it happens, there's a family of functions called logistic functions whose output has those same characteristics. The standard logistic function, also known as the [sigmoid function](https://developers.google.com/machine-learning/glossary#sigmoid-function) (sigmoid means "s-shaped"), has the formula:

