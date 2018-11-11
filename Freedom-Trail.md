# Freedom Trail
![Hard](https://img.shields.io/badge/Difficulty-Hard-red.svg)

## Description
[Link to the Problem](https://leetcode.com/problems/freedom-trail/description/)

## Code Implementation
[Source Code](https://github.com/BiagioFesta/algorithms/blob/master/src/DynamicProgramming.cpp#L177)

## Formalization
### Definitions
![](http://chart.apis.google.com/chart?cht=tx&chl=\Sigma:=\text{alphabet})

![](http://chart.apis.google.com/chart?cht=tx&chl=ring\in\Sigma^*)

![](http://chart.apis.google.com/chart?cht=tx&chl=|ring|=R)

![](http://chart.apis.google.com/chart?cht=tx&chl=key\in\Sigma^*)

![](http://chart.apis.google.com/chart?cht=tx&chl=|key|=K)

### Problem Definition
Given ![](http://chart.apis.google.com/chart?cht=tx&chl=i,j\in\mathbb{N}\cup\\{0\\}), then:

![](http://chart.apis.google.com/chart?cht=tx&chl=m(i,\\quad{}j)=\min_{q\in\[0,R\)\\quad\bigg(ring[q]=key[i]\bigg)}\\bigg{m(i%2B1\quad,q)\qquad%2B\qquad1\qquad%2B\qquad\{}dist(j,\\quad\{}q)\\bigg})

Note that:

![](http://chart.apis.google.com/chart?cht=tx&chl=m(i,\\quad\{}j)=0\\qquad\\qquad\forall\{}i\in\[K,\infty\)\\qquad\\qquad\forall\{}k\in\[R,\infty\))

Finally:

![](http://chart.apis.google.com/chart?cht=tx&chl=dist(i,\\quad{}j)=\min\begin{cases}|i\\quad-\\quad{}j|\\\\R-\\qquad|i\\quad-\\quad{}j|\end{cases})

### Problem solution
The solution simply is: 
![](http://chart.apis.google.com/chart?cht=tx&chl=m(0,0))