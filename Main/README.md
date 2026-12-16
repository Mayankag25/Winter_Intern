# AIM 
1) To find best possible parameter for 3d printing a metal using Machine Learning
2) How different processing condition (parameter for printing) affect the properties of final material obtained.


## About

 We were given a problem where we have to find the best possible parameter for 3d printing of metal . 

 we convert this problem into more fundamental problem in this way :
 Best possible parameter --> has high strength --> less cracks in microstructure  --> less cracks density .

 Every material has cracks and it can be observed its microstructure . We cant directly change the properties of material .
 We have to do changes in its microstructure to vary the properties of material . When we change the processing PARAMETER ,
 it affects the microstructure of material which in turn affects the properties of material. 

 ## How 

 First we convert this problem into SUPERVISED MACHINE LEARNING PROBLEM , which contain both input and corresponding output . and then we predict output for unknown input.
 
 For this we train a model to detect cracks in microstructure by giving it optical micrographs of microstructure at different processing parameter with there labelled mask of cracks.
 Then we train model which contains two input which are its processing parameter and its optical micrograph and the model produce a mask of crack and then calculate crack density .
