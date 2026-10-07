
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>ED3-CS | Concept Selection & Pugh Chart</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 25px;
      background-color: #f8f9fa;
      color: #333;
    }
    h2 {
      color: #b25900;
      font-size: 16px;
      margin-top: 25px;
      margin-bottom: 8px;
    }
    table {
      border-collapse: collapse;
      width: 100%;
      margin-bottom: 25px;
      background-color: #ffffff;
      box-shadow: 0 1px 4px rgba(0,0,0,0.08);
    }
    th, td {
      border: 1px solid #bfbfbf;
      padding: 6px 10px;
      font-size: 13px;
    }
    .header-gray {
      background-color: #e0e0e0;
      font-weight: bold;
      text-align: center;
    }
    .header-pugh {
      background-color: #dbe5d1;
      font-weight: bold;
      text-align: center;
    }
    .text-center { text-align: center; }
    .text-left { text-align: left; }
    .total-row {
      font-weight: bold;
      background-color: #f2f2f2;
    }
  </style>
</head>
<body>

  <!-- Task 1 -->
  <h2>Task 1- Assign weights to the objectives</h2>
  <table style="width: 320px;">
    <tr>
      <th class="header-gray">Objectives</th>
      <th class="header-gray" style="width: 90px;">Weights</th>
    </tr>
    <tr><td>Safety</td><td class="text-center">9</td></tr>
    <tr><td>Ease of use</td><td class="text-center">7</td></tr>
    <tr><td>Portability</td><td class="text-center">5</td></tr>
    <tr><td>Use of standard</td><td class="text-center">6</td></tr>
    <tr><td>Cost</td><td class="text-center">6</td></tr>
  </table>

  <!-- Task 2: Pugh Chart -->
  <h2>Task 2 : Write Pugh chart for the 4 alternative designs shown in figures</h2>
  <table>
    <tr>
      <th class="header-pugh" style="width: 18%;">Design Objectives</th>
      <th class="header-pugh" style="width: 9%;">Weights</th>
      <th class="header-pugh">polar tracker</th>
      <th class="header-pugh">gimble</th>
      <th class="header-pugh">bladeless</th>
      <th class="header-pugh">monolith tower</th>
      <th class="header-pugh">unidirect</th>
    </tr>
    <tr>
      <td>Saftey</td>
      <td class="text-center">9</td>
      <td class="text-center">-</td>
      <td class="text-center">datum</td>
      <td class="text-center">+</td>
      <td class="text-center">+</td>
      <td class="text-center">-</td>
    </tr>
    <tr>
      <td>ease of use</td>
      <td class="text-center">7</td>
      <td class="text-center">+</td>
      <td class="text-center">datum</td>
      <td class="text-center">+</td>
      <td class="text-center">-</td>
      <td class="text-center">+</td>
    </tr>
    <tr>
      <td>portability</td>
      <td class="text-center">5</td>
      <td class="text-center">+</td>
      <td class="text-center">datum</td>
      <td class="text-center">0</td>
      <td class="text-center">0</td>
      <td class="text-center">0</td>
    </tr>
    <tr>
      <td>use of standard</td>
      <td class="text-center">6</td>
      <td class="text-center">+</td>
      <td class="text-center">datum</td>
      <td class="text-center">+</td>
      <td class="text-center">+</td>
      <td class="text-center">-</td>
    </tr>
    <tr>
      <td>cost</td>
      <td class="text-center">6</td>
      <td class="text-center">++</td>
      <td class="text-center">datum</td>
      <td class="text-center">-</td>
      <td class="text-center">-</td>
      <td class="text-center">+</td>
    </tr>
    <tr class="total-row">
      <td>Score(+)</td>
      <td class="text-center">-</td>
      <td class="text-center">30</td>
      <td class="text-center">0</td>
      <td class="text-center">23</td>
      <td class="text-center">15</td>
      <td class="text-center">13</td>
    </tr>
    <tr class="total-row">
      <td>Score (-)</td>
      <td class="text-center">-</td>
      <td class="text-center">-9</td>
      <td class="text-center">0</td>
      <td class="text-center">-6</td>
      <td class="text-center">-13</td>
      <td class="text-center">-15</td>
    </tr>
    <tr class="total-row" style="background-color: #e6e6e6;">
      <td>Total</td>
      <td class="text-center">-</td>
      <td class="text-center">21</td>
      <td class="text-center">0</td>
      <td class="text-center">17</td>
      <td class="text-center">2</td>
      <td class="text-center">-2</td>
    </tr>
  </table>

  <!-- Score Justification Table -->
  <h2>Score Justification Table</h2>
  <table>
    <tr>
      <th class="header-gray" style="width: 10%;">Design No.</th>
      <th class="header-gray" style="width: 18%;">Objective</th>
      <th class="header-gray" style="width: 14%;">Score allocated</th>
      <th class="header-gray">Justification for the Score</th>
    </tr>
    <!-- Design 1 -->
    <tr>
      <td rowspan="5" class="text-center" style="font-weight: bold;">1</td>
      <td>Safety</td>
      <td class="text-center">-9</td>
      <td>Blades are unsafe</td>
    </tr>
    <tr>
      <td>Ease of use</td>
      <td class="text-center">7</td>
      <td>Easy access</td>
    </tr>
    <tr>
      <td>Portability</td>
      <td class="text-center">5</td>
      <td>Lightweight material</td>
    </tr>
    <tr>
      <td>Use of standard</td>
      <td class="text-center">6</td>
      <td>Outstanding adherence to standard components</td>
    </tr>
    <tr>
      <td>Cost</td>
      <td class="text-center">12</td>
      <td>affordable price range</td>
    </tr>

    <!-- Design 2 -->
    <tr>
      <td rowspan="5" class="text-center" style="font-weight: bold;">2</td>
      <td>Safety</td>
      <td class="text-center">9</td>
      <td>enhanced structural safety characteristic compared to Gimble</td>
    </tr>
    <tr>
      <td>Ease of use</td>
      <td class="text-center">7</td>
      <td>simpler and more user friendly interface</td>
    </tr>
    <tr>
      <td>portability</td>
      <td class="text-center">0</td>
      <td>offers a slight layout or design advantage for portability</td>
    </tr>
    <tr>
      <td>Use of standard</td>
      <td class="text-center">6</td>
      <td>uses standard components</td>
    </tr>
    <tr>
      <td>Cost</td>
      <td class="text-center">-6</td>
      <td>cost is balanced</td>
    </tr>

    <!-- Design 3 -->
    <tr>
      <td rowspan="5" class="text-center" style="font-weight: bold;">3</td>
      <td>Safety</td>
      <td class="text-center">9</td>
      <td>safety profile is standard and directly on par with baseline gimble</td>
    </tr>
    <tr>
      <td>Ease of use</td>
      <td class="text-center">-7</td>
      <td>operating complexity is virtually identical to baseline</td>
    </tr>
    <tr>
      <td>portability</td>
      <td class="text-center">0</td>
      <td>significantly bulkier or harder to transport</td>
    </tr>
    <tr>
      <td>Use of standard</td>
      <td class="text-center">6</td>
      <td>utilizes fewer standard parts</td>
    </tr>
    <tr>
      <td>Cost</td>
      <td class="text-center">-6</td>
      <td>considerably more expensive</td>
    </tr>

    <!-- Design 4 -->
    <tr>
      <td rowspan="5" class="text-center" style="font-weight: bold;">4</td>
      <td>Safety</td>
      <td class="text-center">-9</td>
      <td>safe design with structural features and stability</td>
    </tr>
    <tr>
      <td>Ease of use</td>
      <td class="text-center">7</td>
      <td>offers standard operational complexity</td>
    </tr>
    <tr>
      <td>portability</td>
      <td class="text-center">0</td>
      <td>features a streamlined directionally focused layout</td>
    </tr>
    <tr>
      <td>Use of standard</td>
      <td class="text-center">-6</td>
      <td>adheres well to industry guidlines</td>
    </tr>
    <tr>
      <td>Cost</td>
      <td class="text-center">6</td>
      <td>standard manufacturing and material layout</td>
    </tr>
  </table>

</body>
</html>