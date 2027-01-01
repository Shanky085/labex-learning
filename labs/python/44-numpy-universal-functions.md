# LabEx — NumPy Universal Functions

**Confirmed by:** 2027-01-01 (IST)  
**Activity timestamp:** 2027-01-01 14:17:36 (as displayed by LabEx; timezone not specified)  
**Course:** [NumPy for Beginners](https://labex.io/courses/numpy-for-beginners)  
**Activity:** [NumPy Universal Functions](https://labex.io/labs/numpy-numpy-universal-functions-596345)  
**Status:** Completed  
**Accounting:** Newly documented; first-ever completion versus repeat status not independently verified.

## Practical focus

Apply universal functions to arrays, perform reductions across axes, and understand element-wise operations and vectorized computation.

## Concepts revisited

- `np.add.reduce` and mapping numerical axes to positions in the shape tuple for 1D, 2D, and 3D arrays.
- The example subclasses `np.ndarray`, uses `.view(MyArray)`, and overrides `__add__` with a call to `super().__add__`. This overrides the Python addition operator, not the `__array_ufunc__` protocol directly.
- Follow-up learning gap: revise basic classes, objects, `self`, inheritance, `super()`, and operator overloading. The OOP revision lab is planned, not completed.

## Evidence

Learner supplied the NumPy course completion certificate issued January 1 and shared code from the final lab. Earlier public course snapshot showed 7/8; the certificate confirms completion of the course.

Learning focus is drawn from the published course syllabus and, where specified, the learner's questions and shared examples. No submitted code or grader output is reconstructed.
