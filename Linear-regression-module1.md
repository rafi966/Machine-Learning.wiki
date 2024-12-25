Linear regression is a statistical technique used to find the relationship between variables. In an ML context, linear regression finds the relationship between features and a label.

For example, suppose we want to predict a car's fuel efficiency in miles per gallon based on how heavy the car is, and we have the following dataset:
![image](https://github.com/user-attachments/assets/760fdae6-7c93-4e76-8528-fc8e47ceeb69)

If we plotted these points, we'd get the following graph:

![image](https://github.com/user-attachments/assets/b652b12e-0968-4ee0-b455-6b610fb01413)
Figure 1. Car heaviness (in pounds) versus miles per gallon rating. As a car gets heavier, its miles per gallon rating generally decreases.

We could create our own model by drawing a best fit line through the points: 

![image](https://github.com/user-attachments/assets/aeb136ae-f544-49a7-8456-d18c91bfb33c)


Figure 2. A best fit line drawn through the data from the previous figure.

Linear regression equation
In algebraic terms, the model would be defined as y= mx+b.
, where

 y is miles per gallon—the value we want to predict.
 m is the slope of the line.
 x is pounds—our input value.
 b  is the y-intercept.
In ML, we write the equation for a linear regression model as follows:![Uploading Screenshot 2024-12-25 113546.png…]()  
   y' = b + w₁x₁ 


where:
![image](https://github.com/user-attachments/assets/67626e4b-1f9e-4db0-9b62-d12b313d9aae)
![image](https://github.com/user-attachments/assets/b9b13be6-f969-415e-a953-81e03bc5ef36)
![image](https://github.com/user-attachments/assets/f12e1eec-b81c-418c-931a-787794ec42a4)
![image](https://github.com/user-attachments/assets/7eceb021-3166-4784-a723-a1d9bb623324)
![image](https://github.com/user-attachments/assets/aabbc263-c8fc-4678-ba0f-6a73e6681150)
![image](https://github.com/user-attachments/assets/d318aa79-68c0-4232-80e4-5f82b3c73a54)
![image](https://github.com/user-attachments/assets/546f2cb7-883f-41a4-b581-433f6fff9806)
![image](https://github.com/user-attachments/assets/b34e05d4-ad05-491e-a2f4-3483f66bd061)



