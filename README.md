# TCSO-Dashboard <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tarrant County Sheriff Dashboard</title>
  <style>
    body { margin:0; font-family: Arial, sans-serif; background-color: #f4f6f8; }
    .sidebar { width: 250px; background-color: #1f3b4d; color: white; position: fixed; height: 100%; padding-top: 20px; }
    .sidebar h2 { text-align: center; margin-bottom: 30px; }
    .sidebar a { display: block; color: white; padding: 15px 20px; text-decoration: none; }
    .sidebar a:hover { background-color: #162b36; }
    .main { margin-left: 250px; padding: 20px; }
    h1 { color: #1f3b4d; }
    .form-section { background: white; padding: 20px; margin-bottom: 20px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
    input, textarea, select, button { width: 100%; padding: 10px; margin-top: 10px; margin-bottom: 15px; border-radius: 5px; border: 1px solid #ccc; }
    button { background-color: #1f3b4d; color: white; border: none; cursor: pointer; }
    button:hover { background-color: #162b36; }
  </style>
</head>
<body>
  <div class="sidebar">
    <h2>TCSO Dashboard</h2>
    <a href="#shift">Shift Log</a>
    <a href="#loa">LOA Requests</a>
    <a href="#traffic">Traffic Stops</a>
    <a href="#arrests">Arrests</a>
    <a href="#reports">Reports</a>
  </div>
  <div class="main">
    <section id="shift" class="form-section">
      <h1>Shift Log</h1>
      <input type="text" id="shiftOfficer" placeholder="Officer Name">
      <input type="datetime-local" id="shiftStart">
      <input type="datetime-local" id="shiftEnd">
      <button onclick="saveShift()">Save Shift</button>
    </section>

    <section id="loa" class="form-section">
      <h1>LOA Requests</h1>
      <input type="text" id="loaOfficer" placeholder="Officer Name">
      <input type="date" id="loaStart">
      <input type="date" id="loaEnd">
      <textarea id="loaReason" placeholder="Reason"></textarea>
      <button onclick="saveLOA()">Submit Request</button>
    </section>

    <section id="traffic" class="form-section">
      <h1>Traffic Stops</h1>
      <input type="text" id="trafficOfficer" placeholder="Officer Name">
      <input type="text" id="trafficVehicle" placeholder="Vehicle Info">
      <textarea id="trafficNotes" placeholder="Notes"></textarea>
      <button onclick="saveTraffic()">Log Stop</button>
    </section>

    <section id="arrests" class="form-section">
      <h1>Arrests</h1>
      <input type="text" id="arrestOfficer" placeholder="Officer Name">
      <input type="text" id="arrestSuspect" placeholder="Suspect Name">
      <textarea id="arrestDetails" placeholder="Details"></textarea>
      <button onclick="saveArrest()">Log Arrest</button>
    </section>

    <section id="reports" class="form-section">
      <h1>Reports</h1>
      <textarea id="reportsText" placeholder="Write your report here..."></textarea>
      <button onclick="saveReport()">Save Report</button>
    </section>
  </div>

  <script>
    function saveShift(){ alert('Shift saved!'); }
    function saveLOA(){ alert('LOA request submitted!'); }
    function saveTraffic(){ alert('Traffic stop logged!'); }
    function saveArrest(){ alert('Arrest logged!'); }
    function saveReport(){ alert('Report saved!'); }
  </script>
</body>
</html>
