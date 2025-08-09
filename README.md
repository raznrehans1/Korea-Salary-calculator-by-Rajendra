# Korea-Salary-calculator-by-Rajendra
Korea salary
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Salary Calculator</title>
<style>
  body { font-family: Arial, sans-serif; padding: 20px; max-width: 400px; margin: auto; background: #f9f9f9; }
  h1 { text-align: center; }
  label { display: block; margin-top: 10px; }
  input { width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box; }
  button { margin-top: 15px; width: 100%; padding: 10px; font-size: 16px; background: #007bff; color: white; border: none; border-radius: 4px; }
  button:hover { background: #0056b3; cursor: pointer; }
  .result { margin-top: 20px; font-weight: bold; background: white; padding: 15px; border-radius: 8px; box-shadow: 0 0 5px rgba(0,0,0,0.1); }
  hr { margin: 15px 0; }
</style>
</head>
<body>

<h1>Salary Calculator</h1>

<label>Hourly Rate (₩):
<input type="number" id="hourlyRate" value="10030" />
</label>

<label>Basic Hours/Day:
<input type="number" id="basicHours" value="8" />
</label>

<label>Overtime Hours/Day:
<input type="number" id="overtimeHours" value="2.5" />
</label>

<label>Night Bonus Hours/Day:
<input type="number" id="nightHours" value="3.5" />
</label>

<label>Working Days/Month:
<input type="number" id="workingDays" value="26" />
</label>

<label>Saturday Hours:
<input type="number" id="saturdayHours" value="8" />
</label>

<button onclick="calculateSalary()">Calculate</button>

<div class="result" id="result"></div>

<script>
function calculateSalary() {
  const rate = parseFloat(document.getElementById('hourlyRate').value) || 0;
  const basicHours = parseFloat(document.getElementById('basicHours').value) || 0;
  const overtimeHours = parseFloat(document.getElementById('overtimeHours').value) || 0;
  const nightHours = parseFloat(document.getElementById('nightHours').value) || 0;
  const workingDays = parseFloat(document.getElementById('workingDays').value) || 0;
  const saturdayHours = parseFloat(document.getElementById('saturdayHours').value) || 0;

  const sundayFreePay = rate * 8 * 4; // 4 Sundays
  const basicPay = rate * basicHours * workingDays;
  const overtimePay = rate * overtimeHours * workingDays * 1.5;
  const nightPay = rate * nightHours * workingDays * 1.5;
  const saturdayPay = rate * saturdayHours * 4 * 1.5;

  const total = basicPay + overtimePay + nightPay + saturdayPay + sundayFreePay;

  function formatKRW(n) {
    return '₩' + n.toFixed(0).replace(/\B(?=(\d{3})+(?!\d))/g, ',');
  }

  document.getElementById('result').innerHTML =
    `<p>Basic Pay: ${formatKRW(basicPay)}</p>
     <p>Overtime Pay: ${formatKRW(overtimePay)}</p>
     <p>Night Bonus: ${formatKRW(nightPay)}</p>
     <p>Saturday Pay: ${formatKRW(saturdayPay)}</p>
     <p>Sunday Free Pay: ${formatKRW(sundayFreePay)}</p>
     <hr />
     <p>Total Salary: ${formatKRW(total)}</p>`;
}
</script>

</body>
</html>