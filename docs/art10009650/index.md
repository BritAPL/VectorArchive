---
vid: '10009650'
title: The ASL Regression Shelf
authors:
- Alan Sykes
volume: '7'
issue: '4'
page: '40'
transcribed: from page images of VOL.7-NO.4-APRIL-1991.pdf, pages 42–48 (printed 40–46); Claude, 2026-12-29
review: draft
tags:
- mathematics and statistics
- applications
queries:
- The index gives p.41 and the title The Regression Shelf; the article begins on p.40, headed The ASL Regression Shelf.
- 'Kept as printed: “mean a+bU+cU+...+dW” (p.40); `=` in the first summary table but `*` in the second (“Percentage Variation Accounted for *”).'
status: transcribed
issue_tab: n4-april-1991
---

*Transcribed from the printed issue; not yet reviewed. [Read it in the PDF of the issue, page 40](../7/4/VOL.7-NO.4-APRIL-1991.pdf#page=42)*
{ .transcribed }

by Alan Sykes
{ .byline }

## Introduction

The ASL project outlined initial ‘shelves’ to be produced in the first year. One of these was a Regression Shelf. An exploratory workspace was produced and discussed by the ASL committee. That workspace built on the work of Jake Ansell and Alan Sykes over recent years in using APL routines that behaved similarly to those implemented in the Royal Statistical Society’s Software Package ‘GLIM’. It was decided that the Regression Shelf should contain a set of functions that performed GLIM-type calculations in a way that allowed them to be incorporated into user functions.

## Introduction to Regression

Most users of Statistics, or for that matter users of APL, understand the basic principle of ‘Simple Linear Regression’ where a response variable’s average value depends on a predictor variable in a linear way. The equation of that line is estimated from bi-variate data by the method of least-squares, which in APL means the use of the dyadic version of ‘domino’.

In this introduction, some basic terminology is explained and the simple linear regression model is extended into the concept of a statistical linear model.

There are three major attributes of a statistical linear model. First we have the RESPONSE variable, often referred to as the ‘y-variable’. This is usually random, with distribution assumed to be NORMAL or GAUSSIAN. Secondly, we have one or more PREDICTOR variables, usually regarded as non-random, which predict the average value of the response variable in a linear way. If E(Y) denotes the ‘expected’ value or mean value of the response variable Y, and U,V,..W are predictor variables then we assume that

```
E(Y) = a+bU+cV+....dW ,
```

where a,b,...d are unknown constants.

So much for the mean of Y; what about its variance? The simplest assumption to make is that the variance is constant, given by k say. Hence y has a Normal Distribution with mean a+bU+cU+...+dW and variance k. Regression Analysis concerns itself with the statistical procedures appropriate to estimating the unknown linear regression parameters a,b, ...d, together with the nuisance/scale parameter k. As such it is merely one example of the basic paradigm

```
Observation = Signal + Noise
```

Given a collection of values of the response variable, and the associated values of the predictor variables, the machinery of statistical linear models concerns itself with:

(a) Choosing appropriate models;

(b) Validating a chosen model;

(c) Estimating the parameters;

(d) Using the model for prediction.

Hence, functions are required to enable the user to:

(a) Specify a model;

(b) Estimate the parameters of the model;

(c) Test hypotheses concerning that model;

(d) Perform diagnostic tests and graphical plots to investigate the validity and appropriateness of the model.

## Generalized Linear Models

Over the last twenty years the success of statistical linear models has been strengthened by relaxing two of their basic assumptions. First the assumption that the response variable has a Normal distribution is relaxed. Alternatives (from the ‘Exponential family’) such as Poisson, Binomial, and Gamma distributions are allowed extending the scope considerably. For example if Y is a count of radioactive particles emitted from a source in a time period of size x, then, rather than assuming that y had a Normal distribution with mean a+bx, it is likely to be more appropriate (since the y values are counts) to assume that Y has a Poisson distribution with mean a+bx - hence the idea of ‘Poisson Regression’.

The second assumption that is relaxed is the idea that the ‘linear predictor’, i.e. the function a+bu+cv+..dw, need not specify the expected response E(Y). Rather, the linear predictor specifies a function of the expected response. For example in Poisson regression we may assume that a+bU+cV+..dW = log(E(Y)). This concept of a ‘Link Function’ extends the scope even further. Generalized Linear Modelling is now an accepted part of an applied statistician’s armoury of tools. It is not surprising that the success of the package GLIM has resulted in the inclusion of such tools in many other statistical packages, such as SAS, GENSTAT and now ASL!

## The Facilities Within the Regression Shelf

The first, draft, version of the Regression Shelf was distributed to interested parties during and after the second ASL conference in October 1990. Feedback gained as a result of that exercise has resulted in some modifications to the shelf which I shall detail below.

In the remainder of this article, I shall introduce the facilities offered in the Regression Shelf and in a future article I shall discuss the operation of the functions supplied within the shelf in more detail.

## A Database of Examples

In order that the Regression Shelf may be tried and tested, a number of databases have been provided in a separate workspace. Each database is stored under a variable name, which specifies a character matrix with a simple but specific format:

1. Introductory Lines, specifying appropriate references
2. Blank Line
3. Variable Names; one per line with at least one space between the name and the (tabulated) start of the explanation of the variable names
4. Blank line
5. Lines of Data

As an example consider the data set `HOUSEPRICES`

```apl
      HOUSEPRICES
 HOUSE PRICE DATA, SOURCE: Genstat 5 An Introduction, by Lane,
 Galvey and Alvey, Page 55. 20 similar houses for sale in
 Harpenden in 1977

 PRICE  House price in pounds sterling
 SPACE  Total floor space of the house in square-metres
 GARDEN Area of the garden in square-metres
 AGE    Age of the house in years

 11500 131 140 88
 15500 154 245 70
 12950 137 150 66
 14000 121 180 43
 16500 135 260 17
 17600 172 400 23
 12450 112  90 52
 15500 124 120 10
 14900 141 180 43
 16250 149 350 36
 18400 170 320  7
 11950  93 350 19
 10400 111 280 62
 17250 162 380 12
 13450 148 190 23
 10950 128 160 75
 13950 152  95 92
 11500 101 450 42
 17500 145 275  0
```

Functions are supplied to allow you access to the explanation, the names and the data. A function is also provided to extract the data into numerical form attached to the names provided.

```apl
      EXTRACT HOUSEPRICES
  PRICE +SPACE +GARDEN +AGE
```

(N.B. the explicit result of using `EXTRACT` is a string variable containing the variable names, separated by plus signs - this is useful for feeding into the regression routines. But in addition of course, the variables `PRICE`, `SPACE`, `GARDEN` and `AGE` are now in the workspace.)

## An Introductory Example

A simple example of the basic regression directives using the database on `HOUSEPRICES` as described above gives a flavour of the Regression Shelf.

```apl
      EXTRACT HOUSEPRICES
 PRICE +SPACE +GARDEN +AGE
```

The aim of the use of regression here is to attempt to explain the variation in house prices in terms of the information about the houses contained in the variables `SPACE`, `GARDEN` and `AGE`. Intuitively, a large house with a large garden will command a higher price than a smaller house. As for age, perhaps its influence on house price is debatable.

Since the object is to predict house prices, the variable `PRICE`, or some transformation of it must be declared to be the ‘y- variable’. This is done using the directive `YVAR`.

```apl
      YVAR 'PRICE/1000'
 Y variable is PRICE/1000
 units set to 19
```

To predict this variable, we have the choice of using all or some of the variables `SPACE`, `GARDEN`, `AGE`, together with any variables that can be constructed using them, such as for example `SPACE×SPACE`, `SPACE×GARDEN`, `÷AGE`, etcetera. In addition, we usually require a constant term, which is denoted by ‘`GM`’. Let’s try using just the variable `SPACE`, and of course a constant. Predicting `PRICE` using ‘`GM+SPACE`’ is then equivalent to finding the regression line of `PRICE` on `SPACE`.

The linear predictor is specified by using the directive LP.

```apl
 LP 'GM+SPACE'
```

To fit, follow this with the directive `FIT`.

```apl
      FIT

 Response Variable is PRICE/1000
 Fitted Model is GM+SPACE

 source                 ss    df             ms
 ------                 --    --             --
 Due to model       66.223     1         66.223
 Residual           46.083    17          2.711
 ----------------------------------------------
 Total Corrected   112.306    18          6.239

 Percentage Variation Accounted for =   58.97
 F-statistic =                          24.43
 p-value=                                 .00
```

This table presents a summary of the ability of the chosen linear predictor to predict `PRICE÷1000`. It takes the form of an ‘ANOVA’ table which breaks down the variation in the ‘y-variable’ (in this case 112.306), into that explained by the model (66.223) and the residual variation of the data about the fitted regression line (46.083). Hence we can see that using `SPACE` as a predictor variable explains `100×66.223÷112.306` or 58.97% of the variation.

This summary does not however give the estimated coefficients of the predictor variables (`GM` and `SPACE`). The directive `DISPLAY` does.

```apl
      DISPLAY

 Var           Est       Std Err  t-stat  p-val
 ---           ---       -------  ------  -----
 GM          2.576         2.410     1.1   .300
 SPACE        .086          .017     4.9   .000
```

Now it should be clear from this simple one-variable model how to fit more complicated models. Let’s use all the supplied variables, for example.

```apl
      LP 'GM+SPACE+GARDEN+AGE'
      FIT

 Response Variable is PRICE/1000
 Fitted Model is GM+SPACE+GARDEN+AGE

 source                  ss      df             ms
 ------                  --      --             --
 Due to model        96.986       3         32.329
 Residual            15.321      15          1.021
 -------------------------------------------------
 Total Corrected    112.306      18          6.239

 Percentage Variation Accounted for *  86.36
 F-statistic *                         31.65
 p-value*                                .00


      DISPLAY
 Var             Est         Std Err  t-stat  p-val
 ---             ---         -------  ------  -----
 GM            6.079           1.769     3.4   .004
 SPACE          .077            .011     7.0   .000
 GARDEN        -.001            .003     -.3   .751
 AGE           -.048            .010    -4.9   .000
```

From these results, we can see that with the additional variables, the total prediction capability is 86.36%. Note from the estimates, that the coefficient of `AGE` is negative (older houses tend to be sold for less than younger houses, other things being equal), and that the coefficient of `GARDEN` is less than its standard error, indicating that its predictive capabilities in the presence of the other variables is very small.

Fitting a model such as the above is fraught with problems. There are so many assumptions involved which should be checked. There is a vast array of suggested techniques for doing this and the regression shelf includes a number of the most popular regression diagnostics as well as a repertoire of functions to run and test more complex models. In the next article on the Regression Shelf I shall illustrate the full scope of the code supplied in the Regression Shelf.

Since January 1991, I have been working on a complete revision of the Regression Shelf. The basic weighted least-squares routine has been changed from one based on Householder’s method to a version of Beaton’s method.

The criticism raised by early testers that the Shelf was ‘too packaged’ has been considered seriously. However it does seem that it is difficult to provide useful functions including output without a good deal of packaging. So, in the revision, we have tried to reach a compromise - the package is there, but it is more modular, with core functions, such as the weighted-least-squares routine available to the user directly. With the aid of good documentation, a user has a choice of using the Regression package or choosing core routines for his own use.

The numerical computations have now been checked by reference to published examples in the GLIM manual and in Aitken’s book on Generalised Linear Modelling. Additional functions have been added including Summary Statistics, correlation matrices (both for estimates and regression variables), and Box-Cox loglikelihood for power transformation.
