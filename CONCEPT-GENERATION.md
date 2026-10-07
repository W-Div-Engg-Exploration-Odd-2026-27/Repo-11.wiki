<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Person Tracking Desk Fan - Functions</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f5f7fa;
            margin: 0;
            padding: 30px;
        }

        .container {
            max-width: 1200px;
            margin: auto;
            background: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
        }

        h1 {
            text-align: center;
            color: #222;
            margin-bottom: 25px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            overflow: hidden;
            border-radius: 8px;
        }

        th {
            background-color: #e9b4b4;
            color: #222;
            padding: 14px;
            text-align: center;
            border: 1px solid #999;
        }

        td {
            padding: 12px;
            border: 1px solid #aaa;
            vertical-align: middle;
        }

        td:first-child {
            text-align: center;
            font-weight: bold;
            width: 8%;
        }

        tr:nth-child(even) {
            background-color: #f9f9f9;
        }

        tr:hover {
            background-color: #f1f1f1;
        }

        .user-function {
            font-weight: 500;
        }

        .designer-function {
            color: #333;
        }

        @media (max-width: 768px) {
            body {
                padding: 10px;
            }

            .container {
                padding: 10px;
            }

            table {
                font-size: 13px;
            }

            th, td {
                padding: 8px;
            }
        }
    </style>
</head>

<body>

<div class="container">

    <h1>Person Tracking Desk Fan – Function Analysis</h1>

    <table>

        <thead>
            <tr>
                <th>Team</th>
                <th>Functions from User Perspective</th>
                <th>Functions from Designer Perspective</th>
            </tr>
        </thead>

        <tbody>

            <tr>
                <td>1</td>
                <td class="user-function">Fan should follow person's motion</td>
                <td class="designer-function">Person detection and tracking algorithm (camera)</td>
            </tr>

            <tr>
                <td>2</td>
                <td class="user-function">Automatic turning on/off</td>
                <td class="designer-function">Sensor works when no person is detected and stops</td>
            </tr>

            <tr>
                <td>3</td>
                <td class="user-function">Control it without touching</td>
                <td class="designer-function">App connectivity (Bluetooth or Wi-Fi connectivity)</td>
            </tr>

            <tr>
                <td>4</td>
                <td class="user-function">Save the battery power</td>
                <td class="designer-function">Auto sleep triggered by prolonged nondetection state</td>
            </tr>

            <tr>
                <td>5</td>
                <td class="user-function">Adjust speed based on distance</td>
                <td class="designer-function">Distance-based airflow speed controller</td>
            </tr>

            <tr>
                <td>6</td>
                <td class="user-function">Check status of fan when away</td>
                <td class="designer-function">ESP32 cloud connectivity</td>
            </tr>

            <tr>
                <td>7</td>
                <td class="user-function">Light to sync with fan speed</td>
                <td class="designer-function">Event-driven lighting logic</td>
            </tr>

            <tr>
                <td>8</td>
                <td class="user-function">A simple setup</td>
                <td class="designer-function">ESP32 Wi-Fi provisioning flow</td>
            </tr>

            <tr>
                <td>9</td>
                <td class="user-function">Want one app for everything</td>
                <td class="designer-function">Unified framework architecture</td>
            </tr>

            <tr>
                <td>10</td>
                <td class="user-function">Ambient lightning without fan operating</td>
                <td class="designer-function">Independent power/control circuit for lights</td>
            </tr>

            <tr>
                <td>11</td>
                <td class="user-function">Strong airflow without noise</td>
                <td class="designer-function">Curvature and material optimized via aerodynamic simulation</td>
            </tr>

            <tr>
                <td>12</td>
                <td class="user-function">Can clean easily</td>
                <td class="designer-function">Modular design with sealed motor compartment</td>
            </tr>

            <tr>
                <td>13</td>
                <td class="user-function">Portable at any place</td>
                <td class="designer-function">Carriageable size and light weight</td>
            </tr>

            <tr>
                <td>14</td>
                <td class="user-function">Quick setup without complication</td>
                <td class="designer-function">Tool-free assembly design</td>
            </tr>

            <tr>
                <td>15</td>
                <td class="user-function">Replaceable parts</td>
                <td class="designer-function">Standardized, replaceable component design</td>
            </tr>

            <tr>
                <td>16</td>
                <td class="user-function">Auto adjustable brightness of lights</td>
                <td class="designer-function">Ambient light sensor</td>
            </tr>

            <tr>
                <td>17</td>
                <td class="user-function">Eco friendly packaging</td>
                <td class="designer-function">Sustainable packaging design (recyclable)</td>
            </tr>

            <tr>
                <td>18</td>
                <td class="user-function">Function for long time</td>
                <td class="designer-function">Component lifecycle testing</td>
            </tr>

            <tr>
                <td>19</td>
                <td class="user-function">Physical buttons if app fails</td>
                <td class="designer-function">Manual override controls on fan body</td>
            </tr>

        </tbody>

    </table>

</div>

</body>
</html>
