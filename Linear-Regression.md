
# Notes on Linear Regression
(These notes are from EDX course, stanford , udacity, university of washington)
* The baseline model is the one that will always give the same value irrespective of the input. One of the baseline could be y=mean(X)

* The **training model** R2 will alsways increase or remain same if we increase the number of variables. It can never be -ve and the model cannot do worse than the baseline (mean)

* The **testing model** R2 can be in negative as it can do worse on the unknown data

* you should check if the variables are **multicolinear**...also you should remove the variable one at a time and see the effect as they are being insignificant together but may be significant independently

* For the **correlation** to be of concern the value should typically be higher than 0.7 or less than -0.7
