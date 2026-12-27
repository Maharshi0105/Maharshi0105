# Maharshi Rajyaguru

I am pursuing a **Master of Science in Embedded Systems** at Chemnitz University of Technology in Germany. I am particularly interested in automotive software, real-time systems and robotics.

## [Developing a new controller for my ELEGOO robot car](https://github.com/Maharshi0105/RC_Car_Motor_Test)

The car could already drive using the original mobile app. I wanted to understand how a sensor reading becomes a motor command, so I started replacing the controller and developing my own firmware while retaining the motors, sensors and camera.

[![Simulated motor commands. The left channel stays at 600 when the right channel reaches its limit of 999. A stop command clears both.](https://raw.githubusercontent.com/Maharshi0105/RC_Car_Motor_Test/main/docs/motor-commands.svg)](https://github.com/Maharshi0105/RC_Car_Motor_Test#readme)

- **On the bench** I measured distance with an ultrasonic sensor and logged the results over UART. A stationary target gave readings of 25.5–26.0 cm.
- **In software** I implemented independent speed and direction commands. The project includes 12 automated checks using simulated hardware calls.
- **Next** I want to verify both wheels on the car, then make it stop when an obstacle is detected.

[Explore the code](https://github.com/Maharshi0105/RC_Car_Motor_Test/blob/main/Core/Src/main.c#L66-L101) · [Read the bench notes](https://github.com/Maharshi0105/RC_Car_Motor_Test/blob/main/docs/bench-notes.md) · [Replay six commands](https://github.com/Maharshi0105/RC_Car_Motor_Test/blob/main/docs/motor-lab.html) · [See the test runs](https://github.com/Maharshi0105/RC_Car_Motor_Test/actions/workflows/motor-checks.yml)

## Background

Before my master's degree, I worked on cross-platform applications at Code Alchemy and a community support application at TatvaSoft during my software development internships.

**Skills** · Embedded C · C++ · Python · Git · Linux · STM32CubeIDE

[LinkedIn](https://www.linkedin.com/in/maharshi-rajyaguru/)
