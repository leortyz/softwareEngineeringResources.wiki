# Objectives
* Test the program freely using intuitive test cases.
# Requirements
Eclipse IDE for Java Developers >= 2019-09 R (4.13.0)
Git

# Introduction

The triangle problem is the most widely used example in software testing literature. The logic used for the problem is clear but complex, meaning that behind some intuitive conditions are other hidden ones more difficult to get. 
The traditional problem states the following: the triangle program accepts three integers, a, b, and c, as input. These are taken to be sides of a triangle. The output of the program is the type of triangle determined by the three sides: Equilateral, Isosceles, Scalene, or Not Triangle. [1]
To start, it is important to define what a triangle is. Let us see some definitions and compare them with yours:

* A closed plane figure having three sides and three angles.
* A polygon having three sides.
* A triangle is a polygon with three edges and three vertices.

These definitions describe what it is explicitly seen by a person, not what mathematical/ geometrical implications and theorems really define a triangle. Here is where this simple problem turns into a difficult and complex task. Not because of triangle’s properties and rules, but the assumptions the problem does. One assumption is that developers know some details about triangles, particularly the triangle inequality theorem: the sum of any pair of sides must be strictly greater than the third side.
Here is an improved version of the problem and the one we will use during the lab [1]: 
The triangle program accepts three integers, a, b, and c, as input. These are taken to be sides of a triangle. The integers a, b, and c must satisfy the following conditions:

* 1 ≤ a ≤ 200.
* 1 ≤ c ≤ 200
* 1 ≤ b ≤ 200
* b < a + c
* a < b + c
* c < a + b 

The output of the program is the type of triangle determined by the three sides: Equilateral, Isosceles, Scalene, or Not Triangle. If an input value fails any of conditions c1, c2, or c3, the program notes this with an output message, for example, “Value of b is not in the range of permitted values.” If values of a, b, and c satisfy conditions c4, c5, and c6, one of four mutually exclusive outputs is given:
1. If all three sides are equal, the program output is Equilateral.
2. If exactly one pair of sides is equal, the program output is Isosceles.
3. If no pair of sides is equal, the program output is Scalene.
4. If any of conditions c4, c5, and c6 is not met, the program output is Not Triangle.
