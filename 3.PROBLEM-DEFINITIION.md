1. QUESTION AND ANSWER


<table>
  <thead>
    <tr>
      <th colspan="2">TEAM Number- 11</th>
      <th colspan="4">Team Number - 11</th>
    </tr>
    <tr>
      <th>#</th>
      <th>Questions</th>
      <th>Answers</th>
      <th>Objective</th>
      <th>Function</th>
      <th>Constraint</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>What is the main purpose of the device?</td>
      <td>To autonomously track and cool a user at a desk</td>
      <td>✅</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>2</td>
      <td>How is the user detected?</td>
      <td>Using an ESP32 camera and ToF distance sensor array</td>
      <td></td>
      <td>✅</td>
      <td></td>
    </tr>
    <tr>
      <td>3</td>
      <td>What processes the sensor and vision data?</td>
      <td>An onboard ESP32-S3 microcontroller</td>
      <td></td>
      <td>✅</td>
      <td></td>
    </tr>
    <tr>
      <td>4</td>
      <td>How does the fan rotate horizontally?</td>
      <td>Using a brushless gimbal motor with magnetic encoder</td>
      <td></td>
      <td>✅</td>
      <td></td>
    </tr>
    <tr>
      <td>5</td>
      <td>How does the fan tilt vertically?</td>
      <td>Using a dual-arm parallel linkage and gimbal motor</td>
      <td></td>
      <td>✅</td>
      <td></td>
    </tr>
    <tr>
      <td>6</td>
      <td>How is continuous 180° rotation enabled?</td>
      <td>Using mechanical gearbox/rotor shaft of the main motor</td>
      <td></td>
      <td>✅</td>
      <td></td>
    </tr>
    <tr>
      <td>7</td>
      <td>How is airflow adjusted based on distance?</td>
      <td>Scaling fan PWM speed proportionally to ToF distance data</td>
      <td></td>
      <td>✅</td>
      <td></td>
    </tr>
    <tr>
      <td>8</td>
      <td>How can the user control the fan touchlessly?</td>
      <td>Using TinyML hand gesture recognition</td>
      <td></td>
      <td>✅</td>
      <td></td>
    </tr>
    <tr>
      <td>9</td>
      <td>How is additional cooling provided?</td>
      <td>Using an ultrasonic piezo misting atomize</td>
      <td></td>
      <td>✅</td>
      <td></td>
    </tr>
    <tr>
      <td>10</td>
      <td>What is the target cost of the prototype?</td>
      <td>Under ₹10,000 INR</td>
      <td></td>
      <td></td>
      <td>✅</td>
    </tr>
    <tr>
      <td>11</td>
      <td>How will the user know tracking status?</td>
      <td>Via an RGB LED ring/status indicator</td>
      <td></td>
      <td>✅</td>
      <td></td>
    </tr>
    <tr>
      <td>12</td>
      <td>What happens when the user leaves the desk?</td>
      <td>Automatically enters low-power sleep mode after 3 minutes</td>
      <td></td>
      <td>✅</td>
      <td></td>
    </tr>
    <tr>
      <td>13</td>
      <td>How will the system be powered?</td>
      <td>External 12V DC power adapter with buck converter</td>
      <td></td>
      <td></td>
      <td>✅</td>



























 Problem Definition for Functions
The system must autonomously detect a user utilizing an ESP32 camera and a Time-of-Flight (ToF) distance sensor array. It needs to process this sensor and vision data via an onboard ESP32-S3 microcontroller to drive horizontal rotation using a brushless gimbal motor with a magnetic encoder, and vertical tilt using a dual-arm parallel linkage and gimbal motor. Continuous 180° rotation must be enabled through a mechanical gearbox or the rotor shaft of the main motor. Additionally, the device must adjust airflow by scaling fan PWM speed proportionally to ToF distance data, provide extra cooling via an ultrasonic piezo misting atomizer, and allow touchless control through TinyML hand gesture recognition. Finally, it must display tracking status using an RGB LED ring indicator and manage power efficiently by automatically entering a low-power sleep mode after three minutes of user absence.
2. Problem Definition for Objectives
The primary objective is to autonomously track and cool a user at a desk. The device must be highly portable and compact, which is achieved by housing it in a lightweight 3D-printed PETG enclosure. Furthermore, it aims to deliver high tracking stability during operation by implementing closed-loop Field-Oriented Control (FOC) drivers.
3. Problem Definition for Constraints
The development and operation of this prototype are subject to strict boundaries. Financially, the target cost of the prototype must remain under ₹10,000 INR. Electrically, the system must be powered by an external 12V DC power adapter equipped with a buck converter. Operationally, the maximum tracking distance limit is restricted to up to 4.0 meters indoors.
4. Comprehensive Problem Definition
The goal of this engineering project is to develop a compact, portable, and autonomous desk fan that tracks and cools a user, housed in a lightweight 3D-printed PETG enclosure. The system must detect the user via an ESP32 camera and ToF sensor array, processing the data through an ESP32-S3 microcontroller to actuate gimbal motors for horizontal and vertical tracking with continuous 180° rotation. It must feature dynamic airflow adjustment based on distance, an ultrasonic misting atomizer for additional cooling, TinyML hand gesture controls, an RGB LED status indicator, and an auto-sleep power management system. The system must maintain high tracking stability utilizing closed-loop FOC drivers. The entire design must be executed within strict constraints: the prototype cost cannot exceed ₹10,000 INR, it must be powered by an external 12V DC adapter with a buck converter, and its indoor tracking range is limited to a maximum of 4.0 m
