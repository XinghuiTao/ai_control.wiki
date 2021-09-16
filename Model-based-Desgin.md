Model-based design provides an efficient approach for establishing a common framework for communication throughout the design process while supporting the development cycle ([V-model](https://github.com/XinghuiTao/ai_control/blob/main/img/v-model.jpg)). In model-based design of control systems, development is manifested in these four steps:

* modeling a plant,
* analyzing and synthesizing a controller for the plant,
* simulating the plant and controller,
* integrating all these phases by deploying the controller.
* continue cycling through each of these steps until we have confidence in your model and your control system.

In model-based design, a lot of effort is put into creating very accurate mathematical models of the physical hardware and the environment in which it will operate. Building the model is typically done in parallel with the hardware and software engineers who are developing the system.
Without the model-based design approach, projects typically don’t find design errors until the system is mature enough to build prototype hardware and a physical test can be executed.

When it comes to physical testing, model-based design can allow you to start testing hardware earlier in the project life cycle by using hardware-in-the-loop (HITL) testing.

One purpose of testing is to verify that the real physical system behaves the way you need it toin an operational environment. This can be difficult to accomplish if the operational environment is hard to achieve.
