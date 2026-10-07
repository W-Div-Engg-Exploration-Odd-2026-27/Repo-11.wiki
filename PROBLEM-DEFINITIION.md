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