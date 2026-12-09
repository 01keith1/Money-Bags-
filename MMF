<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kenya MMF vs Bond Calculator</title>
<style>
  *{box-sizing:border-box;font-family:system-ui,-apple-system,sans-serif}
  body{background:#0f1115;color:#fff;margin:0;padding:20px}
  .wrap{max-width:560px;margin:0 auto}
  h1{font-size:24px;margin:0}
  h1 span{color:#f5c518}
  p.sub{color:#9aa0a6;font-size:14px}
  .card{background:#1a1d24;border-radius:16px;padding:18px;margin-top:16px}
  label{font-size:13px;color:#9aa0a6;display:block;margin-top:14px}
  input,select{width:100%;padding:12px;border-radius:10px;border:1px solid #333;background:#111;color:#fff;font-size:16px;margin-top:6px}
  .grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
  .result{background:#f5c518;color:#000;border-radius:16px;padding:18px;margin-top:16px}
  .result h2{margin:0;font-size:20px}
  .row{display:flex;justify-content:space-between;padding:10px 0;border-bottom:1px solid rgba(0,0,0,.1)}
  .row:last-child{border:0;font-weight:800;font-size:18px}
  .winner{background:#1a1d24;border:1px solid #f5c518;border-radius:12px;padding:12px;margin-top:12px;font-size:14px}
  .winner b{color:#f5c518}
  button{width:100%;padding:14px;border:0;border-radius:12px;background:#f5c518;font-weight:800;font-size:16px;margin-top:16px;cursor:pointer}
  .note{font-size:12px;color:#9aa0a6;margin-top:12px;line-height:1.5}
</style>
</head>
<body>
<div class="wrap">
  <h1>Kenya <span>MMF vs Bond</span> Calculator</h1>
  <p class="sub">Compare Etica, Cytonn & IFB Bond — net after tax. Rates Dec 2026.</p>

  <div class="card">
    <label>How much are you investing? (KES)</label>
    <input type="number" id="amount" value="10000" min="100">

    <div class="grid">
      <div>
        <label>For how long?</label>
        <input type="number" id="months" value="12" min="1" max="120">
      </div>
      <div>
        <label>Top-up every month? (KES)</label>
        <input type="number" id="topup" value="0" min="0">
      </div>
    </div>
    <button onclick="calc()">Calculate</button>
  </div>

  <div id="out"></div>

  <p class="note">
    Rates used: Etica 10.13% gross, Cytonn 11.00% gross, IFB Bond 13.00% tax-free.
    MMF taxed at 15% withholding tax. IFB Bond 0% tax. Ziidi MMF 6.1% shown for comparison.
    This is education, not financial advice. Rates change daily.
  </p>
</div>

<script>
const OPTIONS = [
  { name: "🏆 IFB Bond", gross: 13.00, tax: 0, min: 50000, note: "Tax-free, min KES 50,000" },
  { name: "Cytonn MMF", gross: 11.00, tax: 0.15, min: 1000, note: "Min KES 1,000" },
  { name: "Etica MMF", gross: 10.13, tax: 0.15, min: 100, note: "Min KES 100, instant withdrawal" },
  { name: "Ziidi MMF", gross: 6.10, tax: 0.15, min: 100, note: "Min KES 100, lowest yield" },
  { name: "Bank Savings", gross: 3.25, tax: 0.15, min: 0, note: "Average bank" },
];

function futureValue(principal, monthly, annualNet, months) {
  const r = annualNet / 100 / 12;
  let total = principal * Math.pow(1 + r, months);
  if (monthly > 0) {
    total += monthly * ((Math.pow(1 + r, months) - 1) / r);
  }
  return total;
}

function calc() {
  const amount = Number(document.getElementById('amount').value) || 0;
  const months = Number(document.getElementById('months').value) || 12;
  const topup = Number(document.getElementById('topup').value) || 0;

  let rows = OPTIONS.map(o => {
    const net = o.gross * (1 - o.tax);
    const fv = futureValue(amount, topup, net, months);
    const invested = amount + (topup * months);
    const profit = fv - invested;
    return { ...o, net, fv, profit, invested };
  }).sort((a,b) => b.fv - a.fv);

  const best = rows[0];
  const worst = rows[rows.length-1];

  let html = `<div class="result"><h2>After ${months} months</h2>`;
  rows.forEach(r => {
    const warn = amount < r.min ? ` ⚠️ Min is KES ${r.min.toLocaleString()}` : "";
    html += `<div class="row"><span>${r.name}<br><small>${r.net.toFixed(2)}% net • ${r.note}${warn}</small></span><span>KES ${Math.round(r.fv).toLocaleString()}<br><small>+KES ${Math.round(r.profit).toLocaleString()}</small></span></div>`;
  });
  html += `</div>`;
  html += `<div class="winner">🏆 <b>${best.name}</b> wins by <b>KES ${Math.round(best.fv - worst.fv).toLocaleString()}</b> over ${worst.name}. You invested KES ${(amount + topup*months).toLocaleString()}, you get KES ${Math.round(best.fv).toLocaleString()} back.</div>`;
  document.getElementById('out').innerHTML = html;
}
calc();
</script>
</body>
</html>