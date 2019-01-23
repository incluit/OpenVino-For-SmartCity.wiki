# Testing Strategy
As this development is in a P.O.C stage, the testing strategy will be separated into two different approaches, as it follows:

1) Step by Step User Guide Validation:
In this case the effort will be focused on validating that the user guide, as it's written and detailed, allows the user to successfully install and use the OpenVINO-for-SmartCity application.
In this case, we will pay attention on the prerequisites and, especially, on the Building and Compiling described procedures. Finally, for the "Usage" section the testing approach will be focused on validating the different detection modules proposed in order to gather information regarding their behavior and performance.

2) Uses Cases Verification:
Part of the testing effort will be dedicated for researching regarding different kinds of video (input resource) for running the OpenVINO-for-SmartCity application. For this, we have defined several uses cases that might help us to increase and to improve our understanding regarding the implementation of the detection modules included within the OpenVINO's toolkit.
The uses cases will be focused in the following 3 events:
- Object Detection and Traking on simple and multiple intersections.
- Collision Detection.
- Near Misses Detection.

It is important to take into account that, for the moment, the detection modules present different kind of limitations according to the quality of each video (e.g footage resolution, camera angle, horizon line, etc). Under these issues, each one of the videos we show has been optimized in order to accomplished to purpose of each use cases declared.  
