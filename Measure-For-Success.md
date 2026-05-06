<!-- Score box-->
<img width="435" height="277" alt="Screenshot 2026-05-05 at 7 34 40 PM" src="https://github.com/user-attachments/assets/46c718e8-3aa5-45d6-902a-4dbb8e31832e" />


<!-- OKRs box -->
<img width="841" height="424" alt="Screenshot 2026-05-05 at 7 34 47 PM" src="https://github.com/user-attachments/assets/fe7f8a08-22c6-488f-9ef7-1a2cfb4e1b53" />


<!-- KPIs box -->
<img width="841" height="422" alt="Screenshot 2026-05-05 at 7 34 56 PM" src="https://github.com/user-attachments/assets/aea2e59e-4c7b-4b17-b05f-c656b8561c01" />

<!--
HTML TABLE TEMPLATE FOR REFERENCE!!!

Use this if you want to update the colored OKR/KPI tables and take new screenshots.

Instructions:
1. Copy everything between START HTML and END HTML into a new file.
2. Open that file in Chrome or Safari.
3. Take screenshots of the colored tables.
4. Drag the screenshots into this GitHub Wiki editor directly and GitHub will turn them into usable images.
5. Replace the image links above with the new GitHub image links.

START HTML

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TreeView OKRs and KPIs</title>
  <style>
    body {
      font-family: Arial, Helvetica, sans-serif;
      margin: 40px;
      color: #222;
      background: white;
    }

    h2 {
      margin-top: 34px;
      margin-bottom: 12px;
      font-size: 26px;
      border-bottom: 2px solid #d0d7de;
      padding-bottom: 8px;
    }

    table {
      border-collapse: collapse;
      width: 100%;
      max-width: 1100px;
      margin-bottom: 30px;
      font-size: 17px;
      line-height: 1.35;
    }

    th, td {
      border: 2px solid #333;
      padding: 12px 14px;
      vertical-align: middle;
    }

    th {
      background-color: #e6e6e6;
      font-weight: 700;
      text-align: center;
    }

    .small-table {
      width: 560px;
    }

    .score-col {
      width: 70px;
      text-align: center;
      font-weight: 700;
      font-size: 20px;
    }

    .objective-col {
      width: 52%;
    }

    .notes-col {
      width: 43%;
    }

    .red {
      background-color: #f4cccc;
    }

    .orange {
      background-color: #fce5cd;
    }

    .yellow {
      background-color: #fff2cc;
    }

    .light-green {
      background-color: #d9ead3;
    }

    .green {
      background-color: #93c47d;
    }

    .purple {
      background-color: #d9d2e9;
    }

    strong {
      font-weight: 700;
    }
  </style>
</head>
<body>

  <h2>Score Key</h2>

  <table class="small-table">
    <tr>
      <th>Score</th>
      <th>Status</th>
      <th>Color</th>
    </tr>
    <tr class="red">
      <td>0</td>
      <td>Not Started</td>
      <td>Red</td>
    </tr>
    <tr class="orange">
      <td>0.3</td>
      <td>To Be Determined</td>
      <td>Orange</td>
    </tr>
    <tr class="yellow">
      <td>0.5</td>
      <td>On Track</td>
      <td>Yellow</td>
    </tr>
    <tr class="light-green">
      <td>0.7</td>
      <td>Delivered</td>
      <td>Light Green</td>
    </tr>
    <tr class="green">
      <td>1.0</td>
      <td>Beyond Expectations</td>
      <td>Green</td>
    </tr>
  </table>

  <h2>Objectives and Key Results (OKRs)</h2>

  <table>
    <tr>
      <th></th>
      <th class="objective-col">Objectives and Key Results (OKRs)</th>
      <th class="notes-col">Scores and Notes</th>
    </tr>

    <tr class="yellow">
      <td class="score-col">O</td>
      <td>
        <strong>Build a mobile-friendly web app dorm explorer that helps incoming Stanford freshmen understand and plan their room before move-in day.</strong>
      </td>
      <td>
        <strong>Score: 0.5 — Yellow / On Track</strong><br>
        This matches TreeView’s main goal because the product is supposed to make dorm planning feel more clear, visual, and trustworthy for students.
      </td>
    </tr>

    <tr class="yellow">
      <td class="score-col">KR1</td>
      <td>
        <strong>Implement 3–5 Stanford freshman dorm room models with basic dimensions, included dorm layout and ideally furniture and clear labeling.</strong>
      </td>
      <td>
        <strong>Score: 0.5 — Yellow / On Track</strong><br>
        This keeps the scope realistic for the class while still making the prototype useful.
      </td>
    </tr>

    <tr class="yellow">
      <td class="score-col">KR2</td>
      <td>
        <strong>Let users complete the main flow from room selection to 3D room view to at least one layout action without major confusion.</strong>
      </td>
      <td>
        <strong>Score: 0.5 — Yellow / On Track</strong><br>
        This matters because the early prototype flow needs to be easy to understand, so our next versions need to feel simple.
      </td>
    </tr>

    <tr class="orange">
      <td class="score-col">KR3</td>
      <td>
        <strong>Run another small user test and show trust or usefulness that surpasses our previous interview.</strong>
      </td>
      <td>
        <strong>Score: 0.3 — Orange / To Be Determined</strong><br>
        We already know students liked the idea, but the next test still needs to prove that the updated version feels accurate enough.
      </td>
    </tr>
  </table>

  <h2>Key Performance Indicators (KPIs)</h2>

  <table>
    <tr>
      <th>Key Performance Indicators (KPIs)</th>
      <th>Details</th>
      <th>Relevant Metrics and Notes</th>
    </tr>

    <tr class="green">
      <td><strong>Prototype entry rate</strong></td>
      <td>Track how many users who open TreeView click into the main dorm exploration experience.</td>
      <td>This shows whether users understand what the product is and are interested enough to start exploring. Since the PRD focuses on helping students preview dorm spaces before move-in, getting users into the visual flow is the first signal that the product is useful.</td>
    </tr>

    <tr class="green">
      <td><strong>Dorm walkthrough completion rate</strong></td>
      <td>Track how many users move through the main dorm walkthrough from the first view to the final interior view.</td>
      <td>This shows whether users can follow the current prototype flow without dropping off. Even before the product has a larger dorm database, completion rate gives us a realistic signal about whether the visual exploration experience is clear and engaging.</td>
    </tr>

    <tr class="light-green">
      <td><strong>Prototype confusion rate</strong></td>
      <td>Track how many users need help, get stuck, or say that a label, button, or step is unclear during testing.</td>
      <td>This connects to the earlier testing because some users were confused by part of the prototype flow. We want this number to go down in the next version.</td>
    </tr>
  </table>

</body>
</html>

END HTML
-->