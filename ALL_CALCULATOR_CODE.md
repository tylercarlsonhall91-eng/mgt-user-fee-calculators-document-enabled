# MGT User Fee Calculator Suite - Document Enabled Code

Copy each file into GitHub as needed. The full ZIP is easier for deployment.


## 01_current_cost_recovery_snapshot.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MGT | Current Cost Recovery Snapshot</title>
  <style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&family=Roboto+Condensed:wght@400;700&display=swap');
:root {
  --mgt-blue: #000F9E;
  --mgt-medium-blue: #0061C8;
  --mgt-soft-blue: #89B7E8;
  --mgt-purple: #B54096;
  --mgt-grey: #E6E6E6;
  --mgt-ink: #141827;
  --mgt-muted: #5f6675;
  --mgt-card: #ffffff;
  --mgt-bg: #f6f8fc;
  --mgt-good: #0f7b45;
  --mgt-warn: #a16207;
  --mgt-bad: #b42318;
  --radius-xl: 28px;
  --radius-md: 16px;
  --shadow: 0 22px 60px rgba(0, 15, 158, 0.16);
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(137,183,232,.45), transparent 34rem),
    linear-gradient(180deg, #ffffff 0%, var(--mgt-bg) 70%, #eef3ff 100%);
  color: var(--mgt-ink);
  font-family: 'Roboto', Arial, sans-serif;
  min-height: 100vh;
}
.page-shell { width: min(1180px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 42px; }
.hero {
  position: relative;
  overflow: hidden;
  color: #ffffff;
  padding: 32px;
  border-radius: var(--radius-xl);
  background: linear-gradient(135deg, var(--mgt-blue) 0%, var(--mgt-medium-blue) 58%, var(--mgt-purple) 116%);
  box-shadow: var(--shadow);
}
.hero::after {
  content: '';
  position: absolute;
  right: -80px;
  bottom: -100px;
  width: 330px;
  height: 330px;
  border-radius: 55% 45% 55% 45%;
  background: rgba(255,255,255,.12);
  transform: rotate(18deg);
}
.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  margin-bottom: 18px;
  padding: 18px 22px;
  background: #ffffff;
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: 24px;
  box-shadow: 0 14px 34px rgba(20, 24, 39, .07);
}
.brand-lockup {
  display: flex;
  align-items: center;
  gap: 18px;
  min-width: 0;
}
.mgt-logo {
  width: 150px;
  max-width: 38vw;
  height: auto;
  display: block;
  flex: 0 0 auto;
}
.site-tagline {
  border-left: 1px solid rgba(0, 15, 158, .22);
  padding-left: 18px;
  color: var(--mgt-blue);
  line-height: 1.25;
  font-weight: 500;
}
.site-tagline .eyebrow {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  text-transform: uppercase;
  letter-spacing: .08em;
  font-size: 14px;
  color: var(--mgt-muted);
  margin-bottom: 4px;
}

h1 {
  position: relative;
  z-index: 1;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-weight: 700;
  font-size: clamp(38px, 6vw, 70px);
  line-height: .92;
  margin: 0 0 16px;
  max-width: 780px;
}
.hero p { position: relative; z-index: 1; max-width: 820px; font-size: 18px; line-height: 1.55; margin: 0; color: rgba(255,255,255,.88); }
.tool-grid { display: grid; grid-template-columns: minmax(340px, .82fr) minmax(360px, 1fr); gap: 22px; margin-top: 22px; align-items: start; }
.panel {
  background: rgba(255,255,255,.94);
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: var(--radius-xl);
  box-shadow: 0 18px 48px rgba(20, 24, 39, .08);
  padding: 24px;
}
.panel h2, .panel h3 {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  color: var(--mgt-blue);
  line-height: 1;
  margin: 0 0 16px;
}
.panel h2 { font-size: 34px; }
.panel h3 { font-size: 26px; }
.help-text { color: var(--mgt-muted); line-height: 1.45; margin: -4px 0 18px; }
.field-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.field-grid.one { grid-template-columns: 1fr; }
label.field { display: grid; gap: 7px; }
label.field span, .table-label {
  font-size: 13px;
  color: var(--mgt-ink);
  font-weight: 700;
  letter-spacing: .01em;
}
input, select, textarea {
  width: 100%;
  border: 1px solid #d8deee;
  background: #fff;
  color: var(--mgt-ink);
  border-radius: 13px;
  padding: 12px 12px;
  font: 500 15px 'Roboto', Arial, sans-serif;
  outline: none;
  transition: border-color .18s ease, box-shadow .18s ease, transform .18s ease;
}
input:focus, select:focus, textarea:focus { border-color: var(--mgt-medium-blue); box-shadow: 0 0 0 4px rgba(0, 97, 200, .12); }
.btn-row { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 18px; }
button, .button-link {
  appearance: none;
  border: 0;
  border-radius: 999px;
  padding: 12px 18px;
  background: linear-gradient(135deg, var(--mgt-blue), var(--mgt-medium-blue));
  color: #fff;
  font: 700 15px 'Roboto', Arial, sans-serif;
  cursor: pointer;
  box-shadow: 0 12px 22px rgba(0, 15, 158, .22);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
button.secondary, .button-link.secondary { background: #fff; color: var(--mgt-blue); border: 1px solid rgba(0,15,158,.2); box-shadow: none; }
button:hover, .button-link:hover { transform: translateY(-1px); }
.metric-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
.metric {
  min-height: 102px;
  border-radius: 20px;
  padding: 16px;
  background: linear-gradient(180deg, #fff, #f8fbff);
  border: 1px solid rgba(0, 15, 158, .10);
}
.metric span { display: block; color: var(--mgt-muted); font-size: 13px; font-weight: 700; margin-bottom: 8px; }
.metric strong { display: block; font-family: 'Roboto Condensed', Arial, sans-serif; font-size: 34px; line-height: 1; color: var(--mgt-blue); }
.metric.full { grid-column: 1 / -1; }
.notice {
  margin-top: 16px;
  border-radius: 18px;
  padding: 16px;
  border-left: 6px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-ink);
  line-height: 1.45;
}
.notice.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.notice.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.notice.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.notice strong { color: var(--mgt-blue); }
.chart-wrap { margin-top: 18px; min-height: 260px; }
canvas { max-width: 100%; }
.small-note { font-size: 12px; color: var(--mgt-muted); line-height: 1.45; margin-top: 14px; }
.table-wrap { width: 100%; overflow-x: auto; border: 1px solid rgba(0,15,158,.1); border-radius: 18px; }
table { width: 100%; border-collapse: collapse; min-width: 760px; background: #fff; }
th, td { border-bottom: 1px solid #edf1f8; padding: 10px; text-align: left; vertical-align: middle; }
th { color: var(--mgt-blue); font: 700 13px 'Roboto Condensed', Arial, sans-serif; letter-spacing: .06em; text-transform: uppercase; background: #f8fbff; }
td input, td select { min-width: 110px; padding: 9px; border-radius: 10px; }
td:first-child input { min-width: 180px; }
.badge { display: inline-flex; align-items: center; border-radius: 999px; padding: 5px 10px; font-size: 12px; font-weight: 700; background: #edf4ff; color: var(--mgt-blue); }
.badge.good { background: #dcfce7; color: #166534; }
.badge.warn { background: #fef3c7; color: #92400e; }
.badge.bad { background: #fee2e2; color: #991b1b; }
.footer {
  margin-top: 18px;
  color: var(--mgt-muted);
  text-align: center;
  font-size: 12px;
  line-height: 1.5;
}
.footer strong { color: var(--mgt-blue); }
@media (max-width: 900px) {
  .tool-grid { grid-template-columns: 1fr; }
  .field-grid, .metric-grid { grid-template-columns: 1fr; }
  .hero { padding: 26px; }
  .site-header { align-items: flex-start; }
  .brand-lockup { align-items: flex-start; }
  .mgt-logo { width: 128px; max-width: 42vw; }
}
@media (max-width: 620px) {
  .site-header { padding: 16px; }
  .brand-lockup { gap: 14px; }
  .site-tagline { font-size: 14px; padding-left: 14px; }
}
@media print {
  body { background: #fff; }
  .page-shell { width: 100%; padding: 0; }
  .hero, .panel { box-shadow: none; }
  button, .btn-row { display: none; }
}


/* Document import, source citation, and scenario override layer */
.doc-import-card {
  margin: 0 0 22px;
  padding: 18px;
  border: 1px solid rgba(0, 15, 158, .13);
  border-radius: 22px;
  background: linear-gradient(180deg, #ffffff, #f8fbff);
}
.doc-import-card h3 { margin-bottom: 8px; }
.upload-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.file-field input[type="file"] { padding: 10px; background: #ffffff; }
.btn-row.compact { margin-top: 12px; gap: 10px; }
.doc-status {
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 16px;
  background: #f4f8ff;
  border-left: 5px solid var(--mgt-medium-blue);
  color: var(--mgt-ink);
  line-height: 1.45;
}
.doc-status.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.doc-status.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.doc-status.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.source-review { margin-top: 14px; }
.source-review summary {
  cursor: pointer;
  color: var(--mgt-blue);
  font-weight: 700;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-size: 18px;
}
.source-note {
  margin-top: 8px;
  padding: 9px 10px;
  border-radius: 12px;
  border-left: 4px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-muted);
  font-size: 12px;
  line-height: 1.35;
}
.source-note.adjusted { border-left-color: var(--mgt-purple); background: #fff7fd; }
.source-note strong { color: var(--mgt-blue); }
.source-note button, .mini-button {
  margin-top: 8px;
  padding: 7px 10px;
  border-radius: 999px;
  font-size: 12px;
  box-shadow: none;
}
.source-review-table { margin-top: 10px; }
.source-review-table table { min-width: 980px; }
.source-review-table td, .source-review-table th { font-size: 12px; }
.source-review-table .citation-cell { max-width: 340px; line-height: 1.35; }
.status-pill {
  display: inline-flex;
  border-radius: 999px;
  padding: 4px 9px;
  font-size: 11px;
  font-weight: 700;
  background: #edf4ff;
  color: var(--mgt-blue);
  white-space: nowrap;
}
.status-pill.adjusted { background: #fce7f3; color: #9d174d; }
.status-pill.missing { background: #f3f4f6; color: #4b5563; }
.status-pill.high { background: #dcfce7; color: #166534; }
.status-pill.medium { background: #fef3c7; color: #92400e; }
.status-pill.low { background: #fee2e2; color: #991b1b; }
.audit-note { color: var(--mgt-muted); font-size: 12px; line-height: 1.45; margin: 10px 0 0; }
@media (max-width: 900px) { .upload-grid { grid-template-columns: 1fr; } }

</style>
</head>
<body>
  <div class="page-shell">
    <div class="site-header">
      <div class="brand-lockup">
        <img class="mgt-logo" src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAfAAAADcCAYAAACPtfMfAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAAHYcAAB2HAY/l8WUAADxLSURBVHhe7d13gBzFmfD/71PdMxskrXIECRAggogSYKJIAiQQEsnghM8+n/074A6fzfnufe/sl3PA+XxOh8EEkwQIARIiB4HISQiECBJBEeWslTbMTNfz+6Nn12IMSNrdmenZfT52G9PVuzuhu56u6qqnRFUVY4wxxlQUV7jDGGOMMclnAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmAokqqqFO40x5rOoKiICgPce75X6+m1s2dLEtoZmsplcfBxx9ZJOhXTvXk1dXQ09etTinGv9+U/6ncaYHbMAboz5VJlMlkWLVjL/vVUsWrSBxYvXk83Vsm1bwOo1ASvXNLJufY6tWyEXNaEeWmoUzQdlAIcjcBFBoFSlahk0uIY9hgqDBkF1uomhQ3swcuQgDj54d4YM7otzceegBXRjPp0FcGO6oO0ve1Ulm82x4L3FLF6yiede2MjcuduY99YGttRDFKXwCIIiLgM+AAEVRdQhKiAeTwQSACDEgbf1z2gA4kCykP9toEgc5uNyQIlwQY49htZw3DH9OP7oOg44oC/77rs7vXrVISKtr92Cu+nqLIAb08WoKs3NGZ5//m3eemcDM2dt5YVXttGwTREiVCPAoeKJVEHzg2U0AFHAg0r+GFBp+fcQR9x1/rei+B/qQDxoKt9Gz/9863Cc+Pc7ApwIOedxGlKTEsYc34MTx9RywAF1nHLSKNLp1F9/vTFdUKICeBRFbNy4henTXyWby7Ve4KUVtwxQx0knHcABB+xZeID5BKqKqvLUU2/y3vsr40q+LOJWWb9+3Thn0nGEYdClW2rbX97ZbI5HH53Lk0+tYNqDW1i9RlH9tICbQOpAQFzEsN2quPC8OiadvS+jRo1obZm3dL0nlarivWfOnA+Y/dr7+b1d9/zcWbmcp6Gx+a89OiWwz/BBTJx4FGEYJva8SlQAX7z4Iyae+yTvLw5RmuILtuQk7uKTgIGDYN4r59GjR/fCg0wBVeXxJ+Zw/hffIuu1jPE7BxoiIpx5ei1TJp9LGIaFR3V6LTdUM2fOBWDajEU88XQzi5c34jREI4+TliFmlSJ/cy0+DtgOJAo5alQ3zhhbw8UXj2Lo7oMSPRhOVfnxj+/j17/fQjbyJQ1IlUjL9jUqITVcdJ5w3Z8vIAjiRzxJk6gAfuWV0/jlH7bgfYRTynNnqgISxX9bHb/62XAuveT4xN6BJYX3nrGnT+eZOVtI57SMF16ASi7fZet4bMZoxow5rPCgTktVmT9/MX++7k0ef7KJD5c2QHyhg28J2AFOPSoen39mXRlaqiqJ4zigrjn+dxdSm6pj9GHCP/5/QznvnKMSGcTffnshR415Ce+3gW+pU6Q8dV2FKE9d4lEEEXjpqeM47LD9Cg9IhERFpXUbQtR7BEURvFCGTfHi8BL//f/542qampoLX6rZjqrywkvv8OrcdYQ+QF30CZ9rqbYciqKE4EI2bdpa+HI7lZYu2S1b6vnLzc9w9JhbGH3sk1xz40Y+WLoNfEvgdkTi4nMbJeeESBJ1+e8SFcULqK9BNY1G0NBcz7Mvb+Er33iX4QfcwlU/e4gFC5a09kYkwZq1m/E0ohrk65iWrfA8tq1l0/ytW2k3h9P4xmrlqk2FX2NiJOsKlvh/VBREW+9LS7rJ9v9fWbl6K0899VbhKzXbUVXuvudDcrlq0LiV9zefa8k2QXBI/nXFl2Pn1djYxG9++zijDn+Kb1+xkLnzPF5dPP/aS36cd/x8uPUzaj3HpfDXJVzLO2j5nkHE5/e6uKmmgqiyejVc9at1HHvKM1z108dpbGwq/GVlIwiq8TtofR+2JW5TiRL/iCNZATyBIpfl7nuXJuYOPokymSzTH2hEveYfP9hpVSwtrclsNsuNf3mKE057gP/7o/Us3biC5ijufejqvI8f6UQ+R31Djp/+ZjljTnyIq69+lKamZqIoPyLemApnNe0OiKZ58OEmNmzYXFhk8h57fA6rVmdb5/i2zOk1HasleF9/41Mc9rkpXPYvS3j33S0ENCBRDfh0vu3Qtal4VMD5kDCKP7d3PtzKv35/JUcefQ+PPf5m4Y8YU5EsgO9ITqhvyDLl7lesFf4pbrl9MaIeCOJTSso1BL3z8t4z6+m5HHHU3Xz7Xxfx4cJs/BzYOyCIu5IlsvANf32E4iK8A/XSmu71w6WNXPDFOZx88l289PJb1ho3Fc0C+A5oPgPV3dM2FBZ1ed571q7dyBNPZhCxirCjee9RVVavXs/l//wwEy58lXmLtthl2x6REPluvPDmOk4ZN4+f/fIJstks3ttNp6k8VhPsgHcZnDpeeS3LosXLC4u7vD/96VmacyFIprDItJOqMuWuZzlh7ENcf9cayKZIZYM4O5ppE4/Du3qIahAa+fl/L+eLX7mbNWvsBt1UHgvgOxBoQOQ8Poq45dY5dqe+nW3bGrj2ls2Qy+J9VWGxaSPvPYsWr2DShXfz95csYumyHGTjtKbeUYGjxxNEFKchAkQq5HKOh59o4qgxjzJjxmvWpW4qigXwXXDnnQ1ksxWUerLIpk17lY0bs0AUT/0z7aaq3DnlZY485mFmPtmcT3Uap/Y1HU2B+Nn4mrXNfOlr8/j1fz9kQdxUDKsVdoIqeK8sWZnlkUffKCzusu66Zw2qLh4lYAG83XK5HFf97FG+cdkCmrKgNKJE+eBtre7i0Hiurzq8KD/61Rp+ctWj1tNmKoIF8F0gkuPq6z7o8he3qrJy1TqefbEJaVkcsjz5Ditey8yGjz5axZe/Oo2f/no54IhyAfhq8FXxCmA2sr+IJA7kkSOXc/zif9bwT9+extat2woPNCZRLIDvAvXCsy80Mm/eh11+Stkdd8ymORN3PyL2XLY95sxZwPhJjzD94Xq8d6iP4oQs4rcL3Pb5djz5WBWoeETBq/KXW+v5/EUPsGVL507FayqbBfBd4FE0G3LDzW916QDuveeWydY6aQ/N5zC//4GXOfXMF5m/ML/UtkkEJceTL2zmtDNnsHr1utYkOsYkiQXwXSAouAz3PlBPLtd1B7PNmTOfBYusZdIeqsq902bzlW++Q1MGQu8RG6iWHL4aUcebb+X46j88Qn391kSubma6NqsxdoFTiCRg3VrPrKe7ZjpGVeXuexfGKVNNm3jvufbPT/L1b71DpgnUKyo2EDBRXDZempaIp59r4qtff4iNGy2dskkWC+C7wOMQjXDiufW2rrfAiarS1NTMlLsbbVpTG7R0m193/dN85/sriLyPV9EyCZfi4Vn1/N3fzSSbzRYWGlM2VnvsAhWfTwKhPPBoE6tXr+9SQVxEmHzHS6xc14j3Nld2V6kqN944i//zgyW4XESk8drcJuG8h1zIY89u4oc/fLiw1JiysQC+C+L5zhB5R0NzM1df81rhIZ1aFEVc/Yd6HM0IFsB3lveeKIq4Y8oLXP5/PqKxWfH5MRX2VDX5VJRQlUCFGydvLCw2pmwsgLdRIAGT71hFY2NTYVGn9eKLb/Peh1tBQtBUYbH5FCLCI4/O5tJ/+YAwsrEDlceRC5qIEBoaoi49gNUkiwXwNlLNsWINzLh/dpfoRvfec9vkD4lcM17j5RrNZ2uZejRnzgK+eckiGjNZMmqVf+VRRKtw5DjphBqCwNa7N8lgAbzNPErIrbev7RKZ2bZubeDe+7egEsWpuW0U+g6JCCtXruPLX32JjVu24HwVnrDwMJNAKjnQAKc5HCHOCcOH1vDb/x5j08lMYlgAbyNVh2ozs57byvr1mzp9K/zBh+awpSFeVENQsEpshzKZLBPPfZAlKxyqKZAIZ4PWKoJEteC24knjpZm9h6Z5cuZ4hg0dXHioMWVjAbyt1CGSI1Lhrrte69R35arK3fest3Seu0BV+d6/PcC8DzJEFrQrjkgT+O44F3DWqd148flz6devF85ZlWmSw87GNlPwaVQibrtjTWFhp6GqLF6ygseeqi8sMp/hrqnPc93N29AojesCj1g6A80vLyoAkgaX4ZJvdmfKHRdQW1ttwdskjp2RbSWAKIHCm/OzvDmv865SNv2BN8lmFfXWktwRVWXt2g386w/eBRSn2EpiFUIRRKvBeXDw7Uv68KufTySVSlnwNolkZ2U7ee9BYdq0+YVFnUKcs3szogFqgWinXPnDWaxfW4X3FrwrSYigQROpsIpf/mg3rvrRRAvcJtHs7Gw3wXu4bUojmUznS7P4wovv8Nob2xAyqJ0un8l7z51TXuSmO7fiIw+SARVQm3ZUEZzSq64b9911EJddehJhaDMGTLJZjdxBli3fyrT7Zhfurlgtc5h//dv5CCm8gOvkI+3b6/0PlvLP312E5HL5lnfLoD/73JJIVVA8ThScsucetTx07+GcfNJh1vI2FcHO0g7iXMDV1y7vVNPJFi9ZwcxZW1H1IGJj0D+DqvKzq95mS1NzftS5xFv+HyZ5ROKkOlkXsN+wKu66dRSHHbZv4WHGJJYF8A6imuWVNzLMmfNepwniU+9+k2wOvA1e+0zee1548W3ufXh5PEfeuswrgpOQdApOPz7No4+czkEH7Wstb1NR7GztKFGKnGzlllsWFJZUJO89t9y62bp/d0IURfzHf84jm63Gee2cC71ovPSKR1GJ+xjiTfPP+V3cJa2udfM4fP6YeIKW4iXeykY9aNxD4sVzwcTeTJt6PgMG9C08skgE0ZzlQUo6lXgWiYBocr8sC+AdRbIEURXTZ2xl27aGwtKKoqo88+xcFi1rRixl6g5Nn/4qr77RiGqEEqDS2S4rBcmCZFBxOJ/CqcNpHNLJbyIRTnJ/3cjiiHAqrVsYCalcOT+fgEgCenSDX/94N67/8yTS6XTJWt5hAJ5aW4cu6SRCSRGJp6YmuQs3leas7QJUIpyvYsPmDI8/Mbeiu9FVlbunLsLnrP39WVQV7z2/+c2iThi0txcgUkMgVQQ+wLsIH2TwLgCpw4VV9OiZYtDgHuy5Ry92370nPXvWkAqrCIJqCCJ80IyGAaQFn/KIlCcbrwrUpAOu+cOBXHrJaSVfmOTAA/egZ22Ac/H7L+eWZIWvteQbAeIievfozcGH7FX48hJDNEGR5rLL7+eGW9ajkkPUVdToH1XB4ZFAuWDSQG664cyS3dV3tMbGJvY7+C7WrfFErnLbCirC1Jv3ZuLEEwqLOoT3nnvvfZW/+9Zb5AiQzjpWQCKcpDhgRB0nnlDNiOE1dK/zDBvWh2FDB9CvXy+qq6sQAedc6wyGTCbL2rWbWL5iPUuWrGXDhixvz8/y3MtZPnh/I95r3JtdQjU1ITdcvReTJh6Dc67kKZBVlSeeeIN//8G7vP9htuTvv0X82Zf+899Z8bkkO/X9tATdDn0vDvYe3ocf/2d/zjrzqMTW5RbAi6C2JuStOaczZPDAwqKKMHXqs1x8yXx8rgZHpmK/h2IH8E2bNnPMsQ+wcEWWQCN8hbfCReO50JBCxLP/CDj1xAFMOGsQ++67G0MGDyj8kTZRVZYuW8lbb63inumLePHVLSxZEhBpM6Jh/DzdZeLW/k5U4DukiguEvXYL+fM1h3HMMSPLXiF776mv31a4u2Qam5qYPXsR/3zFO6xaLYiPiASSMNek/0Dl6l8fxNFH70M6vePu6zAMSKfThbvbRUQIgtLf4O0qC+BFIM7z8yuH8e1vn1ZYlHiqyqRz7+XxZzbjfcs3UJnfQ7ED+G9++yjf/+EKcijiHVLOwVnt0FJHRS7HgB7duOjCGr70hQMZdfiIguM6/jxoeQwxbfrLXH/Tcp55LgM0kyNEvLRO9WqPUIQTT+jDrTedSO/edVCk97KrklD13nb7M3zz8g+QbBXeZcoawDVOZss9kw9i/PjRrb05OyMJ32c5lPc2tJMSDZhy78bC3YnnvWfZR6t46oUGnAZIPHzJFFBVoiji+ps24MQReKnolKlK3EL9xhcH8eJzp/DLn01k9Kj9EIm7MFu2YohbOgEXnH8sD04/jztv3o+D9++B02y8Ilg7icBJx9cw9c7T6NOnZ1Hfy64q/HzLsR2w/wAiTaEuOVkkR43eE8l/R4Wv99O2rsoCeFFkef3dbbzxxvs7fQeZBCLC9Te+TSabwavPT6XouhfHpxERnnl2HouWNhB5QHKJnmqyPc2vt6UoIh4JHGef0YPH7z+Kq/8wgd13G1jygV0tnHNMnHgEM6afzBfP64Fz3RCNp6Dt8CpSlz8qQkQRB+IcE06vY/Jt46mtrSn8CZP/zEVByzr1Mf8Nb1ffdOWgvCssgBeDOqJcml//trJSq27eXM+1N65E1MUVplj4/jQ33PhhPN8ZjxJWzAflNE7xqqL0qOnGX64ewZTbz+eYow8oe2um5W8PGNCX6/58Hj+9she4NOpyrVPVPpVE8QmrKfDVhEEz/3nFIG656Sx69oy7zc0nE4mQRIQCsZC0i+zTKoIIwUVZpj/UxKLFywuLE+ueaa+ztb58FXglUFWWL1/DjIeaKyVmf4wEISknjD22O6/PPpkvXFSe0difRUQIw5B/+faZzHpkNHsMqMVJNZ89RtCDBgSh0LNnM7ddP5rv/+cZ1NRUFx5oTKfxmZeEaSuHI0M2cky56/XCwsRpmfYz+c5VKMl5FpZEqsq06fPIamZnOnbLS1uypAkqESIO75R//Ic6Ztx3foeNKi+mI4/cj+n3HMPAgYoX99c2mpLvcvUo4MQhQUj3blluv/lwzj57dOGvMqbTsQBeBKLgSeM0yz0zGomiKPHPwpcsXcGrr9fjo/I8/6wk99y3Ho0Un/DvFAR1WdRlcUEKJ8plX+/LL346gTAME9Xq/jTOOUaOHM6UW0bRt65b6xN8JL9ca8txAgP6Oe685ShOOvGQsk8TM6YU7CwvBvHx5lO8/XaG2a/NLzwiUUSE2yfPI5tNIVLZaWCL7b33lvHKnKb8Wt8JXy/aARKABIRe+NEPBvKLn40v2yC19jjqyAOYdudIetZUEzmPuBDVKgQhLcKoUSEvPn0yJ514kAVv02XYmV4MGnf0KRFKMzff+kGiW+C5XI4779yMx+O8PTP8NKrKtX9+nax6RIPkd6ETkXYhaRfyi6sG851vn1ExLe9CIsJRRx3IrFknMGRANwIFXDOB1jDp7O48/uAXGDSwf0W+N2PaygJ4MQj5yj0O5DMeriebbX9CimJQVWY+9RYfrmiMbzlc0oNSeagq2WyOex9eR+AdqiGSwLnfXjyinrQ4nHNMOrsHk87uwaWXnFbxLVMRYf/9hnHzdYdQ1yckna7hm99I8ZcbJlFVVboFSYxJCjvjS2DD+ojHH0/uYLb//d9FRDlf1ixMlWD2a/NZuzoV97BIOefNfrr45qKGjMux957V/PZXJ/LbX52Y6B6gXXX88Qfy9uyzWfD6OP771+dV5CMBYzqCBfBScDn+cuvi1tHeSTJv3vs88WxjPOApWS8tcR5+dAk+AiUXXzpJTN6iaTTcTLWkufGaw+jXrw/9+vXpVF3LIkLv3nUMGdIf5+KeBmO6IjvzS8GneOzJHEuWriosKbtbb1+A9+1PWdkVPDUrC5JPKpLE4A3gGhHpwW9+uRujRu1XWGqM6UQsgJeA91myUZbrrn8zUS2hKIqYdv9WHNYFuSP19duY9/a2/CXj4rmCyfkq/0qUE4+p5atfHWMtU2M6ObvCS0EEIeLWyc1s3botEd3oqsrTz8xl2QpQteQtOzJ79ntkc8kciLg9kSqu/I8RFTva3Biz8yyAl4DiEA1ZvXkt982Yk4gADnDb5GV4aUrkaOqkeemldfnu8+RRND/pQTlrfIrPfe6AwkOMMZ2QBfASEBSvHokcN9yyrLC4LNat28i9D2wjjDzeVxUWm+2oKi++ujletCSRPAGOdMrx//7vkdbyNqaLsABeYi+/HK+5XW4PPfgWmagRtBp1jYXFZjuqypvvNn3mYljlJBqiAsceWctBI/e2Z9/GdBF2pZdYJBnumVbe1Kqqyl33Lifyml9vOVV4iMlTVVatWsfytVG8OEgiedR5Lv7KboUFxphOzAJ4iQmO2+7cgPe+LM/CVZV35y/hmReyOB/gXRZROw0+yzvzPyL0OXxCR+tLIAzsB+dMPLywyBjTiVnNXXLCuws288QTc8sSwAF++7vXyeZycYNSkjkbKknefnsdDteSIzdxnDj+4Wu7U1NTbc+/jelCLICXmPcR6uE3f1hUlsp27doNTJ1WX5a/XYlEhA8+bMQrQDLTpzrnufgrtgqXMV2NXfHloMJzLzTzwQdLCkuKSlW5Z/psmqNsgp/nJs+SJdk4+1pCp9sdsF8VQ3cfWLjbGNPJWQAvtfxcYsl5Jt8+r7C06G6/czMaxesom52zcGE2Tp2a0LECp53c3XpUjOmCklkjdWLi06Bpcm4rk+/cSDZbuixor7++gDlv1CM05LuEzY40N2dYvS6KU6cm1AnHDyrcZYzpAiyAl5p4CLbgtZplK4Vnn3un8IiiuWfaQrxPQVSNJrQ7OGnWrd/I1kYF8SS1kTt61D7WAjemC7IAXnICWoPggSx33f1+0Ueje+/JZDJMm7aaACFyWdCkZhVLlhUrtgCZRH1emv+fQJShw7rTv3+fwkOMMV2ABfByEsf0GY1s2bK16EH8yVlzWbYcfMta1pLMEdVJ89FH6+Pn30I8kC0BBA8S4TXFYSMtDa4xXZUF8LJSNm7Lcu+014oawEWEm2/9iIwXIhUEb0PYdtKatc2Ay39eCQng+bXINVD23zcZr8kYU3oWwMtIvcMRMeXedUUN4Js21fPYE1vzA7Hy2VsshO+QqrJuXTZe70tJzOWiAmgaT4Y997Duc2O6qmTUSF2VeNQLz71Yz5KlKwtLO8wNNz1PU1MUh23BgvdOEhE2bWpZ6CU5Nz1KBL4KyDJkt+rCYmNMF2EBvKwURdBI+N3vXyssbDdVZdu2Bq65bmNiR1AnmaqyaXNjAnPepCDYhIt6MHT3/oWFxpguwgJ4WcWtOu+VO6ZuYOXKNYUHtNvDD7/BslVb8d4ieFs0NJRunv7O8/GoeMkyYEBdYaExpouwAF5GcfiORzhvaxTum/FGhz4LFxHuvHsl4sF34O/tSpqbkhfARR0iEASO7t1rC4uNMV2EaEdGjHa67PL7ueGW9ajk8ktcdo1WY0v39jFHpJn52Jc6LCnHunUb2e+gh2lsyBAFOUSTuRxmsagIU2/em4kTTygs2imqysRzb+TxWQm7z1WH4KntnmbV4otIpZIzR70jqSobNm4il8t12DWRBKqKqtKrZx3V1eUdwzDn9QUcc+oLiNf88NZyfM5xCFJ1iDgWzR/P4EH2aGhnWABPkDBI8epzx3LAAcMLi9rk6quf4LvfX0aQE7JOu1x3S0cE8Enn3chjTyXsk1NByNF3QBVLF3y5U65CtnDRUmYtVNbl0khrFd95LF2d4dTBmzj3tEMLi0rKAnhl63xXfgVTmrh58oIO6UaPooibb18NHqIuGLw7u8gpaZFOFby990RRxBvz5nPfe8qaTC2qDq8OrcDNt25CpA4hxOOY/fYmpr+wgmxkc/hN+3Seq78TUITp0zomK9v8+YuZNy9e+cx0TlXpoEPOlSSZ+84inlvVmwZ6gCRv/MGuafluApwCeJ55dQXPvrOF5lw5Wrqms7EAniA+F7JsxVaefa79y4zefc+7+LjWMJ1UNtc5WnCqShRFPDTrNR5fMYD6SBAynSbdr3rIRI4nZ6/gtQ9yZH1y15Y3lcUCeIIIGXLiueXWFW1uWakqjY1N3HpnQ1meZnU2YZDAS0QinE+T1coOcC2DuXK5HNNmvcObzcNRqcepEngHvqbwR5JPBU/8PDlueXuaMvDwc0t5fVEWDTOEqvkxPsa0j51FCSI4IODhRzexdWtDYfFOe/SxuaxY09zmmwDzV9U1qcJdCSCIBjQ1x2MdKlkul+OumXNZHPXFSYREQX5+pSIV2AL3AqIhgXocDazfBtOf/JCF6wT1HvEBKi0DdO36NO1jATxBPIJ42FTfxB1T2rbAiaryxz99hM9l/zo/zbSJqlJVlcApWhqvJtfURAKzxO0cVWXDho1MefJDlstwmtWh5HAV3zJVAlVUU6zZlGLG00tYti3As63wQGPardKvlk5FBZzkUPH87vcb2tS6mjv3fZ6bvQ3RuJI0bSci9OpZjUiy7oXibzVLc3OWpqbmwuKKsHzFKu56ZTPLpDcaNRN6AUIiqbBzVhXi/+aDt0Mlw6J1jUydtZSNDZ5Qs0hky76ajmcBPEEEwWuAescHy7fw8MOzdzkI33rbO7gogxIiVPoo3vLr3asGEUlWS1cUNI1znvXrNxWWJpr3nrnvvM/09wK2SA0uEhAHAg5N1I3SzvNx/5l6cuSY/V4DDzy7lIZmRdXFj8Zs0JopAgvgxhhjTAWyAL4TWrpQS9k6EB9xz7RVhbs/UyaT5d7pWVQ8ceqW4jcby/HZlFKf3lUg2jquOBk8uAzqq1i3rr6wMLFUlSdfmMcjH/VlW5OPB3KJr+iEiyrxe3B4PFU8M3sVs+atpSGXomslLjblYAF8B+LgJCXPxSya5aGZW9m8eecqaFXliZlzWb1hM5GmEMmAlibPcqk/m1IREXr3TaGatBsUB3hUlVWrNhQWJtaTL8/n1aZBOJ+N34OSv8ms5O5lRVTI+BoefXU5cxdlEVUCyaGVfGdiKoIF8EIqQAQuJHCOs8/owTOPHcVLTx/LP/5DL0IXxhNAir0wiFM2bw6YNn1OYcknEhEm37EErwGi0vpcrph69wy48er9eG7mkdx2w/4MHBDiRXDF/bMlNXBALWh1nCdak1IhK+DQQFi2LPmjm7333PX467y+qQ+S8/mzsqVHQ/Jb5Yh7Y7LgQ0SyrG9w3DnzA95ZvI1IcuADRF1clRhTRBbA/4bmV3uKGLl/NXdMPpdRo/bn4IP25dc/n8gJx3QDCeIWbhFplEalgb/cvGanBrKtWbOeBx/ZhiAICuTn0xZBS5f5f/98OF/4wjGMOnwk5517NDOmHk0YCJHb9dHzSTVsWB+cNCMaluSRxM5R0BBR5cPFbc8XUAqrVq/hllmrWeKHENGS62D7uF2BAdwpqjWoa2LZmoApj73L2k0+fhqg8YA84lWCjSkqC+CFJB/8NMO+w1MEQYBzDskvHHHhBQPQEqzZE1d0EXPmZli8ZEVh8cd475lx/xs0Z0sXYFIpx+mnjfzYzcUhh+xDXXdFS9R1Xwr9+/Ui5RSRXH5cQfl5ATTAqbJwcWFp+bVkWFu9Zi33vZllaRTiOlFafhdVoUGWjzZGPPD0MhoyNeAFrbQpcKbiJaNGSpD4EoxvoT8pE9SECQdSVdWIo7awqEMpimhIJBnumjq3sPhv3DV1HQRNhbs7Vv6ZpTpl9GG19O3bq3U1rJZxAkJ3hM5TW/fqVUePHtWo5AddJUD8KuIg+cHCZH7Wi5d+xINvNbPRh9Rmc2SCSg5uCkRECKKCI2Lh0gwPPLWKbUT52sLHN1bGlJAF8E/kUVJ/MwhFROjXrzenjumFL/Yca8m381W46bYN5HK5T+1Kn/vmhzz/UgbNFjdZhIqCD1HnmHRWr78ZvKaqKCH6CTc+lUpEGDbMAQEqyQiWTh3qIsQJHy6sZ926DZ96bpRaFEW8Nu89Hnw3YG0mRBQi53AJuflpi3h50CoClyEr8OTsldz//GK25SCI4r5yFcFZdWpKzM64XSQinDWuP6UaqaVeWbIsx7TpLxUWtfr5L98gchmkyIPW4kFxAc57xo8bUVjYKakqw/dKxUtKFf3z3TWqivfKa3M+LCwqOe89uVyOx154l4dXDWCLtHZndQIelWYyuZAHn17G64uaiVwaUY9WfOpXU8ns7GuDsWP3J5BS5cgWIvVcf/0nZ9xauXItjz4W4Qnzg9eKR3Hgmtl7jypGjBhWWNwpiQjDdu+OkzAxz8BbqMbba6+vLywqOVXlwWfeYW5jX2q0mVSUxEVg2kZEyWaF+59ezftrmlFpIozi4aJR0Hl6m0zlSVaNVCGG7j6Q/fYr7jPw7TmU516p5513F35sv/eeqffMJqtNBOrxUtyvMxSPBrWMPbk2MV22pbDvPmkijRK70MYLL+1croBi8N6TyWS4/5n5vJsdhHhHpIJ3PmmT53dJPE3U4zVibb0ydeYilq5pwvkAfIh3ChLnPjemXOzsawMR4azTq0qXgUxDPE1MvuPtjwVOVeX2OzZ/7NBiUjyBNHPWuGGtg9e6ghH79S1670Z7vPxKPZs2bSncXXSqyrr1G7j18UW8k+uHoxO1RqUZ8bBibZZpM5ewbktAThyRi2x+t0mMrlMLd7BzJu6Dc6W5klU9kYfJd22iufmv889feWU+b87fShRpaRbb0DSD+tVw4okHF5Z0WqrKgQfsgZPkhvBtjY47puxcwp+ONP/9hUyd28j6oBdhTvAlOQlLQ6Sat5Zt477n1rAto0QKSJbAJymhj+nqLIC3gYhw2GEjGDrY4UNf/ME6ogQ+YNXaiFlPv4n3cRrNe6ctRnyRM8JtxwtMGJcinU4XFnVqdXXd2Wt4GpfQ7Naqnutv+qhNy8+2hary3odLmLm0lvpciogIj0vsI4adpRqgeHI+xex31vLES6toiqI4lS4ep1iVaRLFzsY2cs5x/jl98ZEDBC3mCGUVRLKIpph69yJEhMbGJu57aB2+hNNzHCGfP3+fwt2dWsv89oP374EERZ462EYapXh3QcSrry4oLCqK1996jyeWCPVRgAMcASJRvLBHJZMc5JSn5yzj6XkbiQjivE7iQCS/LChJSQdgjAXw9vjylw4kRVj0JB8qms/+luX+h7NcffWTfPc7M1i8LMRraVpdIrDn7gHHHTeysKjTExGOHF2DT2iCGnGNePFc++d3ijq4UFV58Ok5zFzZi02Z6jija/H+XEkJkMvCPS+uZ87CpnzgLt41bUxHsADeDvvvvweHHFiTT7pSzO5VRTUEyVDfmOOKH6zg1rs3g+SK/jwuzgin4ITx43p0qcFr2zvqiEFAqaYO7iJNgYbMeKCZJUtXFC2IL/hgEW83D8VHEKon0CjOva+VuoGqgHo2NcKUWcv4aGU9gWr+ptyYZOuatXEHERFOO6UWF8TPyIpFcOAi1KfRyIPPEUUpHMWfqqMSp4dXHGecNqiwuMs48sj9SIfF/azbSgUcEU1Rlj/+78uFxR3GR1GcMtTliFxE5DyRyxG5bEVuOZfFS8SaLcIdD73P2o0en+8mL+4NuTEdwwJ4O4gI484YisMV9xl4GYkKKkJdN+X44w4sLO4yqqurGHVI98LdiaEK3is3T25k6bKVhcUdYv8Re7NPsJR9eqc7xbZv7zS+wTNl5oc0+DBxmfaM2RHRYvW3tcFll9/PDbesRyUXL8tXxOfKnybuMnbg4PwJ3Zl86wWFh3xMLpdj35HTWLl6S+e8H1IFESac2ZOpk8/9m/zn21NVBu91Hxs2rU9EXmgVYerNezNx4gmFRW3yo588xE9/vbpwd6JIoFw0sSc3/eX8wqJ20/wqY591DlSan14/k/95qQ/pqIGcpJASrSimTvjjBSkuHDeqsKik5ry+gGNOfQHx8SrnxV9n8ZPEn7mqQ8SxaP54Bg/qX3iQ+QTlr2UrXBiGjB+b7rRLCQpK1nkmje9TWNSlqCpjTxkGLiCQOEuXFnn8QVu4nOPO+7Yy+fYX8b5jW5SSX1K3ZWR+p9jwhOTIugCx596mwlgA7wAnn9wb0YQOcGonFzhCX8Wpp3bd7vMWo0ePoH9P8CoocSrNpIlchEe5/LsLWLZsdWur2RjT+VgAbydVZeyph1KV7pyVpKpj9CFpBg/uj3SirtNdJSJUVaU5Z0I3NMiixEtlJo46xAuZKMu3LplJc3OG5uaMBXFjOiEL4O0kIvTqVcexR3dDQoeoL2lylWLz4jnrjG5dOnhv7+tfPxhEcBo/M0wcBSFDlO3G0y9m+f5/Pcr3/+tRa4kb0wlZAO8AIsI5E/rHgzCgdVBGZ6BemDBh38LdXdahh+7N4QfWxt9zEu9pBCDE04yocu21m7n22s386n8esQBuTCdjAbyDnH7avogS54TuRAF8xPAqDjnEAngLEeG8ib0gEEq0lk2bKZ6sz5H1Oa68aj1XX/1Max59Y0zlswDeQfbcczcOP7hbPBo9gaOTd4WqIOJRgfMm1VmFvx0RYeLE/XGuBIvYtJPi8BJvARm+9/8W84tfPNbho9ONMeVhAbwDXfzF/kAElZ7FScCpxwUpvvKlg+3593ZEhBH7DuOEz/XBJzzxR7z8hsfhibxDvXLVb5bz3Ssepqmp2W7MjKlwFsA7iIhw4ecPoUdVDbhkLnqxs4Qc0I0jDkqx777DLIB/gq98qTeOoGRrwneUKBtyza1rOW3cQ7z55gfWGjemglkA70B9+/bkyNEBPpHzi3aeqCPSLKeclCosMi2DFicdQd8+RU9F3+EiBKfNzHmznjPPnc1DD88uPMQYUyEsgHewM8f1RZK6atWuCHKMH7d/4V6T1717Ny66oC9eIrzkV2yrAEIOjarwmmXdxq18/ssL+O4V97Bq1Vob4GZMhbEA3sHGj98fJ6VZo7toxDF0YB1HHDGisMRs57J/PJzuYRWixV0PviNJvNQWqg7nU6hGXHPzZg498iF+8cuZbN5cX/gjxpiEsgDewfbeZygj96sq3F1RgjDgtFMcQVDhg/GKbM89h/C1i/viXA5fGfG7QA5EyeSq2VgPP/nlKo47fga//PUDbNq0xZ6PG5NwFsA7mKpy+il1SOAR7/BSeQPavEacccYQG7y2A845/uM/jqN7bQ9cBS6EoYQoEYFsJqAZpZlFy5Urf7KRQ0c/xHeveJR16zZ9/Gesi92YxLAA3sGcc5xy0mDEkV9Ss/KCYDpwjDlhZOFu8wl6967jW1/vA67yAjiiCAGi1SgpvA/wmkPJsW5jA9fetI6DR8/g3AumcuvkF6173ZiEsQBeBCeddBj9eqfxQYRo5XVDnzymO7169SjcbT7FFd85hgF96ypuStln8hGqnvX1wiMzt/KPl85nyF5TGHXsHfzXlY9z++3PsHDhRyUd+Fb4d1S1pH/fmKSxAF4EYRgy9uSeeJetiNHJ8SvML8EinvHjelr3+S7o1auO7/xTHYISLzSa/O98RyJNo3hclAXvyTgl8mnem5/lF7//iL+/7ANGHjWTg4+YxsVfe4h//vbd/PwXM7j33peZ8/r7LF+xhubmTJufo0dRRGNjE8s+Wsu8eQuZ+eRcpt79CldfM5Of/Ow+rvj3O/iX79zO//7xMbZu3QafEOCN6exEE3TWX3b5/dxwy3pUcoiWp/tZ0fhvOzh/Qncm33pB4SE7ZcrUp/m7f1gaT9sp/dvYJYogZAikCh943n5lLMOHDy08bIdUlcF73ceGTevzjw/KS0WYevPeTJx4QmFRh2toaOSQw+/lozWN4F3lTRDvICK09kQEKaVv7zp61eXo1TNHKpVqXeznrzc5giAoEEXKtoYsm+ph47oUDU2NRFF8XolIfkW1+KdUQSRLqN05crTy2KMXEgQBzu3aeffT6x7j9y/1ItIof8aW5ntTJ/zxghQXjhtVWFRSc15fwDGnvoD4+BuREr3/j4u/VFWHiGPR/PEMHtS/8CDzCXbtbDc77eQTD6Ym7cAlf0qZkAXfHYIMo0f2Ya+9di88xOxATU01/3TpQCJJkZKufVl5HwfaTDOsWrWJ+e818uIrnmeeb+Dp5xt4+vlGnn6hOb818fTzDTzzfAMvvNzEG2/mWLLIs6U+Qy6Xa21V/207Q/DiiIJGXn49Yvr0FwvKjen8unZNU0T9+/dm7FhBK+AjdqqoeCIf8uUv9rDu8zYQES69ZAzHjw7JBm3rNu4MVOPNe0W8oCpEZPHShBIPkFNyiGZbt5Z9XrMoUX7LoD7V+vtathYiHucDNErhvfDu/I3bvwxjuoTkR5cKJSJ842sjEJf8QWw5qcKRoVttyEUXji4sNjspnU5z0/WnMqBfFaItj2OCihgHUQyKB3WITyEaIrjWTbfb2G5/3IUbd+byWYvFtDyXkgxIJn5ev4vd58ZUOjvji+jkkw6hT13y06qKxj0Fx4yupWfP7oXFZhcMHTqA710+CEXxrplIq9AKnCPeIUTiqWqi+Ser0roV/mf7stbtszqCWg4jsGrMdFl25hdROp1izHHJz8oWSg4NhVNPrrXu83ZSVb7x9WM57KAaQu2GSKZ1kI4xxnQkC+BFNnHC4HzCDIAITeCQdMHjQuXsCSMtgLdTEATU1FRz7dWj6VEFocvisFXdTKEu2itjOpQF8CI7bewBVKXTiOQS+3F7SbP/8IB99rG1vzuCiHDQQXvzg+8PwgVSoXnSTTE5jafOGdMeyYwonYSI0K9fH44eVUPUOssyeXfekQqnn9StcLdphyAIuPSSUzl1TI/4UbAFcbM9dfnZ78a0nQXwEjhtbB0i3UGa8wlqEibIcfrYvQr3mnZyznHTjadzyAGWltZ8nOCpStldnWmfBEaTzmfCWfvg3DYk6k6UkE9c8XjAEzCkT5oTbPGSDici9OpVx123H82g3tV4ifBddUR6V6eKqsPjEIXetQHHHLJn4VHG7JKEhJPObcSIPRi+ex0aNiZn2UmJO/QDyXHuxDpSKRtoVSx77LEbv/3t3gTSDeniWdq6Ks1fa87lqK5yXHW2o1/fXoWHGbNLrDYpARHhxDEpIvEECRnRpBogRKSccP55e9ngtSKbNPEo/udnu1EV2CXXFYlTnDh271nNLX/fjXPPGG2JZ0y72RlUAiLCpLP3REijkoyBK4GCimOP3as4+ugDCotNEXzrm8dz1ZVD4twjbJd31HRKokoknjQBijBycIq7Lx/ACUceWHioMW1iAbxExpwwksF9axKTG12IEAfjzuhJECQ/3Wtncdmlp/Kj/zMYCVziV6kz7aMIqciTdcK4fRq447vD2WuP3a23y3SYZESTLqCqKs1ZY2tQSUZqVUXAR4w9ddAnrPRkisE5h3OOf73idC7/Vm8CSX12ulBT2ZygYTWfP7ie6684nr59ehceYUy7WAAvoS98YTg4n8/GVubuUxfQs3s1xx23f2GJKYGrfnwm376sB3Hnh8SZucp4OpiO0bLOuYggEvG9Exr53T+faINETVFYAC+hY489gKGDa+KsHiplTeSgeMaMqaZbt9rCIlNkzjnCMOQnPzyb3/9qb6rSLl/xl+98MB0j8Io6qA6y/Obcar5z8XE456zb3BSFBfASERHCMGTCuGqcZFHKm2LTEXD2uD75lkIZX0gXpaoEQcDff30Mk/9yAN2q4+51y9pW2TQQeqfgxq/14otnHm7XlikqC+AldvrYgYjWgGtGKd/z8MDB6acdXLjblEhLxS4inDl+NA9NP5bqaiWwaWYVbUid8uSV+3DS0fFIcwvgppistiix448bSV3PZtAqkGxhcckcfHDAwIH9CnebMnDOcfTR+zNv9gSOP7o7kVNCAuJh6jnEO+teTyqFwEdEgePQgc3c/2/7MHiA9WyZ0rAAXmLdu9cy5tg+iIJo6advxXWKMmF8n8IiU2ZDhvRjxr1n8++XDERCRVwWkZDIRa2Do0xyiIAGEZkw4EuHeO783iEMGdTfgrcpGQvgZXDWmX1wZZwE7Jxw9pkjCnebMhMR0uk0P/zReKZNOZTdBlTjNMgPdrRLNWkESKvwo7ERv/unz9GnT28L3qakrFYog1NP2Q8J4/SKJaMg6lEHew51jBxp6VOTSkQ49ZRDeWfeFzh/Ug0iId4pgQhOs6iWb+xEV6QoHs33mnmcBPhwKykXctWkai656Fi7lkxZWAAvgyGD+3PsMb3RUg5DF4/gUHVcdN5Ay8OcYC2tuDAMuOkv53PNb/dgz0EpNIiIqEXc1sIfMUUmKF4iIglRMvQPenPV2TkunnCYBW9TNlaLl5iI4Jzj4i/0I1XCR+CKQzVFOmzii1+0XMyVoCVz29f+7iTeePV8/u3y3elZFxFotU03KyFRwXlBA0coyt79Utx0aXcunni03QibsrKzr0w+f8EoutdW5f+tJYlH8brURTwEGQ4bWcu++w4tLDYJV1tbw5U/OJ3ZL5zGFy/qjZBDxMX/BEQ0fwrZJd0hNB554PHgQEURrebowfXc92/7MvrAfQp/wpiSs6u9TKqq0hx7bDo/FIY4lWYRCaBOOH1s38IiUwFautWHDR3CdddM4q3XzuKow9MEYQAEoCnUNaMSFf6oaQvJ4iWKBxBGgguFzw1p5vbvH0+/vr1tASCTCBbAy+i0U+riZ9NC8b8KFRyOsafsUVhiKoyIsNdeg3ny8YuYetsoDj8kjG8DJQUi1rXeAXJUEfgg/kwDz1kjMtzx74dQXdXSa2ZM+RU5apjPMuGsQ0mFLWuauO1a48XgGDQgxdFHH2iDbjqBlrEU48cdxrNPXcQTD43mqxf2oq5WcM6+3/YSPAHNSAg/HAfXfvd4utXW2LVjEsUCeJmICEN3H8ihI7tDkMJpVNRn4CoR407tXrjbdAJBEHDssQdy3TXn8+oLp/Oj/9yd/fepIwgEJUKJQFz+7Mqi6vAaFvmhTeVRdeCFCKhWIajuwZ/OU7553lEEQWDB2ySOBfAyaakMzji9GjSLuubiDkDSkNNP62eVUCe3x7DBfPc7p/Lay+fwyPQjOOesQZxz1iDSKGHkwHfDSROhbCHUXOGPd2kqccs7G2aIah1/uTjNOacdaSPNTWLZmVlmZ4zdGxdVge+GFqkL3Tmhtlo5+SRbvKSzaxnsFgQBJ5xwEFMmT2DK5AksX/p5/vSnEYwfl2LQoO5o0IsoqLLn5dsR9eCUw2pSPPUv/Rl77EG2FKhJtEQFcCHAaYT48GMTq0q5xTyOLFKCO+9Ro/ZjyJA0Ih4n/m9eT7s2FcQLaMSYMd3p0aNb4Z/vcOKUluSf5dla/nY5V1tPnh49uvHVrxzDtLsuZMGbF/LYfYdyxaU9OHNsb7rVdENTTagoOEVdFnEST0/TOAOZaoAnwANePB5FJZvPUebR1v/4eK17pWVwR/uo5mdoRPktPq+15d9VCCWktiaNtuHvOXGIKqEGhAQcsZvn7h/sx377DCs8tFMSJB59oyFo8AnXUyk2iefauxwBIYEUv97tLBL1Se29l0ND8M7j1BOolnxz6olciHcphu9R/KkiYRgy8awADfIDZz7hNbV1E/HkwhyqtUw8s1dJugL33K0ZUtHfvJZSbU7BaXwDFpBl2LCBbarYO7N0OsUJxx/EVT8+h7vvmsTi987igcmf4w+/3ItvXjyQA4f3IeUAp+ScEDlPQBOB5nB4nHc4n8JpgPMpAh8QeIfzDiXo0JsnlQA0BE0hGiIa4cgR+BSiAd5FpGuVc85pW+/SKaOHUJtK4VOecQc2cvv3DqV/v3g1sa5g2LD+9KiqJucyiGRxccqnkm6iELkILyFDh0LvPnWFL9N8CtEE1W6bNm3h5PH38978HKpQykyjLSRuY7DHHt2Z9cgpDBrUv/CQDrds2UrGn/kS7y/bnJ8O1DFvPFBPjpAzT+3GbbeMo1u32sJDOtzMJ1/jvC99QHNzU2FRieQQDXBO+MqXunH17861ObufQVU/MVitWbOe9977iOUrmnjp5Q3MfWsb77zbzJZ6RcmihGjQCD4gcEKkDu+VQLOIU7xP40QQ0daGuIi03kx90t9s0fKaVJUIl6/oIzxp1HlEM4gIEQED62q49up9OHP8EZ/6Xj6LqrJw8XLWbdrK6IP3IQy7Vp55VeXaPz/FFf+xjEgdqqUf2igoTnJUp7pz6037cNb4IwoPMZ8iUQE8iiI2b67ngw9Wxkv1FR5QAqrgRNhzzwH07VuaVquqsnlzPe+//xFeP7ty2xWSH6F84IF7kE6nSvZePlz4EevX18MOKupiiDt+wTnPwfkKuRTvu7NqCYree6LIs2LFajZu3EI2Cxs3N7F2dSPr1jewabOnfquyZXMjmRxsra8hIqChIYv30NiYI5PxNDVHNDVFRJHS2JTDR397lafSjprqkO7dQrp3T9O3t9K/r2fQoDRDBtew25BuDBzYjdrakD33HEK3brUlP886C1VFVZk/fzHbGjId1XbYRYKg9OxVy/C9drfrdRckKoAbY4wxZufYrY4xxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgf5/LTcfnPUDALQAAAAASUVORK5CYII=" alt="MGT" />
        <div class="site-tagline">
          <div class="eyebrow">Strategic Financial Planning</div>
          <div>Impacting communities for good.</div>
        </div>
      </div>
    </div>
    <header class="hero">
      <h1>Current Cost Recovery Snapshot</h1>
      <p>Estimate recoverable program cost, current fee recovery, and the annual gap between current revenue and a stated cost recovery target.</p>
    </header>

    <main class="tool-grid">
      <section class="panel">
        <h2>Enter current budget and revenue data</h2>
        
        
        <div class="doc-import-card">
          <h3>Optional Budget / ACFR Import</h3>
          <p class="help-text">Upload PDF versions of a budget and/or ACFR. Extraction runs in the user's browser, pre-fills likely fields, cites source pages, and keeps every input editable for scenario planning.</p>
          <div class="upload-grid">
            <label class="field file-field"><span>Budget PDF(s)</span><input id="budgetFiles" type="file" accept="application/pdf" multiple></label>
            <label class="field file-field"><span>ACFR PDF(s)</span><input id="acfrFiles" type="file" accept="application/pdf" multiple></label>
          </div>
          <div class="btn-row compact">
            <button id="extractDocsBtn" type="button">Extract and Pre-Fill</button>
            <button id="resetSourceBtn" class="secondary" type="button">Reset to Source Values</button>
            <button id="downloadAuditBtn" class="secondary" type="button">Download Source Audit</button>
            <button id="clearSourceBtn" class="secondary" type="button">Clear Source Data</button>
          </div>
          <div id="docStatus" class="doc-status">No document import has been run. Manual entry and scenario overrides are always available.</div>
          <details class="source-review" open>
            <summary>Source values and scenario overrides</summary>
            <div id="sourceReview" class="source-review-table"></div>
            <p class="audit-note">The calculator uses the scenario value in the editable input field. Source values are retained for citation, reset, and audit trail purposes.</p>
          </details>
        </div>
<p class="help-text">Use audited actuals from the ACFR or adopted budget where available. Include only costs reasonably tied to fee-supported services.</p>
        <div class="field-grid">
          <label class="field"><span>Direct personnel cost ($)</span><input id="personnel" type="number" value="2250000" min="0" step="1000"></label>
          <label class="field"><span>Benefits / fringe cost ($)</span><input id="benefits" type="number" value="900000" min="0" step="1000"></label>
          <label class="field"><span>Services, supplies, contracts ($)</span><input id="operating" type="number" value="750000" min="0" step="1000"></label>
          <label class="field"><span>Capital / replacement cost ($)</span><input id="capital" type="number" value="180000" min="0" step="1000"></label>
          <label class="field"><span>Allocated indirect cost ($)</span><input id="indirect" type="number" value="425000" min="0" step="1000"></label>
          <label class="field"><span>Current fee revenue ($)</span><input id="feeRevenue" type="number" value="2450000" min="0" step="1000"></label>
          <label class="field"><span>Current General Fund subsidy ($)</span><input id="gfSubsidy" type="number" value="1000000" min="0" step="1000"></label>
          <label class="field"><span>Target recovery (%)</span><input id="targetRecovery" type="number" value="80" min="0" max="125" step="1"></label>
        </div>
    
        <div class="btn-row">
          <button id="runBtn" type="button">Run Calculation</button>
          <button class="secondary" type="button" onclick="window.print()">Print / Save PDF</button>
        </div>
        <p class="small-note">This calculator is a directional estimate only. It is not a fee study, legal opinion, or rate adoption recommendation.</p>
      </section>
      <section class="panel">
        <h2>Results</h2>
        
        <div class="metric-grid">
          <div class="metric"><span>Estimated recoverable cost</span><strong id="recoverableCost">$0</strong></div>
          <div class="metric"><span>Current recovery rate</span><strong id="recoveryRate">0%</strong></div>
          <div class="metric"><span>Target fee revenue</span><strong id="targetRevenue">$0</strong></div>
          <div class="metric"><span>Annual revenue gap</span><strong id="revenueGap">$0</strong></div>
          <div class="metric full"><span>Potential General Fund relief</span><strong id="gfRelief">$0</strong></div>
        </div>
        <div id="notice" class="notice"></div>
        <div class="chart-wrap"><canvas id="chart"></canvas></div>
    
      </section>
    </main>

    <footer class="footer">
      <strong>MGT</strong> | Estimate-only user fee diagnostic. Copy this standalone HTML file into GitHub Pages as index.html.
    </footer>
  </div>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script>
const $ = (id) => document.getElementById(id);
const MGT_COLORS = ['#000F9E', '#0061C8', '#89B7E8', '#B54096', '#5f6675', '#E6E6E6'];
let mgtChart;
function num(id) {
  const el = $(id);
  if (!el) return 0;
  const raw = String(el.value || '0').replace(/,/g, '').trim();
  const n = Number(raw);
  return Number.isFinite(n) ? n : 0;
}
function money(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(n);
}
function money1(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 1 }).format(n);
}
function pct(value) {
  const n = Number.isFinite(value) ? value : 0;
  return `${(n * 100).toFixed(1)}%`;
}
function pctInput(id) { return num(id) / 100; }
function safeDiv(a, b) { return b ? a / b : 0; }
function setText(id, value) { const el = $(id); if (el) el.textContent = value; }
function setNotice(id, level, html) {
  const el = $(id);
  if (!el) return;
  el.className = `notice ${level || ''}`.trim();
  el.innerHTML = html;
}
function makeChart(config) {
  const canvas = $('chart');
  if (!canvas || !window.Chart) return;
  if (mgtChart) mgtChart.destroy();
  Chart.defaults.font.family = "Roboto, Arial, sans-serif";
  Chart.defaults.color = '#141827';
  mgtChart = new Chart(canvas, config);
}
function getCurrentYear() { return new Date().getFullYear(); }
function initCalculator(run) {
  document.querySelectorAll('input, select, textarea').forEach((el) => {
    el.addEventListener('input', run);
    el.addEventListener('change', run);
  });
  const btn = $('runBtn');
  if (btn) btn.addEventListener('click', run);
  run();
}


const DOCUMENT_FIELD_MAP = {
  "personnel": {
    "label": "Direct personnel cost",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "personnel services",
      "salaries and wages",
      "salaries and benefits",
      "salaries",
      "wages"
    ],
    "type": "money",
    "pick": "last"
  },
  "benefits": {
    "label": "Benefits / fringe cost",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "employee benefits",
      "fringe benefits",
      "benefits"
    ],
    "type": "money",
    "pick": "last"
  },
  "operating": {
    "label": "Services, supplies, contracts",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "services and supplies",
      "contractual services",
      "materials and supplies",
      "operating expenses",
      "supplies and services"
    ],
    "type": "money",
    "pick": "last"
  },
  "capital": {
    "label": "Capital / replacement cost",
    "source": [
      "budget",
      "acfr"
    ],
    "preferredSource": "budget",
    "terms": [
      "capital outlay",
      "capital equipment",
      "capital replacement",
      "equipment replacement"
    ],
    "type": "money",
    "pick": "last"
  },
  "indirect": {
    "label": "Allocated indirect cost",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "indirect cost",
      "central services allocation",
      "cost allocation",
      "administrative overhead",
      "overhead allocation"
    ],
    "type": "money",
    "pick": "last"
  },
  "feeRevenue": {
    "label": "Current fee revenue",
    "source": [
      "acfr",
      "budget"
    ],
    "preferredSource": "acfr",
    "type": "money",
    "components": [
      {
        "label": "Charges for services",
        "terms": [
          "charges for services",
          "charges services"
        ]
      },
      {
        "label": "Licenses and permits",
        "terms": [
          "licenses and permits",
          "licenses permits",
          "permits and licenses"
        ]
      }
    ],
    "pick": "first"
  },
  "gfSubsidy": {
    "label": "Current General Fund subsidy",
    "source": [
      "budget",
      "acfr"
    ],
    "preferredSource": "budget",
    "terms": [
      "general fund subsidy",
      "general fund contribution",
      "transfer from general fund",
      "general fund transfer",
      "subsidy"
    ],
    "type": "money",
    "pick": "last"
  }
};


const MGT_DOC_STATE = { records: {}, run: null, importedAt: null };

function initDocumentAssistant(run) {
  MGT_DOC_STATE.run = run;
  setupPdfJsWorker();
  const extractBtn = $('extractDocsBtn');
  const resetBtn = $('resetSourceBtn');
  const clearBtn = $('clearSourceBtn');
  const auditBtn = $('downloadAuditBtn');
  if (extractBtn) extractBtn.addEventListener('click', extractDocumentsAndPopulate);
  if (resetBtn) resetBtn.addEventListener('click', resetAllSourceValues);
  if (clearBtn) clearBtn.addEventListener('click', clearSourceData);
  if (auditBtn) auditBtn.addEventListener('click', downloadSourceAudit);
  document.addEventListener('input', (event) => {
    const el = event.target;
    if (el && el.dataset && el.dataset.docKey) {
      refreshSourceNote(el);
      renderSourceReview();
    }
  }, true);
  renderSourceReview();
}

function setupPdfJsWorker() {
  if (window.pdfjsLib && window.pdfjsLib.GlobalWorkerOptions) {
    window.pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
  }
}

function setDocStatus(html, level = '') {
  const el = $('docStatus');
  if (!el) return;
  el.className = `doc-status ${level}`.trim();
  el.innerHTML = html;
}

function getFieldEl(key, def) {
  if (def && def.selector) return document.querySelector(def.selector);
  return $(def && def.id ? def.id : key);
}

function normalizeText(text) {
  return String(text || '').toLowerCase().replace(/&/g, ' and ').replace(/[^a-z0-9%$.,()\-\s]/g, ' ').replace(/\s+/g, ' ').trim();
}

function escapeHtml(value) {
  return String(value ?? '').replace(/[&<>'"]/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;' }[ch]));
}

function csvEscape(value) {
  const s = String(value ?? '');
  return /[",\n]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
}

async function extractDocumentsAndPopulate() {
  if (!window.pdfjsLib) {
    setDocStatus('<strong>PDF parser unavailable:</strong> PDF.js did not load. Check the browser connection or CDN policy.', 'bad');
    return;
  }
  const budgetFiles = [...(($('budgetFiles') || {}).files || [])].map(file => ({ file, docType: 'budget' }));
  const acfrFiles = [...(($('acfrFiles') || {}).files || [])].map(file => ({ file, docType: 'acfr' }));
  const files = [...budgetFiles, ...acfrFiles];
  if (!files.length) {
    setDocStatus('<strong>No files selected.</strong> Upload at least one Budget or ACFR PDF, or keep using manual scenario inputs.', 'warn');
    return;
  }
  if (!Object.keys(DOCUMENT_FIELD_MAP || {}).length) {
    setDocStatus('<strong>No document-mapped fields on this calculator.</strong> Use manual inputs for service-level assumptions and scenarios.', 'warn');
    return;
  }
  try {
    setDocStatus(`<strong>Reading ${files.length} PDF file(s)...</strong> This may take a minute for large ACFR or budget books.`);
    const docs = [];
    for (const item of files) {
      docs.push(await extractPdfFile(item.file, item.docType));
    }
    const records = {};
    let matched = 0;
    for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
      const field = getFieldEl(key, def);
      if (!field) continue;
      const candidate = findBestCandidate(docs, def);
      if (candidate) {
        applyCandidateToField(key, def, field, candidate);
        records[key] = buildRecord(key, def, field, candidate);
        matched += 1;
      } else {
        records[key] = buildMissingRecord(key, def, field);
      }
    }
    MGT_DOC_STATE.records = records;
    MGT_DOC_STATE.importedAt = new Date().toISOString();
    renderSourceReview();
    if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
    setDocStatus(`<strong>Extraction complete:</strong> ${matched} of ${Object.keys(records).length} mapped field(s) were pre-filled. Review the source table and override scenario values as needed.`, matched ? 'good' : 'warn');
  } catch (error) {
    console.error(error);
    setDocStatus(`<strong>Extraction failed:</strong> ${escapeHtml(error.message || error)}. Manual entry still works.`, 'bad');
  }
}

async function extractPdfFile(file, docType) {
  const data = await file.arrayBuffer();
  const pdf = await window.pdfjsLib.getDocument({ data }).promise;
  const pages = [];
  for (let pageNumber = 1; pageNumber <= pdf.numPages; pageNumber += 1) {
    const page = await pdf.getPage(pageNumber);
    const content = await page.getTextContent();
    const lines = groupTextIntoLines(content.items || []);
    pages.push({ docName: file.name, docType, pageNumber, lines, text: lines.join('\n') });
  }
  return { docName: file.name, docType, pages };
}

function groupTextIntoLines(items) {
  const points = items
    .filter(item => String(item.str || '').trim())
    .map(item => ({ str: String(item.str).trim(), x: Number(item.transform && item.transform[4]) || 0, y: Number(item.transform && item.transform[5]) || 0 }))
    .sort((a, b) => Math.abs(b.y - a.y) > 3 ? b.y - a.y : a.x - b.x);
  const rows = [];
  for (const point of points) {
    let row = rows.find(r => Math.abs(r.y - point.y) <= 3);
    if (!row) {
      row = { y: point.y, items: [] };
      rows.push(row);
    }
    row.items.push(point);
  }
  return rows
    .sort((a, b) => b.y - a.y)
    .map(row => row.items.sort((a, b) => a.x - b.x).map(item => item.str).join(' ').replace(/\s+/g, ' ').trim())
    .filter(Boolean);
}

function findBestCandidate(docs, def) {
  if (def.components && def.components.length) return findCompositeCandidate(docs, def);
  return findSingleCandidate(docs, def);
}

function findCompositeCandidate(docs, def) {
  const pieces = [];
  const used = new Set();
  for (const component of def.components) {
    const candidate = findSingleCandidate(docs, { ...def, ...component, components: null });
    if (!candidate) continue;
    const key = `${candidate.docName}|${candidate.page}|${candidate.lineIndex}|${candidate.value}`;
    if (used.has(key)) continue;
    used.add(key);
    candidate.componentLabel = component.label || component.terms?.[0] || def.label;
    pieces.push(candidate);
  }
  if (!pieces.length) return null;
  const value = pieces.reduce((sum, item) => sum + item.value, 0);
  const confidence = pieces.length >= 2 && pieces.every(p => p.confidence === 'High') ? 'High' : pieces.some(p => p.confidence === 'Low') ? 'Low' : 'Medium';
  return {
    value,
    confidence,
    docName: pieces.map(p => p.docName).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    docType: pieces.map(p => p.docType).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    page: pieces.map(p => p.page).join(', '),
    lineIndex: -1,
    matchedTerm: pieces.map(p => p.componentLabel).join(' + '),
    snippet: pieces.map(p => `${p.componentLabel}: ${p.snippet}`).join(' | '),
    citation: pieces.map(p => `${p.componentLabel}: ${p.citation}`).join('; '),
    pieces
  };
}

function findSingleCandidate(docs, def) {
  const candidates = [];
  const allowedSources = (def.source || ['budget', 'acfr']).map(s => String(s).toLowerCase());
  const preferredSource = String(def.preferredSource || '').toLowerCase();
  const terms = (def.terms || []).map(normalizeText).filter(Boolean);
  if (!terms.length) return null;
  for (const doc of docs) {
    if (!allowedSources.includes(String(doc.docType).toLowerCase())) continue;
    for (const page of doc.pages) {
      for (let i = 0; i < page.lines.length; i += 1) {
        const line = page.lines[i];
        const normLine = normalizeText(line);
        const matchedTerm = terms.find(term => normLine.includes(term));
        if (!matchedTerm) continue;
        const contextLines = page.lines.slice(Math.max(0, i - 1), Math.min(page.lines.length, i + 3));
        const lineOnlyValues = extractValuesByType(line, def);
        const contextValues = lineOnlyValues.length ? lineOnlyValues : extractValuesByType(contextLines.join(' '), def);
        if (!contextValues.length) continue;
        const value = selectCandidateValue(contextValues, def, doc.docType);
        if (value === null || value === undefined || Number.isNaN(value)) continue;
        if (typeof def.min === 'number' && value < def.min) continue;
        if (typeof def.max === 'number' && value > def.max) continue;
        const confidence = lineOnlyValues.length ? 'High' : 'Medium';
        let score = 50 + matchedTerm.length;
        if (lineOnlyValues.length) score += 20;
        if (preferredSource && preferredSource === doc.docType) score += 18;
        if (!preferredSource && doc.docType === 'budget') score += 4;
        if (def.type === 'money' || !def.type) score += Math.min(Math.abs(value) / 1000000, 12);
        candidates.push({
          value: roundCandidateValue(value, def),
          confidence,
          score,
          docName: doc.docName,
          docType: doc.docType,
          page: page.pageNumber,
          lineIndex: i + 1,
          matchedTerm,
          snippet: contextLines.join(' ').slice(0, 420),
          citation: `${doc.docName}, p. ${page.pageNumber}, near "${line.slice(0, 140)}"`
        });
      }
    }
  }
  if (!candidates.length) return null;
  return candidates.sort((a, b) => b.score - a.score)[0];
}

function extractValuesByType(text, def) {
  const type = def.type || 'money';
  if (type === 'year') return extractYears(text, def);
  if (type === 'percent') return extractPercents(text, def);
  if (type === 'number' || type === 'fte' || type === 'hours') return extractPlainNumbers(text, def);
  return extractMoneyAmounts(text, def);
}

function extractMoneyAmounts(text, def = {}) {
  const regex = /(\(\s*\$?\s*\d{1,3}(?:,\d{3})+(?:\.\d+)?\s*\)|-?\$\s*\d+(?:,\d{3})*(?:\.\d+)?|-?\d{1,3}(?:,\d{3})+(?:\.\d+)?)/g;
  const matches = String(text || '').match(regex) || [];
  const min = typeof def.min === 'number' ? def.min : 1000;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(token => {
    const negative = /\(/.test(token) || /^\s*-/.test(token);
    const n = Number(token.replace(/[^0-9.]/g, ''));
    return negative ? -n : n;
  }).filter(n => Number.isFinite(n) && Math.abs(n) >= min && Math.abs(n) <= max);
}

function extractYears(text, def = {}) {
  const current = getCurrentYear();
  const min = typeof def.min === 'number' ? def.min : 1990;
  const max = typeof def.max === 'number' ? def.max : current + 1;
  const matches = String(text || '').match(/\b(?:19|20)\d{2}\b/g) || [];
  return [...new Set(matches.map(Number))].filter(n => n >= min && n <= max);
}

function extractPercents(text, def = {}) {
  const matches = String(text || '').match(/-?\d{1,3}(?:\.\d+)?\s*%/g) || [];
  const min = typeof def.min === 'number' ? def.min : -100;
  const max = typeof def.max === 'number' ? def.max : 300;
  return matches.map(token => Number(token.replace(/[^0-9.-]/g, ''))).filter(n => Number.isFinite(n) && n >= min && n <= max);
}

function extractPlainNumbers(text, def = {}) {
  const matches = String(text || '').match(/\b-?\d{1,6}(?:\.\d+)?\b/g) || [];
  const min = typeof def.min === 'number' ? def.min : 0;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(Number).filter(n => Number.isFinite(n) && n >= min && n <= max && (n < 1900 || n > 2100));
}

function selectCandidateValue(values, def, docType) {
  if (!values.length) return null;
  if (def.pick === 'largest') return values.slice().sort((a, b) => Math.abs(b) - Math.abs(a))[0];
  if (def.pick === 'smallest') return values.slice().sort((a, b) => Math.abs(a) - Math.abs(b))[0];
  if (def.pick === 'first') return values[0];
  if (def.pick === 'latestYear') return values.slice().sort((a, b) => b - a)[0];
  if (def.pick === 'earliestYear') return values.slice().sort((a, b) => a - b)[0];
  if ((def.type || 'money') === 'year') return values.slice().sort((a, b) => b - a)[0];
  if (docType === 'acfr') return values[0];
  return values[values.length - 1];
}

function roundCandidateValue(value, def) {
  if (def.type === 'percent') return Math.round(value * 10) / 10;
  if (def.type === 'number' || def.type === 'fte' || def.type === 'hours') return Math.round(value * 100) / 100;
  return Math.round(value);
}

function applyCandidateToField(key, def, field, candidate) {
  field.value = candidate.value;
  field.dataset.docKey = key;
  field.dataset.sourceValue = String(candidate.value);
  field.dataset.sourceCitation = candidate.citation;
  field.dataset.sourceConfidence = candidate.confidence;
  field.dataset.sourceLabel = def.label || field.closest('label')?.querySelector('span')?.textContent || key;
  field.dataset.sourceDoc = candidate.docName;
  field.dataset.sourcePage = String(candidate.page || '');
  field.dataset.sourceSnippet = candidate.snippet || '';
  annotateField(field);
  field.dispatchEvent(new Event('input', { bubbles: true }));
}

function buildRecord(key, def, field, candidate) {
  return {
    key,
    label: def.label || field.dataset.sourceLabel || key,
    type: def.type || 'money',
    found: true,
    sourceValue: candidate.value,
    scenarioValue: field.value,
    citation: candidate.citation,
    confidence: candidate.confidence,
    docName: candidate.docName,
    page: candidate.page,
    snippet: candidate.snippet || ''
  };
}

function buildMissingRecord(key, def, field) {
  return {
    key,
    label: def.label || field.closest('label')?.querySelector('span')?.textContent || key,
    type: def.type || 'money',
    found: false,
    sourceValue: '',
    scenarioValue: field ? field.value : '',
    citation: 'No confident match found in uploaded PDFs.',
    confidence: 'Missing',
    docName: '',
    page: '',
    snippet: ''
  };
}

function annotateField(field) {
  const label = field.closest('label.field');
  if (!label) return;
  let note = label.querySelector('.source-note');
  if (!note) {
    note = document.createElement('div');
    note.className = 'source-note';
    label.appendChild(note);
  }
  refreshSourceNote(field);
}

function refreshSourceNote(field) {
  const label = field.closest('label.field');
  if (!label) return;
  const note = label.querySelector('.source-note');
  if (!note || !field.dataset.sourceValue) return;
  const adjusted = isFieldAdjusted(field);
  note.className = `source-note ${adjusted ? 'adjusted' : ''}`.trim();
  note.innerHTML = `<strong>${adjusted ? 'Scenario override' : 'Source value'}:</strong> ${escapeHtml(formatAuditValue(field.dataset.sourceValue, field.dataset.docKey))}<br>${escapeHtml(field.dataset.sourceCitation || '')}<br><button class="secondary mini-button" type="button" data-reset-field="${escapeHtml(field.dataset.docKey)}">Reset to source</button>`;
  const reset = note.querySelector('[data-reset-field]');
  if (reset) reset.addEventListener('click', () => resetFieldToSource(field));
}

function isFieldAdjusted(field) {
  if (!field || !field.dataset || field.dataset.sourceValue === undefined) return false;
  const current = Number(String(field.value || '0').replace(/,/g, ''));
  const source = Number(String(field.dataset.sourceValue || '0').replace(/,/g, ''));
  if (Number.isFinite(current) && Number.isFinite(source)) return Math.abs(current - source) > Math.max(1, Math.abs(source) * 0.0001);
  return String(field.value || '') !== String(field.dataset.sourceValue || '');
}

function resetFieldToSource(field) {
  if (!field || field.dataset.sourceValue === undefined) return;
  field.value = field.dataset.sourceValue;
  field.dispatchEvent(new Event('input', { bubbles: true }));
  refreshSourceNote(field);
  renderSourceReview();
  if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
}

function resetAllSourceValues() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (field && field.dataset.sourceValue !== undefined) resetFieldToSource(field);
  }
  setDocStatus('<strong>Scenario values reset:</strong> all matched fields now equal the extracted source values.', 'good');
}

function clearSourceData() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (!field) continue;
    delete field.dataset.docKey;
    delete field.dataset.sourceValue;
    delete field.dataset.sourceCitation;
    delete field.dataset.sourceConfidence;
    delete field.dataset.sourceLabel;
    delete field.dataset.sourceDoc;
    delete field.dataset.sourcePage;
    delete field.dataset.sourceSnippet;
    const note = field.closest('label.field')?.querySelector('.source-note');
    if (note) note.remove();
  }
  MGT_DOC_STATE.records = {};
  renderSourceReview();
  setDocStatus('<strong>Source data cleared.</strong> Current inputs remain in place as manual scenario values.', 'warn');
}

function renderSourceReview() {
  const container = $('sourceReview');
  if (!container) return;
  const defs = DOCUMENT_FIELD_MAP || {};
  const keys = Object.keys(defs);
  if (!keys.length) {
    container.innerHTML = '<p class="small-note">This calculator relies primarily on service-specific assumptions. Use the editable fields for scenario planning.</p>';
    return;
  }
  const rows = keys.map(key => {
    const def = defs[key];
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const scenario = field ? field.value : record.scenarioValue;
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    const confidenceClass = String(record.confidence || 'Missing').toLowerCase();
    const status = !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value';
    const statusClass = !record.found ? 'missing' : adjusted ? 'adjusted' : 'high';
    return `<tr>
      <td>${escapeHtml(record.label)}</td>
      <td>${record.found ? escapeHtml(formatAuditValue(record.sourceValue, key)) : '<span class="status-pill missing">Not found</span>'}</td>
      <td>${escapeHtml(formatAuditValue(scenario, key))}</td>
      <td><span class="status-pill ${confidenceClass}">${escapeHtml(record.confidence || 'Missing')}</span></td>
      <td><span class="status-pill ${statusClass}">${status}</span></td>
      <td class="citation-cell">${escapeHtml(record.citation || '')}</td>
      <td>${record.found && field ? `<button class="secondary mini-button" type="button" onclick="resetSourceFieldByKey('${escapeHtml(key)}')">Reset</button>` : ''}</td>
    </tr>`;
  }).join('');
  container.innerHTML = `<div class="table-wrap"><table><thead><tr><th>Field</th><th>Source Value</th><th>Scenario Value Used</th><th>Confidence</th><th>Status</th><th>Source Citation</th><th>Action</th></tr></thead><tbody>${rows}</tbody></table></div>`;
}

function resetSourceFieldByKey(key) {
  const def = DOCUMENT_FIELD_MAP[key];
  const field = getFieldEl(key, def);
  resetFieldToSource(field);
}

function formatAuditValue(value, key) {
  const def = (DOCUMENT_FIELD_MAP || {})[key] || {};
  const n = Number(String(value || '0').replace(/,/g, ''));
  if ((def.type || 'money') === 'money' && Number.isFinite(n)) return money(n);
  if (def.type === 'percent' && Number.isFinite(n)) return `${n.toFixed(1)}%`;
  if (def.type === 'year' && Number.isFinite(n)) return String(Math.round(n));
  if (Number.isFinite(n)) return new Intl.NumberFormat('en-US', { maximumFractionDigits: 2 }).format(n);
  return String(value ?? '');
}

function downloadSourceAudit() {
  const defs = DOCUMENT_FIELD_MAP || {};
  const rows = [['Field', 'Source Value', 'Scenario Value Used', 'Confidence', 'Status', 'Citation', 'Source Snippet']];
  for (const [key, def] of Object.entries(defs)) {
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    rows.push([
      record.label,
      record.found ? formatAuditValue(record.sourceValue, key) : '',
      field ? formatAuditValue(field.value, key) : record.scenarioValue,
      record.confidence || 'Missing',
      !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value',
      record.citation || '',
      record.snippet || ''
    ]);
  }
  const csv = rows.map(row => row.map(csvEscape).join(',')).join('\n');
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = 'mgt-user-fee-source-audit.csv';
  document.body.appendChild(link);
  link.click();
  URL.revokeObjectURL(link.href);
  link.remove();
}


function runCalc() {
  const cost = num('personnel') + num('benefits') + num('operating') + num('capital') + num('indirect');
  const revenue = num('feeRevenue');
  const target = pctInput('targetRecovery');
  const targetRevenue = cost * target;
  const gap = Math.max(targetRevenue - revenue, 0);
  const gfRelief = Math.min(gap, num('gfSubsidy'));
  const recovery = safeDiv(revenue, cost);

  setText('recoverableCost', money(cost));
  setText('recoveryRate', pct(recovery));
  setText('targetRevenue', money(targetRevenue));
  setText('revenueGap', money(gap));
  setText('gfRelief', money(gfRelief));

  const level = recovery >= target ? 'good' : recovery < 0.5 ? 'bad' : 'warn';
  const message = recovery >= target
    ? `<strong>On target:</strong> current fee revenue appears to meet or exceed the ${pct(target)} target.`
    : `<strong>Cost recovery gap:</strong> current fee revenue is ${money(gap)} below the ${pct(target)} recovery target. This is the cleanest lead signal for a user fee study.`;
  setNotice('notice', level, message);

  makeChart({
    type: 'bar',
    data: {
      labels: ['Recoverable Cost', 'Current Fee Revenue', 'Target Fee Revenue'],
      datasets: [{
        label: 'Dollars',
        data: [cost, revenue, targetRevenue],
        backgroundColor: [MGT_COLORS[0], MGT_COLORS[1], MGT_COLORS[3]],
        borderRadius: 10
      }]
    },
    options: { responsive: true, plugins: { legend: { display: false } }, scales: { y: { ticks: { callback: v => money(v) } } } }
  });
}
initCalculator(runCalc);
initDocumentAssistant(runCalc);
    </script>
</body>
</html>

```


## 02_fully_burdened_hourly_rate.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MGT | Fully Burdened Hourly Rate Estimator</title>
  <style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&family=Roboto+Condensed:wght@400;700&display=swap');
:root {
  --mgt-blue: #000F9E;
  --mgt-medium-blue: #0061C8;
  --mgt-soft-blue: #89B7E8;
  --mgt-purple: #B54096;
  --mgt-grey: #E6E6E6;
  --mgt-ink: #141827;
  --mgt-muted: #5f6675;
  --mgt-card: #ffffff;
  --mgt-bg: #f6f8fc;
  --mgt-good: #0f7b45;
  --mgt-warn: #a16207;
  --mgt-bad: #b42318;
  --radius-xl: 28px;
  --radius-md: 16px;
  --shadow: 0 22px 60px rgba(0, 15, 158, 0.16);
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(137,183,232,.45), transparent 34rem),
    linear-gradient(180deg, #ffffff 0%, var(--mgt-bg) 70%, #eef3ff 100%);
  color: var(--mgt-ink);
  font-family: 'Roboto', Arial, sans-serif;
  min-height: 100vh;
}
.page-shell { width: min(1180px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 42px; }
.hero {
  position: relative;
  overflow: hidden;
  color: #ffffff;
  padding: 32px;
  border-radius: var(--radius-xl);
  background: linear-gradient(135deg, var(--mgt-blue) 0%, var(--mgt-medium-blue) 58%, var(--mgt-purple) 116%);
  box-shadow: var(--shadow);
}
.hero::after {
  content: '';
  position: absolute;
  right: -80px;
  bottom: -100px;
  width: 330px;
  height: 330px;
  border-radius: 55% 45% 55% 45%;
  background: rgba(255,255,255,.12);
  transform: rotate(18deg);
}
.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  margin-bottom: 18px;
  padding: 18px 22px;
  background: #ffffff;
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: 24px;
  box-shadow: 0 14px 34px rgba(20, 24, 39, .07);
}
.brand-lockup {
  display: flex;
  align-items: center;
  gap: 18px;
  min-width: 0;
}
.mgt-logo {
  width: 150px;
  max-width: 38vw;
  height: auto;
  display: block;
  flex: 0 0 auto;
}
.site-tagline {
  border-left: 1px solid rgba(0, 15, 158, .22);
  padding-left: 18px;
  color: var(--mgt-blue);
  line-height: 1.25;
  font-weight: 500;
}
.site-tagline .eyebrow {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  text-transform: uppercase;
  letter-spacing: .08em;
  font-size: 14px;
  color: var(--mgt-muted);
  margin-bottom: 4px;
}

h1 {
  position: relative;
  z-index: 1;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-weight: 700;
  font-size: clamp(38px, 6vw, 70px);
  line-height: .92;
  margin: 0 0 16px;
  max-width: 780px;
}
.hero p { position: relative; z-index: 1; max-width: 820px; font-size: 18px; line-height: 1.55; margin: 0; color: rgba(255,255,255,.88); }
.tool-grid { display: grid; grid-template-columns: minmax(340px, .82fr) minmax(360px, 1fr); gap: 22px; margin-top: 22px; align-items: start; }
.panel {
  background: rgba(255,255,255,.94);
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: var(--radius-xl);
  box-shadow: 0 18px 48px rgba(20, 24, 39, .08);
  padding: 24px;
}
.panel h2, .panel h3 {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  color: var(--mgt-blue);
  line-height: 1;
  margin: 0 0 16px;
}
.panel h2 { font-size: 34px; }
.panel h3 { font-size: 26px; }
.help-text { color: var(--mgt-muted); line-height: 1.45; margin: -4px 0 18px; }
.field-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.field-grid.one { grid-template-columns: 1fr; }
label.field { display: grid; gap: 7px; }
label.field span, .table-label {
  font-size: 13px;
  color: var(--mgt-ink);
  font-weight: 700;
  letter-spacing: .01em;
}
input, select, textarea {
  width: 100%;
  border: 1px solid #d8deee;
  background: #fff;
  color: var(--mgt-ink);
  border-radius: 13px;
  padding: 12px 12px;
  font: 500 15px 'Roboto', Arial, sans-serif;
  outline: none;
  transition: border-color .18s ease, box-shadow .18s ease, transform .18s ease;
}
input:focus, select:focus, textarea:focus { border-color: var(--mgt-medium-blue); box-shadow: 0 0 0 4px rgba(0, 97, 200, .12); }
.btn-row { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 18px; }
button, .button-link {
  appearance: none;
  border: 0;
  border-radius: 999px;
  padding: 12px 18px;
  background: linear-gradient(135deg, var(--mgt-blue), var(--mgt-medium-blue));
  color: #fff;
  font: 700 15px 'Roboto', Arial, sans-serif;
  cursor: pointer;
  box-shadow: 0 12px 22px rgba(0, 15, 158, .22);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
button.secondary, .button-link.secondary { background: #fff; color: var(--mgt-blue); border: 1px solid rgba(0,15,158,.2); box-shadow: none; }
button:hover, .button-link:hover { transform: translateY(-1px); }
.metric-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
.metric {
  min-height: 102px;
  border-radius: 20px;
  padding: 16px;
  background: linear-gradient(180deg, #fff, #f8fbff);
  border: 1px solid rgba(0, 15, 158, .10);
}
.metric span { display: block; color: var(--mgt-muted); font-size: 13px; font-weight: 700; margin-bottom: 8px; }
.metric strong { display: block; font-family: 'Roboto Condensed', Arial, sans-serif; font-size: 34px; line-height: 1; color: var(--mgt-blue); }
.metric.full { grid-column: 1 / -1; }
.notice {
  margin-top: 16px;
  border-radius: 18px;
  padding: 16px;
  border-left: 6px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-ink);
  line-height: 1.45;
}
.notice.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.notice.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.notice.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.notice strong { color: var(--mgt-blue); }
.chart-wrap { margin-top: 18px; min-height: 260px; }
canvas { max-width: 100%; }
.small-note { font-size: 12px; color: var(--mgt-muted); line-height: 1.45; margin-top: 14px; }
.table-wrap { width: 100%; overflow-x: auto; border: 1px solid rgba(0,15,158,.1); border-radius: 18px; }
table { width: 100%; border-collapse: collapse; min-width: 760px; background: #fff; }
th, td { border-bottom: 1px solid #edf1f8; padding: 10px; text-align: left; vertical-align: middle; }
th { color: var(--mgt-blue); font: 700 13px 'Roboto Condensed', Arial, sans-serif; letter-spacing: .06em; text-transform: uppercase; background: #f8fbff; }
td input, td select { min-width: 110px; padding: 9px; border-radius: 10px; }
td:first-child input { min-width: 180px; }
.badge { display: inline-flex; align-items: center; border-radius: 999px; padding: 5px 10px; font-size: 12px; font-weight: 700; background: #edf4ff; color: var(--mgt-blue); }
.badge.good { background: #dcfce7; color: #166534; }
.badge.warn { background: #fef3c7; color: #92400e; }
.badge.bad { background: #fee2e2; color: #991b1b; }
.footer {
  margin-top: 18px;
  color: var(--mgt-muted);
  text-align: center;
  font-size: 12px;
  line-height: 1.5;
}
.footer strong { color: var(--mgt-blue); }
@media (max-width: 900px) {
  .tool-grid { grid-template-columns: 1fr; }
  .field-grid, .metric-grid { grid-template-columns: 1fr; }
  .hero { padding: 26px; }
  .site-header { align-items: flex-start; }
  .brand-lockup { align-items: flex-start; }
  .mgt-logo { width: 128px; max-width: 42vw; }
}
@media (max-width: 620px) {
  .site-header { padding: 16px; }
  .brand-lockup { gap: 14px; }
  .site-tagline { font-size: 14px; padding-left: 14px; }
}
@media print {
  body { background: #fff; }
  .page-shell { width: 100%; padding: 0; }
  .hero, .panel { box-shadow: none; }
  button, .btn-row { display: none; }
}


/* Document import, source citation, and scenario override layer */
.doc-import-card {
  margin: 0 0 22px;
  padding: 18px;
  border: 1px solid rgba(0, 15, 158, .13);
  border-radius: 22px;
  background: linear-gradient(180deg, #ffffff, #f8fbff);
}
.doc-import-card h3 { margin-bottom: 8px; }
.upload-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.file-field input[type="file"] { padding: 10px; background: #ffffff; }
.btn-row.compact { margin-top: 12px; gap: 10px; }
.doc-status {
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 16px;
  background: #f4f8ff;
  border-left: 5px solid var(--mgt-medium-blue);
  color: var(--mgt-ink);
  line-height: 1.45;
}
.doc-status.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.doc-status.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.doc-status.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.source-review { margin-top: 14px; }
.source-review summary {
  cursor: pointer;
  color: var(--mgt-blue);
  font-weight: 700;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-size: 18px;
}
.source-note {
  margin-top: 8px;
  padding: 9px 10px;
  border-radius: 12px;
  border-left: 4px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-muted);
  font-size: 12px;
  line-height: 1.35;
}
.source-note.adjusted { border-left-color: var(--mgt-purple); background: #fff7fd; }
.source-note strong { color: var(--mgt-blue); }
.source-note button, .mini-button {
  margin-top: 8px;
  padding: 7px 10px;
  border-radius: 999px;
  font-size: 12px;
  box-shadow: none;
}
.source-review-table { margin-top: 10px; }
.source-review-table table { min-width: 980px; }
.source-review-table td, .source-review-table th { font-size: 12px; }
.source-review-table .citation-cell { max-width: 340px; line-height: 1.35; }
.status-pill {
  display: inline-flex;
  border-radius: 999px;
  padding: 4px 9px;
  font-size: 11px;
  font-weight: 700;
  background: #edf4ff;
  color: var(--mgt-blue);
  white-space: nowrap;
}
.status-pill.adjusted { background: #fce7f3; color: #9d174d; }
.status-pill.missing { background: #f3f4f6; color: #4b5563; }
.status-pill.high { background: #dcfce7; color: #166534; }
.status-pill.medium { background: #fef3c7; color: #92400e; }
.status-pill.low { background: #fee2e2; color: #991b1b; }
.audit-note { color: var(--mgt-muted); font-size: 12px; line-height: 1.45; margin: 10px 0 0; }
@media (max-width: 900px) { .upload-grid { grid-template-columns: 1fr; } }

</style>
</head>
<body>
  <div class="page-shell">
    <div class="site-header">
      <div class="brand-lockup">
        <img class="mgt-logo" src="data:image/png;base64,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" alt="MGT" />
        <div class="site-tagline">
          <div class="eyebrow">Strategic Financial Planning</div>
          <div>Impacting communities for good.</div>
        </div>
      </div>
    </div>
    <header class="hero">
      <h1>Fully Burdened Hourly Rate Estimator</h1>
      <p>Convert budget totals into a fully burdened hourly rate and compare it against the rate implied by current fee revenue.</p>
    </header>

    <main class="tool-grid">
      <section class="panel">
        <h2>Enter staffing and cost assumptions</h2>
        
        
        <div class="doc-import-card">
          <h3>Optional Budget / ACFR Import</h3>
          <p class="help-text">Upload PDF versions of a budget and/or ACFR. Extraction runs in the user's browser, pre-fills likely fields, cites source pages, and keeps every input editable for scenario planning.</p>
          <div class="upload-grid">
            <label class="field file-field"><span>Budget PDF(s)</span><input id="budgetFiles" type="file" accept="application/pdf" multiple></label>
            <label class="field file-field"><span>ACFR PDF(s)</span><input id="acfrFiles" type="file" accept="application/pdf" multiple></label>
          </div>
          <div class="btn-row compact">
            <button id="extractDocsBtn" type="button">Extract and Pre-Fill</button>
            <button id="resetSourceBtn" class="secondary" type="button">Reset to Source Values</button>
            <button id="downloadAuditBtn" class="secondary" type="button">Download Source Audit</button>
            <button id="clearSourceBtn" class="secondary" type="button">Clear Source Data</button>
          </div>
          <div id="docStatus" class="doc-status">No document import has been run. Manual entry and scenario overrides are always available.</div>
          <details class="source-review" open>
            <summary>Source values and scenario overrides</summary>
            <div id="sourceReview" class="source-review-table"></div>
            <p class="audit-note">The calculator uses the scenario value in the editable input field. Source values are retained for citation, reset, and audit trail purposes.</p>
          </details>
        </div>
<p class="help-text">This is the fastest way to show whether fee revenue is even close to the true cost of staff time.</p>
        <div class="field-grid">
          <label class="field"><span>Total salaries / wages ($)</span><input id="salaries" type="number" value="1800000" min="0" step="1000"></label>
          <label class="field"><span>Benefit / fringe rate (%)</span><input id="benefitRate" type="number" value="38" min="0" step="1"></label>
          <label class="field"><span>Operating and support cost ($)</span><input id="operating" type="number" value="650000" min="0" step="1000"></label>
          <label class="field"><span>Allocated indirect cost ($)</span><input id="indirect" type="number" value="360000" min="0" step="1000"></label>
          <label class="field"><span>Fee-service FTEs</span><input id="ftes" type="number" value="14" min="0" step="0.1"></label>
          <label class="field"><span>Productive hours per FTE</span><input id="hoursPerFte" type="number" value="1450" min="0" step="10"></label>
          <label class="field"><span>Current fee revenue ($)</span><input id="feeRevenue" type="number" value="1900000" min="0" step="1000"></label>
          <label class="field"><span>Estimated annual fee-service hours</span><input id="feeHours" type="number" value="14500" min="0" step="100"></label>
        </div>
    
        <div class="btn-row">
          <button id="runBtn" type="button">Run Calculation</button>
          <button class="secondary" type="button" onclick="window.print()">Print / Save PDF</button>
        </div>
        <p class="small-note">This calculator is a directional estimate only. It is not a fee study, legal opinion, or rate adoption recommendation.</p>
      </section>
      <section class="panel">
        <h2>Results</h2>
        
        <div class="metric-grid">
          <div class="metric"><span>Total loaded cost</span><strong id="loadedCost">$0</strong></div>
          <div class="metric"><span>Available productive hours</span><strong id="productiveHours">0</strong></div>
          <div class="metric"><span>Fully burdened hourly rate</span><strong id="burdenedRate">$0</strong></div>
          <div class="metric"><span>Implied recovered hourly rate</span><strong id="recoveredRate">$0</strong></div>
          <div class="metric full"><span>Hourly recovery gap</span><strong id="hourlyGap">$0</strong></div>
        </div>
        <div id="notice" class="notice"></div>
        <div class="chart-wrap"><canvas id="chart"></canvas></div>
    
      </section>
    </main>

    <footer class="footer">
      <strong>MGT</strong> | Estimate-only user fee diagnostic. Copy this standalone HTML file into GitHub Pages as index.html.
    </footer>
  </div>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script>
const $ = (id) => document.getElementById(id);
const MGT_COLORS = ['#000F9E', '#0061C8', '#89B7E8', '#B54096', '#5f6675', '#E6E6E6'];
let mgtChart;
function num(id) {
  const el = $(id);
  if (!el) return 0;
  const raw = String(el.value || '0').replace(/,/g, '').trim();
  const n = Number(raw);
  return Number.isFinite(n) ? n : 0;
}
function money(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(n);
}
function money1(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 1 }).format(n);
}
function pct(value) {
  const n = Number.isFinite(value) ? value : 0;
  return `${(n * 100).toFixed(1)}%`;
}
function pctInput(id) { return num(id) / 100; }
function safeDiv(a, b) { return b ? a / b : 0; }
function setText(id, value) { const el = $(id); if (el) el.textContent = value; }
function setNotice(id, level, html) {
  const el = $(id);
  if (!el) return;
  el.className = `notice ${level || ''}`.trim();
  el.innerHTML = html;
}
function makeChart(config) {
  const canvas = $('chart');
  if (!canvas || !window.Chart) return;
  if (mgtChart) mgtChart.destroy();
  Chart.defaults.font.family = "Roboto, Arial, sans-serif";
  Chart.defaults.color = '#141827';
  mgtChart = new Chart(canvas, config);
}
function getCurrentYear() { return new Date().getFullYear(); }
function initCalculator(run) {
  document.querySelectorAll('input, select, textarea').forEach((el) => {
    el.addEventListener('input', run);
    el.addEventListener('change', run);
  });
  const btn = $('runBtn');
  if (btn) btn.addEventListener('click', run);
  run();
}


const DOCUMENT_FIELD_MAP = {
  "salaries": {
    "label": "Total salaries / wages",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "personnel services",
      "salaries and wages",
      "regular salaries",
      "salaries",
      "wages"
    ],
    "type": "money",
    "pick": "last"
  },
  "operating": {
    "label": "Operating cost",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "services and supplies",
      "contractual services",
      "materials and supplies",
      "operating expenses",
      "supplies and services"
    ],
    "type": "money",
    "pick": "last"
  },
  "indirect": {
    "label": "Allocated indirect cost",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "indirect cost",
      "central services allocation",
      "cost allocation",
      "administrative overhead",
      "overhead allocation"
    ],
    "type": "money",
    "pick": "last"
  },
  "ftes": {
    "label": "FTEs",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "full time equivalent",
      "full-time equivalent",
      "fte",
      "authorized positions"
    ],
    "type": "number",
    "min": 1,
    "max": 5000,
    "pick": "last"
  },
  "feeRevenue": {
    "label": "Current fee revenue",
    "source": [
      "acfr",
      "budget"
    ],
    "preferredSource": "acfr",
    "type": "money",
    "components": [
      {
        "label": "Charges for services",
        "terms": [
          "charges for services",
          "charges services"
        ]
      },
      {
        "label": "Licenses and permits",
        "terms": [
          "licenses and permits",
          "permits and licenses"
        ]
      }
    ],
    "pick": "first"
  }
};


const MGT_DOC_STATE = { records: {}, run: null, importedAt: null };

function initDocumentAssistant(run) {
  MGT_DOC_STATE.run = run;
  setupPdfJsWorker();
  const extractBtn = $('extractDocsBtn');
  const resetBtn = $('resetSourceBtn');
  const clearBtn = $('clearSourceBtn');
  const auditBtn = $('downloadAuditBtn');
  if (extractBtn) extractBtn.addEventListener('click', extractDocumentsAndPopulate);
  if (resetBtn) resetBtn.addEventListener('click', resetAllSourceValues);
  if (clearBtn) clearBtn.addEventListener('click', clearSourceData);
  if (auditBtn) auditBtn.addEventListener('click', downloadSourceAudit);
  document.addEventListener('input', (event) => {
    const el = event.target;
    if (el && el.dataset && el.dataset.docKey) {
      refreshSourceNote(el);
      renderSourceReview();
    }
  }, true);
  renderSourceReview();
}

function setupPdfJsWorker() {
  if (window.pdfjsLib && window.pdfjsLib.GlobalWorkerOptions) {
    window.pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
  }
}

function setDocStatus(html, level = '') {
  const el = $('docStatus');
  if (!el) return;
  el.className = `doc-status ${level}`.trim();
  el.innerHTML = html;
}

function getFieldEl(key, def) {
  if (def && def.selector) return document.querySelector(def.selector);
  return $(def && def.id ? def.id : key);
}

function normalizeText(text) {
  return String(text || '').toLowerCase().replace(/&/g, ' and ').replace(/[^a-z0-9%$.,()\-\s]/g, ' ').replace(/\s+/g, ' ').trim();
}

function escapeHtml(value) {
  return String(value ?? '').replace(/[&<>'"]/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;' }[ch]));
}

function csvEscape(value) {
  const s = String(value ?? '');
  return /[",\n]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
}

async function extractDocumentsAndPopulate() {
  if (!window.pdfjsLib) {
    setDocStatus('<strong>PDF parser unavailable:</strong> PDF.js did not load. Check the browser connection or CDN policy.', 'bad');
    return;
  }
  const budgetFiles = [...(($('budgetFiles') || {}).files || [])].map(file => ({ file, docType: 'budget' }));
  const acfrFiles = [...(($('acfrFiles') || {}).files || [])].map(file => ({ file, docType: 'acfr' }));
  const files = [...budgetFiles, ...acfrFiles];
  if (!files.length) {
    setDocStatus('<strong>No files selected.</strong> Upload at least one Budget or ACFR PDF, or keep using manual scenario inputs.', 'warn');
    return;
  }
  if (!Object.keys(DOCUMENT_FIELD_MAP || {}).length) {
    setDocStatus('<strong>No document-mapped fields on this calculator.</strong> Use manual inputs for service-level assumptions and scenarios.', 'warn');
    return;
  }
  try {
    setDocStatus(`<strong>Reading ${files.length} PDF file(s)...</strong> This may take a minute for large ACFR or budget books.`);
    const docs = [];
    for (const item of files) {
      docs.push(await extractPdfFile(item.file, item.docType));
    }
    const records = {};
    let matched = 0;
    for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
      const field = getFieldEl(key, def);
      if (!field) continue;
      const candidate = findBestCandidate(docs, def);
      if (candidate) {
        applyCandidateToField(key, def, field, candidate);
        records[key] = buildRecord(key, def, field, candidate);
        matched += 1;
      } else {
        records[key] = buildMissingRecord(key, def, field);
      }
    }
    MGT_DOC_STATE.records = records;
    MGT_DOC_STATE.importedAt = new Date().toISOString();
    renderSourceReview();
    if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
    setDocStatus(`<strong>Extraction complete:</strong> ${matched} of ${Object.keys(records).length} mapped field(s) were pre-filled. Review the source table and override scenario values as needed.`, matched ? 'good' : 'warn');
  } catch (error) {
    console.error(error);
    setDocStatus(`<strong>Extraction failed:</strong> ${escapeHtml(error.message || error)}. Manual entry still works.`, 'bad');
  }
}

async function extractPdfFile(file, docType) {
  const data = await file.arrayBuffer();
  const pdf = await window.pdfjsLib.getDocument({ data }).promise;
  const pages = [];
  for (let pageNumber = 1; pageNumber <= pdf.numPages; pageNumber += 1) {
    const page = await pdf.getPage(pageNumber);
    const content = await page.getTextContent();
    const lines = groupTextIntoLines(content.items || []);
    pages.push({ docName: file.name, docType, pageNumber, lines, text: lines.join('\n') });
  }
  return { docName: file.name, docType, pages };
}

function groupTextIntoLines(items) {
  const points = items
    .filter(item => String(item.str || '').trim())
    .map(item => ({ str: String(item.str).trim(), x: Number(item.transform && item.transform[4]) || 0, y: Number(item.transform && item.transform[5]) || 0 }))
    .sort((a, b) => Math.abs(b.y - a.y) > 3 ? b.y - a.y : a.x - b.x);
  const rows = [];
  for (const point of points) {
    let row = rows.find(r => Math.abs(r.y - point.y) <= 3);
    if (!row) {
      row = { y: point.y, items: [] };
      rows.push(row);
    }
    row.items.push(point);
  }
  return rows
    .sort((a, b) => b.y - a.y)
    .map(row => row.items.sort((a, b) => a.x - b.x).map(item => item.str).join(' ').replace(/\s+/g, ' ').trim())
    .filter(Boolean);
}

function findBestCandidate(docs, def) {
  if (def.components && def.components.length) return findCompositeCandidate(docs, def);
  return findSingleCandidate(docs, def);
}

function findCompositeCandidate(docs, def) {
  const pieces = [];
  const used = new Set();
  for (const component of def.components) {
    const candidate = findSingleCandidate(docs, { ...def, ...component, components: null });
    if (!candidate) continue;
    const key = `${candidate.docName}|${candidate.page}|${candidate.lineIndex}|${candidate.value}`;
    if (used.has(key)) continue;
    used.add(key);
    candidate.componentLabel = component.label || component.terms?.[0] || def.label;
    pieces.push(candidate);
  }
  if (!pieces.length) return null;
  const value = pieces.reduce((sum, item) => sum + item.value, 0);
  const confidence = pieces.length >= 2 && pieces.every(p => p.confidence === 'High') ? 'High' : pieces.some(p => p.confidence === 'Low') ? 'Low' : 'Medium';
  return {
    value,
    confidence,
    docName: pieces.map(p => p.docName).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    docType: pieces.map(p => p.docType).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    page: pieces.map(p => p.page).join(', '),
    lineIndex: -1,
    matchedTerm: pieces.map(p => p.componentLabel).join(' + '),
    snippet: pieces.map(p => `${p.componentLabel}: ${p.snippet}`).join(' | '),
    citation: pieces.map(p => `${p.componentLabel}: ${p.citation}`).join('; '),
    pieces
  };
}

function findSingleCandidate(docs, def) {
  const candidates = [];
  const allowedSources = (def.source || ['budget', 'acfr']).map(s => String(s).toLowerCase());
  const preferredSource = String(def.preferredSource || '').toLowerCase();
  const terms = (def.terms || []).map(normalizeText).filter(Boolean);
  if (!terms.length) return null;
  for (const doc of docs) {
    if (!allowedSources.includes(String(doc.docType).toLowerCase())) continue;
    for (const page of doc.pages) {
      for (let i = 0; i < page.lines.length; i += 1) {
        const line = page.lines[i];
        const normLine = normalizeText(line);
        const matchedTerm = terms.find(term => normLine.includes(term));
        if (!matchedTerm) continue;
        const contextLines = page.lines.slice(Math.max(0, i - 1), Math.min(page.lines.length, i + 3));
        const lineOnlyValues = extractValuesByType(line, def);
        const contextValues = lineOnlyValues.length ? lineOnlyValues : extractValuesByType(contextLines.join(' '), def);
        if (!contextValues.length) continue;
        const value = selectCandidateValue(contextValues, def, doc.docType);
        if (value === null || value === undefined || Number.isNaN(value)) continue;
        if (typeof def.min === 'number' && value < def.min) continue;
        if (typeof def.max === 'number' && value > def.max) continue;
        const confidence = lineOnlyValues.length ? 'High' : 'Medium';
        let score = 50 + matchedTerm.length;
        if (lineOnlyValues.length) score += 20;
        if (preferredSource && preferredSource === doc.docType) score += 18;
        if (!preferredSource && doc.docType === 'budget') score += 4;
        if (def.type === 'money' || !def.type) score += Math.min(Math.abs(value) / 1000000, 12);
        candidates.push({
          value: roundCandidateValue(value, def),
          confidence,
          score,
          docName: doc.docName,
          docType: doc.docType,
          page: page.pageNumber,
          lineIndex: i + 1,
          matchedTerm,
          snippet: contextLines.join(' ').slice(0, 420),
          citation: `${doc.docName}, p. ${page.pageNumber}, near "${line.slice(0, 140)}"`
        });
      }
    }
  }
  if (!candidates.length) return null;
  return candidates.sort((a, b) => b.score - a.score)[0];
}

function extractValuesByType(text, def) {
  const type = def.type || 'money';
  if (type === 'year') return extractYears(text, def);
  if (type === 'percent') return extractPercents(text, def);
  if (type === 'number' || type === 'fte' || type === 'hours') return extractPlainNumbers(text, def);
  return extractMoneyAmounts(text, def);
}

function extractMoneyAmounts(text, def = {}) {
  const regex = /(\(\s*\$?\s*\d{1,3}(?:,\d{3})+(?:\.\d+)?\s*\)|-?\$\s*\d+(?:,\d{3})*(?:\.\d+)?|-?\d{1,3}(?:,\d{3})+(?:\.\d+)?)/g;
  const matches = String(text || '').match(regex) || [];
  const min = typeof def.min === 'number' ? def.min : 1000;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(token => {
    const negative = /\(/.test(token) || /^\s*-/.test(token);
    const n = Number(token.replace(/[^0-9.]/g, ''));
    return negative ? -n : n;
  }).filter(n => Number.isFinite(n) && Math.abs(n) >= min && Math.abs(n) <= max);
}

function extractYears(text, def = {}) {
  const current = getCurrentYear();
  const min = typeof def.min === 'number' ? def.min : 1990;
  const max = typeof def.max === 'number' ? def.max : current + 1;
  const matches = String(text || '').match(/\b(?:19|20)\d{2}\b/g) || [];
  return [...new Set(matches.map(Number))].filter(n => n >= min && n <= max);
}

function extractPercents(text, def = {}) {
  const matches = String(text || '').match(/-?\d{1,3}(?:\.\d+)?\s*%/g) || [];
  const min = typeof def.min === 'number' ? def.min : -100;
  const max = typeof def.max === 'number' ? def.max : 300;
  return matches.map(token => Number(token.replace(/[^0-9.-]/g, ''))).filter(n => Number.isFinite(n) && n >= min && n <= max);
}

function extractPlainNumbers(text, def = {}) {
  const matches = String(text || '').match(/\b-?\d{1,6}(?:\.\d+)?\b/g) || [];
  const min = typeof def.min === 'number' ? def.min : 0;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(Number).filter(n => Number.isFinite(n) && n >= min && n <= max && (n < 1900 || n > 2100));
}

function selectCandidateValue(values, def, docType) {
  if (!values.length) return null;
  if (def.pick === 'largest') return values.slice().sort((a, b) => Math.abs(b) - Math.abs(a))[0];
  if (def.pick === 'smallest') return values.slice().sort((a, b) => Math.abs(a) - Math.abs(b))[0];
  if (def.pick === 'first') return values[0];
  if (def.pick === 'latestYear') return values.slice().sort((a, b) => b - a)[0];
  if (def.pick === 'earliestYear') return values.slice().sort((a, b) => a - b)[0];
  if ((def.type || 'money') === 'year') return values.slice().sort((a, b) => b - a)[0];
  if (docType === 'acfr') return values[0];
  return values[values.length - 1];
}

function roundCandidateValue(value, def) {
  if (def.type === 'percent') return Math.round(value * 10) / 10;
  if (def.type === 'number' || def.type === 'fte' || def.type === 'hours') return Math.round(value * 100) / 100;
  return Math.round(value);
}

function applyCandidateToField(key, def, field, candidate) {
  field.value = candidate.value;
  field.dataset.docKey = key;
  field.dataset.sourceValue = String(candidate.value);
  field.dataset.sourceCitation = candidate.citation;
  field.dataset.sourceConfidence = candidate.confidence;
  field.dataset.sourceLabel = def.label || field.closest('label')?.querySelector('span')?.textContent || key;
  field.dataset.sourceDoc = candidate.docName;
  field.dataset.sourcePage = String(candidate.page || '');
  field.dataset.sourceSnippet = candidate.snippet || '';
  annotateField(field);
  field.dispatchEvent(new Event('input', { bubbles: true }));
}

function buildRecord(key, def, field, candidate) {
  return {
    key,
    label: def.label || field.dataset.sourceLabel || key,
    type: def.type || 'money',
    found: true,
    sourceValue: candidate.value,
    scenarioValue: field.value,
    citation: candidate.citation,
    confidence: candidate.confidence,
    docName: candidate.docName,
    page: candidate.page,
    snippet: candidate.snippet || ''
  };
}

function buildMissingRecord(key, def, field) {
  return {
    key,
    label: def.label || field.closest('label')?.querySelector('span')?.textContent || key,
    type: def.type || 'money',
    found: false,
    sourceValue: '',
    scenarioValue: field ? field.value : '',
    citation: 'No confident match found in uploaded PDFs.',
    confidence: 'Missing',
    docName: '',
    page: '',
    snippet: ''
  };
}

function annotateField(field) {
  const label = field.closest('label.field');
  if (!label) return;
  let note = label.querySelector('.source-note');
  if (!note) {
    note = document.createElement('div');
    note.className = 'source-note';
    label.appendChild(note);
  }
  refreshSourceNote(field);
}

function refreshSourceNote(field) {
  const label = field.closest('label.field');
  if (!label) return;
  const note = label.querySelector('.source-note');
  if (!note || !field.dataset.sourceValue) return;
  const adjusted = isFieldAdjusted(field);
  note.className = `source-note ${adjusted ? 'adjusted' : ''}`.trim();
  note.innerHTML = `<strong>${adjusted ? 'Scenario override' : 'Source value'}:</strong> ${escapeHtml(formatAuditValue(field.dataset.sourceValue, field.dataset.docKey))}<br>${escapeHtml(field.dataset.sourceCitation || '')}<br><button class="secondary mini-button" type="button" data-reset-field="${escapeHtml(field.dataset.docKey)}">Reset to source</button>`;
  const reset = note.querySelector('[data-reset-field]');
  if (reset) reset.addEventListener('click', () => resetFieldToSource(field));
}

function isFieldAdjusted(field) {
  if (!field || !field.dataset || field.dataset.sourceValue === undefined) return false;
  const current = Number(String(field.value || '0').replace(/,/g, ''));
  const source = Number(String(field.dataset.sourceValue || '0').replace(/,/g, ''));
  if (Number.isFinite(current) && Number.isFinite(source)) return Math.abs(current - source) > Math.max(1, Math.abs(source) * 0.0001);
  return String(field.value || '') !== String(field.dataset.sourceValue || '');
}

function resetFieldToSource(field) {
  if (!field || field.dataset.sourceValue === undefined) return;
  field.value = field.dataset.sourceValue;
  field.dispatchEvent(new Event('input', { bubbles: true }));
  refreshSourceNote(field);
  renderSourceReview();
  if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
}

function resetAllSourceValues() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (field && field.dataset.sourceValue !== undefined) resetFieldToSource(field);
  }
  setDocStatus('<strong>Scenario values reset:</strong> all matched fields now equal the extracted source values.', 'good');
}

function clearSourceData() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (!field) continue;
    delete field.dataset.docKey;
    delete field.dataset.sourceValue;
    delete field.dataset.sourceCitation;
    delete field.dataset.sourceConfidence;
    delete field.dataset.sourceLabel;
    delete field.dataset.sourceDoc;
    delete field.dataset.sourcePage;
    delete field.dataset.sourceSnippet;
    const note = field.closest('label.field')?.querySelector('.source-note');
    if (note) note.remove();
  }
  MGT_DOC_STATE.records = {};
  renderSourceReview();
  setDocStatus('<strong>Source data cleared.</strong> Current inputs remain in place as manual scenario values.', 'warn');
}

function renderSourceReview() {
  const container = $('sourceReview');
  if (!container) return;
  const defs = DOCUMENT_FIELD_MAP || {};
  const keys = Object.keys(defs);
  if (!keys.length) {
    container.innerHTML = '<p class="small-note">This calculator relies primarily on service-specific assumptions. Use the editable fields for scenario planning.</p>';
    return;
  }
  const rows = keys.map(key => {
    const def = defs[key];
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const scenario = field ? field.value : record.scenarioValue;
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    const confidenceClass = String(record.confidence || 'Missing').toLowerCase();
    const status = !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value';
    const statusClass = !record.found ? 'missing' : adjusted ? 'adjusted' : 'high';
    return `<tr>
      <td>${escapeHtml(record.label)}</td>
      <td>${record.found ? escapeHtml(formatAuditValue(record.sourceValue, key)) : '<span class="status-pill missing">Not found</span>'}</td>
      <td>${escapeHtml(formatAuditValue(scenario, key))}</td>
      <td><span class="status-pill ${confidenceClass}">${escapeHtml(record.confidence || 'Missing')}</span></td>
      <td><span class="status-pill ${statusClass}">${status}</span></td>
      <td class="citation-cell">${escapeHtml(record.citation || '')}</td>
      <td>${record.found && field ? `<button class="secondary mini-button" type="button" onclick="resetSourceFieldByKey('${escapeHtml(key)}')">Reset</button>` : ''}</td>
    </tr>`;
  }).join('');
  container.innerHTML = `<div class="table-wrap"><table><thead><tr><th>Field</th><th>Source Value</th><th>Scenario Value Used</th><th>Confidence</th><th>Status</th><th>Source Citation</th><th>Action</th></tr></thead><tbody>${rows}</tbody></table></div>`;
}

function resetSourceFieldByKey(key) {
  const def = DOCUMENT_FIELD_MAP[key];
  const field = getFieldEl(key, def);
  resetFieldToSource(field);
}

function formatAuditValue(value, key) {
  const def = (DOCUMENT_FIELD_MAP || {})[key] || {};
  const n = Number(String(value || '0').replace(/,/g, ''));
  if ((def.type || 'money') === 'money' && Number.isFinite(n)) return money(n);
  if (def.type === 'percent' && Number.isFinite(n)) return `${n.toFixed(1)}%`;
  if (def.type === 'year' && Number.isFinite(n)) return String(Math.round(n));
  if (Number.isFinite(n)) return new Intl.NumberFormat('en-US', { maximumFractionDigits: 2 }).format(n);
  return String(value ?? '');
}

function downloadSourceAudit() {
  const defs = DOCUMENT_FIELD_MAP || {};
  const rows = [['Field', 'Source Value', 'Scenario Value Used', 'Confidence', 'Status', 'Citation', 'Source Snippet']];
  for (const [key, def] of Object.entries(defs)) {
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    rows.push([
      record.label,
      record.found ? formatAuditValue(record.sourceValue, key) : '',
      field ? formatAuditValue(field.value, key) : record.scenarioValue,
      record.confidence || 'Missing',
      !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value',
      record.citation || '',
      record.snippet || ''
    ]);
  }
  const csv = rows.map(row => row.map(csvEscape).join(',')).join('\n');
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = 'mgt-user-fee-source-audit.csv';
  document.body.appendChild(link);
  link.click();
  URL.revokeObjectURL(link.href);
  link.remove();
}


function runCalc() {
  const salaries = num('salaries');
  const benefits = salaries * pctInput('benefitRate');
  const loadedCost = salaries + benefits + num('operating') + num('indirect');
  const productiveHours = num('ftes') * num('hoursPerFte');
  const burdenedRate = safeDiv(loadedCost, productiveHours);
  const recoveredRate = safeDiv(num('feeRevenue'), num('feeHours'));
  const gap = Math.max(burdenedRate - recoveredRate, 0);

  setText('loadedCost', money(loadedCost));
  setText('productiveHours', productiveHours.toLocaleString('en-US', { maximumFractionDigits: 0 }));
  setText('burdenedRate', money1(burdenedRate));
  setText('recoveredRate', money1(recoveredRate));
  setText('hourlyGap', money1(gap));

  const ratio = safeDiv(recoveredRate, burdenedRate);
  const level = ratio >= 1 ? 'good' : ratio < .65 ? 'bad' : 'warn';
  setNotice('notice', level, ratio >= 1
    ? `<strong>Healthy signal:</strong> fee revenue appears to cover the fully burdened hourly rate.`
    : `<strong>Pricing signal:</strong> current fees recover about ${pct(ratio)} of the fully burdened hourly cost. That gap compounds across every service transaction.`);

  makeChart({
    type: 'bar',
    data: {
      labels: ['Burdened Hourly Rate', 'Implied Recovered Rate', 'Hourly Gap'],
      datasets: [{ label: 'Rate', data: [burdenedRate, recoveredRate, gap], backgroundColor: [MGT_COLORS[0], MGT_COLORS[1], MGT_COLORS[3]], borderRadius: 10 }]
    },
    options: { responsive: true, plugins: { legend: { display: false } }, scales: { y: { ticks: { callback: v => money1(v) } } } }
  });
}
initCalculator(runCalc);
initDocumentAssistant(runCalc);
    </script>
</body>
</html>

```


## 03_department_recovery_gap.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MGT | Department Recovery Gap Calculator</title>
  <style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&family=Roboto+Condensed:wght@400;700&display=swap');
:root {
  --mgt-blue: #000F9E;
  --mgt-medium-blue: #0061C8;
  --mgt-soft-blue: #89B7E8;
  --mgt-purple: #B54096;
  --mgt-grey: #E6E6E6;
  --mgt-ink: #141827;
  --mgt-muted: #5f6675;
  --mgt-card: #ffffff;
  --mgt-bg: #f6f8fc;
  --mgt-good: #0f7b45;
  --mgt-warn: #a16207;
  --mgt-bad: #b42318;
  --radius-xl: 28px;
  --radius-md: 16px;
  --shadow: 0 22px 60px rgba(0, 15, 158, 0.16);
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(137,183,232,.45), transparent 34rem),
    linear-gradient(180deg, #ffffff 0%, var(--mgt-bg) 70%, #eef3ff 100%);
  color: var(--mgt-ink);
  font-family: 'Roboto', Arial, sans-serif;
  min-height: 100vh;
}
.page-shell { width: min(1180px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 42px; }
.hero {
  position: relative;
  overflow: hidden;
  color: #ffffff;
  padding: 32px;
  border-radius: var(--radius-xl);
  background: linear-gradient(135deg, var(--mgt-blue) 0%, var(--mgt-medium-blue) 58%, var(--mgt-purple) 116%);
  box-shadow: var(--shadow);
}
.hero::after {
  content: '';
  position: absolute;
  right: -80px;
  bottom: -100px;
  width: 330px;
  height: 330px;
  border-radius: 55% 45% 55% 45%;
  background: rgba(255,255,255,.12);
  transform: rotate(18deg);
}
.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  margin-bottom: 18px;
  padding: 18px 22px;
  background: #ffffff;
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: 24px;
  box-shadow: 0 14px 34px rgba(20, 24, 39, .07);
}
.brand-lockup {
  display: flex;
  align-items: center;
  gap: 18px;
  min-width: 0;
}
.mgt-logo {
  width: 150px;
  max-width: 38vw;
  height: auto;
  display: block;
  flex: 0 0 auto;
}
.site-tagline {
  border-left: 1px solid rgba(0, 15, 158, .22);
  padding-left: 18px;
  color: var(--mgt-blue);
  line-height: 1.25;
  font-weight: 500;
}
.site-tagline .eyebrow {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  text-transform: uppercase;
  letter-spacing: .08em;
  font-size: 14px;
  color: var(--mgt-muted);
  margin-bottom: 4px;
}

h1 {
  position: relative;
  z-index: 1;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-weight: 700;
  font-size: clamp(38px, 6vw, 70px);
  line-height: .92;
  margin: 0 0 16px;
  max-width: 780px;
}
.hero p { position: relative; z-index: 1; max-width: 820px; font-size: 18px; line-height: 1.55; margin: 0; color: rgba(255,255,255,.88); }
.tool-grid { display: grid; grid-template-columns: minmax(340px, .82fr) minmax(360px, 1fr); gap: 22px; margin-top: 22px; align-items: start; }
.panel {
  background: rgba(255,255,255,.94);
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: var(--radius-xl);
  box-shadow: 0 18px 48px rgba(20, 24, 39, .08);
  padding: 24px;
}
.panel h2, .panel h3 {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  color: var(--mgt-blue);
  line-height: 1;
  margin: 0 0 16px;
}
.panel h2 { font-size: 34px; }
.panel h3 { font-size: 26px; }
.help-text { color: var(--mgt-muted); line-height: 1.45; margin: -4px 0 18px; }
.field-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.field-grid.one { grid-template-columns: 1fr; }
label.field { display: grid; gap: 7px; }
label.field span, .table-label {
  font-size: 13px;
  color: var(--mgt-ink);
  font-weight: 700;
  letter-spacing: .01em;
}
input, select, textarea {
  width: 100%;
  border: 1px solid #d8deee;
  background: #fff;
  color: var(--mgt-ink);
  border-radius: 13px;
  padding: 12px 12px;
  font: 500 15px 'Roboto', Arial, sans-serif;
  outline: none;
  transition: border-color .18s ease, box-shadow .18s ease, transform .18s ease;
}
input:focus, select:focus, textarea:focus { border-color: var(--mgt-medium-blue); box-shadow: 0 0 0 4px rgba(0, 97, 200, .12); }
.btn-row { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 18px; }
button, .button-link {
  appearance: none;
  border: 0;
  border-radius: 999px;
  padding: 12px 18px;
  background: linear-gradient(135deg, var(--mgt-blue), var(--mgt-medium-blue));
  color: #fff;
  font: 700 15px 'Roboto', Arial, sans-serif;
  cursor: pointer;
  box-shadow: 0 12px 22px rgba(0, 15, 158, .22);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
button.secondary, .button-link.secondary { background: #fff; color: var(--mgt-blue); border: 1px solid rgba(0,15,158,.2); box-shadow: none; }
button:hover, .button-link:hover { transform: translateY(-1px); }
.metric-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
.metric {
  min-height: 102px;
  border-radius: 20px;
  padding: 16px;
  background: linear-gradient(180deg, #fff, #f8fbff);
  border: 1px solid rgba(0, 15, 158, .10);
}
.metric span { display: block; color: var(--mgt-muted); font-size: 13px; font-weight: 700; margin-bottom: 8px; }
.metric strong { display: block; font-family: 'Roboto Condensed', Arial, sans-serif; font-size: 34px; line-height: 1; color: var(--mgt-blue); }
.metric.full { grid-column: 1 / -1; }
.notice {
  margin-top: 16px;
  border-radius: 18px;
  padding: 16px;
  border-left: 6px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-ink);
  line-height: 1.45;
}
.notice.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.notice.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.notice.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.notice strong { color: var(--mgt-blue); }
.chart-wrap { margin-top: 18px; min-height: 260px; }
canvas { max-width: 100%; }
.small-note { font-size: 12px; color: var(--mgt-muted); line-height: 1.45; margin-top: 14px; }
.table-wrap { width: 100%; overflow-x: auto; border: 1px solid rgba(0,15,158,.1); border-radius: 18px; }
table { width: 100%; border-collapse: collapse; min-width: 760px; background: #fff; }
th, td { border-bottom: 1px solid #edf1f8; padding: 10px; text-align: left; vertical-align: middle; }
th { color: var(--mgt-blue); font: 700 13px 'Roboto Condensed', Arial, sans-serif; letter-spacing: .06em; text-transform: uppercase; background: #f8fbff; }
td input, td select { min-width: 110px; padding: 9px; border-radius: 10px; }
td:first-child input { min-width: 180px; }
.badge { display: inline-flex; align-items: center; border-radius: 999px; padding: 5px 10px; font-size: 12px; font-weight: 700; background: #edf4ff; color: var(--mgt-blue); }
.badge.good { background: #dcfce7; color: #166534; }
.badge.warn { background: #fef3c7; color: #92400e; }
.badge.bad { background: #fee2e2; color: #991b1b; }
.footer {
  margin-top: 18px;
  color: var(--mgt-muted);
  text-align: center;
  font-size: 12px;
  line-height: 1.5;
}
.footer strong { color: var(--mgt-blue); }
@media (max-width: 900px) {
  .tool-grid { grid-template-columns: 1fr; }
  .field-grid, .metric-grid { grid-template-columns: 1fr; }
  .hero { padding: 26px; }
  .site-header { align-items: flex-start; }
  .brand-lockup { align-items: flex-start; }
  .mgt-logo { width: 128px; max-width: 42vw; }
}
@media (max-width: 620px) {
  .site-header { padding: 16px; }
  .brand-lockup { gap: 14px; }
  .site-tagline { font-size: 14px; padding-left: 14px; }
}
@media print {
  body { background: #fff; }
  .page-shell { width: 100%; padding: 0; }
  .hero, .panel { box-shadow: none; }
  button, .btn-row { display: none; }
}


/* Document import, source citation, and scenario override layer */
.doc-import-card {
  margin: 0 0 22px;
  padding: 18px;
  border: 1px solid rgba(0, 15, 158, .13);
  border-radius: 22px;
  background: linear-gradient(180deg, #ffffff, #f8fbff);
}
.doc-import-card h3 { margin-bottom: 8px; }
.upload-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.file-field input[type="file"] { padding: 10px; background: #ffffff; }
.btn-row.compact { margin-top: 12px; gap: 10px; }
.doc-status {
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 16px;
  background: #f4f8ff;
  border-left: 5px solid var(--mgt-medium-blue);
  color: var(--mgt-ink);
  line-height: 1.45;
}
.doc-status.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.doc-status.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.doc-status.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.source-review { margin-top: 14px; }
.source-review summary {
  cursor: pointer;
  color: var(--mgt-blue);
  font-weight: 700;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-size: 18px;
}
.source-note {
  margin-top: 8px;
  padding: 9px 10px;
  border-radius: 12px;
  border-left: 4px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-muted);
  font-size: 12px;
  line-height: 1.35;
}
.source-note.adjusted { border-left-color: var(--mgt-purple); background: #fff7fd; }
.source-note strong { color: var(--mgt-blue); }
.source-note button, .mini-button {
  margin-top: 8px;
  padding: 7px 10px;
  border-radius: 999px;
  font-size: 12px;
  box-shadow: none;
}
.source-review-table { margin-top: 10px; }
.source-review-table table { min-width: 980px; }
.source-review-table td, .source-review-table th { font-size: 12px; }
.source-review-table .citation-cell { max-width: 340px; line-height: 1.35; }
.status-pill {
  display: inline-flex;
  border-radius: 999px;
  padding: 4px 9px;
  font-size: 11px;
  font-weight: 700;
  background: #edf4ff;
  color: var(--mgt-blue);
  white-space: nowrap;
}
.status-pill.adjusted { background: #fce7f3; color: #9d174d; }
.status-pill.missing { background: #f3f4f6; color: #4b5563; }
.status-pill.high { background: #dcfce7; color: #166534; }
.status-pill.medium { background: #fef3c7; color: #92400e; }
.status-pill.low { background: #fee2e2; color: #991b1b; }
.audit-note { color: var(--mgt-muted); font-size: 12px; line-height: 1.45; margin: 10px 0 0; }
@media (max-width: 900px) { .upload-grid { grid-template-columns: 1fr; } }

</style>
</head>
<body>
  <div class="page-shell">
    <div class="site-header">
      <div class="brand-lockup">
        <img class="mgt-logo" src="data:image/png;base64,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" alt="MGT" />
        <div class="site-tagline">
          <div class="eyebrow">Strategic Financial Planning</div>
          <div>Impacting communities for good.</div>
        </div>
      </div>
    </div>
    <header class="hero">
      <h1>Department Recovery Gap Calculator</h1>
      <p>Compare cost recovery across departments or fee programs and isolate where the biggest revenue gaps sit.</p>
    </header>

    <main class="tool-grid">
      <section class="panel">
        <h2>Enter department-level budget and fee revenue</h2>
        
        
        <div class="doc-import-card">
          <h3>Optional Budget / ACFR Import</h3>
          <p class="help-text">Upload PDF versions of a budget and/or ACFR. Extraction runs in the user's browser, pre-fills likely fields, cites source pages, and keeps every input editable for scenario planning.</p>
          <div class="upload-grid">
            <label class="field file-field"><span>Budget PDF(s)</span><input id="budgetFiles" type="file" accept="application/pdf" multiple></label>
            <label class="field file-field"><span>ACFR PDF(s)</span><input id="acfrFiles" type="file" accept="application/pdf" multiple></label>
          </div>
          <div class="btn-row compact">
            <button id="extractDocsBtn" type="button">Extract and Pre-Fill</button>
            <button id="resetSourceBtn" class="secondary" type="button">Reset to Source Values</button>
            <button id="downloadAuditBtn" class="secondary" type="button">Download Source Audit</button>
            <button id="clearSourceBtn" class="secondary" type="button">Clear Source Data</button>
          </div>
          <div id="docStatus" class="doc-status">No document import has been run. Manual entry and scenario overrides are always available.</div>
          <details class="source-review" open>
            <summary>Source values and scenario overrides</summary>
            <div id="sourceReview" class="source-review-table"></div>
            <p class="audit-note">The calculator uses the scenario value in the editable input field. Source values are retained for citation, reset, and audit trail purposes.</p>
          </details>
        </div>
<p class="help-text">Add rows for any fee-supported function: planning, building, fire prevention, public works, health, clerk, parks, or records.</p>
        <div class="table-wrap">
          <table id="inputTable">
            <thead><tr><th>Department / Program</th><th>Recoverable Cost ($)</th><th>Current Fee Revenue ($)</th><th>Target Recovery (%)</th><th></th></tr></thead>
            <tbody id="deptRows">
              <tr><td><input value="Planning"></td><td><input type="number" value="1200000"></td><td><input type="number" value="525000"></td><td><input type="number" value="80"></td><td><button class="secondary" type="button" onclick="removeRow(this)">Remove</button></td></tr>
              <tr><td><input value="Building Permits"></td><td><input type="number" value="2600000"></td><td><input type="number" value="2100000"></td><td><input type="number" value="100"></td><td><button class="secondary" type="button" onclick="removeRow(this)">Remove</button></td></tr>
              <tr><td><input value="Fire Prevention"></td><td><input type="number" value="850000"></td><td><input type="number" value="320000"></td><td><input type="number" value="80"></td><td><button class="secondary" type="button" onclick="removeRow(this)">Remove</button></td></tr>
              <tr><td><input value="Public Works Encroachment"></td><td><input type="number" value="650000"></td><td><input type="number" value="280000"></td><td><input type="number" value="75"></td><td><button class="secondary" type="button" onclick="removeRow(this)">Remove</button></td></tr>
            </tbody>
          </table>
        </div>
        <div class="btn-row"><button class="secondary" type="button" onclick="addRow()">Add Department</button></div>
    
        <div class="btn-row">
          <button id="runBtn" type="button">Run Calculation</button>
          <button class="secondary" type="button" onclick="window.print()">Print / Save PDF</button>
        </div>
        <p class="small-note">This calculator is a directional estimate only. It is not a fee study, legal opinion, or rate adoption recommendation.</p>
      </section>
      <section class="panel">
        <h2>Results</h2>
        
        <div class="metric-grid">
          <div class="metric"><span>Total recoverable cost</span><strong id="totalCost">$0</strong></div>
          <div class="metric"><span>Total current fee revenue</span><strong id="totalRevenue">$0</strong></div>
          <div class="metric"><span>Weighted current recovery</span><strong id="weightedRecovery">0%</strong></div>
          <div class="metric"><span>Total target gap</span><strong id="totalGap">$0</strong></div>
        </div>
        <div id="notice" class="notice"></div>
        <h3 style="margin-top:20px;">Program Output</h3>
        <div class="table-wrap"><table><thead><tr><th>Program</th><th>Current Recovery</th><th>Target Revenue</th><th>Gap</th><th>Status</th></tr></thead><tbody id="outputRows"></tbody></table></div>
        <div class="chart-wrap"><canvas id="chart"></canvas></div>
    
      </section>
    </main>

    <footer class="footer">
      <strong>MGT</strong> | Estimate-only user fee diagnostic. Copy this standalone HTML file into GitHub Pages as index.html.
    </footer>
  </div>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script>
const $ = (id) => document.getElementById(id);
const MGT_COLORS = ['#000F9E', '#0061C8', '#89B7E8', '#B54096', '#5f6675', '#E6E6E6'];
let mgtChart;
function num(id) {
  const el = $(id);
  if (!el) return 0;
  const raw = String(el.value || '0').replace(/,/g, '').trim();
  const n = Number(raw);
  return Number.isFinite(n) ? n : 0;
}
function money(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(n);
}
function money1(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 1 }).format(n);
}
function pct(value) {
  const n = Number.isFinite(value) ? value : 0;
  return `${(n * 100).toFixed(1)}%`;
}
function pctInput(id) { return num(id) / 100; }
function safeDiv(a, b) { return b ? a / b : 0; }
function setText(id, value) { const el = $(id); if (el) el.textContent = value; }
function setNotice(id, level, html) {
  const el = $(id);
  if (!el) return;
  el.className = `notice ${level || ''}`.trim();
  el.innerHTML = html;
}
function makeChart(config) {
  const canvas = $('chart');
  if (!canvas || !window.Chart) return;
  if (mgtChart) mgtChart.destroy();
  Chart.defaults.font.family = "Roboto, Arial, sans-serif";
  Chart.defaults.color = '#141827';
  mgtChart = new Chart(canvas, config);
}
function getCurrentYear() { return new Date().getFullYear(); }
function initCalculator(run) {
  document.querySelectorAll('input, select, textarea').forEach((el) => {
    el.addEventListener('input', run);
    el.addEventListener('change', run);
  });
  const btn = $('runBtn');
  if (btn) btn.addEventListener('click', run);
  run();
}


function rowData() {
  return [...document.querySelectorAll('#deptRows tr')].map((tr) => {
    const cells = tr.querySelectorAll('input');
    return {
      name: cells[0].value || 'Unnamed',
      cost: Number(cells[1].value) || 0,
      revenue: Number(cells[2].value) || 0,
      target: (Number(cells[3].value) || 0) / 100
    };
  });
}
function addRow() {
  const tr = document.createElement('tr');
  tr.innerHTML = `<td><input value="New Program"></td><td><input type="number" value="500000"></td><td><input type="number" value="250000"></td><td><input type="number" value="80"></td><td><button class="secondary" type="button" onclick="removeRow(this)">Remove</button></td>`;
  $('deptRows').appendChild(tr);
  tr.querySelectorAll('input').forEach(el => el.addEventListener('input', runCalc));
  runCalc();
}
function removeRow(btn) {
  if (document.querySelectorAll('#deptRows tr').length > 1) btn.closest('tr').remove();
  runCalc();
}
const DOCUMENT_FIELD_MAP = {
  "planningCost": {
    "label": "Planning cost",
    "selector": "#deptRows tr:nth-child(1) td:nth-child(2) input",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "planning",
      "community development",
      "development services"
    ],
    "type": "money",
    "pick": "last"
  },
  "planningRevenue": {
    "label": "Planning fee revenue",
    "selector": "#deptRows tr:nth-child(1) td:nth-child(3) input",
    "source": [
      "budget",
      "acfr"
    ],
    "preferredSource": "budget",
    "terms": [
      "planning fees",
      "planning revenue",
      "development review fees",
      "zoning fees"
    ],
    "type": "money",
    "pick": "last"
  },
  "buildingCost": {
    "label": "Building permit cost",
    "selector": "#deptRows tr:nth-child(2) td:nth-child(2) input",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "building permits",
      "building division",
      "building inspection",
      "building safety"
    ],
    "type": "money",
    "pick": "last"
  },
  "buildingRevenue": {
    "label": "Building permit revenue",
    "selector": "#deptRows tr:nth-child(2) td:nth-child(3) input",
    "source": [
      "budget",
      "acfr"
    ],
    "preferredSource": "budget",
    "terms": [
      "building permit fees",
      "building permits",
      "permit revenue",
      "licenses and permits"
    ],
    "type": "money",
    "pick": "last"
  },
  "fireCost": {
    "label": "Fire prevention cost",
    "selector": "#deptRows tr:nth-child(3) td:nth-child(2) input",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "fire prevention",
      "fire inspection",
      "fire marshal"
    ],
    "type": "money",
    "pick": "last"
  },
  "fireRevenue": {
    "label": "Fire prevention revenue",
    "selector": "#deptRows tr:nth-child(3) td:nth-child(3) input",
    "source": [
      "budget",
      "acfr"
    ],
    "preferredSource": "budget",
    "terms": [
      "fire prevention fees",
      "fire inspection fees",
      "fire permit fees"
    ],
    "type": "money",
    "pick": "last"
  },
  "publicWorksCost": {
    "label": "Public works encroachment cost",
    "selector": "#deptRows tr:nth-child(4) td:nth-child(2) input",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "public works",
      "engineering",
      "encroachment"
    ],
    "type": "money",
    "pick": "last"
  },
  "publicWorksRevenue": {
    "label": "Public works encroachment revenue",
    "selector": "#deptRows tr:nth-child(4) td:nth-child(3) input",
    "source": [
      "budget",
      "acfr"
    ],
    "preferredSource": "budget",
    "terms": [
      "encroachment permit fees",
      "engineering fees",
      "public works fees"
    ],
    "type": "money",
    "pick": "last"
  }
};


const MGT_DOC_STATE = { records: {}, run: null, importedAt: null };

function initDocumentAssistant(run) {
  MGT_DOC_STATE.run = run;
  setupPdfJsWorker();
  const extractBtn = $('extractDocsBtn');
  const resetBtn = $('resetSourceBtn');
  const clearBtn = $('clearSourceBtn');
  const auditBtn = $('downloadAuditBtn');
  if (extractBtn) extractBtn.addEventListener('click', extractDocumentsAndPopulate);
  if (resetBtn) resetBtn.addEventListener('click', resetAllSourceValues);
  if (clearBtn) clearBtn.addEventListener('click', clearSourceData);
  if (auditBtn) auditBtn.addEventListener('click', downloadSourceAudit);
  document.addEventListener('input', (event) => {
    const el = event.target;
    if (el && el.dataset && el.dataset.docKey) {
      refreshSourceNote(el);
      renderSourceReview();
    }
  }, true);
  renderSourceReview();
}

function setupPdfJsWorker() {
  if (window.pdfjsLib && window.pdfjsLib.GlobalWorkerOptions) {
    window.pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
  }
}

function setDocStatus(html, level = '') {
  const el = $('docStatus');
  if (!el) return;
  el.className = `doc-status ${level}`.trim();
  el.innerHTML = html;
}

function getFieldEl(key, def) {
  if (def && def.selector) return document.querySelector(def.selector);
  return $(def && def.id ? def.id : key);
}

function normalizeText(text) {
  return String(text || '').toLowerCase().replace(/&/g, ' and ').replace(/[^a-z0-9%$.,()\-\s]/g, ' ').replace(/\s+/g, ' ').trim();
}

function escapeHtml(value) {
  return String(value ?? '').replace(/[&<>'"]/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;' }[ch]));
}

function csvEscape(value) {
  const s = String(value ?? '');
  return /[",\n]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
}

async function extractDocumentsAndPopulate() {
  if (!window.pdfjsLib) {
    setDocStatus('<strong>PDF parser unavailable:</strong> PDF.js did not load. Check the browser connection or CDN policy.', 'bad');
    return;
  }
  const budgetFiles = [...(($('budgetFiles') || {}).files || [])].map(file => ({ file, docType: 'budget' }));
  const acfrFiles = [...(($('acfrFiles') || {}).files || [])].map(file => ({ file, docType: 'acfr' }));
  const files = [...budgetFiles, ...acfrFiles];
  if (!files.length) {
    setDocStatus('<strong>No files selected.</strong> Upload at least one Budget or ACFR PDF, or keep using manual scenario inputs.', 'warn');
    return;
  }
  if (!Object.keys(DOCUMENT_FIELD_MAP || {}).length) {
    setDocStatus('<strong>No document-mapped fields on this calculator.</strong> Use manual inputs for service-level assumptions and scenarios.', 'warn');
    return;
  }
  try {
    setDocStatus(`<strong>Reading ${files.length} PDF file(s)...</strong> This may take a minute for large ACFR or budget books.`);
    const docs = [];
    for (const item of files) {
      docs.push(await extractPdfFile(item.file, item.docType));
    }
    const records = {};
    let matched = 0;
    for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
      const field = getFieldEl(key, def);
      if (!field) continue;
      const candidate = findBestCandidate(docs, def);
      if (candidate) {
        applyCandidateToField(key, def, field, candidate);
        records[key] = buildRecord(key, def, field, candidate);
        matched += 1;
      } else {
        records[key] = buildMissingRecord(key, def, field);
      }
    }
    MGT_DOC_STATE.records = records;
    MGT_DOC_STATE.importedAt = new Date().toISOString();
    renderSourceReview();
    if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
    setDocStatus(`<strong>Extraction complete:</strong> ${matched} of ${Object.keys(records).length} mapped field(s) were pre-filled. Review the source table and override scenario values as needed.`, matched ? 'good' : 'warn');
  } catch (error) {
    console.error(error);
    setDocStatus(`<strong>Extraction failed:</strong> ${escapeHtml(error.message || error)}. Manual entry still works.`, 'bad');
  }
}

async function extractPdfFile(file, docType) {
  const data = await file.arrayBuffer();
  const pdf = await window.pdfjsLib.getDocument({ data }).promise;
  const pages = [];
  for (let pageNumber = 1; pageNumber <= pdf.numPages; pageNumber += 1) {
    const page = await pdf.getPage(pageNumber);
    const content = await page.getTextContent();
    const lines = groupTextIntoLines(content.items || []);
    pages.push({ docName: file.name, docType, pageNumber, lines, text: lines.join('\n') });
  }
  return { docName: file.name, docType, pages };
}

function groupTextIntoLines(items) {
  const points = items
    .filter(item => String(item.str || '').trim())
    .map(item => ({ str: String(item.str).trim(), x: Number(item.transform && item.transform[4]) || 0, y: Number(item.transform && item.transform[5]) || 0 }))
    .sort((a, b) => Math.abs(b.y - a.y) > 3 ? b.y - a.y : a.x - b.x);
  const rows = [];
  for (const point of points) {
    let row = rows.find(r => Math.abs(r.y - point.y) <= 3);
    if (!row) {
      row = { y: point.y, items: [] };
      rows.push(row);
    }
    row.items.push(point);
  }
  return rows
    .sort((a, b) => b.y - a.y)
    .map(row => row.items.sort((a, b) => a.x - b.x).map(item => item.str).join(' ').replace(/\s+/g, ' ').trim())
    .filter(Boolean);
}

function findBestCandidate(docs, def) {
  if (def.components && def.components.length) return findCompositeCandidate(docs, def);
  return findSingleCandidate(docs, def);
}

function findCompositeCandidate(docs, def) {
  const pieces = [];
  const used = new Set();
  for (const component of def.components) {
    const candidate = findSingleCandidate(docs, { ...def, ...component, components: null });
    if (!candidate) continue;
    const key = `${candidate.docName}|${candidate.page}|${candidate.lineIndex}|${candidate.value}`;
    if (used.has(key)) continue;
    used.add(key);
    candidate.componentLabel = component.label || component.terms?.[0] || def.label;
    pieces.push(candidate);
  }
  if (!pieces.length) return null;
  const value = pieces.reduce((sum, item) => sum + item.value, 0);
  const confidence = pieces.length >= 2 && pieces.every(p => p.confidence === 'High') ? 'High' : pieces.some(p => p.confidence === 'Low') ? 'Low' : 'Medium';
  return {
    value,
    confidence,
    docName: pieces.map(p => p.docName).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    docType: pieces.map(p => p.docType).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    page: pieces.map(p => p.page).join(', '),
    lineIndex: -1,
    matchedTerm: pieces.map(p => p.componentLabel).join(' + '),
    snippet: pieces.map(p => `${p.componentLabel}: ${p.snippet}`).join(' | '),
    citation: pieces.map(p => `${p.componentLabel}: ${p.citation}`).join('; '),
    pieces
  };
}

function findSingleCandidate(docs, def) {
  const candidates = [];
  const allowedSources = (def.source || ['budget', 'acfr']).map(s => String(s).toLowerCase());
  const preferredSource = String(def.preferredSource || '').toLowerCase();
  const terms = (def.terms || []).map(normalizeText).filter(Boolean);
  if (!terms.length) return null;
  for (const doc of docs) {
    if (!allowedSources.includes(String(doc.docType).toLowerCase())) continue;
    for (const page of doc.pages) {
      for (let i = 0; i < page.lines.length; i += 1) {
        const line = page.lines[i];
        const normLine = normalizeText(line);
        const matchedTerm = terms.find(term => normLine.includes(term));
        if (!matchedTerm) continue;
        const contextLines = page.lines.slice(Math.max(0, i - 1), Math.min(page.lines.length, i + 3));
        const lineOnlyValues = extractValuesByType(line, def);
        const contextValues = lineOnlyValues.length ? lineOnlyValues : extractValuesByType(contextLines.join(' '), def);
        if (!contextValues.length) continue;
        const value = selectCandidateValue(contextValues, def, doc.docType);
        if (value === null || value === undefined || Number.isNaN(value)) continue;
        if (typeof def.min === 'number' && value < def.min) continue;
        if (typeof def.max === 'number' && value > def.max) continue;
        const confidence = lineOnlyValues.length ? 'High' : 'Medium';
        let score = 50 + matchedTerm.length;
        if (lineOnlyValues.length) score += 20;
        if (preferredSource && preferredSource === doc.docType) score += 18;
        if (!preferredSource && doc.docType === 'budget') score += 4;
        if (def.type === 'money' || !def.type) score += Math.min(Math.abs(value) / 1000000, 12);
        candidates.push({
          value: roundCandidateValue(value, def),
          confidence,
          score,
          docName: doc.docName,
          docType: doc.docType,
          page: page.pageNumber,
          lineIndex: i + 1,
          matchedTerm,
          snippet: contextLines.join(' ').slice(0, 420),
          citation: `${doc.docName}, p. ${page.pageNumber}, near "${line.slice(0, 140)}"`
        });
      }
    }
  }
  if (!candidates.length) return null;
  return candidates.sort((a, b) => b.score - a.score)[0];
}

function extractValuesByType(text, def) {
  const type = def.type || 'money';
  if (type === 'year') return extractYears(text, def);
  if (type === 'percent') return extractPercents(text, def);
  if (type === 'number' || type === 'fte' || type === 'hours') return extractPlainNumbers(text, def);
  return extractMoneyAmounts(text, def);
}

function extractMoneyAmounts(text, def = {}) {
  const regex = /(\(\s*\$?\s*\d{1,3}(?:,\d{3})+(?:\.\d+)?\s*\)|-?\$\s*\d+(?:,\d{3})*(?:\.\d+)?|-?\d{1,3}(?:,\d{3})+(?:\.\d+)?)/g;
  const matches = String(text || '').match(regex) || [];
  const min = typeof def.min === 'number' ? def.min : 1000;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(token => {
    const negative = /\(/.test(token) || /^\s*-/.test(token);
    const n = Number(token.replace(/[^0-9.]/g, ''));
    return negative ? -n : n;
  }).filter(n => Number.isFinite(n) && Math.abs(n) >= min && Math.abs(n) <= max);
}

function extractYears(text, def = {}) {
  const current = getCurrentYear();
  const min = typeof def.min === 'number' ? def.min : 1990;
  const max = typeof def.max === 'number' ? def.max : current + 1;
  const matches = String(text || '').match(/\b(?:19|20)\d{2}\b/g) || [];
  return [...new Set(matches.map(Number))].filter(n => n >= min && n <= max);
}

function extractPercents(text, def = {}) {
  const matches = String(text || '').match(/-?\d{1,3}(?:\.\d+)?\s*%/g) || [];
  const min = typeof def.min === 'number' ? def.min : -100;
  const max = typeof def.max === 'number' ? def.max : 300;
  return matches.map(token => Number(token.replace(/[^0-9.-]/g, ''))).filter(n => Number.isFinite(n) && n >= min && n <= max);
}

function extractPlainNumbers(text, def = {}) {
  const matches = String(text || '').match(/\b-?\d{1,6}(?:\.\d+)?\b/g) || [];
  const min = typeof def.min === 'number' ? def.min : 0;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(Number).filter(n => Number.isFinite(n) && n >= min && n <= max && (n < 1900 || n > 2100));
}

function selectCandidateValue(values, def, docType) {
  if (!values.length) return null;
  if (def.pick === 'largest') return values.slice().sort((a, b) => Math.abs(b) - Math.abs(a))[0];
  if (def.pick === 'smallest') return values.slice().sort((a, b) => Math.abs(a) - Math.abs(b))[0];
  if (def.pick === 'first') return values[0];
  if (def.pick === 'latestYear') return values.slice().sort((a, b) => b - a)[0];
  if (def.pick === 'earliestYear') return values.slice().sort((a, b) => a - b)[0];
  if ((def.type || 'money') === 'year') return values.slice().sort((a, b) => b - a)[0];
  if (docType === 'acfr') return values[0];
  return values[values.length - 1];
}

function roundCandidateValue(value, def) {
  if (def.type === 'percent') return Math.round(value * 10) / 10;
  if (def.type === 'number' || def.type === 'fte' || def.type === 'hours') return Math.round(value * 100) / 100;
  return Math.round(value);
}

function applyCandidateToField(key, def, field, candidate) {
  field.value = candidate.value;
  field.dataset.docKey = key;
  field.dataset.sourceValue = String(candidate.value);
  field.dataset.sourceCitation = candidate.citation;
  field.dataset.sourceConfidence = candidate.confidence;
  field.dataset.sourceLabel = def.label || field.closest('label')?.querySelector('span')?.textContent || key;
  field.dataset.sourceDoc = candidate.docName;
  field.dataset.sourcePage = String(candidate.page || '');
  field.dataset.sourceSnippet = candidate.snippet || '';
  annotateField(field);
  field.dispatchEvent(new Event('input', { bubbles: true }));
}

function buildRecord(key, def, field, candidate) {
  return {
    key,
    label: def.label || field.dataset.sourceLabel || key,
    type: def.type || 'money',
    found: true,
    sourceValue: candidate.value,
    scenarioValue: field.value,
    citation: candidate.citation,
    confidence: candidate.confidence,
    docName: candidate.docName,
    page: candidate.page,
    snippet: candidate.snippet || ''
  };
}

function buildMissingRecord(key, def, field) {
  return {
    key,
    label: def.label || field.closest('label')?.querySelector('span')?.textContent || key,
    type: def.type || 'money',
    found: false,
    sourceValue: '',
    scenarioValue: field ? field.value : '',
    citation: 'No confident match found in uploaded PDFs.',
    confidence: 'Missing',
    docName: '',
    page: '',
    snippet: ''
  };
}

function annotateField(field) {
  const label = field.closest('label.field');
  if (!label) return;
  let note = label.querySelector('.source-note');
  if (!note) {
    note = document.createElement('div');
    note.className = 'source-note';
    label.appendChild(note);
  }
  refreshSourceNote(field);
}

function refreshSourceNote(field) {
  const label = field.closest('label.field');
  if (!label) return;
  const note = label.querySelector('.source-note');
  if (!note || !field.dataset.sourceValue) return;
  const adjusted = isFieldAdjusted(field);
  note.className = `source-note ${adjusted ? 'adjusted' : ''}`.trim();
  note.innerHTML = `<strong>${adjusted ? 'Scenario override' : 'Source value'}:</strong> ${escapeHtml(formatAuditValue(field.dataset.sourceValue, field.dataset.docKey))}<br>${escapeHtml(field.dataset.sourceCitation || '')}<br><button class="secondary mini-button" type="button" data-reset-field="${escapeHtml(field.dataset.docKey)}">Reset to source</button>`;
  const reset = note.querySelector('[data-reset-field]');
  if (reset) reset.addEventListener('click', () => resetFieldToSource(field));
}

function isFieldAdjusted(field) {
  if (!field || !field.dataset || field.dataset.sourceValue === undefined) return false;
  const current = Number(String(field.value || '0').replace(/,/g, ''));
  const source = Number(String(field.dataset.sourceValue || '0').replace(/,/g, ''));
  if (Number.isFinite(current) && Number.isFinite(source)) return Math.abs(current - source) > Math.max(1, Math.abs(source) * 0.0001);
  return String(field.value || '') !== String(field.dataset.sourceValue || '');
}

function resetFieldToSource(field) {
  if (!field || field.dataset.sourceValue === undefined) return;
  field.value = field.dataset.sourceValue;
  field.dispatchEvent(new Event('input', { bubbles: true }));
  refreshSourceNote(field);
  renderSourceReview();
  if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
}

function resetAllSourceValues() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (field && field.dataset.sourceValue !== undefined) resetFieldToSource(field);
  }
  setDocStatus('<strong>Scenario values reset:</strong> all matched fields now equal the extracted source values.', 'good');
}

function clearSourceData() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (!field) continue;
    delete field.dataset.docKey;
    delete field.dataset.sourceValue;
    delete field.dataset.sourceCitation;
    delete field.dataset.sourceConfidence;
    delete field.dataset.sourceLabel;
    delete field.dataset.sourceDoc;
    delete field.dataset.sourcePage;
    delete field.dataset.sourceSnippet;
    const note = field.closest('label.field')?.querySelector('.source-note');
    if (note) note.remove();
  }
  MGT_DOC_STATE.records = {};
  renderSourceReview();
  setDocStatus('<strong>Source data cleared.</strong> Current inputs remain in place as manual scenario values.', 'warn');
}

function renderSourceReview() {
  const container = $('sourceReview');
  if (!container) return;
  const defs = DOCUMENT_FIELD_MAP || {};
  const keys = Object.keys(defs);
  if (!keys.length) {
    container.innerHTML = '<p class="small-note">This calculator relies primarily on service-specific assumptions. Use the editable fields for scenario planning.</p>';
    return;
  }
  const rows = keys.map(key => {
    const def = defs[key];
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const scenario = field ? field.value : record.scenarioValue;
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    const confidenceClass = String(record.confidence || 'Missing').toLowerCase();
    const status = !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value';
    const statusClass = !record.found ? 'missing' : adjusted ? 'adjusted' : 'high';
    return `<tr>
      <td>${escapeHtml(record.label)}</td>
      <td>${record.found ? escapeHtml(formatAuditValue(record.sourceValue, key)) : '<span class="status-pill missing">Not found</span>'}</td>
      <td>${escapeHtml(formatAuditValue(scenario, key))}</td>
      <td><span class="status-pill ${confidenceClass}">${escapeHtml(record.confidence || 'Missing')}</span></td>
      <td><span class="status-pill ${statusClass}">${status}</span></td>
      <td class="citation-cell">${escapeHtml(record.citation || '')}</td>
      <td>${record.found && field ? `<button class="secondary mini-button" type="button" onclick="resetSourceFieldByKey('${escapeHtml(key)}')">Reset</button>` : ''}</td>
    </tr>`;
  }).join('');
  container.innerHTML = `<div class="table-wrap"><table><thead><tr><th>Field</th><th>Source Value</th><th>Scenario Value Used</th><th>Confidence</th><th>Status</th><th>Source Citation</th><th>Action</th></tr></thead><tbody>${rows}</tbody></table></div>`;
}

function resetSourceFieldByKey(key) {
  const def = DOCUMENT_FIELD_MAP[key];
  const field = getFieldEl(key, def);
  resetFieldToSource(field);
}

function formatAuditValue(value, key) {
  const def = (DOCUMENT_FIELD_MAP || {})[key] || {};
  const n = Number(String(value || '0').replace(/,/g, ''));
  if ((def.type || 'money') === 'money' && Number.isFinite(n)) return money(n);
  if (def.type === 'percent' && Number.isFinite(n)) return `${n.toFixed(1)}%`;
  if (def.type === 'year' && Number.isFinite(n)) return String(Math.round(n));
  if (Number.isFinite(n)) return new Intl.NumberFormat('en-US', { maximumFractionDigits: 2 }).format(n);
  return String(value ?? '');
}

function downloadSourceAudit() {
  const defs = DOCUMENT_FIELD_MAP || {};
  const rows = [['Field', 'Source Value', 'Scenario Value Used', 'Confidence', 'Status', 'Citation', 'Source Snippet']];
  for (const [key, def] of Object.entries(defs)) {
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    rows.push([
      record.label,
      record.found ? formatAuditValue(record.sourceValue, key) : '',
      field ? formatAuditValue(field.value, key) : record.scenarioValue,
      record.confidence || 'Missing',
      !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value',
      record.citation || '',
      record.snippet || ''
    ]);
  }
  const csv = rows.map(row => row.map(csvEscape).join(',')).join('\n');
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = 'mgt-user-fee-source-audit.csv';
  document.body.appendChild(link);
  link.click();
  URL.revokeObjectURL(link.href);
  link.remove();
}


function runCalc() {
  const rows = rowData();
  const totalCost = rows.reduce((s, r) => s + r.cost, 0);
  const totalRevenue = rows.reduce((s, r) => s + r.revenue, 0);
  const totalTargetRevenue = rows.reduce((s, r) => s + r.cost * r.target, 0);
  const totalGap = Math.max(totalTargetRevenue - totalRevenue, 0);
  const weightedRecovery = safeDiv(totalRevenue, totalCost);

  setText('totalCost', money(totalCost));
  setText('totalRevenue', money(totalRevenue));
  setText('weightedRecovery', pct(weightedRecovery));
  setText('totalGap', money(totalGap));

  const sorted = rows.map(r => ({...r, gap: Math.max(r.cost * r.target - r.revenue, 0), recovery: safeDiv(r.revenue, r.cost)}))
    .sort((a, b) => b.gap - a.gap);
  $('outputRows').innerHTML = sorted.map(r => {
    const cls = r.recovery >= r.target ? 'good' : r.recovery < .5 ? 'bad' : 'warn';
    const label = r.recovery >= r.target ? 'On target' : r.recovery < .5 ? 'High gap' : 'Below target';
    return `<tr><td>${r.name}</td><td>${pct(r.recovery)}</td><td>${money(r.cost * r.target)}</td><td>${money(r.gap)}</td><td><span class="badge ${cls}">${label}</span></td></tr>`;
  }).join('');

  const top = sorted[0];
  setNotice('notice', totalGap > 0 ? 'warn' : 'good', totalGap > 0
    ? `<strong>Priority program:</strong> ${top.name} has the largest estimated gap at ${money(top.gap)}.`
    : `<strong>On target:</strong> current department revenue meets the stated targets.`);

  makeChart({
    type: 'bar',
    data: { labels: sorted.map(r => r.name), datasets: [{ label: 'Gap to Target', data: sorted.map(r => r.gap), backgroundColor: MGT_COLORS[3], borderRadius: 10 }] },
    options: { indexAxis: 'y', responsive: true, plugins: { legend: { display: false } }, scales: { x: { ticks: { callback: v => money(v) } } } }
  });
}
initCalculator(runCalc);
initDocumentAssistant(runCalc);
    </script>
</body>
</html>

```


## 04_general_fund_subsidy_exposure.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MGT | General Fund Subsidy Exposure Calculator</title>
  <style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&family=Roboto+Condensed:wght@400;700&display=swap');
:root {
  --mgt-blue: #000F9E;
  --mgt-medium-blue: #0061C8;
  --mgt-soft-blue: #89B7E8;
  --mgt-purple: #B54096;
  --mgt-grey: #E6E6E6;
  --mgt-ink: #141827;
  --mgt-muted: #5f6675;
  --mgt-card: #ffffff;
  --mgt-bg: #f6f8fc;
  --mgt-good: #0f7b45;
  --mgt-warn: #a16207;
  --mgt-bad: #b42318;
  --radius-xl: 28px;
  --radius-md: 16px;
  --shadow: 0 22px 60px rgba(0, 15, 158, 0.16);
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(137,183,232,.45), transparent 34rem),
    linear-gradient(180deg, #ffffff 0%, var(--mgt-bg) 70%, #eef3ff 100%);
  color: var(--mgt-ink);
  font-family: 'Roboto', Arial, sans-serif;
  min-height: 100vh;
}
.page-shell { width: min(1180px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 42px; }
.hero {
  position: relative;
  overflow: hidden;
  color: #ffffff;
  padding: 32px;
  border-radius: var(--radius-xl);
  background: linear-gradient(135deg, var(--mgt-blue) 0%, var(--mgt-medium-blue) 58%, var(--mgt-purple) 116%);
  box-shadow: var(--shadow);
}
.hero::after {
  content: '';
  position: absolute;
  right: -80px;
  bottom: -100px;
  width: 330px;
  height: 330px;
  border-radius: 55% 45% 55% 45%;
  background: rgba(255,255,255,.12);
  transform: rotate(18deg);
}
.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  margin-bottom: 18px;
  padding: 18px 22px;
  background: #ffffff;
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: 24px;
  box-shadow: 0 14px 34px rgba(20, 24, 39, .07);
}
.brand-lockup {
  display: flex;
  align-items: center;
  gap: 18px;
  min-width: 0;
}
.mgt-logo {
  width: 150px;
  max-width: 38vw;
  height: auto;
  display: block;
  flex: 0 0 auto;
}
.site-tagline {
  border-left: 1px solid rgba(0, 15, 158, .22);
  padding-left: 18px;
  color: var(--mgt-blue);
  line-height: 1.25;
  font-weight: 500;
}
.site-tagline .eyebrow {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  text-transform: uppercase;
  letter-spacing: .08em;
  font-size: 14px;
  color: var(--mgt-muted);
  margin-bottom: 4px;
}

h1 {
  position: relative;
  z-index: 1;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-weight: 700;
  font-size: clamp(38px, 6vw, 70px);
  line-height: .92;
  margin: 0 0 16px;
  max-width: 780px;
}
.hero p { position: relative; z-index: 1; max-width: 820px; font-size: 18px; line-height: 1.55; margin: 0; color: rgba(255,255,255,.88); }
.tool-grid { display: grid; grid-template-columns: minmax(340px, .82fr) minmax(360px, 1fr); gap: 22px; margin-top: 22px; align-items: start; }
.panel {
  background: rgba(255,255,255,.94);
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: var(--radius-xl);
  box-shadow: 0 18px 48px rgba(20, 24, 39, .08);
  padding: 24px;
}
.panel h2, .panel h3 {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  color: var(--mgt-blue);
  line-height: 1;
  margin: 0 0 16px;
}
.panel h2 { font-size: 34px; }
.panel h3 { font-size: 26px; }
.help-text { color: var(--mgt-muted); line-height: 1.45; margin: -4px 0 18px; }
.field-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.field-grid.one { grid-template-columns: 1fr; }
label.field { display: grid; gap: 7px; }
label.field span, .table-label {
  font-size: 13px;
  color: var(--mgt-ink);
  font-weight: 700;
  letter-spacing: .01em;
}
input, select, textarea {
  width: 100%;
  border: 1px solid #d8deee;
  background: #fff;
  color: var(--mgt-ink);
  border-radius: 13px;
  padding: 12px 12px;
  font: 500 15px 'Roboto', Arial, sans-serif;
  outline: none;
  transition: border-color .18s ease, box-shadow .18s ease, transform .18s ease;
}
input:focus, select:focus, textarea:focus { border-color: var(--mgt-medium-blue); box-shadow: 0 0 0 4px rgba(0, 97, 200, .12); }
.btn-row { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 18px; }
button, .button-link {
  appearance: none;
  border: 0;
  border-radius: 999px;
  padding: 12px 18px;
  background: linear-gradient(135deg, var(--mgt-blue), var(--mgt-medium-blue));
  color: #fff;
  font: 700 15px 'Roboto', Arial, sans-serif;
  cursor: pointer;
  box-shadow: 0 12px 22px rgba(0, 15, 158, .22);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
button.secondary, .button-link.secondary { background: #fff; color: var(--mgt-blue); border: 1px solid rgba(0,15,158,.2); box-shadow: none; }
button:hover, .button-link:hover { transform: translateY(-1px); }
.metric-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
.metric {
  min-height: 102px;
  border-radius: 20px;
  padding: 16px;
  background: linear-gradient(180deg, #fff, #f8fbff);
  border: 1px solid rgba(0, 15, 158, .10);
}
.metric span { display: block; color: var(--mgt-muted); font-size: 13px; font-weight: 700; margin-bottom: 8px; }
.metric strong { display: block; font-family: 'Roboto Condensed', Arial, sans-serif; font-size: 34px; line-height: 1; color: var(--mgt-blue); }
.metric.full { grid-column: 1 / -1; }
.notice {
  margin-top: 16px;
  border-radius: 18px;
  padding: 16px;
  border-left: 6px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-ink);
  line-height: 1.45;
}
.notice.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.notice.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.notice.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.notice strong { color: var(--mgt-blue); }
.chart-wrap { margin-top: 18px; min-height: 260px; }
canvas { max-width: 100%; }
.small-note { font-size: 12px; color: var(--mgt-muted); line-height: 1.45; margin-top: 14px; }
.table-wrap { width: 100%; overflow-x: auto; border: 1px solid rgba(0,15,158,.1); border-radius: 18px; }
table { width: 100%; border-collapse: collapse; min-width: 760px; background: #fff; }
th, td { border-bottom: 1px solid #edf1f8; padding: 10px; text-align: left; vertical-align: middle; }
th { color: var(--mgt-blue); font: 700 13px 'Roboto Condensed', Arial, sans-serif; letter-spacing: .06em; text-transform: uppercase; background: #f8fbff; }
td input, td select { min-width: 110px; padding: 9px; border-radius: 10px; }
td:first-child input { min-width: 180px; }
.badge { display: inline-flex; align-items: center; border-radius: 999px; padding: 5px 10px; font-size: 12px; font-weight: 700; background: #edf4ff; color: var(--mgt-blue); }
.badge.good { background: #dcfce7; color: #166534; }
.badge.warn { background: #fef3c7; color: #92400e; }
.badge.bad { background: #fee2e2; color: #991b1b; }
.footer {
  margin-top: 18px;
  color: var(--mgt-muted);
  text-align: center;
  font-size: 12px;
  line-height: 1.5;
}
.footer strong { color: var(--mgt-blue); }
@media (max-width: 900px) {
  .tool-grid { grid-template-columns: 1fr; }
  .field-grid, .metric-grid { grid-template-columns: 1fr; }
  .hero { padding: 26px; }
  .site-header { align-items: flex-start; }
  .brand-lockup { align-items: flex-start; }
  .mgt-logo { width: 128px; max-width: 42vw; }
}
@media (max-width: 620px) {
  .site-header { padding: 16px; }
  .brand-lockup { gap: 14px; }
  .site-tagline { font-size: 14px; padding-left: 14px; }
}
@media print {
  body { background: #fff; }
  .page-shell { width: 100%; padding: 0; }
  .hero, .panel { box-shadow: none; }
  button, .btn-row { display: none; }
}


/* Document import, source citation, and scenario override layer */
.doc-import-card {
  margin: 0 0 22px;
  padding: 18px;
  border: 1px solid rgba(0, 15, 158, .13);
  border-radius: 22px;
  background: linear-gradient(180deg, #ffffff, #f8fbff);
}
.doc-import-card h3 { margin-bottom: 8px; }
.upload-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.file-field input[type="file"] { padding: 10px; background: #ffffff; }
.btn-row.compact { margin-top: 12px; gap: 10px; }
.doc-status {
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 16px;
  background: #f4f8ff;
  border-left: 5px solid var(--mgt-medium-blue);
  color: var(--mgt-ink);
  line-height: 1.45;
}
.doc-status.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.doc-status.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.doc-status.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.source-review { margin-top: 14px; }
.source-review summary {
  cursor: pointer;
  color: var(--mgt-blue);
  font-weight: 700;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-size: 18px;
}
.source-note {
  margin-top: 8px;
  padding: 9px 10px;
  border-radius: 12px;
  border-left: 4px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-muted);
  font-size: 12px;
  line-height: 1.35;
}
.source-note.adjusted { border-left-color: var(--mgt-purple); background: #fff7fd; }
.source-note strong { color: var(--mgt-blue); }
.source-note button, .mini-button {
  margin-top: 8px;
  padding: 7px 10px;
  border-radius: 999px;
  font-size: 12px;
  box-shadow: none;
}
.source-review-table { margin-top: 10px; }
.source-review-table table { min-width: 980px; }
.source-review-table td, .source-review-table th { font-size: 12px; }
.source-review-table .citation-cell { max-width: 340px; line-height: 1.35; }
.status-pill {
  display: inline-flex;
  border-radius: 999px;
  padding: 4px 9px;
  font-size: 11px;
  font-weight: 700;
  background: #edf4ff;
  color: var(--mgt-blue);
  white-space: nowrap;
}
.status-pill.adjusted { background: #fce7f3; color: #9d174d; }
.status-pill.missing { background: #f3f4f6; color: #4b5563; }
.status-pill.high { background: #dcfce7; color: #166534; }
.status-pill.medium { background: #fef3c7; color: #92400e; }
.status-pill.low { background: #fee2e2; color: #991b1b; }
.audit-note { color: var(--mgt-muted); font-size: 12px; line-height: 1.45; margin: 10px 0 0; }
@media (max-width: 900px) { .upload-grid { grid-template-columns: 1fr; } }

</style>
</head>
<body>
  <div class="page-shell">
    <div class="site-header">
      <div class="brand-lockup">
        <img class="mgt-logo" src="data:image/png;base64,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" alt="MGT" />
        <div class="site-tagline">
          <div class="eyebrow">Strategic Financial Planning</div>
          <div>Impacting communities for good.</div>
        </div>
      </div>
    </div>
    <header class="hero">
      <h1>General Fund Subsidy Exposure Calculator</h1>
      <p>Estimate taxpayer subsidy exposure created when fee revenue does not keep pace with recoverable service cost.</p>
    </header>

    <main class="tool-grid">
      <section class="panel">
        <h2>Enter current subsidy and growth assumptions</h2>
        
        
        <div class="doc-import-card">
          <h3>Optional Budget / ACFR Import</h3>
          <p class="help-text">Upload PDF versions of a budget and/or ACFR. Extraction runs in the user's browser, pre-fills likely fields, cites source pages, and keeps every input editable for scenario planning.</p>
          <div class="upload-grid">
            <label class="field file-field"><span>Budget PDF(s)</span><input id="budgetFiles" type="file" accept="application/pdf" multiple></label>
            <label class="field file-field"><span>ACFR PDF(s)</span><input id="acfrFiles" type="file" accept="application/pdf" multiple></label>
          </div>
          <div class="btn-row compact">
            <button id="extractDocsBtn" type="button">Extract and Pre-Fill</button>
            <button id="resetSourceBtn" class="secondary" type="button">Reset to Source Values</button>
            <button id="downloadAuditBtn" class="secondary" type="button">Download Source Audit</button>
            <button id="clearSourceBtn" class="secondary" type="button">Clear Source Data</button>
          </div>
          <div id="docStatus" class="doc-status">No document import has been run. Manual entry and scenario overrides are always available.</div>
          <details class="source-review" open>
            <summary>Source values and scenario overrides</summary>
            <div id="sourceReview" class="source-review-table"></div>
            <p class="audit-note">The calculator uses the scenario value in the editable input field. Source values are retained for citation, reset, and audit trail purposes.</p>
          </details>
        </div>
<p class="help-text">This calculator translates under-recovery into a General Fund pressure point.</p>
        <div class="field-grid">
          <label class="field"><span>Current recoverable cost ($)</span><input id="cost" type="number" value="5200000" min="0" step="1000"></label>
          <label class="field"><span>Current fee revenue ($)</span><input id="revenue" type="number" value="3100000" min="0" step="1000"></label>
          <label class="field"><span>Current General Fund support ($)</span><input id="gfSupport" type="number" value="1850000" min="0" step="1000"></label>
          <label class="field"><span>Policy subsidy target (%)</span><input id="policySubsidy" type="number" value="15" min="0" max="100" step="1"></label>
          <label class="field"><span>Projection years</span><input id="years" type="number" value="5" min="1" max="20" step="1"></label>
          <label class="field"><span>Annual cost inflation (%)</span><input id="costInflation" type="number" value="4" min="-10" max="25" step="0.1"></label>
          <label class="field"><span>Annual fee revenue growth (%)</span><input id="revenueGrowth" type="number" value="2" min="-25" max="25" step="0.1"></label>
        </div>
    
        <div class="btn-row">
          <button id="runBtn" type="button">Run Calculation</button>
          <button class="secondary" type="button" onclick="window.print()">Print / Save PDF</button>
        </div>
        <p class="small-note">This calculator is a directional estimate only. It is not a fee study, legal opinion, or rate adoption recommendation.</p>
      </section>
      <section class="panel">
        <h2>Results</h2>
        
        <div class="metric-grid">
          <div class="metric"><span>Current subsidy need</span><strong id="subsidyNeed">$0</strong></div>
          <div class="metric"><span>Policy subsidy allowance</span><strong id="policyAllowance">$0</strong></div>
          <div class="metric"><span>Avoidable annual subsidy</span><strong id="avoidableSubsidy">$0</strong></div>
          <div class="metric"><span>Cumulative projected exposure</span><strong id="cumulativeExposure">$0</strong></div>
        </div>
        <div id="notice" class="notice"></div>
        <div class="chart-wrap"><canvas id="chart"></canvas></div>
    
      </section>
    </main>

    <footer class="footer">
      <strong>MGT</strong> | Estimate-only user fee diagnostic. Copy this standalone HTML file into GitHub Pages as index.html.
    </footer>
  </div>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script>
const $ = (id) => document.getElementById(id);
const MGT_COLORS = ['#000F9E', '#0061C8', '#89B7E8', '#B54096', '#5f6675', '#E6E6E6'];
let mgtChart;
function num(id) {
  const el = $(id);
  if (!el) return 0;
  const raw = String(el.value || '0').replace(/,/g, '').trim();
  const n = Number(raw);
  return Number.isFinite(n) ? n : 0;
}
function money(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(n);
}
function money1(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 1 }).format(n);
}
function pct(value) {
  const n = Number.isFinite(value) ? value : 0;
  return `${(n * 100).toFixed(1)}%`;
}
function pctInput(id) { return num(id) / 100; }
function safeDiv(a, b) { return b ? a / b : 0; }
function setText(id, value) { const el = $(id); if (el) el.textContent = value; }
function setNotice(id, level, html) {
  const el = $(id);
  if (!el) return;
  el.className = `notice ${level || ''}`.trim();
  el.innerHTML = html;
}
function makeChart(config) {
  const canvas = $('chart');
  if (!canvas || !window.Chart) return;
  if (mgtChart) mgtChart.destroy();
  Chart.defaults.font.family = "Roboto, Arial, sans-serif";
  Chart.defaults.color = '#141827';
  mgtChart = new Chart(canvas, config);
}
function getCurrentYear() { return new Date().getFullYear(); }
function initCalculator(run) {
  document.querySelectorAll('input, select, textarea').forEach((el) => {
    el.addEventListener('input', run);
    el.addEventListener('change', run);
  });
  const btn = $('runBtn');
  if (btn) btn.addEventListener('click', run);
  run();
}


const DOCUMENT_FIELD_MAP = {
  "cost": {
    "label": "Recoverable program cost",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "total expenditures",
      "total expenses",
      "operating expenditures",
      "community development",
      "development services"
    ],
    "type": "money",
    "pick": "last"
  },
  "revenue": {
    "label": "Current fee revenue",
    "source": [
      "acfr",
      "budget"
    ],
    "preferredSource": "acfr",
    "type": "money",
    "components": [
      {
        "label": "Charges for services",
        "terms": [
          "charges for services",
          "charges services"
        ]
      },
      {
        "label": "Licenses and permits",
        "terms": [
          "licenses and permits",
          "permits and licenses"
        ]
      }
    ],
    "pick": "first"
  },
  "gfSupport": {
    "label": "General Fund support",
    "source": [
      "budget",
      "acfr"
    ],
    "preferredSource": "budget",
    "terms": [
      "general fund subsidy",
      "general fund contribution",
      "transfer from general fund",
      "general fund transfer",
      "subsidy"
    ],
    "type": "money",
    "pick": "last"
  }
};


const MGT_DOC_STATE = { records: {}, run: null, importedAt: null };

function initDocumentAssistant(run) {
  MGT_DOC_STATE.run = run;
  setupPdfJsWorker();
  const extractBtn = $('extractDocsBtn');
  const resetBtn = $('resetSourceBtn');
  const clearBtn = $('clearSourceBtn');
  const auditBtn = $('downloadAuditBtn');
  if (extractBtn) extractBtn.addEventListener('click', extractDocumentsAndPopulate);
  if (resetBtn) resetBtn.addEventListener('click', resetAllSourceValues);
  if (clearBtn) clearBtn.addEventListener('click', clearSourceData);
  if (auditBtn) auditBtn.addEventListener('click', downloadSourceAudit);
  document.addEventListener('input', (event) => {
    const el = event.target;
    if (el && el.dataset && el.dataset.docKey) {
      refreshSourceNote(el);
      renderSourceReview();
    }
  }, true);
  renderSourceReview();
}

function setupPdfJsWorker() {
  if (window.pdfjsLib && window.pdfjsLib.GlobalWorkerOptions) {
    window.pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
  }
}

function setDocStatus(html, level = '') {
  const el = $('docStatus');
  if (!el) return;
  el.className = `doc-status ${level}`.trim();
  el.innerHTML = html;
}

function getFieldEl(key, def) {
  if (def && def.selector) return document.querySelector(def.selector);
  return $(def && def.id ? def.id : key);
}

function normalizeText(text) {
  return String(text || '').toLowerCase().replace(/&/g, ' and ').replace(/[^a-z0-9%$.,()\-\s]/g, ' ').replace(/\s+/g, ' ').trim();
}

function escapeHtml(value) {
  return String(value ?? '').replace(/[&<>'"]/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;' }[ch]));
}

function csvEscape(value) {
  const s = String(value ?? '');
  return /[",\n]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
}

async function extractDocumentsAndPopulate() {
  if (!window.pdfjsLib) {
    setDocStatus('<strong>PDF parser unavailable:</strong> PDF.js did not load. Check the browser connection or CDN policy.', 'bad');
    return;
  }
  const budgetFiles = [...(($('budgetFiles') || {}).files || [])].map(file => ({ file, docType: 'budget' }));
  const acfrFiles = [...(($('acfrFiles') || {}).files || [])].map(file => ({ file, docType: 'acfr' }));
  const files = [...budgetFiles, ...acfrFiles];
  if (!files.length) {
    setDocStatus('<strong>No files selected.</strong> Upload at least one Budget or ACFR PDF, or keep using manual scenario inputs.', 'warn');
    return;
  }
  if (!Object.keys(DOCUMENT_FIELD_MAP || {}).length) {
    setDocStatus('<strong>No document-mapped fields on this calculator.</strong> Use manual inputs for service-level assumptions and scenarios.', 'warn');
    return;
  }
  try {
    setDocStatus(`<strong>Reading ${files.length} PDF file(s)...</strong> This may take a minute for large ACFR or budget books.`);
    const docs = [];
    for (const item of files) {
      docs.push(await extractPdfFile(item.file, item.docType));
    }
    const records = {};
    let matched = 0;
    for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
      const field = getFieldEl(key, def);
      if (!field) continue;
      const candidate = findBestCandidate(docs, def);
      if (candidate) {
        applyCandidateToField(key, def, field, candidate);
        records[key] = buildRecord(key, def, field, candidate);
        matched += 1;
      } else {
        records[key] = buildMissingRecord(key, def, field);
      }
    }
    MGT_DOC_STATE.records = records;
    MGT_DOC_STATE.importedAt = new Date().toISOString();
    renderSourceReview();
    if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
    setDocStatus(`<strong>Extraction complete:</strong> ${matched} of ${Object.keys(records).length} mapped field(s) were pre-filled. Review the source table and override scenario values as needed.`, matched ? 'good' : 'warn');
  } catch (error) {
    console.error(error);
    setDocStatus(`<strong>Extraction failed:</strong> ${escapeHtml(error.message || error)}. Manual entry still works.`, 'bad');
  }
}

async function extractPdfFile(file, docType) {
  const data = await file.arrayBuffer();
  const pdf = await window.pdfjsLib.getDocument({ data }).promise;
  const pages = [];
  for (let pageNumber = 1; pageNumber <= pdf.numPages; pageNumber += 1) {
    const page = await pdf.getPage(pageNumber);
    const content = await page.getTextContent();
    const lines = groupTextIntoLines(content.items || []);
    pages.push({ docName: file.name, docType, pageNumber, lines, text: lines.join('\n') });
  }
  return { docName: file.name, docType, pages };
}

function groupTextIntoLines(items) {
  const points = items
    .filter(item => String(item.str || '').trim())
    .map(item => ({ str: String(item.str).trim(), x: Number(item.transform && item.transform[4]) || 0, y: Number(item.transform && item.transform[5]) || 0 }))
    .sort((a, b) => Math.abs(b.y - a.y) > 3 ? b.y - a.y : a.x - b.x);
  const rows = [];
  for (const point of points) {
    let row = rows.find(r => Math.abs(r.y - point.y) <= 3);
    if (!row) {
      row = { y: point.y, items: [] };
      rows.push(row);
    }
    row.items.push(point);
  }
  return rows
    .sort((a, b) => b.y - a.y)
    .map(row => row.items.sort((a, b) => a.x - b.x).map(item => item.str).join(' ').replace(/\s+/g, ' ').trim())
    .filter(Boolean);
}

function findBestCandidate(docs, def) {
  if (def.components && def.components.length) return findCompositeCandidate(docs, def);
  return findSingleCandidate(docs, def);
}

function findCompositeCandidate(docs, def) {
  const pieces = [];
  const used = new Set();
  for (const component of def.components) {
    const candidate = findSingleCandidate(docs, { ...def, ...component, components: null });
    if (!candidate) continue;
    const key = `${candidate.docName}|${candidate.page}|${candidate.lineIndex}|${candidate.value}`;
    if (used.has(key)) continue;
    used.add(key);
    candidate.componentLabel = component.label || component.terms?.[0] || def.label;
    pieces.push(candidate);
  }
  if (!pieces.length) return null;
  const value = pieces.reduce((sum, item) => sum + item.value, 0);
  const confidence = pieces.length >= 2 && pieces.every(p => p.confidence === 'High') ? 'High' : pieces.some(p => p.confidence === 'Low') ? 'Low' : 'Medium';
  return {
    value,
    confidence,
    docName: pieces.map(p => p.docName).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    docType: pieces.map(p => p.docType).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    page: pieces.map(p => p.page).join(', '),
    lineIndex: -1,
    matchedTerm: pieces.map(p => p.componentLabel).join(' + '),
    snippet: pieces.map(p => `${p.componentLabel}: ${p.snippet}`).join(' | '),
    citation: pieces.map(p => `${p.componentLabel}: ${p.citation}`).join('; '),
    pieces
  };
}

function findSingleCandidate(docs, def) {
  const candidates = [];
  const allowedSources = (def.source || ['budget', 'acfr']).map(s => String(s).toLowerCase());
  const preferredSource = String(def.preferredSource || '').toLowerCase();
  const terms = (def.terms || []).map(normalizeText).filter(Boolean);
  if (!terms.length) return null;
  for (const doc of docs) {
    if (!allowedSources.includes(String(doc.docType).toLowerCase())) continue;
    for (const page of doc.pages) {
      for (let i = 0; i < page.lines.length; i += 1) {
        const line = page.lines[i];
        const normLine = normalizeText(line);
        const matchedTerm = terms.find(term => normLine.includes(term));
        if (!matchedTerm) continue;
        const contextLines = page.lines.slice(Math.max(0, i - 1), Math.min(page.lines.length, i + 3));
        const lineOnlyValues = extractValuesByType(line, def);
        const contextValues = lineOnlyValues.length ? lineOnlyValues : extractValuesByType(contextLines.join(' '), def);
        if (!contextValues.length) continue;
        const value = selectCandidateValue(contextValues, def, doc.docType);
        if (value === null || value === undefined || Number.isNaN(value)) continue;
        if (typeof def.min === 'number' && value < def.min) continue;
        if (typeof def.max === 'number' && value > def.max) continue;
        const confidence = lineOnlyValues.length ? 'High' : 'Medium';
        let score = 50 + matchedTerm.length;
        if (lineOnlyValues.length) score += 20;
        if (preferredSource && preferredSource === doc.docType) score += 18;
        if (!preferredSource && doc.docType === 'budget') score += 4;
        if (def.type === 'money' || !def.type) score += Math.min(Math.abs(value) / 1000000, 12);
        candidates.push({
          value: roundCandidateValue(value, def),
          confidence,
          score,
          docName: doc.docName,
          docType: doc.docType,
          page: page.pageNumber,
          lineIndex: i + 1,
          matchedTerm,
          snippet: contextLines.join(' ').slice(0, 420),
          citation: `${doc.docName}, p. ${page.pageNumber}, near "${line.slice(0, 140)}"`
        });
      }
    }
  }
  if (!candidates.length) return null;
  return candidates.sort((a, b) => b.score - a.score)[0];
}

function extractValuesByType(text, def) {
  const type = def.type || 'money';
  if (type === 'year') return extractYears(text, def);
  if (type === 'percent') return extractPercents(text, def);
  if (type === 'number' || type === 'fte' || type === 'hours') return extractPlainNumbers(text, def);
  return extractMoneyAmounts(text, def);
}

function extractMoneyAmounts(text, def = {}) {
  const regex = /(\(\s*\$?\s*\d{1,3}(?:,\d{3})+(?:\.\d+)?\s*\)|-?\$\s*\d+(?:,\d{3})*(?:\.\d+)?|-?\d{1,3}(?:,\d{3})+(?:\.\d+)?)/g;
  const matches = String(text || '').match(regex) || [];
  const min = typeof def.min === 'number' ? def.min : 1000;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(token => {
    const negative = /\(/.test(token) || /^\s*-/.test(token);
    const n = Number(token.replace(/[^0-9.]/g, ''));
    return negative ? -n : n;
  }).filter(n => Number.isFinite(n) && Math.abs(n) >= min && Math.abs(n) <= max);
}

function extractYears(text, def = {}) {
  const current = getCurrentYear();
  const min = typeof def.min === 'number' ? def.min : 1990;
  const max = typeof def.max === 'number' ? def.max : current + 1;
  const matches = String(text || '').match(/\b(?:19|20)\d{2}\b/g) || [];
  return [...new Set(matches.map(Number))].filter(n => n >= min && n <= max);
}

function extractPercents(text, def = {}) {
  const matches = String(text || '').match(/-?\d{1,3}(?:\.\d+)?\s*%/g) || [];
  const min = typeof def.min === 'number' ? def.min : -100;
  const max = typeof def.max === 'number' ? def.max : 300;
  return matches.map(token => Number(token.replace(/[^0-9.-]/g, ''))).filter(n => Number.isFinite(n) && n >= min && n <= max);
}

function extractPlainNumbers(text, def = {}) {
  const matches = String(text || '').match(/\b-?\d{1,6}(?:\.\d+)?\b/g) || [];
  const min = typeof def.min === 'number' ? def.min : 0;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(Number).filter(n => Number.isFinite(n) && n >= min && n <= max && (n < 1900 || n > 2100));
}

function selectCandidateValue(values, def, docType) {
  if (!values.length) return null;
  if (def.pick === 'largest') return values.slice().sort((a, b) => Math.abs(b) - Math.abs(a))[0];
  if (def.pick === 'smallest') return values.slice().sort((a, b) => Math.abs(a) - Math.abs(b))[0];
  if (def.pick === 'first') return values[0];
  if (def.pick === 'latestYear') return values.slice().sort((a, b) => b - a)[0];
  if (def.pick === 'earliestYear') return values.slice().sort((a, b) => a - b)[0];
  if ((def.type || 'money') === 'year') return values.slice().sort((a, b) => b - a)[0];
  if (docType === 'acfr') return values[0];
  return values[values.length - 1];
}

function roundCandidateValue(value, def) {
  if (def.type === 'percent') return Math.round(value * 10) / 10;
  if (def.type === 'number' || def.type === 'fte' || def.type === 'hours') return Math.round(value * 100) / 100;
  return Math.round(value);
}

function applyCandidateToField(key, def, field, candidate) {
  field.value = candidate.value;
  field.dataset.docKey = key;
  field.dataset.sourceValue = String(candidate.value);
  field.dataset.sourceCitation = candidate.citation;
  field.dataset.sourceConfidence = candidate.confidence;
  field.dataset.sourceLabel = def.label || field.closest('label')?.querySelector('span')?.textContent || key;
  field.dataset.sourceDoc = candidate.docName;
  field.dataset.sourcePage = String(candidate.page || '');
  field.dataset.sourceSnippet = candidate.snippet || '';
  annotateField(field);
  field.dispatchEvent(new Event('input', { bubbles: true }));
}

function buildRecord(key, def, field, candidate) {
  return {
    key,
    label: def.label || field.dataset.sourceLabel || key,
    type: def.type || 'money',
    found: true,
    sourceValue: candidate.value,
    scenarioValue: field.value,
    citation: candidate.citation,
    confidence: candidate.confidence,
    docName: candidate.docName,
    page: candidate.page,
    snippet: candidate.snippet || ''
  };
}

function buildMissingRecord(key, def, field) {
  return {
    key,
    label: def.label || field.closest('label')?.querySelector('span')?.textContent || key,
    type: def.type || 'money',
    found: false,
    sourceValue: '',
    scenarioValue: field ? field.value : '',
    citation: 'No confident match found in uploaded PDFs.',
    confidence: 'Missing',
    docName: '',
    page: '',
    snippet: ''
  };
}

function annotateField(field) {
  const label = field.closest('label.field');
  if (!label) return;
  let note = label.querySelector('.source-note');
  if (!note) {
    note = document.createElement('div');
    note.className = 'source-note';
    label.appendChild(note);
  }
  refreshSourceNote(field);
}

function refreshSourceNote(field) {
  const label = field.closest('label.field');
  if (!label) return;
  const note = label.querySelector('.source-note');
  if (!note || !field.dataset.sourceValue) return;
  const adjusted = isFieldAdjusted(field);
  note.className = `source-note ${adjusted ? 'adjusted' : ''}`.trim();
  note.innerHTML = `<strong>${adjusted ? 'Scenario override' : 'Source value'}:</strong> ${escapeHtml(formatAuditValue(field.dataset.sourceValue, field.dataset.docKey))}<br>${escapeHtml(field.dataset.sourceCitation || '')}<br><button class="secondary mini-button" type="button" data-reset-field="${escapeHtml(field.dataset.docKey)}">Reset to source</button>`;
  const reset = note.querySelector('[data-reset-field]');
  if (reset) reset.addEventListener('click', () => resetFieldToSource(field));
}

function isFieldAdjusted(field) {
  if (!field || !field.dataset || field.dataset.sourceValue === undefined) return false;
  const current = Number(String(field.value || '0').replace(/,/g, ''));
  const source = Number(String(field.dataset.sourceValue || '0').replace(/,/g, ''));
  if (Number.isFinite(current) && Number.isFinite(source)) return Math.abs(current - source) > Math.max(1, Math.abs(source) * 0.0001);
  return String(field.value || '') !== String(field.dataset.sourceValue || '');
}

function resetFieldToSource(field) {
  if (!field || field.dataset.sourceValue === undefined) return;
  field.value = field.dataset.sourceValue;
  field.dispatchEvent(new Event('input', { bubbles: true }));
  refreshSourceNote(field);
  renderSourceReview();
  if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
}

function resetAllSourceValues() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (field && field.dataset.sourceValue !== undefined) resetFieldToSource(field);
  }
  setDocStatus('<strong>Scenario values reset:</strong> all matched fields now equal the extracted source values.', 'good');
}

function clearSourceData() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (!field) continue;
    delete field.dataset.docKey;
    delete field.dataset.sourceValue;
    delete field.dataset.sourceCitation;
    delete field.dataset.sourceConfidence;
    delete field.dataset.sourceLabel;
    delete field.dataset.sourceDoc;
    delete field.dataset.sourcePage;
    delete field.dataset.sourceSnippet;
    const note = field.closest('label.field')?.querySelector('.source-note');
    if (note) note.remove();
  }
  MGT_DOC_STATE.records = {};
  renderSourceReview();
  setDocStatus('<strong>Source data cleared.</strong> Current inputs remain in place as manual scenario values.', 'warn');
}

function renderSourceReview() {
  const container = $('sourceReview');
  if (!container) return;
  const defs = DOCUMENT_FIELD_MAP || {};
  const keys = Object.keys(defs);
  if (!keys.length) {
    container.innerHTML = '<p class="small-note">This calculator relies primarily on service-specific assumptions. Use the editable fields for scenario planning.</p>';
    return;
  }
  const rows = keys.map(key => {
    const def = defs[key];
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const scenario = field ? field.value : record.scenarioValue;
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    const confidenceClass = String(record.confidence || 'Missing').toLowerCase();
    const status = !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value';
    const statusClass = !record.found ? 'missing' : adjusted ? 'adjusted' : 'high';
    return `<tr>
      <td>${escapeHtml(record.label)}</td>
      <td>${record.found ? escapeHtml(formatAuditValue(record.sourceValue, key)) : '<span class="status-pill missing">Not found</span>'}</td>
      <td>${escapeHtml(formatAuditValue(scenario, key))}</td>
      <td><span class="status-pill ${confidenceClass}">${escapeHtml(record.confidence || 'Missing')}</span></td>
      <td><span class="status-pill ${statusClass}">${status}</span></td>
      <td class="citation-cell">${escapeHtml(record.citation || '')}</td>
      <td>${record.found && field ? `<button class="secondary mini-button" type="button" onclick="resetSourceFieldByKey('${escapeHtml(key)}')">Reset</button>` : ''}</td>
    </tr>`;
  }).join('');
  container.innerHTML = `<div class="table-wrap"><table><thead><tr><th>Field</th><th>Source Value</th><th>Scenario Value Used</th><th>Confidence</th><th>Status</th><th>Source Citation</th><th>Action</th></tr></thead><tbody>${rows}</tbody></table></div>`;
}

function resetSourceFieldByKey(key) {
  const def = DOCUMENT_FIELD_MAP[key];
  const field = getFieldEl(key, def);
  resetFieldToSource(field);
}

function formatAuditValue(value, key) {
  const def = (DOCUMENT_FIELD_MAP || {})[key] || {};
  const n = Number(String(value || '0').replace(/,/g, ''));
  if ((def.type || 'money') === 'money' && Number.isFinite(n)) return money(n);
  if (def.type === 'percent' && Number.isFinite(n)) return `${n.toFixed(1)}%`;
  if (def.type === 'year' && Number.isFinite(n)) return String(Math.round(n));
  if (Number.isFinite(n)) return new Intl.NumberFormat('en-US', { maximumFractionDigits: 2 }).format(n);
  return String(value ?? '');
}

function downloadSourceAudit() {
  const defs = DOCUMENT_FIELD_MAP || {};
  const rows = [['Field', 'Source Value', 'Scenario Value Used', 'Confidence', 'Status', 'Citation', 'Source Snippet']];
  for (const [key, def] of Object.entries(defs)) {
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    rows.push([
      record.label,
      record.found ? formatAuditValue(record.sourceValue, key) : '',
      field ? formatAuditValue(field.value, key) : record.scenarioValue,
      record.confidence || 'Missing',
      !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value',
      record.citation || '',
      record.snippet || ''
    ]);
  }
  const csv = rows.map(row => row.map(csvEscape).join(',')).join('\n');
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = 'mgt-user-fee-source-audit.csv';
  document.body.appendChild(link);
  link.click();
  URL.revokeObjectURL(link.href);
  link.remove();
}


function runCalc() {
  const cost = num('cost');
  const revenue = num('revenue');
  const gfSupport = num('gfSupport');
  const policySubsidyRate = pctInput('policySubsidy');
  const subsidyNeed = Math.max(cost - revenue, 0);
  const policyAllowance = cost * policySubsidyRate;
  const avoidable = Math.max(Math.min(gfSupport, subsidyNeed) - policyAllowance, 0);
  const years = Math.max(1, Math.round(num('years')));
  const ci = pctInput('costInflation');
  const rg = pctInput('revenueGrowth');
  let labels = [], subsidy = [], cumulative = 0;
  for (let t = 1; t <= years; t++) {
    const projectedCost = cost * Math.pow(1 + ci, t);
    const projectedRevenue = revenue * Math.pow(1 + rg, t);
    const projectedSubsidy = Math.max(projectedCost - projectedRevenue, 0);
    cumulative += projectedSubsidy;
    labels.push(`Year ${t}`);
    subsidy.push(projectedSubsidy);
  }
  setText('subsidyNeed', money(subsidyNeed));
  setText('policyAllowance', money(policyAllowance));
  setText('avoidableSubsidy', money(avoidable));
  setText('cumulativeExposure', money(cumulative));

  const level = avoidable > cost * .15 ? 'bad' : avoidable > 0 ? 'warn' : 'good';
  setNotice('notice', level, avoidable > 0
    ? `<strong>General Fund pressure:</strong> estimated avoidable annual subsidy is ${money(avoidable)} after applying the policy subsidy target.`
    : `<strong>Policy aligned:</strong> subsidy appears consistent with the stated policy target.`);

  makeChart({
    type: 'line',
    data: { labels, datasets: [{ label: 'Projected Subsidy Need', data: subsidy, borderColor: MGT_COLORS[3], backgroundColor: 'rgba(181,64,150,.16)', fill: true, tension: .25 }] },
    options: { responsive: true, scales: { y: { ticks: { callback: v => money(v) } } } }
  });
}
initCalculator(runCalc);
initDocumentAssistant(runCalc);
    </script>
</body>
</html>

```


## 05_cost_recovery_projection.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MGT | Cost Recovery Projection Calculator</title>
  <style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&family=Roboto+Condensed:wght@400;700&display=swap');
:root {
  --mgt-blue: #000F9E;
  --mgt-medium-blue: #0061C8;
  --mgt-soft-blue: #89B7E8;
  --mgt-purple: #B54096;
  --mgt-grey: #E6E6E6;
  --mgt-ink: #141827;
  --mgt-muted: #5f6675;
  --mgt-card: #ffffff;
  --mgt-bg: #f6f8fc;
  --mgt-good: #0f7b45;
  --mgt-warn: #a16207;
  --mgt-bad: #b42318;
  --radius-xl: 28px;
  --radius-md: 16px;
  --shadow: 0 22px 60px rgba(0, 15, 158, 0.16);
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(137,183,232,.45), transparent 34rem),
    linear-gradient(180deg, #ffffff 0%, var(--mgt-bg) 70%, #eef3ff 100%);
  color: var(--mgt-ink);
  font-family: 'Roboto', Arial, sans-serif;
  min-height: 100vh;
}
.page-shell { width: min(1180px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 42px; }
.hero {
  position: relative;
  overflow: hidden;
  color: #ffffff;
  padding: 32px;
  border-radius: var(--radius-xl);
  background: linear-gradient(135deg, var(--mgt-blue) 0%, var(--mgt-medium-blue) 58%, var(--mgt-purple) 116%);
  box-shadow: var(--shadow);
}
.hero::after {
  content: '';
  position: absolute;
  right: -80px;
  bottom: -100px;
  width: 330px;
  height: 330px;
  border-radius: 55% 45% 55% 45%;
  background: rgba(255,255,255,.12);
  transform: rotate(18deg);
}
.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  margin-bottom: 18px;
  padding: 18px 22px;
  background: #ffffff;
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: 24px;
  box-shadow: 0 14px 34px rgba(20, 24, 39, .07);
}
.brand-lockup {
  display: flex;
  align-items: center;
  gap: 18px;
  min-width: 0;
}
.mgt-logo {
  width: 150px;
  max-width: 38vw;
  height: auto;
  display: block;
  flex: 0 0 auto;
}
.site-tagline {
  border-left: 1px solid rgba(0, 15, 158, .22);
  padding-left: 18px;
  color: var(--mgt-blue);
  line-height: 1.25;
  font-weight: 500;
}
.site-tagline .eyebrow {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  text-transform: uppercase;
  letter-spacing: .08em;
  font-size: 14px;
  color: var(--mgt-muted);
  margin-bottom: 4px;
}

h1 {
  position: relative;
  z-index: 1;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-weight: 700;
  font-size: clamp(38px, 6vw, 70px);
  line-height: .92;
  margin: 0 0 16px;
  max-width: 780px;
}
.hero p { position: relative; z-index: 1; max-width: 820px; font-size: 18px; line-height: 1.55; margin: 0; color: rgba(255,255,255,.88); }
.tool-grid { display: grid; grid-template-columns: minmax(340px, .82fr) minmax(360px, 1fr); gap: 22px; margin-top: 22px; align-items: start; }
.panel {
  background: rgba(255,255,255,.94);
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: var(--radius-xl);
  box-shadow: 0 18px 48px rgba(20, 24, 39, .08);
  padding: 24px;
}
.panel h2, .panel h3 {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  color: var(--mgt-blue);
  line-height: 1;
  margin: 0 0 16px;
}
.panel h2 { font-size: 34px; }
.panel h3 { font-size: 26px; }
.help-text { color: var(--mgt-muted); line-height: 1.45; margin: -4px 0 18px; }
.field-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.field-grid.one { grid-template-columns: 1fr; }
label.field { display: grid; gap: 7px; }
label.field span, .table-label {
  font-size: 13px;
  color: var(--mgt-ink);
  font-weight: 700;
  letter-spacing: .01em;
}
input, select, textarea {
  width: 100%;
  border: 1px solid #d8deee;
  background: #fff;
  color: var(--mgt-ink);
  border-radius: 13px;
  padding: 12px 12px;
  font: 500 15px 'Roboto', Arial, sans-serif;
  outline: none;
  transition: border-color .18s ease, box-shadow .18s ease, transform .18s ease;
}
input:focus, select:focus, textarea:focus { border-color: var(--mgt-medium-blue); box-shadow: 0 0 0 4px rgba(0, 97, 200, .12); }
.btn-row { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 18px; }
button, .button-link {
  appearance: none;
  border: 0;
  border-radius: 999px;
  padding: 12px 18px;
  background: linear-gradient(135deg, var(--mgt-blue), var(--mgt-medium-blue));
  color: #fff;
  font: 700 15px 'Roboto', Arial, sans-serif;
  cursor: pointer;
  box-shadow: 0 12px 22px rgba(0, 15, 158, .22);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
button.secondary, .button-link.secondary { background: #fff; color: var(--mgt-blue); border: 1px solid rgba(0,15,158,.2); box-shadow: none; }
button:hover, .button-link:hover { transform: translateY(-1px); }
.metric-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
.metric {
  min-height: 102px;
  border-radius: 20px;
  padding: 16px;
  background: linear-gradient(180deg, #fff, #f8fbff);
  border: 1px solid rgba(0, 15, 158, .10);
}
.metric span { display: block; color: var(--mgt-muted); font-size: 13px; font-weight: 700; margin-bottom: 8px; }
.metric strong { display: block; font-family: 'Roboto Condensed', Arial, sans-serif; font-size: 34px; line-height: 1; color: var(--mgt-blue); }
.metric.full { grid-column: 1 / -1; }
.notice {
  margin-top: 16px;
  border-radius: 18px;
  padding: 16px;
  border-left: 6px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-ink);
  line-height: 1.45;
}
.notice.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.notice.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.notice.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.notice strong { color: var(--mgt-blue); }
.chart-wrap { margin-top: 18px; min-height: 260px; }
canvas { max-width: 100%; }
.small-note { font-size: 12px; color: var(--mgt-muted); line-height: 1.45; margin-top: 14px; }
.table-wrap { width: 100%; overflow-x: auto; border: 1px solid rgba(0,15,158,.1); border-radius: 18px; }
table { width: 100%; border-collapse: collapse; min-width: 760px; background: #fff; }
th, td { border-bottom: 1px solid #edf1f8; padding: 10px; text-align: left; vertical-align: middle; }
th { color: var(--mgt-blue); font: 700 13px 'Roboto Condensed', Arial, sans-serif; letter-spacing: .06em; text-transform: uppercase; background: #f8fbff; }
td input, td select { min-width: 110px; padding: 9px; border-radius: 10px; }
td:first-child input { min-width: 180px; }
.badge { display: inline-flex; align-items: center; border-radius: 999px; padding: 5px 10px; font-size: 12px; font-weight: 700; background: #edf4ff; color: var(--mgt-blue); }
.badge.good { background: #dcfce7; color: #166534; }
.badge.warn { background: #fef3c7; color: #92400e; }
.badge.bad { background: #fee2e2; color: #991b1b; }
.footer {
  margin-top: 18px;
  color: var(--mgt-muted);
  text-align: center;
  font-size: 12px;
  line-height: 1.5;
}
.footer strong { color: var(--mgt-blue); }
@media (max-width: 900px) {
  .tool-grid { grid-template-columns: 1fr; }
  .field-grid, .metric-grid { grid-template-columns: 1fr; }
  .hero { padding: 26px; }
  .site-header { align-items: flex-start; }
  .brand-lockup { align-items: flex-start; }
  .mgt-logo { width: 128px; max-width: 42vw; }
}
@media (max-width: 620px) {
  .site-header { padding: 16px; }
  .brand-lockup { gap: 14px; }
  .site-tagline { font-size: 14px; padding-left: 14px; }
}
@media print {
  body { background: #fff; }
  .page-shell { width: 100%; padding: 0; }
  .hero, .panel { box-shadow: none; }
  button, .btn-row { display: none; }
}


/* Document import, source citation, and scenario override layer */
.doc-import-card {
  margin: 0 0 22px;
  padding: 18px;
  border: 1px solid rgba(0, 15, 158, .13);
  border-radius: 22px;
  background: linear-gradient(180deg, #ffffff, #f8fbff);
}
.doc-import-card h3 { margin-bottom: 8px; }
.upload-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.file-field input[type="file"] { padding: 10px; background: #ffffff; }
.btn-row.compact { margin-top: 12px; gap: 10px; }
.doc-status {
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 16px;
  background: #f4f8ff;
  border-left: 5px solid var(--mgt-medium-blue);
  color: var(--mgt-ink);
  line-height: 1.45;
}
.doc-status.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.doc-status.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.doc-status.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.source-review { margin-top: 14px; }
.source-review summary {
  cursor: pointer;
  color: var(--mgt-blue);
  font-weight: 700;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-size: 18px;
}
.source-note {
  margin-top: 8px;
  padding: 9px 10px;
  border-radius: 12px;
  border-left: 4px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-muted);
  font-size: 12px;
  line-height: 1.35;
}
.source-note.adjusted { border-left-color: var(--mgt-purple); background: #fff7fd; }
.source-note strong { color: var(--mgt-blue); }
.source-note button, .mini-button {
  margin-top: 8px;
  padding: 7px 10px;
  border-radius: 999px;
  font-size: 12px;
  box-shadow: none;
}
.source-review-table { margin-top: 10px; }
.source-review-table table { min-width: 980px; }
.source-review-table td, .source-review-table th { font-size: 12px; }
.source-review-table .citation-cell { max-width: 340px; line-height: 1.35; }
.status-pill {
  display: inline-flex;
  border-radius: 999px;
  padding: 4px 9px;
  font-size: 11px;
  font-weight: 700;
  background: #edf4ff;
  color: var(--mgt-blue);
  white-space: nowrap;
}
.status-pill.adjusted { background: #fce7f3; color: #9d174d; }
.status-pill.missing { background: #f3f4f6; color: #4b5563; }
.status-pill.high { background: #dcfce7; color: #166534; }
.status-pill.medium { background: #fef3c7; color: #92400e; }
.status-pill.low { background: #fee2e2; color: #991b1b; }
.audit-note { color: var(--mgt-muted); font-size: 12px; line-height: 1.45; margin: 10px 0 0; }
@media (max-width: 900px) { .upload-grid { grid-template-columns: 1fr; } }

</style>
</head>
<body>
  <div class="page-shell">
    <div class="site-header">
      <div class="brand-lockup">
        <img class="mgt-logo" src="data:image/png;base64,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" alt="MGT" />
        <div class="site-tagline">
          <div class="eyebrow">Strategic Financial Planning</div>
          <div>Impacting communities for good.</div>
        </div>
      </div>
    </div>
    <header class="hero">
      <h1>Cost Recovery Projection Calculator</h1>
      <p>Project whether fee revenue will keep pace with cost growth over a multi-year planning horizon.</p>
    </header>

    <main class="tool-grid">
      <section class="panel">
        <h2>Enter projection assumptions</h2>
        
        
        <div class="doc-import-card">
          <h3>Optional Budget / ACFR Import</h3>
          <p class="help-text">Upload PDF versions of a budget and/or ACFR. Extraction runs in the user's browser, pre-fills likely fields, cites source pages, and keeps every input editable for scenario planning.</p>
          <div class="upload-grid">
            <label class="field file-field"><span>Budget PDF(s)</span><input id="budgetFiles" type="file" accept="application/pdf" multiple></label>
            <label class="field file-field"><span>ACFR PDF(s)</span><input id="acfrFiles" type="file" accept="application/pdf" multiple></label>
          </div>
          <div class="btn-row compact">
            <button id="extractDocsBtn" type="button">Extract and Pre-Fill</button>
            <button id="resetSourceBtn" class="secondary" type="button">Reset to Source Values</button>
            <button id="downloadAuditBtn" class="secondary" type="button">Download Source Audit</button>
            <button id="clearSourceBtn" class="secondary" type="button">Clear Source Data</button>
          </div>
          <div id="docStatus" class="doc-status">No document import has been run. Manual entry and scenario overrides are always available.</div>
          <details class="source-review" open>
            <summary>Source values and scenario overrides</summary>
            <div id="sourceReview" class="source-review-table"></div>
            <p class="audit-note">The calculator uses the scenario value in the editable input field. Source values are retained for citation, reset, and audit trail purposes.</p>
          </details>
        </div>
<p class="help-text">Use this when prospects want a simple future-state view using budget or ACFR inputs.</p>
        <div class="field-grid">
          <label class="field"><span>Current recoverable cost ($)</span><input id="cost" type="number" value="4700000" min="0" step="1000"></label>
          <label class="field"><span>Current fee revenue ($)</span><input id="revenue" type="number" value="2850000" min="0" step="1000"></label>
          <label class="field"><span>Annual cost inflation (%)</span><input id="costInflation" type="number" value="4.5" min="-10" max="30" step="0.1"></label>
          <label class="field"><span>Annual fee schedule adjustment (%)</span><input id="feeAdjustment" type="number" value="2.5" min="-10" max="30" step="0.1"></label>
          <label class="field"><span>Annual workload / volume change (%)</span><input id="volumeGrowth" type="number" value="0" min="-30" max="30" step="0.1"></label>
          <label class="field"><span>Target recovery (%)</span><input id="target" type="number" value="80" min="0" max="125" step="1"></label>
          <label class="field"><span>Projection years</span><input id="years" type="number" value="5" min="1" max="20" step="1"></label>
        </div>
    
        <div class="btn-row">
          <button id="runBtn" type="button">Run Calculation</button>
          <button class="secondary" type="button" onclick="window.print()">Print / Save PDF</button>
        </div>
        <p class="small-note">This calculator is a directional estimate only. It is not a fee study, legal opinion, or rate adoption recommendation.</p>
      </section>
      <section class="panel">
        <h2>Results</h2>
        
        <div class="metric-grid">
          <div class="metric"><span>Current recovery</span><strong id="currentRecovery">0%</strong></div>
          <div class="metric"><span>Final-year recovery</span><strong id="finalRecovery">0%</strong></div>
          <div class="metric"><span>Final-year target gap</span><strong id="finalGap">$0</strong></div>
          <div class="metric"><span>Cumulative subsidy exposure</span><strong id="cumulativeSubsidy">$0</strong></div>
        </div>
        <div id="notice" class="notice"></div>
        <div class="chart-wrap"><canvas id="chart"></canvas></div>
    
      </section>
    </main>

    <footer class="footer">
      <strong>MGT</strong> | Estimate-only user fee diagnostic. Copy this standalone HTML file into GitHub Pages as index.html.
    </footer>
  </div>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script>
const $ = (id) => document.getElementById(id);
const MGT_COLORS = ['#000F9E', '#0061C8', '#89B7E8', '#B54096', '#5f6675', '#E6E6E6'];
let mgtChart;
function num(id) {
  const el = $(id);
  if (!el) return 0;
  const raw = String(el.value || '0').replace(/,/g, '').trim();
  const n = Number(raw);
  return Number.isFinite(n) ? n : 0;
}
function money(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(n);
}
function money1(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 1 }).format(n);
}
function pct(value) {
  const n = Number.isFinite(value) ? value : 0;
  return `${(n * 100).toFixed(1)}%`;
}
function pctInput(id) { return num(id) / 100; }
function safeDiv(a, b) { return b ? a / b : 0; }
function setText(id, value) { const el = $(id); if (el) el.textContent = value; }
function setNotice(id, level, html) {
  const el = $(id);
  if (!el) return;
  el.className = `notice ${level || ''}`.trim();
  el.innerHTML = html;
}
function makeChart(config) {
  const canvas = $('chart');
  if (!canvas || !window.Chart) return;
  if (mgtChart) mgtChart.destroy();
  Chart.defaults.font.family = "Roboto, Arial, sans-serif";
  Chart.defaults.color = '#141827';
  mgtChart = new Chart(canvas, config);
}
function getCurrentYear() { return new Date().getFullYear(); }
function initCalculator(run) {
  document.querySelectorAll('input, select, textarea').forEach((el) => {
    el.addEventListener('input', run);
    el.addEventListener('change', run);
  });
  const btn = $('runBtn');
  if (btn) btn.addEventListener('click', run);
  run();
}


const DOCUMENT_FIELD_MAP = {
  "cost": {
    "label": "Current recoverable cost",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "total expenditures",
      "total expenses",
      "operating expenditures",
      "community development",
      "development services"
    ],
    "type": "money",
    "pick": "last"
  },
  "revenue": {
    "label": "Current fee revenue",
    "source": [
      "acfr",
      "budget"
    ],
    "preferredSource": "acfr",
    "type": "money",
    "components": [
      {
        "label": "Charges for services",
        "terms": [
          "charges for services",
          "charges services"
        ]
      },
      {
        "label": "Licenses and permits",
        "terms": [
          "licenses and permits",
          "permits and licenses"
        ]
      }
    ],
    "pick": "first"
  }
};


const MGT_DOC_STATE = { records: {}, run: null, importedAt: null };

function initDocumentAssistant(run) {
  MGT_DOC_STATE.run = run;
  setupPdfJsWorker();
  const extractBtn = $('extractDocsBtn');
  const resetBtn = $('resetSourceBtn');
  const clearBtn = $('clearSourceBtn');
  const auditBtn = $('downloadAuditBtn');
  if (extractBtn) extractBtn.addEventListener('click', extractDocumentsAndPopulate);
  if (resetBtn) resetBtn.addEventListener('click', resetAllSourceValues);
  if (clearBtn) clearBtn.addEventListener('click', clearSourceData);
  if (auditBtn) auditBtn.addEventListener('click', downloadSourceAudit);
  document.addEventListener('input', (event) => {
    const el = event.target;
    if (el && el.dataset && el.dataset.docKey) {
      refreshSourceNote(el);
      renderSourceReview();
    }
  }, true);
  renderSourceReview();
}

function setupPdfJsWorker() {
  if (window.pdfjsLib && window.pdfjsLib.GlobalWorkerOptions) {
    window.pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
  }
}

function setDocStatus(html, level = '') {
  const el = $('docStatus');
  if (!el) return;
  el.className = `doc-status ${level}`.trim();
  el.innerHTML = html;
}

function getFieldEl(key, def) {
  if (def && def.selector) return document.querySelector(def.selector);
  return $(def && def.id ? def.id : key);
}

function normalizeText(text) {
  return String(text || '').toLowerCase().replace(/&/g, ' and ').replace(/[^a-z0-9%$.,()\-\s]/g, ' ').replace(/\s+/g, ' ').trim();
}

function escapeHtml(value) {
  return String(value ?? '').replace(/[&<>'"]/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;' }[ch]));
}

function csvEscape(value) {
  const s = String(value ?? '');
  return /[",\n]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
}

async function extractDocumentsAndPopulate() {
  if (!window.pdfjsLib) {
    setDocStatus('<strong>PDF parser unavailable:</strong> PDF.js did not load. Check the browser connection or CDN policy.', 'bad');
    return;
  }
  const budgetFiles = [...(($('budgetFiles') || {}).files || [])].map(file => ({ file, docType: 'budget' }));
  const acfrFiles = [...(($('acfrFiles') || {}).files || [])].map(file => ({ file, docType: 'acfr' }));
  const files = [...budgetFiles, ...acfrFiles];
  if (!files.length) {
    setDocStatus('<strong>No files selected.</strong> Upload at least one Budget or ACFR PDF, or keep using manual scenario inputs.', 'warn');
    return;
  }
  if (!Object.keys(DOCUMENT_FIELD_MAP || {}).length) {
    setDocStatus('<strong>No document-mapped fields on this calculator.</strong> Use manual inputs for service-level assumptions and scenarios.', 'warn');
    return;
  }
  try {
    setDocStatus(`<strong>Reading ${files.length} PDF file(s)...</strong> This may take a minute for large ACFR or budget books.`);
    const docs = [];
    for (const item of files) {
      docs.push(await extractPdfFile(item.file, item.docType));
    }
    const records = {};
    let matched = 0;
    for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
      const field = getFieldEl(key, def);
      if (!field) continue;
      const candidate = findBestCandidate(docs, def);
      if (candidate) {
        applyCandidateToField(key, def, field, candidate);
        records[key] = buildRecord(key, def, field, candidate);
        matched += 1;
      } else {
        records[key] = buildMissingRecord(key, def, field);
      }
    }
    MGT_DOC_STATE.records = records;
    MGT_DOC_STATE.importedAt = new Date().toISOString();
    renderSourceReview();
    if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
    setDocStatus(`<strong>Extraction complete:</strong> ${matched} of ${Object.keys(records).length} mapped field(s) were pre-filled. Review the source table and override scenario values as needed.`, matched ? 'good' : 'warn');
  } catch (error) {
    console.error(error);
    setDocStatus(`<strong>Extraction failed:</strong> ${escapeHtml(error.message || error)}. Manual entry still works.`, 'bad');
  }
}

async function extractPdfFile(file, docType) {
  const data = await file.arrayBuffer();
  const pdf = await window.pdfjsLib.getDocument({ data }).promise;
  const pages = [];
  for (let pageNumber = 1; pageNumber <= pdf.numPages; pageNumber += 1) {
    const page = await pdf.getPage(pageNumber);
    const content = await page.getTextContent();
    const lines = groupTextIntoLines(content.items || []);
    pages.push({ docName: file.name, docType, pageNumber, lines, text: lines.join('\n') });
  }
  return { docName: file.name, docType, pages };
}

function groupTextIntoLines(items) {
  const points = items
    .filter(item => String(item.str || '').trim())
    .map(item => ({ str: String(item.str).trim(), x: Number(item.transform && item.transform[4]) || 0, y: Number(item.transform && item.transform[5]) || 0 }))
    .sort((a, b) => Math.abs(b.y - a.y) > 3 ? b.y - a.y : a.x - b.x);
  const rows = [];
  for (const point of points) {
    let row = rows.find(r => Math.abs(r.y - point.y) <= 3);
    if (!row) {
      row = { y: point.y, items: [] };
      rows.push(row);
    }
    row.items.push(point);
  }
  return rows
    .sort((a, b) => b.y - a.y)
    .map(row => row.items.sort((a, b) => a.x - b.x).map(item => item.str).join(' ').replace(/\s+/g, ' ').trim())
    .filter(Boolean);
}

function findBestCandidate(docs, def) {
  if (def.components && def.components.length) return findCompositeCandidate(docs, def);
  return findSingleCandidate(docs, def);
}

function findCompositeCandidate(docs, def) {
  const pieces = [];
  const used = new Set();
  for (const component of def.components) {
    const candidate = findSingleCandidate(docs, { ...def, ...component, components: null });
    if (!candidate) continue;
    const key = `${candidate.docName}|${candidate.page}|${candidate.lineIndex}|${candidate.value}`;
    if (used.has(key)) continue;
    used.add(key);
    candidate.componentLabel = component.label || component.terms?.[0] || def.label;
    pieces.push(candidate);
  }
  if (!pieces.length) return null;
  const value = pieces.reduce((sum, item) => sum + item.value, 0);
  const confidence = pieces.length >= 2 && pieces.every(p => p.confidence === 'High') ? 'High' : pieces.some(p => p.confidence === 'Low') ? 'Low' : 'Medium';
  return {
    value,
    confidence,
    docName: pieces.map(p => p.docName).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    docType: pieces.map(p => p.docType).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    page: pieces.map(p => p.page).join(', '),
    lineIndex: -1,
    matchedTerm: pieces.map(p => p.componentLabel).join(' + '),
    snippet: pieces.map(p => `${p.componentLabel}: ${p.snippet}`).join(' | '),
    citation: pieces.map(p => `${p.componentLabel}: ${p.citation}`).join('; '),
    pieces
  };
}

function findSingleCandidate(docs, def) {
  const candidates = [];
  const allowedSources = (def.source || ['budget', 'acfr']).map(s => String(s).toLowerCase());
  const preferredSource = String(def.preferredSource || '').toLowerCase();
  const terms = (def.terms || []).map(normalizeText).filter(Boolean);
  if (!terms.length) return null;
  for (const doc of docs) {
    if (!allowedSources.includes(String(doc.docType).toLowerCase())) continue;
    for (const page of doc.pages) {
      for (let i = 0; i < page.lines.length; i += 1) {
        const line = page.lines[i];
        const normLine = normalizeText(line);
        const matchedTerm = terms.find(term => normLine.includes(term));
        if (!matchedTerm) continue;
        const contextLines = page.lines.slice(Math.max(0, i - 1), Math.min(page.lines.length, i + 3));
        const lineOnlyValues = extractValuesByType(line, def);
        const contextValues = lineOnlyValues.length ? lineOnlyValues : extractValuesByType(contextLines.join(' '), def);
        if (!contextValues.length) continue;
        const value = selectCandidateValue(contextValues, def, doc.docType);
        if (value === null || value === undefined || Number.isNaN(value)) continue;
        if (typeof def.min === 'number' && value < def.min) continue;
        if (typeof def.max === 'number' && value > def.max) continue;
        const confidence = lineOnlyValues.length ? 'High' : 'Medium';
        let score = 50 + matchedTerm.length;
        if (lineOnlyValues.length) score += 20;
        if (preferredSource && preferredSource === doc.docType) score += 18;
        if (!preferredSource && doc.docType === 'budget') score += 4;
        if (def.type === 'money' || !def.type) score += Math.min(Math.abs(value) / 1000000, 12);
        candidates.push({
          value: roundCandidateValue(value, def),
          confidence,
          score,
          docName: doc.docName,
          docType: doc.docType,
          page: page.pageNumber,
          lineIndex: i + 1,
          matchedTerm,
          snippet: contextLines.join(' ').slice(0, 420),
          citation: `${doc.docName}, p. ${page.pageNumber}, near "${line.slice(0, 140)}"`
        });
      }
    }
  }
  if (!candidates.length) return null;
  return candidates.sort((a, b) => b.score - a.score)[0];
}

function extractValuesByType(text, def) {
  const type = def.type || 'money';
  if (type === 'year') return extractYears(text, def);
  if (type === 'percent') return extractPercents(text, def);
  if (type === 'number' || type === 'fte' || type === 'hours') return extractPlainNumbers(text, def);
  return extractMoneyAmounts(text, def);
}

function extractMoneyAmounts(text, def = {}) {
  const regex = /(\(\s*\$?\s*\d{1,3}(?:,\d{3})+(?:\.\d+)?\s*\)|-?\$\s*\d+(?:,\d{3})*(?:\.\d+)?|-?\d{1,3}(?:,\d{3})+(?:\.\d+)?)/g;
  const matches = String(text || '').match(regex) || [];
  const min = typeof def.min === 'number' ? def.min : 1000;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(token => {
    const negative = /\(/.test(token) || /^\s*-/.test(token);
    const n = Number(token.replace(/[^0-9.]/g, ''));
    return negative ? -n : n;
  }).filter(n => Number.isFinite(n) && Math.abs(n) >= min && Math.abs(n) <= max);
}

function extractYears(text, def = {}) {
  const current = getCurrentYear();
  const min = typeof def.min === 'number' ? def.min : 1990;
  const max = typeof def.max === 'number' ? def.max : current + 1;
  const matches = String(text || '').match(/\b(?:19|20)\d{2}\b/g) || [];
  return [...new Set(matches.map(Number))].filter(n => n >= min && n <= max);
}

function extractPercents(text, def = {}) {
  const matches = String(text || '').match(/-?\d{1,3}(?:\.\d+)?\s*%/g) || [];
  const min = typeof def.min === 'number' ? def.min : -100;
  const max = typeof def.max === 'number' ? def.max : 300;
  return matches.map(token => Number(token.replace(/[^0-9.-]/g, ''))).filter(n => Number.isFinite(n) && n >= min && n <= max);
}

function extractPlainNumbers(text, def = {}) {
  const matches = String(text || '').match(/\b-?\d{1,6}(?:\.\d+)?\b/g) || [];
  const min = typeof def.min === 'number' ? def.min : 0;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(Number).filter(n => Number.isFinite(n) && n >= min && n <= max && (n < 1900 || n > 2100));
}

function selectCandidateValue(values, def, docType) {
  if (!values.length) return null;
  if (def.pick === 'largest') return values.slice().sort((a, b) => Math.abs(b) - Math.abs(a))[0];
  if (def.pick === 'smallest') return values.slice().sort((a, b) => Math.abs(a) - Math.abs(b))[0];
  if (def.pick === 'first') return values[0];
  if (def.pick === 'latestYear') return values.slice().sort((a, b) => b - a)[0];
  if (def.pick === 'earliestYear') return values.slice().sort((a, b) => a - b)[0];
  if ((def.type || 'money') === 'year') return values.slice().sort((a, b) => b - a)[0];
  if (docType === 'acfr') return values[0];
  return values[values.length - 1];
}

function roundCandidateValue(value, def) {
  if (def.type === 'percent') return Math.round(value * 10) / 10;
  if (def.type === 'number' || def.type === 'fte' || def.type === 'hours') return Math.round(value * 100) / 100;
  return Math.round(value);
}

function applyCandidateToField(key, def, field, candidate) {
  field.value = candidate.value;
  field.dataset.docKey = key;
  field.dataset.sourceValue = String(candidate.value);
  field.dataset.sourceCitation = candidate.citation;
  field.dataset.sourceConfidence = candidate.confidence;
  field.dataset.sourceLabel = def.label || field.closest('label')?.querySelector('span')?.textContent || key;
  field.dataset.sourceDoc = candidate.docName;
  field.dataset.sourcePage = String(candidate.page || '');
  field.dataset.sourceSnippet = candidate.snippet || '';
  annotateField(field);
  field.dispatchEvent(new Event('input', { bubbles: true }));
}

function buildRecord(key, def, field, candidate) {
  return {
    key,
    label: def.label || field.dataset.sourceLabel || key,
    type: def.type || 'money',
    found: true,
    sourceValue: candidate.value,
    scenarioValue: field.value,
    citation: candidate.citation,
    confidence: candidate.confidence,
    docName: candidate.docName,
    page: candidate.page,
    snippet: candidate.snippet || ''
  };
}

function buildMissingRecord(key, def, field) {
  return {
    key,
    label: def.label || field.closest('label')?.querySelector('span')?.textContent || key,
    type: def.type || 'money',
    found: false,
    sourceValue: '',
    scenarioValue: field ? field.value : '',
    citation: 'No confident match found in uploaded PDFs.',
    confidence: 'Missing',
    docName: '',
    page: '',
    snippet: ''
  };
}

function annotateField(field) {
  const label = field.closest('label.field');
  if (!label) return;
  let note = label.querySelector('.source-note');
  if (!note) {
    note = document.createElement('div');
    note.className = 'source-note';
    label.appendChild(note);
  }
  refreshSourceNote(field);
}

function refreshSourceNote(field) {
  const label = field.closest('label.field');
  if (!label) return;
  const note = label.querySelector('.source-note');
  if (!note || !field.dataset.sourceValue) return;
  const adjusted = isFieldAdjusted(field);
  note.className = `source-note ${adjusted ? 'adjusted' : ''}`.trim();
  note.innerHTML = `<strong>${adjusted ? 'Scenario override' : 'Source value'}:</strong> ${escapeHtml(formatAuditValue(field.dataset.sourceValue, field.dataset.docKey))}<br>${escapeHtml(field.dataset.sourceCitation || '')}<br><button class="secondary mini-button" type="button" data-reset-field="${escapeHtml(field.dataset.docKey)}">Reset to source</button>`;
  const reset = note.querySelector('[data-reset-field]');
  if (reset) reset.addEventListener('click', () => resetFieldToSource(field));
}

function isFieldAdjusted(field) {
  if (!field || !field.dataset || field.dataset.sourceValue === undefined) return false;
  const current = Number(String(field.value || '0').replace(/,/g, ''));
  const source = Number(String(field.dataset.sourceValue || '0').replace(/,/g, ''));
  if (Number.isFinite(current) && Number.isFinite(source)) return Math.abs(current - source) > Math.max(1, Math.abs(source) * 0.0001);
  return String(field.value || '') !== String(field.dataset.sourceValue || '');
}

function resetFieldToSource(field) {
  if (!field || field.dataset.sourceValue === undefined) return;
  field.value = field.dataset.sourceValue;
  field.dispatchEvent(new Event('input', { bubbles: true }));
  refreshSourceNote(field);
  renderSourceReview();
  if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
}

function resetAllSourceValues() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (field && field.dataset.sourceValue !== undefined) resetFieldToSource(field);
  }
  setDocStatus('<strong>Scenario values reset:</strong> all matched fields now equal the extracted source values.', 'good');
}

function clearSourceData() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (!field) continue;
    delete field.dataset.docKey;
    delete field.dataset.sourceValue;
    delete field.dataset.sourceCitation;
    delete field.dataset.sourceConfidence;
    delete field.dataset.sourceLabel;
    delete field.dataset.sourceDoc;
    delete field.dataset.sourcePage;
    delete field.dataset.sourceSnippet;
    const note = field.closest('label.field')?.querySelector('.source-note');
    if (note) note.remove();
  }
  MGT_DOC_STATE.records = {};
  renderSourceReview();
  setDocStatus('<strong>Source data cleared.</strong> Current inputs remain in place as manual scenario values.', 'warn');
}

function renderSourceReview() {
  const container = $('sourceReview');
  if (!container) return;
  const defs = DOCUMENT_FIELD_MAP || {};
  const keys = Object.keys(defs);
  if (!keys.length) {
    container.innerHTML = '<p class="small-note">This calculator relies primarily on service-specific assumptions. Use the editable fields for scenario planning.</p>';
    return;
  }
  const rows = keys.map(key => {
    const def = defs[key];
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const scenario = field ? field.value : record.scenarioValue;
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    const confidenceClass = String(record.confidence || 'Missing').toLowerCase();
    const status = !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value';
    const statusClass = !record.found ? 'missing' : adjusted ? 'adjusted' : 'high';
    return `<tr>
      <td>${escapeHtml(record.label)}</td>
      <td>${record.found ? escapeHtml(formatAuditValue(record.sourceValue, key)) : '<span class="status-pill missing">Not found</span>'}</td>
      <td>${escapeHtml(formatAuditValue(scenario, key))}</td>
      <td><span class="status-pill ${confidenceClass}">${escapeHtml(record.confidence || 'Missing')}</span></td>
      <td><span class="status-pill ${statusClass}">${status}</span></td>
      <td class="citation-cell">${escapeHtml(record.citation || '')}</td>
      <td>${record.found && field ? `<button class="secondary mini-button" type="button" onclick="resetSourceFieldByKey('${escapeHtml(key)}')">Reset</button>` : ''}</td>
    </tr>`;
  }).join('');
  container.innerHTML = `<div class="table-wrap"><table><thead><tr><th>Field</th><th>Source Value</th><th>Scenario Value Used</th><th>Confidence</th><th>Status</th><th>Source Citation</th><th>Action</th></tr></thead><tbody>${rows}</tbody></table></div>`;
}

function resetSourceFieldByKey(key) {
  const def = DOCUMENT_FIELD_MAP[key];
  const field = getFieldEl(key, def);
  resetFieldToSource(field);
}

function formatAuditValue(value, key) {
  const def = (DOCUMENT_FIELD_MAP || {})[key] || {};
  const n = Number(String(value || '0').replace(/,/g, ''));
  if ((def.type || 'money') === 'money' && Number.isFinite(n)) return money(n);
  if (def.type === 'percent' && Number.isFinite(n)) return `${n.toFixed(1)}%`;
  if (def.type === 'year' && Number.isFinite(n)) return String(Math.round(n));
  if (Number.isFinite(n)) return new Intl.NumberFormat('en-US', { maximumFractionDigits: 2 }).format(n);
  return String(value ?? '');
}

function downloadSourceAudit() {
  const defs = DOCUMENT_FIELD_MAP || {};
  const rows = [['Field', 'Source Value', 'Scenario Value Used', 'Confidence', 'Status', 'Citation', 'Source Snippet']];
  for (const [key, def] of Object.entries(defs)) {
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    rows.push([
      record.label,
      record.found ? formatAuditValue(record.sourceValue, key) : '',
      field ? formatAuditValue(field.value, key) : record.scenarioValue,
      record.confidence || 'Missing',
      !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value',
      record.citation || '',
      record.snippet || ''
    ]);
  }
  const csv = rows.map(row => row.map(csvEscape).join(',')).join('\n');
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = 'mgt-user-fee-source-audit.csv';
  document.body.appendChild(link);
  link.click();
  URL.revokeObjectURL(link.href);
  link.remove();
}


function runCalc() {
  const baseCost = num('cost');
  const baseRevenue = num('revenue');
  const ci = pctInput('costInflation');
  const fa = pctInput('feeAdjustment');
  const vg = pctInput('volumeGrowth');
  const target = pctInput('target');
  const years = Math.max(1, Math.round(num('years')));
  const labels = ['Current'];
  const costs = [baseCost];
  const revenues = [baseRevenue];
  const recoveries = [safeDiv(baseRevenue, baseCost) * 100];
  let cumulativeSubsidy = Math.max(baseCost * target - baseRevenue, 0);
  for (let t = 1; t <= years; t++) {
    const cost = baseCost * Math.pow(1 + ci, t);
    const revenue = baseRevenue * Math.pow(1 + fa, t) * Math.pow(1 + vg, t);
    labels.push(`Year ${t}`);
    costs.push(cost);
    revenues.push(revenue);
    recoveries.push(safeDiv(revenue, cost) * 100);
    cumulativeSubsidy += Math.max(cost * target - revenue, 0);
  }
  const finalCost = costs[costs.length - 1];
  const finalRevenue = revenues[revenues.length - 1];
  const finalRecovery = safeDiv(finalRevenue, finalCost);
  const finalGap = Math.max(finalCost * target - finalRevenue, 0);

  setText('currentRecovery', pct(safeDiv(baseRevenue, baseCost)));
  setText('finalRecovery', pct(finalRecovery));
  setText('finalGap', money(finalGap));
  setText('cumulativeSubsidy', money(cumulativeSubsidy));

  const level = finalRecovery >= target ? 'good' : finalRecovery < safeDiv(baseRevenue, baseCost) ? 'bad' : 'warn';
  setNotice('notice', level, finalRecovery >= target
    ? `<strong>Projection holds:</strong> fee revenue reaches the ${pct(target)} target by the final year.`
    : `<strong>Structural gap:</strong> by the final year, projected revenue is ${money(finalGap)} below the ${pct(target)} recovery target.`);

  makeChart({
    type: 'line',
    data: {
      labels,
      datasets: [
        { label: 'Recoverable Cost', data: costs, borderColor: MGT_COLORS[0], backgroundColor: 'rgba(0,15,158,.08)', tension: .25, yAxisID: 'y' },
        { label: 'Fee Revenue', data: revenues, borderColor: MGT_COLORS[1], backgroundColor: 'rgba(0,97,200,.08)', tension: .25, yAxisID: 'y' },
        { label: 'Recovery %', data: recoveries, borderColor: MGT_COLORS[3], backgroundColor: 'rgba(181,64,150,.10)', tension: .25, yAxisID: 'y1' }
      ]
    },
    options: { responsive: true, scales: { y: { position: 'left', ticks: { callback: v => money(v) } }, y1: { position: 'right', grid: { drawOnChartArea: false }, ticks: { callback: v => `${v}%` } } } }
  });
}
initCalculator(runCalc);
initDocumentAssistant(runCalc);
    </script>
</body>
</html>

```


## 06_cpi_only_adjustment_risk.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MGT | CPI-Only Adjustment Risk Calculator</title>
  <style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&family=Roboto+Condensed:wght@400;700&display=swap');
:root {
  --mgt-blue: #000F9E;
  --mgt-medium-blue: #0061C8;
  --mgt-soft-blue: #89B7E8;
  --mgt-purple: #B54096;
  --mgt-grey: #E6E6E6;
  --mgt-ink: #141827;
  --mgt-muted: #5f6675;
  --mgt-card: #ffffff;
  --mgt-bg: #f6f8fc;
  --mgt-good: #0f7b45;
  --mgt-warn: #a16207;
  --mgt-bad: #b42318;
  --radius-xl: 28px;
  --radius-md: 16px;
  --shadow: 0 22px 60px rgba(0, 15, 158, 0.16);
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(137,183,232,.45), transparent 34rem),
    linear-gradient(180deg, #ffffff 0%, var(--mgt-bg) 70%, #eef3ff 100%);
  color: var(--mgt-ink);
  font-family: 'Roboto', Arial, sans-serif;
  min-height: 100vh;
}
.page-shell { width: min(1180px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 42px; }
.hero {
  position: relative;
  overflow: hidden;
  color: #ffffff;
  padding: 32px;
  border-radius: var(--radius-xl);
  background: linear-gradient(135deg, var(--mgt-blue) 0%, var(--mgt-medium-blue) 58%, var(--mgt-purple) 116%);
  box-shadow: var(--shadow);
}
.hero::after {
  content: '';
  position: absolute;
  right: -80px;
  bottom: -100px;
  width: 330px;
  height: 330px;
  border-radius: 55% 45% 55% 45%;
  background: rgba(255,255,255,.12);
  transform: rotate(18deg);
}
.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  margin-bottom: 18px;
  padding: 18px 22px;
  background: #ffffff;
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: 24px;
  box-shadow: 0 14px 34px rgba(20, 24, 39, .07);
}
.brand-lockup {
  display: flex;
  align-items: center;
  gap: 18px;
  min-width: 0;
}
.mgt-logo {
  width: 150px;
  max-width: 38vw;
  height: auto;
  display: block;
  flex: 0 0 auto;
}
.site-tagline {
  border-left: 1px solid rgba(0, 15, 158, .22);
  padding-left: 18px;
  color: var(--mgt-blue);
  line-height: 1.25;
  font-weight: 500;
}
.site-tagline .eyebrow {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  text-transform: uppercase;
  letter-spacing: .08em;
  font-size: 14px;
  color: var(--mgt-muted);
  margin-bottom: 4px;
}

h1 {
  position: relative;
  z-index: 1;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-weight: 700;
  font-size: clamp(38px, 6vw, 70px);
  line-height: .92;
  margin: 0 0 16px;
  max-width: 780px;
}
.hero p { position: relative; z-index: 1; max-width: 820px; font-size: 18px; line-height: 1.55; margin: 0; color: rgba(255,255,255,.88); }
.tool-grid { display: grid; grid-template-columns: minmax(340px, .82fr) minmax(360px, 1fr); gap: 22px; margin-top: 22px; align-items: start; }
.panel {
  background: rgba(255,255,255,.94);
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: var(--radius-xl);
  box-shadow: 0 18px 48px rgba(20, 24, 39, .08);
  padding: 24px;
}
.panel h2, .panel h3 {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  color: var(--mgt-blue);
  line-height: 1;
  margin: 0 0 16px;
}
.panel h2 { font-size: 34px; }
.panel h3 { font-size: 26px; }
.help-text { color: var(--mgt-muted); line-height: 1.45; margin: -4px 0 18px; }
.field-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.field-grid.one { grid-template-columns: 1fr; }
label.field { display: grid; gap: 7px; }
label.field span, .table-label {
  font-size: 13px;
  color: var(--mgt-ink);
  font-weight: 700;
  letter-spacing: .01em;
}
input, select, textarea {
  width: 100%;
  border: 1px solid #d8deee;
  background: #fff;
  color: var(--mgt-ink);
  border-radius: 13px;
  padding: 12px 12px;
  font: 500 15px 'Roboto', Arial, sans-serif;
  outline: none;
  transition: border-color .18s ease, box-shadow .18s ease, transform .18s ease;
}
input:focus, select:focus, textarea:focus { border-color: var(--mgt-medium-blue); box-shadow: 0 0 0 4px rgba(0, 97, 200, .12); }
.btn-row { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 18px; }
button, .button-link {
  appearance: none;
  border: 0;
  border-radius: 999px;
  padding: 12px 18px;
  background: linear-gradient(135deg, var(--mgt-blue), var(--mgt-medium-blue));
  color: #fff;
  font: 700 15px 'Roboto', Arial, sans-serif;
  cursor: pointer;
  box-shadow: 0 12px 22px rgba(0, 15, 158, .22);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
button.secondary, .button-link.secondary { background: #fff; color: var(--mgt-blue); border: 1px solid rgba(0,15,158,.2); box-shadow: none; }
button:hover, .button-link:hover { transform: translateY(-1px); }
.metric-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
.metric {
  min-height: 102px;
  border-radius: 20px;
  padding: 16px;
  background: linear-gradient(180deg, #fff, #f8fbff);
  border: 1px solid rgba(0, 15, 158, .10);
}
.metric span { display: block; color: var(--mgt-muted); font-size: 13px; font-weight: 700; margin-bottom: 8px; }
.metric strong { display: block; font-family: 'Roboto Condensed', Arial, sans-serif; font-size: 34px; line-height: 1; color: var(--mgt-blue); }
.metric.full { grid-column: 1 / -1; }
.notice {
  margin-top: 16px;
  border-radius: 18px;
  padding: 16px;
  border-left: 6px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-ink);
  line-height: 1.45;
}
.notice.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.notice.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.notice.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.notice strong { color: var(--mgt-blue); }
.chart-wrap { margin-top: 18px; min-height: 260px; }
canvas { max-width: 100%; }
.small-note { font-size: 12px; color: var(--mgt-muted); line-height: 1.45; margin-top: 14px; }
.table-wrap { width: 100%; overflow-x: auto; border: 1px solid rgba(0,15,158,.1); border-radius: 18px; }
table { width: 100%; border-collapse: collapse; min-width: 760px; background: #fff; }
th, td { border-bottom: 1px solid #edf1f8; padding: 10px; text-align: left; vertical-align: middle; }
th { color: var(--mgt-blue); font: 700 13px 'Roboto Condensed', Arial, sans-serif; letter-spacing: .06em; text-transform: uppercase; background: #f8fbff; }
td input, td select { min-width: 110px; padding: 9px; border-radius: 10px; }
td:first-child input { min-width: 180px; }
.badge { display: inline-flex; align-items: center; border-radius: 999px; padding: 5px 10px; font-size: 12px; font-weight: 700; background: #edf4ff; color: var(--mgt-blue); }
.badge.good { background: #dcfce7; color: #166534; }
.badge.warn { background: #fef3c7; color: #92400e; }
.badge.bad { background: #fee2e2; color: #991b1b; }
.footer {
  margin-top: 18px;
  color: var(--mgt-muted);
  text-align: center;
  font-size: 12px;
  line-height: 1.5;
}
.footer strong { color: var(--mgt-blue); }
@media (max-width: 900px) {
  .tool-grid { grid-template-columns: 1fr; }
  .field-grid, .metric-grid { grid-template-columns: 1fr; }
  .hero { padding: 26px; }
  .site-header { align-items: flex-start; }
  .brand-lockup { align-items: flex-start; }
  .mgt-logo { width: 128px; max-width: 42vw; }
}
@media (max-width: 620px) {
  .site-header { padding: 16px; }
  .brand-lockup { gap: 14px; }
  .site-tagline { font-size: 14px; padding-left: 14px; }
}
@media print {
  body { background: #fff; }
  .page-shell { width: 100%; padding: 0; }
  .hero, .panel { box-shadow: none; }
  button, .btn-row { display: none; }
}


/* Document import, source citation, and scenario override layer */
.doc-import-card {
  margin: 0 0 22px;
  padding: 18px;
  border: 1px solid rgba(0, 15, 158, .13);
  border-radius: 22px;
  background: linear-gradient(180deg, #ffffff, #f8fbff);
}
.doc-import-card h3 { margin-bottom: 8px; }
.upload-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.file-field input[type="file"] { padding: 10px; background: #ffffff; }
.btn-row.compact { margin-top: 12px; gap: 10px; }
.doc-status {
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 16px;
  background: #f4f8ff;
  border-left: 5px solid var(--mgt-medium-blue);
  color: var(--mgt-ink);
  line-height: 1.45;
}
.doc-status.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.doc-status.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.doc-status.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.source-review { margin-top: 14px; }
.source-review summary {
  cursor: pointer;
  color: var(--mgt-blue);
  font-weight: 700;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-size: 18px;
}
.source-note {
  margin-top: 8px;
  padding: 9px 10px;
  border-radius: 12px;
  border-left: 4px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-muted);
  font-size: 12px;
  line-height: 1.35;
}
.source-note.adjusted { border-left-color: var(--mgt-purple); background: #fff7fd; }
.source-note strong { color: var(--mgt-blue); }
.source-note button, .mini-button {
  margin-top: 8px;
  padding: 7px 10px;
  border-radius: 999px;
  font-size: 12px;
  box-shadow: none;
}
.source-review-table { margin-top: 10px; }
.source-review-table table { min-width: 980px; }
.source-review-table td, .source-review-table th { font-size: 12px; }
.source-review-table .citation-cell { max-width: 340px; line-height: 1.35; }
.status-pill {
  display: inline-flex;
  border-radius: 999px;
  padding: 4px 9px;
  font-size: 11px;
  font-weight: 700;
  background: #edf4ff;
  color: var(--mgt-blue);
  white-space: nowrap;
}
.status-pill.adjusted { background: #fce7f3; color: #9d174d; }
.status-pill.missing { background: #f3f4f6; color: #4b5563; }
.status-pill.high { background: #dcfce7; color: #166534; }
.status-pill.medium { background: #fef3c7; color: #92400e; }
.status-pill.low { background: #fee2e2; color: #991b1b; }
.audit-note { color: var(--mgt-muted); font-size: 12px; line-height: 1.45; margin: 10px 0 0; }
@media (max-width: 900px) { .upload-grid { grid-template-columns: 1fr; } }

</style>
</head>
<body>
  <div class="page-shell">
    <div class="site-header">
      <div class="brand-lockup">
        <img class="mgt-logo" src="data:image/png;base64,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" alt="MGT" />
        <div class="site-tagline">
          <div class="eyebrow">Strategic Financial Planning</div>
          <div>Impacting communities for good.</div>
        </div>
      </div>
    </div>
    <header class="hero">
      <h1>CPI-Only Adjustment Risk Calculator</h1>
      <p>Estimate the gap created when fees only receive CPI adjustments while actual service costs grow faster.</p>
    </header>

    <main class="tool-grid">
      <section class="panel">
        <h2>Enter last study and escalation assumptions</h2>
        
        
        <div class="doc-import-card">
          <h3>Optional Budget / ACFR Import</h3>
          <p class="help-text">Upload PDF versions of a budget and/or ACFR. Extraction runs in the user's browser, pre-fills likely fields, cites source pages, and keeps every input editable for scenario planning.</p>
          <div class="upload-grid">
            <label class="field file-field"><span>Budget PDF(s)</span><input id="budgetFiles" type="file" accept="application/pdf" multiple></label>
            <label class="field file-field"><span>ACFR PDF(s)</span><input id="acfrFiles" type="file" accept="application/pdf" multiple></label>
          </div>
          <div class="btn-row compact">
            <button id="extractDocsBtn" type="button">Extract and Pre-Fill</button>
            <button id="resetSourceBtn" class="secondary" type="button">Reset to Source Values</button>
            <button id="downloadAuditBtn" class="secondary" type="button">Download Source Audit</button>
            <button id="clearSourceBtn" class="secondary" type="button">Clear Source Data</button>
          </div>
          <div id="docStatus" class="doc-status">No document import has been run. Manual entry and scenario overrides are always available.</div>
          <details class="source-review" open>
            <summary>Source values and scenario overrides</summary>
            <div id="sourceReview" class="source-review-table"></div>
            <p class="audit-note">The calculator uses the scenario value in the editable input field. Source values are retained for citation, reset, and audit trail purposes.</p>
          </details>
        </div>
<p class="help-text">CPI can maintain a fee schedule between studies. It cannot fix a stale or structurally wrong fee schedule.</p>
        <div class="field-grid">
          <label class="field"><span>Last comprehensive fee study year</span><input id="studyYear" type="number" value="2021" min="1980" max="2100" step="1"></label>
          <label class="field"><span>Current year</span><input id="currentYear" type="number" value="2026" min="1980" max="2100" step="1"></label>
          <label class="field"><span>Fee revenue at last study ($)</span><input id="baseRevenue" type="number" value="2500000" min="0" step="1000"></label>
          <label class="field"><span>Recoverable cost at last study ($)</span><input id="baseCost" type="number" value="3200000" min="0" step="1000"></label>
          <label class="field"><span>Annual CPI fee adjustment (%)</span><input id="cpi" type="number" value="2.5" min="-10" max="25" step="0.1"></label>
          <label class="field"><span>Actual annual cost growth (%)</span><input id="costGrowth" type="number" value="5" min="-10" max="25" step="0.1"></label>
        </div>
    
        <div class="btn-row">
          <button id="runBtn" type="button">Run Calculation</button>
          <button class="secondary" type="button" onclick="window.print()">Print / Save PDF</button>
        </div>
        <p class="small-note">This calculator is a directional estimate only. It is not a fee study, legal opinion, or rate adoption recommendation.</p>
      </section>
      <section class="panel">
        <h2>Results</h2>
        
        <div class="metric-grid">
          <div class="metric"><span>Years since study</span><strong id="yearsSince">0</strong></div>
          <div class="metric"><span>CPI-adjusted fee revenue</span><strong id="cpiRevenue">$0</strong></div>
          <div class="metric"><span>Estimated current cost</span><strong id="currentCost">$0</strong></div>
          <div class="metric"><span>Current adequacy gap</span><strong id="gap">$0</strong></div>
          <div class="metric full"><span>Estimated current recovery</span><strong id="recovery">0%</strong></div>
        </div>
        <div id="notice" class="notice"></div>
        <div class="chart-wrap"><canvas id="chart"></canvas></div>
    
      </section>
    </main>

    <footer class="footer">
      <strong>MGT</strong> | Estimate-only user fee diagnostic. Copy this standalone HTML file into GitHub Pages as index.html.
    </footer>
  </div>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script>
const $ = (id) => document.getElementById(id);
const MGT_COLORS = ['#000F9E', '#0061C8', '#89B7E8', '#B54096', '#5f6675', '#E6E6E6'];
let mgtChart;
function num(id) {
  const el = $(id);
  if (!el) return 0;
  const raw = String(el.value || '0').replace(/,/g, '').trim();
  const n = Number(raw);
  return Number.isFinite(n) ? n : 0;
}
function money(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(n);
}
function money1(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 1 }).format(n);
}
function pct(value) {
  const n = Number.isFinite(value) ? value : 0;
  return `${(n * 100).toFixed(1)}%`;
}
function pctInput(id) { return num(id) / 100; }
function safeDiv(a, b) { return b ? a / b : 0; }
function setText(id, value) { const el = $(id); if (el) el.textContent = value; }
function setNotice(id, level, html) {
  const el = $(id);
  if (!el) return;
  el.className = `notice ${level || ''}`.trim();
  el.innerHTML = html;
}
function makeChart(config) {
  const canvas = $('chart');
  if (!canvas || !window.Chart) return;
  if (mgtChart) mgtChart.destroy();
  Chart.defaults.font.family = "Roboto, Arial, sans-serif";
  Chart.defaults.color = '#141827';
  mgtChart = new Chart(canvas, config);
}
function getCurrentYear() { return new Date().getFullYear(); }
function initCalculator(run) {
  document.querySelectorAll('input, select, textarea').forEach((el) => {
    el.addEventListener('input', run);
    el.addEventListener('change', run);
  });
  const btn = $('runBtn');
  if (btn) btn.addEventListener('click', run);
  run();
}


const DOCUMENT_FIELD_MAP = {
  "studyYear": {
    "label": "Last comprehensive fee study year",
    "source": [
      "budget",
      "acfr"
    ],
    "terms": [
      "user fee study",
      "comprehensive fee study",
      "fee study",
      "cost recovery study"
    ],
    "type": "year",
    "pick": "latestYear"
  },
  "baseRevenue": {
    "label": "Current annual fee revenue",
    "source": [
      "acfr",
      "budget"
    ],
    "preferredSource": "acfr",
    "type": "money",
    "components": [
      {
        "label": "Charges for services",
        "terms": [
          "charges for services",
          "charges services"
        ]
      },
      {
        "label": "Licenses and permits",
        "terms": [
          "licenses and permits",
          "permits and licenses"
        ]
      }
    ],
    "pick": "first"
  },
  "baseCost": {
    "label": "Current recoverable cost",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "total expenditures",
      "total expenses",
      "operating expenditures",
      "community development",
      "development services"
    ],
    "type": "money",
    "pick": "last"
  }
};


const MGT_DOC_STATE = { records: {}, run: null, importedAt: null };

function initDocumentAssistant(run) {
  MGT_DOC_STATE.run = run;
  setupPdfJsWorker();
  const extractBtn = $('extractDocsBtn');
  const resetBtn = $('resetSourceBtn');
  const clearBtn = $('clearSourceBtn');
  const auditBtn = $('downloadAuditBtn');
  if (extractBtn) extractBtn.addEventListener('click', extractDocumentsAndPopulate);
  if (resetBtn) resetBtn.addEventListener('click', resetAllSourceValues);
  if (clearBtn) clearBtn.addEventListener('click', clearSourceData);
  if (auditBtn) auditBtn.addEventListener('click', downloadSourceAudit);
  document.addEventListener('input', (event) => {
    const el = event.target;
    if (el && el.dataset && el.dataset.docKey) {
      refreshSourceNote(el);
      renderSourceReview();
    }
  }, true);
  renderSourceReview();
}

function setupPdfJsWorker() {
  if (window.pdfjsLib && window.pdfjsLib.GlobalWorkerOptions) {
    window.pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
  }
}

function setDocStatus(html, level = '') {
  const el = $('docStatus');
  if (!el) return;
  el.className = `doc-status ${level}`.trim();
  el.innerHTML = html;
}

function getFieldEl(key, def) {
  if (def && def.selector) return document.querySelector(def.selector);
  return $(def && def.id ? def.id : key);
}

function normalizeText(text) {
  return String(text || '').toLowerCase().replace(/&/g, ' and ').replace(/[^a-z0-9%$.,()\-\s]/g, ' ').replace(/\s+/g, ' ').trim();
}

function escapeHtml(value) {
  return String(value ?? '').replace(/[&<>'"]/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;' }[ch]));
}

function csvEscape(value) {
  const s = String(value ?? '');
  return /[",\n]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
}

async function extractDocumentsAndPopulate() {
  if (!window.pdfjsLib) {
    setDocStatus('<strong>PDF parser unavailable:</strong> PDF.js did not load. Check the browser connection or CDN policy.', 'bad');
    return;
  }
  const budgetFiles = [...(($('budgetFiles') || {}).files || [])].map(file => ({ file, docType: 'budget' }));
  const acfrFiles = [...(($('acfrFiles') || {}).files || [])].map(file => ({ file, docType: 'acfr' }));
  const files = [...budgetFiles, ...acfrFiles];
  if (!files.length) {
    setDocStatus('<strong>No files selected.</strong> Upload at least one Budget or ACFR PDF, or keep using manual scenario inputs.', 'warn');
    return;
  }
  if (!Object.keys(DOCUMENT_FIELD_MAP || {}).length) {
    setDocStatus('<strong>No document-mapped fields on this calculator.</strong> Use manual inputs for service-level assumptions and scenarios.', 'warn');
    return;
  }
  try {
    setDocStatus(`<strong>Reading ${files.length} PDF file(s)...</strong> This may take a minute for large ACFR or budget books.`);
    const docs = [];
    for (const item of files) {
      docs.push(await extractPdfFile(item.file, item.docType));
    }
    const records = {};
    let matched = 0;
    for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
      const field = getFieldEl(key, def);
      if (!field) continue;
      const candidate = findBestCandidate(docs, def);
      if (candidate) {
        applyCandidateToField(key, def, field, candidate);
        records[key] = buildRecord(key, def, field, candidate);
        matched += 1;
      } else {
        records[key] = buildMissingRecord(key, def, field);
      }
    }
    MGT_DOC_STATE.records = records;
    MGT_DOC_STATE.importedAt = new Date().toISOString();
    renderSourceReview();
    if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
    setDocStatus(`<strong>Extraction complete:</strong> ${matched} of ${Object.keys(records).length} mapped field(s) were pre-filled. Review the source table and override scenario values as needed.`, matched ? 'good' : 'warn');
  } catch (error) {
    console.error(error);
    setDocStatus(`<strong>Extraction failed:</strong> ${escapeHtml(error.message || error)}. Manual entry still works.`, 'bad');
  }
}

async function extractPdfFile(file, docType) {
  const data = await file.arrayBuffer();
  const pdf = await window.pdfjsLib.getDocument({ data }).promise;
  const pages = [];
  for (let pageNumber = 1; pageNumber <= pdf.numPages; pageNumber += 1) {
    const page = await pdf.getPage(pageNumber);
    const content = await page.getTextContent();
    const lines = groupTextIntoLines(content.items || []);
    pages.push({ docName: file.name, docType, pageNumber, lines, text: lines.join('\n') });
  }
  return { docName: file.name, docType, pages };
}

function groupTextIntoLines(items) {
  const points = items
    .filter(item => String(item.str || '').trim())
    .map(item => ({ str: String(item.str).trim(), x: Number(item.transform && item.transform[4]) || 0, y: Number(item.transform && item.transform[5]) || 0 }))
    .sort((a, b) => Math.abs(b.y - a.y) > 3 ? b.y - a.y : a.x - b.x);
  const rows = [];
  for (const point of points) {
    let row = rows.find(r => Math.abs(r.y - point.y) <= 3);
    if (!row) {
      row = { y: point.y, items: [] };
      rows.push(row);
    }
    row.items.push(point);
  }
  return rows
    .sort((a, b) => b.y - a.y)
    .map(row => row.items.sort((a, b) => a.x - b.x).map(item => item.str).join(' ').replace(/\s+/g, ' ').trim())
    .filter(Boolean);
}

function findBestCandidate(docs, def) {
  if (def.components && def.components.length) return findCompositeCandidate(docs, def);
  return findSingleCandidate(docs, def);
}

function findCompositeCandidate(docs, def) {
  const pieces = [];
  const used = new Set();
  for (const component of def.components) {
    const candidate = findSingleCandidate(docs, { ...def, ...component, components: null });
    if (!candidate) continue;
    const key = `${candidate.docName}|${candidate.page}|${candidate.lineIndex}|${candidate.value}`;
    if (used.has(key)) continue;
    used.add(key);
    candidate.componentLabel = component.label || component.terms?.[0] || def.label;
    pieces.push(candidate);
  }
  if (!pieces.length) return null;
  const value = pieces.reduce((sum, item) => sum + item.value, 0);
  const confidence = pieces.length >= 2 && pieces.every(p => p.confidence === 'High') ? 'High' : pieces.some(p => p.confidence === 'Low') ? 'Low' : 'Medium';
  return {
    value,
    confidence,
    docName: pieces.map(p => p.docName).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    docType: pieces.map(p => p.docType).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    page: pieces.map(p => p.page).join(', '),
    lineIndex: -1,
    matchedTerm: pieces.map(p => p.componentLabel).join(' + '),
    snippet: pieces.map(p => `${p.componentLabel}: ${p.snippet}`).join(' | '),
    citation: pieces.map(p => `${p.componentLabel}: ${p.citation}`).join('; '),
    pieces
  };
}

function findSingleCandidate(docs, def) {
  const candidates = [];
  const allowedSources = (def.source || ['budget', 'acfr']).map(s => String(s).toLowerCase());
  const preferredSource = String(def.preferredSource || '').toLowerCase();
  const terms = (def.terms || []).map(normalizeText).filter(Boolean);
  if (!terms.length) return null;
  for (const doc of docs) {
    if (!allowedSources.includes(String(doc.docType).toLowerCase())) continue;
    for (const page of doc.pages) {
      for (let i = 0; i < page.lines.length; i += 1) {
        const line = page.lines[i];
        const normLine = normalizeText(line);
        const matchedTerm = terms.find(term => normLine.includes(term));
        if (!matchedTerm) continue;
        const contextLines = page.lines.slice(Math.max(0, i - 1), Math.min(page.lines.length, i + 3));
        const lineOnlyValues = extractValuesByType(line, def);
        const contextValues = lineOnlyValues.length ? lineOnlyValues : extractValuesByType(contextLines.join(' '), def);
        if (!contextValues.length) continue;
        const value = selectCandidateValue(contextValues, def, doc.docType);
        if (value === null || value === undefined || Number.isNaN(value)) continue;
        if (typeof def.min === 'number' && value < def.min) continue;
        if (typeof def.max === 'number' && value > def.max) continue;
        const confidence = lineOnlyValues.length ? 'High' : 'Medium';
        let score = 50 + matchedTerm.length;
        if (lineOnlyValues.length) score += 20;
        if (preferredSource && preferredSource === doc.docType) score += 18;
        if (!preferredSource && doc.docType === 'budget') score += 4;
        if (def.type === 'money' || !def.type) score += Math.min(Math.abs(value) / 1000000, 12);
        candidates.push({
          value: roundCandidateValue(value, def),
          confidence,
          score,
          docName: doc.docName,
          docType: doc.docType,
          page: page.pageNumber,
          lineIndex: i + 1,
          matchedTerm,
          snippet: contextLines.join(' ').slice(0, 420),
          citation: `${doc.docName}, p. ${page.pageNumber}, near "${line.slice(0, 140)}"`
        });
      }
    }
  }
  if (!candidates.length) return null;
  return candidates.sort((a, b) => b.score - a.score)[0];
}

function extractValuesByType(text, def) {
  const type = def.type || 'money';
  if (type === 'year') return extractYears(text, def);
  if (type === 'percent') return extractPercents(text, def);
  if (type === 'number' || type === 'fte' || type === 'hours') return extractPlainNumbers(text, def);
  return extractMoneyAmounts(text, def);
}

function extractMoneyAmounts(text, def = {}) {
  const regex = /(\(\s*\$?\s*\d{1,3}(?:,\d{3})+(?:\.\d+)?\s*\)|-?\$\s*\d+(?:,\d{3})*(?:\.\d+)?|-?\d{1,3}(?:,\d{3})+(?:\.\d+)?)/g;
  const matches = String(text || '').match(regex) || [];
  const min = typeof def.min === 'number' ? def.min : 1000;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(token => {
    const negative = /\(/.test(token) || /^\s*-/.test(token);
    const n = Number(token.replace(/[^0-9.]/g, ''));
    return negative ? -n : n;
  }).filter(n => Number.isFinite(n) && Math.abs(n) >= min && Math.abs(n) <= max);
}

function extractYears(text, def = {}) {
  const current = getCurrentYear();
  const min = typeof def.min === 'number' ? def.min : 1990;
  const max = typeof def.max === 'number' ? def.max : current + 1;
  const matches = String(text || '').match(/\b(?:19|20)\d{2}\b/g) || [];
  return [...new Set(matches.map(Number))].filter(n => n >= min && n <= max);
}

function extractPercents(text, def = {}) {
  const matches = String(text || '').match(/-?\d{1,3}(?:\.\d+)?\s*%/g) || [];
  const min = typeof def.min === 'number' ? def.min : -100;
  const max = typeof def.max === 'number' ? def.max : 300;
  return matches.map(token => Number(token.replace(/[^0-9.-]/g, ''))).filter(n => Number.isFinite(n) && n >= min && n <= max);
}

function extractPlainNumbers(text, def = {}) {
  const matches = String(text || '').match(/\b-?\d{1,6}(?:\.\d+)?\b/g) || [];
  const min = typeof def.min === 'number' ? def.min : 0;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(Number).filter(n => Number.isFinite(n) && n >= min && n <= max && (n < 1900 || n > 2100));
}

function selectCandidateValue(values, def, docType) {
  if (!values.length) return null;
  if (def.pick === 'largest') return values.slice().sort((a, b) => Math.abs(b) - Math.abs(a))[0];
  if (def.pick === 'smallest') return values.slice().sort((a, b) => Math.abs(a) - Math.abs(b))[0];
  if (def.pick === 'first') return values[0];
  if (def.pick === 'latestYear') return values.slice().sort((a, b) => b - a)[0];
  if (def.pick === 'earliestYear') return values.slice().sort((a, b) => a - b)[0];
  if ((def.type || 'money') === 'year') return values.slice().sort((a, b) => b - a)[0];
  if (docType === 'acfr') return values[0];
  return values[values.length - 1];
}

function roundCandidateValue(value, def) {
  if (def.type === 'percent') return Math.round(value * 10) / 10;
  if (def.type === 'number' || def.type === 'fte' || def.type === 'hours') return Math.round(value * 100) / 100;
  return Math.round(value);
}

function applyCandidateToField(key, def, field, candidate) {
  field.value = candidate.value;
  field.dataset.docKey = key;
  field.dataset.sourceValue = String(candidate.value);
  field.dataset.sourceCitation = candidate.citation;
  field.dataset.sourceConfidence = candidate.confidence;
  field.dataset.sourceLabel = def.label || field.closest('label')?.querySelector('span')?.textContent || key;
  field.dataset.sourceDoc = candidate.docName;
  field.dataset.sourcePage = String(candidate.page || '');
  field.dataset.sourceSnippet = candidate.snippet || '';
  annotateField(field);
  field.dispatchEvent(new Event('input', { bubbles: true }));
}

function buildRecord(key, def, field, candidate) {
  return {
    key,
    label: def.label || field.dataset.sourceLabel || key,
    type: def.type || 'money',
    found: true,
    sourceValue: candidate.value,
    scenarioValue: field.value,
    citation: candidate.citation,
    confidence: candidate.confidence,
    docName: candidate.docName,
    page: candidate.page,
    snippet: candidate.snippet || ''
  };
}

function buildMissingRecord(key, def, field) {
  return {
    key,
    label: def.label || field.closest('label')?.querySelector('span')?.textContent || key,
    type: def.type || 'money',
    found: false,
    sourceValue: '',
    scenarioValue: field ? field.value : '',
    citation: 'No confident match found in uploaded PDFs.',
    confidence: 'Missing',
    docName: '',
    page: '',
    snippet: ''
  };
}

function annotateField(field) {
  const label = field.closest('label.field');
  if (!label) return;
  let note = label.querySelector('.source-note');
  if (!note) {
    note = document.createElement('div');
    note.className = 'source-note';
    label.appendChild(note);
  }
  refreshSourceNote(field);
}

function refreshSourceNote(field) {
  const label = field.closest('label.field');
  if (!label) return;
  const note = label.querySelector('.source-note');
  if (!note || !field.dataset.sourceValue) return;
  const adjusted = isFieldAdjusted(field);
  note.className = `source-note ${adjusted ? 'adjusted' : ''}`.trim();
  note.innerHTML = `<strong>${adjusted ? 'Scenario override' : 'Source value'}:</strong> ${escapeHtml(formatAuditValue(field.dataset.sourceValue, field.dataset.docKey))}<br>${escapeHtml(field.dataset.sourceCitation || '')}<br><button class="secondary mini-button" type="button" data-reset-field="${escapeHtml(field.dataset.docKey)}">Reset to source</button>`;
  const reset = note.querySelector('[data-reset-field]');
  if (reset) reset.addEventListener('click', () => resetFieldToSource(field));
}

function isFieldAdjusted(field) {
  if (!field || !field.dataset || field.dataset.sourceValue === undefined) return false;
  const current = Number(String(field.value || '0').replace(/,/g, ''));
  const source = Number(String(field.dataset.sourceValue || '0').replace(/,/g, ''));
  if (Number.isFinite(current) && Number.isFinite(source)) return Math.abs(current - source) > Math.max(1, Math.abs(source) * 0.0001);
  return String(field.value || '') !== String(field.dataset.sourceValue || '');
}

function resetFieldToSource(field) {
  if (!field || field.dataset.sourceValue === undefined) return;
  field.value = field.dataset.sourceValue;
  field.dispatchEvent(new Event('input', { bubbles: true }));
  refreshSourceNote(field);
  renderSourceReview();
  if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
}

function resetAllSourceValues() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (field && field.dataset.sourceValue !== undefined) resetFieldToSource(field);
  }
  setDocStatus('<strong>Scenario values reset:</strong> all matched fields now equal the extracted source values.', 'good');
}

function clearSourceData() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (!field) continue;
    delete field.dataset.docKey;
    delete field.dataset.sourceValue;
    delete field.dataset.sourceCitation;
    delete field.dataset.sourceConfidence;
    delete field.dataset.sourceLabel;
    delete field.dataset.sourceDoc;
    delete field.dataset.sourcePage;
    delete field.dataset.sourceSnippet;
    const note = field.closest('label.field')?.querySelector('.source-note');
    if (note) note.remove();
  }
  MGT_DOC_STATE.records = {};
  renderSourceReview();
  setDocStatus('<strong>Source data cleared.</strong> Current inputs remain in place as manual scenario values.', 'warn');
}

function renderSourceReview() {
  const container = $('sourceReview');
  if (!container) return;
  const defs = DOCUMENT_FIELD_MAP || {};
  const keys = Object.keys(defs);
  if (!keys.length) {
    container.innerHTML = '<p class="small-note">This calculator relies primarily on service-specific assumptions. Use the editable fields for scenario planning.</p>';
    return;
  }
  const rows = keys.map(key => {
    const def = defs[key];
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const scenario = field ? field.value : record.scenarioValue;
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    const confidenceClass = String(record.confidence || 'Missing').toLowerCase();
    const status = !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value';
    const statusClass = !record.found ? 'missing' : adjusted ? 'adjusted' : 'high';
    return `<tr>
      <td>${escapeHtml(record.label)}</td>
      <td>${record.found ? escapeHtml(formatAuditValue(record.sourceValue, key)) : '<span class="status-pill missing">Not found</span>'}</td>
      <td>${escapeHtml(formatAuditValue(scenario, key))}</td>
      <td><span class="status-pill ${confidenceClass}">${escapeHtml(record.confidence || 'Missing')}</span></td>
      <td><span class="status-pill ${statusClass}">${status}</span></td>
      <td class="citation-cell">${escapeHtml(record.citation || '')}</td>
      <td>${record.found && field ? `<button class="secondary mini-button" type="button" onclick="resetSourceFieldByKey('${escapeHtml(key)}')">Reset</button>` : ''}</td>
    </tr>`;
  }).join('');
  container.innerHTML = `<div class="table-wrap"><table><thead><tr><th>Field</th><th>Source Value</th><th>Scenario Value Used</th><th>Confidence</th><th>Status</th><th>Source Citation</th><th>Action</th></tr></thead><tbody>${rows}</tbody></table></div>`;
}

function resetSourceFieldByKey(key) {
  const def = DOCUMENT_FIELD_MAP[key];
  const field = getFieldEl(key, def);
  resetFieldToSource(field);
}

function formatAuditValue(value, key) {
  const def = (DOCUMENT_FIELD_MAP || {})[key] || {};
  const n = Number(String(value || '0').replace(/,/g, ''));
  if ((def.type || 'money') === 'money' && Number.isFinite(n)) return money(n);
  if (def.type === 'percent' && Number.isFinite(n)) return `${n.toFixed(1)}%`;
  if (def.type === 'year' && Number.isFinite(n)) return String(Math.round(n));
  if (Number.isFinite(n)) return new Intl.NumberFormat('en-US', { maximumFractionDigits: 2 }).format(n);
  return String(value ?? '');
}

function downloadSourceAudit() {
  const defs = DOCUMENT_FIELD_MAP || {};
  const rows = [['Field', 'Source Value', 'Scenario Value Used', 'Confidence', 'Status', 'Citation', 'Source Snippet']];
  for (const [key, def] of Object.entries(defs)) {
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    rows.push([
      record.label,
      record.found ? formatAuditValue(record.sourceValue, key) : '',
      field ? formatAuditValue(field.value, key) : record.scenarioValue,
      record.confidence || 'Missing',
      !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value',
      record.citation || '',
      record.snippet || ''
    ]);
  }
  const csv = rows.map(row => row.map(csvEscape).join(',')).join('\n');
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = 'mgt-user-fee-source-audit.csv';
  document.body.appendChild(link);
  link.click();
  URL.revokeObjectURL(link.href);
  link.remove();
}


function runCalc() {
  const years = Math.max(0, Math.round(num('currentYear') - num('studyYear')));
  const baseRevenue = num('baseRevenue');
  const baseCost = num('baseCost');
  const cpi = pctInput('cpi');
  const costGrowth = pctInput('costGrowth');
  const cpiRevenue = baseRevenue * Math.pow(1 + cpi, years);
  const currentCost = baseCost * Math.pow(1 + costGrowth, years);
  const gap = Math.max(currentCost - cpiRevenue, 0);
  const recovery = safeDiv(cpiRevenue, currentCost);

  setText('yearsSince', years.toString());
  setText('cpiRevenue', money(cpiRevenue));
  setText('currentCost', money(currentCost));
  setText('gap', money(gap));
  setText('recovery', pct(recovery));

  const level = years >= 5 || recovery < .7 ? 'bad' : years >= 3 || gap > 0 ? 'warn' : 'good';
  setNotice('notice', level, gap > 0
    ? `<strong>CPI risk:</strong> CPI-adjusted revenue is estimated to be ${money(gap)} below current service cost. A comprehensive fee review is likely more useful than another automatic increase.`
    : `<strong>Low escalation risk:</strong> CPI adjustment appears to keep pace with estimated cost growth under these assumptions.`);

  const labels = [];
  const rev = [];
  const costs = [];
  for (let t = 0; t <= years; t++) {
    labels.push(String(num('studyYear') + t));
    rev.push(baseRevenue * Math.pow(1 + cpi, t));
    costs.push(baseCost * Math.pow(1 + costGrowth, t));
  }
  makeChart({
    type: 'line',
    data: { labels, datasets: [
      { label: 'CPI-Adjusted Fee Revenue', data: rev, borderColor: MGT_COLORS[1], tension: .25 },
      { label: 'Estimated Service Cost', data: costs, borderColor: MGT_COLORS[3], tension: .25 }
    ] },
    options: { responsive: true, scales: { y: { ticks: { callback: v => money(v) } } } }
  });
}
window.addEventListener('DOMContentLoaded', () => { if ($('currentYear')) $('currentYear').value = getCurrentYear(); initCalculator(runCalc);
initDocumentAssistant(runCalc); });
    </script>
</body>
</html>

```


## 07_service_level_fee_gap.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MGT | Service-Level Fee Gap Estimator</title>
  <style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&family=Roboto+Condensed:wght@400;700&display=swap');
:root {
  --mgt-blue: #000F9E;
  --mgt-medium-blue: #0061C8;
  --mgt-soft-blue: #89B7E8;
  --mgt-purple: #B54096;
  --mgt-grey: #E6E6E6;
  --mgt-ink: #141827;
  --mgt-muted: #5f6675;
  --mgt-card: #ffffff;
  --mgt-bg: #f6f8fc;
  --mgt-good: #0f7b45;
  --mgt-warn: #a16207;
  --mgt-bad: #b42318;
  --radius-xl: 28px;
  --radius-md: 16px;
  --shadow: 0 22px 60px rgba(0, 15, 158, 0.16);
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(137,183,232,.45), transparent 34rem),
    linear-gradient(180deg, #ffffff 0%, var(--mgt-bg) 70%, #eef3ff 100%);
  color: var(--mgt-ink);
  font-family: 'Roboto', Arial, sans-serif;
  min-height: 100vh;
}
.page-shell { width: min(1180px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 42px; }
.hero {
  position: relative;
  overflow: hidden;
  color: #ffffff;
  padding: 32px;
  border-radius: var(--radius-xl);
  background: linear-gradient(135deg, var(--mgt-blue) 0%, var(--mgt-medium-blue) 58%, var(--mgt-purple) 116%);
  box-shadow: var(--shadow);
}
.hero::after {
  content: '';
  position: absolute;
  right: -80px;
  bottom: -100px;
  width: 330px;
  height: 330px;
  border-radius: 55% 45% 55% 45%;
  background: rgba(255,255,255,.12);
  transform: rotate(18deg);
}
.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  margin-bottom: 18px;
  padding: 18px 22px;
  background: #ffffff;
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: 24px;
  box-shadow: 0 14px 34px rgba(20, 24, 39, .07);
}
.brand-lockup {
  display: flex;
  align-items: center;
  gap: 18px;
  min-width: 0;
}
.mgt-logo {
  width: 150px;
  max-width: 38vw;
  height: auto;
  display: block;
  flex: 0 0 auto;
}
.site-tagline {
  border-left: 1px solid rgba(0, 15, 158, .22);
  padding-left: 18px;
  color: var(--mgt-blue);
  line-height: 1.25;
  font-weight: 500;
}
.site-tagline .eyebrow {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  text-transform: uppercase;
  letter-spacing: .08em;
  font-size: 14px;
  color: var(--mgt-muted);
  margin-bottom: 4px;
}

h1 {
  position: relative;
  z-index: 1;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-weight: 700;
  font-size: clamp(38px, 6vw, 70px);
  line-height: .92;
  margin: 0 0 16px;
  max-width: 780px;
}
.hero p { position: relative; z-index: 1; max-width: 820px; font-size: 18px; line-height: 1.55; margin: 0; color: rgba(255,255,255,.88); }
.tool-grid { display: grid; grid-template-columns: minmax(340px, .82fr) minmax(360px, 1fr); gap: 22px; margin-top: 22px; align-items: start; }
.panel {
  background: rgba(255,255,255,.94);
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: var(--radius-xl);
  box-shadow: 0 18px 48px rgba(20, 24, 39, .08);
  padding: 24px;
}
.panel h2, .panel h3 {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  color: var(--mgt-blue);
  line-height: 1;
  margin: 0 0 16px;
}
.panel h2 { font-size: 34px; }
.panel h3 { font-size: 26px; }
.help-text { color: var(--mgt-muted); line-height: 1.45; margin: -4px 0 18px; }
.field-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.field-grid.one { grid-template-columns: 1fr; }
label.field { display: grid; gap: 7px; }
label.field span, .table-label {
  font-size: 13px;
  color: var(--mgt-ink);
  font-weight: 700;
  letter-spacing: .01em;
}
input, select, textarea {
  width: 100%;
  border: 1px solid #d8deee;
  background: #fff;
  color: var(--mgt-ink);
  border-radius: 13px;
  padding: 12px 12px;
  font: 500 15px 'Roboto', Arial, sans-serif;
  outline: none;
  transition: border-color .18s ease, box-shadow .18s ease, transform .18s ease;
}
input:focus, select:focus, textarea:focus { border-color: var(--mgt-medium-blue); box-shadow: 0 0 0 4px rgba(0, 97, 200, .12); }
.btn-row { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 18px; }
button, .button-link {
  appearance: none;
  border: 0;
  border-radius: 999px;
  padding: 12px 18px;
  background: linear-gradient(135deg, var(--mgt-blue), var(--mgt-medium-blue));
  color: #fff;
  font: 700 15px 'Roboto', Arial, sans-serif;
  cursor: pointer;
  box-shadow: 0 12px 22px rgba(0, 15, 158, .22);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
button.secondary, .button-link.secondary { background: #fff; color: var(--mgt-blue); border: 1px solid rgba(0,15,158,.2); box-shadow: none; }
button:hover, .button-link:hover { transform: translateY(-1px); }
.metric-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
.metric {
  min-height: 102px;
  border-radius: 20px;
  padding: 16px;
  background: linear-gradient(180deg, #fff, #f8fbff);
  border: 1px solid rgba(0, 15, 158, .10);
}
.metric span { display: block; color: var(--mgt-muted); font-size: 13px; font-weight: 700; margin-bottom: 8px; }
.metric strong { display: block; font-family: 'Roboto Condensed', Arial, sans-serif; font-size: 34px; line-height: 1; color: var(--mgt-blue); }
.metric.full { grid-column: 1 / -1; }
.notice {
  margin-top: 16px;
  border-radius: 18px;
  padding: 16px;
  border-left: 6px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-ink);
  line-height: 1.45;
}
.notice.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.notice.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.notice.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.notice strong { color: var(--mgt-blue); }
.chart-wrap { margin-top: 18px; min-height: 260px; }
canvas { max-width: 100%; }
.small-note { font-size: 12px; color: var(--mgt-muted); line-height: 1.45; margin-top: 14px; }
.table-wrap { width: 100%; overflow-x: auto; border: 1px solid rgba(0,15,158,.1); border-radius: 18px; }
table { width: 100%; border-collapse: collapse; min-width: 760px; background: #fff; }
th, td { border-bottom: 1px solid #edf1f8; padding: 10px; text-align: left; vertical-align: middle; }
th { color: var(--mgt-blue); font: 700 13px 'Roboto Condensed', Arial, sans-serif; letter-spacing: .06em; text-transform: uppercase; background: #f8fbff; }
td input, td select { min-width: 110px; padding: 9px; border-radius: 10px; }
td:first-child input { min-width: 180px; }
.badge { display: inline-flex; align-items: center; border-radius: 999px; padding: 5px 10px; font-size: 12px; font-weight: 700; background: #edf4ff; color: var(--mgt-blue); }
.badge.good { background: #dcfce7; color: #166534; }
.badge.warn { background: #fef3c7; color: #92400e; }
.badge.bad { background: #fee2e2; color: #991b1b; }
.footer {
  margin-top: 18px;
  color: var(--mgt-muted);
  text-align: center;
  font-size: 12px;
  line-height: 1.5;
}
.footer strong { color: var(--mgt-blue); }
@media (max-width: 900px) {
  .tool-grid { grid-template-columns: 1fr; }
  .field-grid, .metric-grid { grid-template-columns: 1fr; }
  .hero { padding: 26px; }
  .site-header { align-items: flex-start; }
  .brand-lockup { align-items: flex-start; }
  .mgt-logo { width: 128px; max-width: 42vw; }
}
@media (max-width: 620px) {
  .site-header { padding: 16px; }
  .brand-lockup { gap: 14px; }
  .site-tagline { font-size: 14px; padding-left: 14px; }
}
@media print {
  body { background: #fff; }
  .page-shell { width: 100%; padding: 0; }
  .hero, .panel { box-shadow: none; }
  button, .btn-row { display: none; }
}


/* Document import, source citation, and scenario override layer */
.doc-import-card {
  margin: 0 0 22px;
  padding: 18px;
  border: 1px solid rgba(0, 15, 158, .13);
  border-radius: 22px;
  background: linear-gradient(180deg, #ffffff, #f8fbff);
}
.doc-import-card h3 { margin-bottom: 8px; }
.upload-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.file-field input[type="file"] { padding: 10px; background: #ffffff; }
.btn-row.compact { margin-top: 12px; gap: 10px; }
.doc-status {
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 16px;
  background: #f4f8ff;
  border-left: 5px solid var(--mgt-medium-blue);
  color: var(--mgt-ink);
  line-height: 1.45;
}
.doc-status.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.doc-status.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.doc-status.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.source-review { margin-top: 14px; }
.source-review summary {
  cursor: pointer;
  color: var(--mgt-blue);
  font-weight: 700;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-size: 18px;
}
.source-note {
  margin-top: 8px;
  padding: 9px 10px;
  border-radius: 12px;
  border-left: 4px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-muted);
  font-size: 12px;
  line-height: 1.35;
}
.source-note.adjusted { border-left-color: var(--mgt-purple); background: #fff7fd; }
.source-note strong { color: var(--mgt-blue); }
.source-note button, .mini-button {
  margin-top: 8px;
  padding: 7px 10px;
  border-radius: 999px;
  font-size: 12px;
  box-shadow: none;
}
.source-review-table { margin-top: 10px; }
.source-review-table table { min-width: 980px; }
.source-review-table td, .source-review-table th { font-size: 12px; }
.source-review-table .citation-cell { max-width: 340px; line-height: 1.35; }
.status-pill {
  display: inline-flex;
  border-radius: 999px;
  padding: 4px 9px;
  font-size: 11px;
  font-weight: 700;
  background: #edf4ff;
  color: var(--mgt-blue);
  white-space: nowrap;
}
.status-pill.adjusted { background: #fce7f3; color: #9d174d; }
.status-pill.missing { background: #f3f4f6; color: #4b5563; }
.status-pill.high { background: #dcfce7; color: #166534; }
.status-pill.medium { background: #fef3c7; color: #92400e; }
.status-pill.low { background: #fee2e2; color: #991b1b; }
.audit-note { color: var(--mgt-muted); font-size: 12px; line-height: 1.45; margin: 10px 0 0; }
@media (max-width: 900px) { .upload-grid { grid-template-columns: 1fr; } }

</style>
</head>
<body>
  <div class="page-shell">
    <div class="site-header">
      <div class="brand-lockup">
        <img class="mgt-logo" src="data:image/png;base64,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" alt="MGT" />
        <div class="site-tagline">
          <div class="eyebrow">Strategic Financial Planning</div>
          <div>Impacting communities for good.</div>
        </div>
      </div>
    </div>
    <header class="hero">
      <h1>Service-Level Fee Gap Estimator</h1>
      <p>Estimate the cost per service, target fee, and annual revenue gap for a specific fee item.</p>
    </header>

    <main class="tool-grid">
      <section class="panel">
        <h2>Enter one fee or service transaction</h2>
        
        
        <div class="doc-import-card">
          <h3>Optional Budget / ACFR Import</h3>
          <p class="help-text">Upload PDF versions of a budget and/or ACFR. Extraction runs in the user's browser, pre-fills likely fields, cites source pages, and keeps every input editable for scenario planning.</p>
          <div class="upload-grid">
            <label class="field file-field"><span>Budget PDF(s)</span><input id="budgetFiles" type="file" accept="application/pdf" multiple></label>
            <label class="field file-field"><span>ACFR PDF(s)</span><input id="acfrFiles" type="file" accept="application/pdf" multiple></label>
          </div>
          <div class="btn-row compact">
            <button id="extractDocsBtn" type="button">Extract and Pre-Fill</button>
            <button id="resetSourceBtn" class="secondary" type="button">Reset to Source Values</button>
            <button id="downloadAuditBtn" class="secondary" type="button">Download Source Audit</button>
            <button id="clearSourceBtn" class="secondary" type="button">Clear Source Data</button>
          </div>
          <div id="docStatus" class="doc-status">No document import has been run. Manual entry and scenario overrides are always available.</div>
          <details class="source-review" open>
            <summary>Source values and scenario overrides</summary>
            <div id="sourceReview" class="source-review-table"></div>
            <p class="audit-note">The calculator uses the scenario value in the editable input field. Source values are retained for citation, reset, and audit trail purposes.</p>
          </details>
        </div>
<p class="help-text">Use this for high-volume, high-visibility services such as permits, inspections, plan checks, records, licenses, and reviews.</p>
        <div class="field-grid">
          <label class="field"><span>Service / fee name</span><input id="serviceName" type="text" value="Residential plan review"></label>
          <label class="field"><span>Current fee per unit ($)</span><input id="currentFee" type="number" value="125" min="0" step="1"></label>
          <label class="field"><span>Average staff time per unit (hours)</span><input id="staffHours" type="number" value="2.4" min="0" step="0.1"></label>
          <label class="field"><span>Fully burdened hourly rate ($)</span><input id="hourlyRate" type="number" value="145" min="0" step="1"></label>
          <label class="field"><span>Direct pass-through cost per unit ($)</span><input id="directCost" type="number" value="15" min="0" step="1"></label>
          <label class="field"><span>Annual volume</span><input id="volume" type="number" value="740" min="0" step="1"></label>
          <label class="field"><span>Target recovery (%)</span><input id="target" type="number" value="100" min="0" max="125" step="1"></label>
        </div>
    
        <div class="btn-row">
          <button id="runBtn" type="button">Run Calculation</button>
          <button class="secondary" type="button" onclick="window.print()">Print / Save PDF</button>
        </div>
        <p class="small-note">This calculator is a directional estimate only. It is not a fee study, legal opinion, or rate adoption recommendation.</p>
      </section>
      <section class="panel">
        <h2>Results</h2>
        
        <div class="metric-grid">
          <div class="metric"><span>Cost per service</span><strong id="costPerService">$0</strong></div>
          <div class="metric"><span>Target fee</span><strong id="targetFee">$0</strong></div>
          <div class="metric"><span>Gap per unit</span><strong id="gapPerUnit">$0</strong></div>
          <div class="metric"><span>Annual revenue gap</span><strong id="annualGap">$0</strong></div>
        </div>
        <div id="notice" class="notice"></div>
        <div class="chart-wrap"><canvas id="chart"></canvas></div>
    
      </section>
    </main>

    <footer class="footer">
      <strong>MGT</strong> | Estimate-only user fee diagnostic. Copy this standalone HTML file into GitHub Pages as index.html.
    </footer>
  </div>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script>
const $ = (id) => document.getElementById(id);
const MGT_COLORS = ['#000F9E', '#0061C8', '#89B7E8', '#B54096', '#5f6675', '#E6E6E6'];
let mgtChart;
function num(id) {
  const el = $(id);
  if (!el) return 0;
  const raw = String(el.value || '0').replace(/,/g, '').trim();
  const n = Number(raw);
  return Number.isFinite(n) ? n : 0;
}
function money(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(n);
}
function money1(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 1 }).format(n);
}
function pct(value) {
  const n = Number.isFinite(value) ? value : 0;
  return `${(n * 100).toFixed(1)}%`;
}
function pctInput(id) { return num(id) / 100; }
function safeDiv(a, b) { return b ? a / b : 0; }
function setText(id, value) { const el = $(id); if (el) el.textContent = value; }
function setNotice(id, level, html) {
  const el = $(id);
  if (!el) return;
  el.className = `notice ${level || ''}`.trim();
  el.innerHTML = html;
}
function makeChart(config) {
  const canvas = $('chart');
  if (!canvas || !window.Chart) return;
  if (mgtChart) mgtChart.destroy();
  Chart.defaults.font.family = "Roboto, Arial, sans-serif";
  Chart.defaults.color = '#141827';
  mgtChart = new Chart(canvas, config);
}
function getCurrentYear() { return new Date().getFullYear(); }
function initCalculator(run) {
  document.querySelectorAll('input, select, textarea').forEach((el) => {
    el.addEventListener('input', run);
    el.addEventListener('change', run);
  });
  const btn = $('runBtn');
  if (btn) btn.addEventListener('click', run);
  run();
}


const DOCUMENT_FIELD_MAP = {
  "currentFee": {
    "label": "Current fee per service",
    "source": [
      "budget",
      "acfr"
    ],
    "terms": [
      "building permit fee",
      "plan review fee",
      "inspection fee",
      "application fee",
      "permit fee"
    ],
    "type": "money",
    "min": 1,
    "max": 100000,
    "pick": "last"
  },
  "hourlyRate": {
    "label": "Fully burdened hourly rate",
    "source": [
      "budget"
    ],
    "terms": [
      "fully burdened hourly rate",
      "hourly rate",
      "billing rate",
      "cost per hour"
    ],
    "type": "money",
    "min": 1,
    "max": 1000,
    "pick": "last"
  },
  "directCost": {
    "label": "Additional direct cost per service",
    "source": [
      "budget"
    ],
    "terms": [
      "direct cost",
      "cost per service",
      "unit cost"
    ],
    "type": "money",
    "min": 1,
    "max": 100000,
    "pick": "last"
  },
  "volume": {
    "label": "Annual service volume",
    "source": [
      "budget",
      "acfr"
    ],
    "terms": [
      "permits issued",
      "applications received",
      "inspections performed",
      "annual volume",
      "service volume"
    ],
    "type": "number",
    "min": 1,
    "max": 1000000,
    "pick": "last"
  }
};


const MGT_DOC_STATE = { records: {}, run: null, importedAt: null };

function initDocumentAssistant(run) {
  MGT_DOC_STATE.run = run;
  setupPdfJsWorker();
  const extractBtn = $('extractDocsBtn');
  const resetBtn = $('resetSourceBtn');
  const clearBtn = $('clearSourceBtn');
  const auditBtn = $('downloadAuditBtn');
  if (extractBtn) extractBtn.addEventListener('click', extractDocumentsAndPopulate);
  if (resetBtn) resetBtn.addEventListener('click', resetAllSourceValues);
  if (clearBtn) clearBtn.addEventListener('click', clearSourceData);
  if (auditBtn) auditBtn.addEventListener('click', downloadSourceAudit);
  document.addEventListener('input', (event) => {
    const el = event.target;
    if (el && el.dataset && el.dataset.docKey) {
      refreshSourceNote(el);
      renderSourceReview();
    }
  }, true);
  renderSourceReview();
}

function setupPdfJsWorker() {
  if (window.pdfjsLib && window.pdfjsLib.GlobalWorkerOptions) {
    window.pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
  }
}

function setDocStatus(html, level = '') {
  const el = $('docStatus');
  if (!el) return;
  el.className = `doc-status ${level}`.trim();
  el.innerHTML = html;
}

function getFieldEl(key, def) {
  if (def && def.selector) return document.querySelector(def.selector);
  return $(def && def.id ? def.id : key);
}

function normalizeText(text) {
  return String(text || '').toLowerCase().replace(/&/g, ' and ').replace(/[^a-z0-9%$.,()\-\s]/g, ' ').replace(/\s+/g, ' ').trim();
}

function escapeHtml(value) {
  return String(value ?? '').replace(/[&<>'"]/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;' }[ch]));
}

function csvEscape(value) {
  const s = String(value ?? '');
  return /[",\n]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
}

async function extractDocumentsAndPopulate() {
  if (!window.pdfjsLib) {
    setDocStatus('<strong>PDF parser unavailable:</strong> PDF.js did not load. Check the browser connection or CDN policy.', 'bad');
    return;
  }
  const budgetFiles = [...(($('budgetFiles') || {}).files || [])].map(file => ({ file, docType: 'budget' }));
  const acfrFiles = [...(($('acfrFiles') || {}).files || [])].map(file => ({ file, docType: 'acfr' }));
  const files = [...budgetFiles, ...acfrFiles];
  if (!files.length) {
    setDocStatus('<strong>No files selected.</strong> Upload at least one Budget or ACFR PDF, or keep using manual scenario inputs.', 'warn');
    return;
  }
  if (!Object.keys(DOCUMENT_FIELD_MAP || {}).length) {
    setDocStatus('<strong>No document-mapped fields on this calculator.</strong> Use manual inputs for service-level assumptions and scenarios.', 'warn');
    return;
  }
  try {
    setDocStatus(`<strong>Reading ${files.length} PDF file(s)...</strong> This may take a minute for large ACFR or budget books.`);
    const docs = [];
    for (const item of files) {
      docs.push(await extractPdfFile(item.file, item.docType));
    }
    const records = {};
    let matched = 0;
    for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
      const field = getFieldEl(key, def);
      if (!field) continue;
      const candidate = findBestCandidate(docs, def);
      if (candidate) {
        applyCandidateToField(key, def, field, candidate);
        records[key] = buildRecord(key, def, field, candidate);
        matched += 1;
      } else {
        records[key] = buildMissingRecord(key, def, field);
      }
    }
    MGT_DOC_STATE.records = records;
    MGT_DOC_STATE.importedAt = new Date().toISOString();
    renderSourceReview();
    if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
    setDocStatus(`<strong>Extraction complete:</strong> ${matched} of ${Object.keys(records).length} mapped field(s) were pre-filled. Review the source table and override scenario values as needed.`, matched ? 'good' : 'warn');
  } catch (error) {
    console.error(error);
    setDocStatus(`<strong>Extraction failed:</strong> ${escapeHtml(error.message || error)}. Manual entry still works.`, 'bad');
  }
}

async function extractPdfFile(file, docType) {
  const data = await file.arrayBuffer();
  const pdf = await window.pdfjsLib.getDocument({ data }).promise;
  const pages = [];
  for (let pageNumber = 1; pageNumber <= pdf.numPages; pageNumber += 1) {
    const page = await pdf.getPage(pageNumber);
    const content = await page.getTextContent();
    const lines = groupTextIntoLines(content.items || []);
    pages.push({ docName: file.name, docType, pageNumber, lines, text: lines.join('\n') });
  }
  return { docName: file.name, docType, pages };
}

function groupTextIntoLines(items) {
  const points = items
    .filter(item => String(item.str || '').trim())
    .map(item => ({ str: String(item.str).trim(), x: Number(item.transform && item.transform[4]) || 0, y: Number(item.transform && item.transform[5]) || 0 }))
    .sort((a, b) => Math.abs(b.y - a.y) > 3 ? b.y - a.y : a.x - b.x);
  const rows = [];
  for (const point of points) {
    let row = rows.find(r => Math.abs(r.y - point.y) <= 3);
    if (!row) {
      row = { y: point.y, items: [] };
      rows.push(row);
    }
    row.items.push(point);
  }
  return rows
    .sort((a, b) => b.y - a.y)
    .map(row => row.items.sort((a, b) => a.x - b.x).map(item => item.str).join(' ').replace(/\s+/g, ' ').trim())
    .filter(Boolean);
}

function findBestCandidate(docs, def) {
  if (def.components && def.components.length) return findCompositeCandidate(docs, def);
  return findSingleCandidate(docs, def);
}

function findCompositeCandidate(docs, def) {
  const pieces = [];
  const used = new Set();
  for (const component of def.components) {
    const candidate = findSingleCandidate(docs, { ...def, ...component, components: null });
    if (!candidate) continue;
    const key = `${candidate.docName}|${candidate.page}|${candidate.lineIndex}|${candidate.value}`;
    if (used.has(key)) continue;
    used.add(key);
    candidate.componentLabel = component.label || component.terms?.[0] || def.label;
    pieces.push(candidate);
  }
  if (!pieces.length) return null;
  const value = pieces.reduce((sum, item) => sum + item.value, 0);
  const confidence = pieces.length >= 2 && pieces.every(p => p.confidence === 'High') ? 'High' : pieces.some(p => p.confidence === 'Low') ? 'Low' : 'Medium';
  return {
    value,
    confidence,
    docName: pieces.map(p => p.docName).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    docType: pieces.map(p => p.docType).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    page: pieces.map(p => p.page).join(', '),
    lineIndex: -1,
    matchedTerm: pieces.map(p => p.componentLabel).join(' + '),
    snippet: pieces.map(p => `${p.componentLabel}: ${p.snippet}`).join(' | '),
    citation: pieces.map(p => `${p.componentLabel}: ${p.citation}`).join('; '),
    pieces
  };
}

function findSingleCandidate(docs, def) {
  const candidates = [];
  const allowedSources = (def.source || ['budget', 'acfr']).map(s => String(s).toLowerCase());
  const preferredSource = String(def.preferredSource || '').toLowerCase();
  const terms = (def.terms || []).map(normalizeText).filter(Boolean);
  if (!terms.length) return null;
  for (const doc of docs) {
    if (!allowedSources.includes(String(doc.docType).toLowerCase())) continue;
    for (const page of doc.pages) {
      for (let i = 0; i < page.lines.length; i += 1) {
        const line = page.lines[i];
        const normLine = normalizeText(line);
        const matchedTerm = terms.find(term => normLine.includes(term));
        if (!matchedTerm) continue;
        const contextLines = page.lines.slice(Math.max(0, i - 1), Math.min(page.lines.length, i + 3));
        const lineOnlyValues = extractValuesByType(line, def);
        const contextValues = lineOnlyValues.length ? lineOnlyValues : extractValuesByType(contextLines.join(' '), def);
        if (!contextValues.length) continue;
        const value = selectCandidateValue(contextValues, def, doc.docType);
        if (value === null || value === undefined || Number.isNaN(value)) continue;
        if (typeof def.min === 'number' && value < def.min) continue;
        if (typeof def.max === 'number' && value > def.max) continue;
        const confidence = lineOnlyValues.length ? 'High' : 'Medium';
        let score = 50 + matchedTerm.length;
        if (lineOnlyValues.length) score += 20;
        if (preferredSource && preferredSource === doc.docType) score += 18;
        if (!preferredSource && doc.docType === 'budget') score += 4;
        if (def.type === 'money' || !def.type) score += Math.min(Math.abs(value) / 1000000, 12);
        candidates.push({
          value: roundCandidateValue(value, def),
          confidence,
          score,
          docName: doc.docName,
          docType: doc.docType,
          page: page.pageNumber,
          lineIndex: i + 1,
          matchedTerm,
          snippet: contextLines.join(' ').slice(0, 420),
          citation: `${doc.docName}, p. ${page.pageNumber}, near "${line.slice(0, 140)}"`
        });
      }
    }
  }
  if (!candidates.length) return null;
  return candidates.sort((a, b) => b.score - a.score)[0];
}

function extractValuesByType(text, def) {
  const type = def.type || 'money';
  if (type === 'year') return extractYears(text, def);
  if (type === 'percent') return extractPercents(text, def);
  if (type === 'number' || type === 'fte' || type === 'hours') return extractPlainNumbers(text, def);
  return extractMoneyAmounts(text, def);
}

function extractMoneyAmounts(text, def = {}) {
  const regex = /(\(\s*\$?\s*\d{1,3}(?:,\d{3})+(?:\.\d+)?\s*\)|-?\$\s*\d+(?:,\d{3})*(?:\.\d+)?|-?\d{1,3}(?:,\d{3})+(?:\.\d+)?)/g;
  const matches = String(text || '').match(regex) || [];
  const min = typeof def.min === 'number' ? def.min : 1000;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(token => {
    const negative = /\(/.test(token) || /^\s*-/.test(token);
    const n = Number(token.replace(/[^0-9.]/g, ''));
    return negative ? -n : n;
  }).filter(n => Number.isFinite(n) && Math.abs(n) >= min && Math.abs(n) <= max);
}

function extractYears(text, def = {}) {
  const current = getCurrentYear();
  const min = typeof def.min === 'number' ? def.min : 1990;
  const max = typeof def.max === 'number' ? def.max : current + 1;
  const matches = String(text || '').match(/\b(?:19|20)\d{2}\b/g) || [];
  return [...new Set(matches.map(Number))].filter(n => n >= min && n <= max);
}

function extractPercents(text, def = {}) {
  const matches = String(text || '').match(/-?\d{1,3}(?:\.\d+)?\s*%/g) || [];
  const min = typeof def.min === 'number' ? def.min : -100;
  const max = typeof def.max === 'number' ? def.max : 300;
  return matches.map(token => Number(token.replace(/[^0-9.-]/g, ''))).filter(n => Number.isFinite(n) && n >= min && n <= max);
}

function extractPlainNumbers(text, def = {}) {
  const matches = String(text || '').match(/\b-?\d{1,6}(?:\.\d+)?\b/g) || [];
  const min = typeof def.min === 'number' ? def.min : 0;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(Number).filter(n => Number.isFinite(n) && n >= min && n <= max && (n < 1900 || n > 2100));
}

function selectCandidateValue(values, def, docType) {
  if (!values.length) return null;
  if (def.pick === 'largest') return values.slice().sort((a, b) => Math.abs(b) - Math.abs(a))[0];
  if (def.pick === 'smallest') return values.slice().sort((a, b) => Math.abs(a) - Math.abs(b))[0];
  if (def.pick === 'first') return values[0];
  if (def.pick === 'latestYear') return values.slice().sort((a, b) => b - a)[0];
  if (def.pick === 'earliestYear') return values.slice().sort((a, b) => a - b)[0];
  if ((def.type || 'money') === 'year') return values.slice().sort((a, b) => b - a)[0];
  if (docType === 'acfr') return values[0];
  return values[values.length - 1];
}

function roundCandidateValue(value, def) {
  if (def.type === 'percent') return Math.round(value * 10) / 10;
  if (def.type === 'number' || def.type === 'fte' || def.type === 'hours') return Math.round(value * 100) / 100;
  return Math.round(value);
}

function applyCandidateToField(key, def, field, candidate) {
  field.value = candidate.value;
  field.dataset.docKey = key;
  field.dataset.sourceValue = String(candidate.value);
  field.dataset.sourceCitation = candidate.citation;
  field.dataset.sourceConfidence = candidate.confidence;
  field.dataset.sourceLabel = def.label || field.closest('label')?.querySelector('span')?.textContent || key;
  field.dataset.sourceDoc = candidate.docName;
  field.dataset.sourcePage = String(candidate.page || '');
  field.dataset.sourceSnippet = candidate.snippet || '';
  annotateField(field);
  field.dispatchEvent(new Event('input', { bubbles: true }));
}

function buildRecord(key, def, field, candidate) {
  return {
    key,
    label: def.label || field.dataset.sourceLabel || key,
    type: def.type || 'money',
    found: true,
    sourceValue: candidate.value,
    scenarioValue: field.value,
    citation: candidate.citation,
    confidence: candidate.confidence,
    docName: candidate.docName,
    page: candidate.page,
    snippet: candidate.snippet || ''
  };
}

function buildMissingRecord(key, def, field) {
  return {
    key,
    label: def.label || field.closest('label')?.querySelector('span')?.textContent || key,
    type: def.type || 'money',
    found: false,
    sourceValue: '',
    scenarioValue: field ? field.value : '',
    citation: 'No confident match found in uploaded PDFs.',
    confidence: 'Missing',
    docName: '',
    page: '',
    snippet: ''
  };
}

function annotateField(field) {
  const label = field.closest('label.field');
  if (!label) return;
  let note = label.querySelector('.source-note');
  if (!note) {
    note = document.createElement('div');
    note.className = 'source-note';
    label.appendChild(note);
  }
  refreshSourceNote(field);
}

function refreshSourceNote(field) {
  const label = field.closest('label.field');
  if (!label) return;
  const note = label.querySelector('.source-note');
  if (!note || !field.dataset.sourceValue) return;
  const adjusted = isFieldAdjusted(field);
  note.className = `source-note ${adjusted ? 'adjusted' : ''}`.trim();
  note.innerHTML = `<strong>${adjusted ? 'Scenario override' : 'Source value'}:</strong> ${escapeHtml(formatAuditValue(field.dataset.sourceValue, field.dataset.docKey))}<br>${escapeHtml(field.dataset.sourceCitation || '')}<br><button class="secondary mini-button" type="button" data-reset-field="${escapeHtml(field.dataset.docKey)}">Reset to source</button>`;
  const reset = note.querySelector('[data-reset-field]');
  if (reset) reset.addEventListener('click', () => resetFieldToSource(field));
}

function isFieldAdjusted(field) {
  if (!field || !field.dataset || field.dataset.sourceValue === undefined) return false;
  const current = Number(String(field.value || '0').replace(/,/g, ''));
  const source = Number(String(field.dataset.sourceValue || '0').replace(/,/g, ''));
  if (Number.isFinite(current) && Number.isFinite(source)) return Math.abs(current - source) > Math.max(1, Math.abs(source) * 0.0001);
  return String(field.value || '') !== String(field.dataset.sourceValue || '');
}

function resetFieldToSource(field) {
  if (!field || field.dataset.sourceValue === undefined) return;
  field.value = field.dataset.sourceValue;
  field.dispatchEvent(new Event('input', { bubbles: true }));
  refreshSourceNote(field);
  renderSourceReview();
  if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
}

function resetAllSourceValues() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (field && field.dataset.sourceValue !== undefined) resetFieldToSource(field);
  }
  setDocStatus('<strong>Scenario values reset:</strong> all matched fields now equal the extracted source values.', 'good');
}

function clearSourceData() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (!field) continue;
    delete field.dataset.docKey;
    delete field.dataset.sourceValue;
    delete field.dataset.sourceCitation;
    delete field.dataset.sourceConfidence;
    delete field.dataset.sourceLabel;
    delete field.dataset.sourceDoc;
    delete field.dataset.sourcePage;
    delete field.dataset.sourceSnippet;
    const note = field.closest('label.field')?.querySelector('.source-note');
    if (note) note.remove();
  }
  MGT_DOC_STATE.records = {};
  renderSourceReview();
  setDocStatus('<strong>Source data cleared.</strong> Current inputs remain in place as manual scenario values.', 'warn');
}

function renderSourceReview() {
  const container = $('sourceReview');
  if (!container) return;
  const defs = DOCUMENT_FIELD_MAP || {};
  const keys = Object.keys(defs);
  if (!keys.length) {
    container.innerHTML = '<p class="small-note">This calculator relies primarily on service-specific assumptions. Use the editable fields for scenario planning.</p>';
    return;
  }
  const rows = keys.map(key => {
    const def = defs[key];
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const scenario = field ? field.value : record.scenarioValue;
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    const confidenceClass = String(record.confidence || 'Missing').toLowerCase();
    const status = !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value';
    const statusClass = !record.found ? 'missing' : adjusted ? 'adjusted' : 'high';
    return `<tr>
      <td>${escapeHtml(record.label)}</td>
      <td>${record.found ? escapeHtml(formatAuditValue(record.sourceValue, key)) : '<span class="status-pill missing">Not found</span>'}</td>
      <td>${escapeHtml(formatAuditValue(scenario, key))}</td>
      <td><span class="status-pill ${confidenceClass}">${escapeHtml(record.confidence || 'Missing')}</span></td>
      <td><span class="status-pill ${statusClass}">${status}</span></td>
      <td class="citation-cell">${escapeHtml(record.citation || '')}</td>
      <td>${record.found && field ? `<button class="secondary mini-button" type="button" onclick="resetSourceFieldByKey('${escapeHtml(key)}')">Reset</button>` : ''}</td>
    </tr>`;
  }).join('');
  container.innerHTML = `<div class="table-wrap"><table><thead><tr><th>Field</th><th>Source Value</th><th>Scenario Value Used</th><th>Confidence</th><th>Status</th><th>Source Citation</th><th>Action</th></tr></thead><tbody>${rows}</tbody></table></div>`;
}

function resetSourceFieldByKey(key) {
  const def = DOCUMENT_FIELD_MAP[key];
  const field = getFieldEl(key, def);
  resetFieldToSource(field);
}

function formatAuditValue(value, key) {
  const def = (DOCUMENT_FIELD_MAP || {})[key] || {};
  const n = Number(String(value || '0').replace(/,/g, ''));
  if ((def.type || 'money') === 'money' && Number.isFinite(n)) return money(n);
  if (def.type === 'percent' && Number.isFinite(n)) return `${n.toFixed(1)}%`;
  if (def.type === 'year' && Number.isFinite(n)) return String(Math.round(n));
  if (Number.isFinite(n)) return new Intl.NumberFormat('en-US', { maximumFractionDigits: 2 }).format(n);
  return String(value ?? '');
}

function downloadSourceAudit() {
  const defs = DOCUMENT_FIELD_MAP || {};
  const rows = [['Field', 'Source Value', 'Scenario Value Used', 'Confidence', 'Status', 'Citation', 'Source Snippet']];
  for (const [key, def] of Object.entries(defs)) {
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    rows.push([
      record.label,
      record.found ? formatAuditValue(record.sourceValue, key) : '',
      field ? formatAuditValue(field.value, key) : record.scenarioValue,
      record.confidence || 'Missing',
      !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value',
      record.citation || '',
      record.snippet || ''
    ]);
  }
  const csv = rows.map(row => row.map(csvEscape).join(',')).join('\n');
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = 'mgt-user-fee-source-audit.csv';
  document.body.appendChild(link);
  link.click();
  URL.revokeObjectURL(link.href);
  link.remove();
}


function runCalc() {
  const costPerService = num('staffHours') * num('hourlyRate') + num('directCost');
  const targetFee = costPerService * pctInput('target');
  const currentFee = num('currentFee');
  const gapPerUnit = Math.max(targetFee - currentFee, 0);
  const annualGap = gapPerUnit * num('volume');
  const recovery = safeDiv(currentFee, costPerService);
  const service = $('serviceName').value || 'This service';

  setText('costPerService', money1(costPerService));
  setText('targetFee', money1(targetFee));
  setText('gapPerUnit', money1(gapPerUnit));
  setText('annualGap', money(annualGap));

  const level = recovery >= pctInput('target') ? 'good' : recovery < .5 ? 'bad' : 'warn';
  setNotice('notice', level, gapPerUnit > 0
    ? `<strong>${service}:</strong> current fee recovers about ${pct(recovery)} of estimated cost, creating an estimated annual gap of ${money(annualGap)}.`
    : `<strong>${service}:</strong> current fee appears to meet or exceed the selected recovery target.`);

  makeChart({
    type: 'bar',
    data: { labels: ['Current Fee', 'Cost Per Service', 'Target Fee'], datasets: [{ label: 'Per Unit', data: [currentFee, costPerService, targetFee], backgroundColor: [MGT_COLORS[1], MGT_COLORS[0], MGT_COLORS[3]], borderRadius: 10 }] },
    options: { responsive: true, plugins: { legend: { display: false } }, scales: { y: { ticks: { callback: v => money1(v) } } } }
  });
}
initCalculator(runCalc);
initDocumentAssistant(runCalc);
    </script>
</body>
</html>

```


## 08_volume_sensitivity.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MGT | Volume Sensitivity Calculator</title>
  <style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&family=Roboto+Condensed:wght@400;700&display=swap');
:root {
  --mgt-blue: #000F9E;
  --mgt-medium-blue: #0061C8;
  --mgt-soft-blue: #89B7E8;
  --mgt-purple: #B54096;
  --mgt-grey: #E6E6E6;
  --mgt-ink: #141827;
  --mgt-muted: #5f6675;
  --mgt-card: #ffffff;
  --mgt-bg: #f6f8fc;
  --mgt-good: #0f7b45;
  --mgt-warn: #a16207;
  --mgt-bad: #b42318;
  --radius-xl: 28px;
  --radius-md: 16px;
  --shadow: 0 22px 60px rgba(0, 15, 158, 0.16);
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(137,183,232,.45), transparent 34rem),
    linear-gradient(180deg, #ffffff 0%, var(--mgt-bg) 70%, #eef3ff 100%);
  color: var(--mgt-ink);
  font-family: 'Roboto', Arial, sans-serif;
  min-height: 100vh;
}
.page-shell { width: min(1180px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 42px; }
.hero {
  position: relative;
  overflow: hidden;
  color: #ffffff;
  padding: 32px;
  border-radius: var(--radius-xl);
  background: linear-gradient(135deg, var(--mgt-blue) 0%, var(--mgt-medium-blue) 58%, var(--mgt-purple) 116%);
  box-shadow: var(--shadow);
}
.hero::after {
  content: '';
  position: absolute;
  right: -80px;
  bottom: -100px;
  width: 330px;
  height: 330px;
  border-radius: 55% 45% 55% 45%;
  background: rgba(255,255,255,.12);
  transform: rotate(18deg);
}
.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  margin-bottom: 18px;
  padding: 18px 22px;
  background: #ffffff;
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: 24px;
  box-shadow: 0 14px 34px rgba(20, 24, 39, .07);
}
.brand-lockup {
  display: flex;
  align-items: center;
  gap: 18px;
  min-width: 0;
}
.mgt-logo {
  width: 150px;
  max-width: 38vw;
  height: auto;
  display: block;
  flex: 0 0 auto;
}
.site-tagline {
  border-left: 1px solid rgba(0, 15, 158, .22);
  padding-left: 18px;
  color: var(--mgt-blue);
  line-height: 1.25;
  font-weight: 500;
}
.site-tagline .eyebrow {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  text-transform: uppercase;
  letter-spacing: .08em;
  font-size: 14px;
  color: var(--mgt-muted);
  margin-bottom: 4px;
}

h1 {
  position: relative;
  z-index: 1;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-weight: 700;
  font-size: clamp(38px, 6vw, 70px);
  line-height: .92;
  margin: 0 0 16px;
  max-width: 780px;
}
.hero p { position: relative; z-index: 1; max-width: 820px; font-size: 18px; line-height: 1.55; margin: 0; color: rgba(255,255,255,.88); }
.tool-grid { display: grid; grid-template-columns: minmax(340px, .82fr) minmax(360px, 1fr); gap: 22px; margin-top: 22px; align-items: start; }
.panel {
  background: rgba(255,255,255,.94);
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: var(--radius-xl);
  box-shadow: 0 18px 48px rgba(20, 24, 39, .08);
  padding: 24px;
}
.panel h2, .panel h3 {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  color: var(--mgt-blue);
  line-height: 1;
  margin: 0 0 16px;
}
.panel h2 { font-size: 34px; }
.panel h3 { font-size: 26px; }
.help-text { color: var(--mgt-muted); line-height: 1.45; margin: -4px 0 18px; }
.field-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.field-grid.one { grid-template-columns: 1fr; }
label.field { display: grid; gap: 7px; }
label.field span, .table-label {
  font-size: 13px;
  color: var(--mgt-ink);
  font-weight: 700;
  letter-spacing: .01em;
}
input, select, textarea {
  width: 100%;
  border: 1px solid #d8deee;
  background: #fff;
  color: var(--mgt-ink);
  border-radius: 13px;
  padding: 12px 12px;
  font: 500 15px 'Roboto', Arial, sans-serif;
  outline: none;
  transition: border-color .18s ease, box-shadow .18s ease, transform .18s ease;
}
input:focus, select:focus, textarea:focus { border-color: var(--mgt-medium-blue); box-shadow: 0 0 0 4px rgba(0, 97, 200, .12); }
.btn-row { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 18px; }
button, .button-link {
  appearance: none;
  border: 0;
  border-radius: 999px;
  padding: 12px 18px;
  background: linear-gradient(135deg, var(--mgt-blue), var(--mgt-medium-blue));
  color: #fff;
  font: 700 15px 'Roboto', Arial, sans-serif;
  cursor: pointer;
  box-shadow: 0 12px 22px rgba(0, 15, 158, .22);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
button.secondary, .button-link.secondary { background: #fff; color: var(--mgt-blue); border: 1px solid rgba(0,15,158,.2); box-shadow: none; }
button:hover, .button-link:hover { transform: translateY(-1px); }
.metric-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
.metric {
  min-height: 102px;
  border-radius: 20px;
  padding: 16px;
  background: linear-gradient(180deg, #fff, #f8fbff);
  border: 1px solid rgba(0, 15, 158, .10);
}
.metric span { display: block; color: var(--mgt-muted); font-size: 13px; font-weight: 700; margin-bottom: 8px; }
.metric strong { display: block; font-family: 'Roboto Condensed', Arial, sans-serif; font-size: 34px; line-height: 1; color: var(--mgt-blue); }
.metric.full { grid-column: 1 / -1; }
.notice {
  margin-top: 16px;
  border-radius: 18px;
  padding: 16px;
  border-left: 6px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-ink);
  line-height: 1.45;
}
.notice.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.notice.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.notice.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.notice strong { color: var(--mgt-blue); }
.chart-wrap { margin-top: 18px; min-height: 260px; }
canvas { max-width: 100%; }
.small-note { font-size: 12px; color: var(--mgt-muted); line-height: 1.45; margin-top: 14px; }
.table-wrap { width: 100%; overflow-x: auto; border: 1px solid rgba(0,15,158,.1); border-radius: 18px; }
table { width: 100%; border-collapse: collapse; min-width: 760px; background: #fff; }
th, td { border-bottom: 1px solid #edf1f8; padding: 10px; text-align: left; vertical-align: middle; }
th { color: var(--mgt-blue); font: 700 13px 'Roboto Condensed', Arial, sans-serif; letter-spacing: .06em; text-transform: uppercase; background: #f8fbff; }
td input, td select { min-width: 110px; padding: 9px; border-radius: 10px; }
td:first-child input { min-width: 180px; }
.badge { display: inline-flex; align-items: center; border-radius: 999px; padding: 5px 10px; font-size: 12px; font-weight: 700; background: #edf4ff; color: var(--mgt-blue); }
.badge.good { background: #dcfce7; color: #166534; }
.badge.warn { background: #fef3c7; color: #92400e; }
.badge.bad { background: #fee2e2; color: #991b1b; }
.footer {
  margin-top: 18px;
  color: var(--mgt-muted);
  text-align: center;
  font-size: 12px;
  line-height: 1.5;
}
.footer strong { color: var(--mgt-blue); }
@media (max-width: 900px) {
  .tool-grid { grid-template-columns: 1fr; }
  .field-grid, .metric-grid { grid-template-columns: 1fr; }
  .hero { padding: 26px; }
  .site-header { align-items: flex-start; }
  .brand-lockup { align-items: flex-start; }
  .mgt-logo { width: 128px; max-width: 42vw; }
}
@media (max-width: 620px) {
  .site-header { padding: 16px; }
  .brand-lockup { gap: 14px; }
  .site-tagline { font-size: 14px; padding-left: 14px; }
}
@media print {
  body { background: #fff; }
  .page-shell { width: 100%; padding: 0; }
  .hero, .panel { box-shadow: none; }
  button, .btn-row { display: none; }
}


/* Document import, source citation, and scenario override layer */
.doc-import-card {
  margin: 0 0 22px;
  padding: 18px;
  border: 1px solid rgba(0, 15, 158, .13);
  border-radius: 22px;
  background: linear-gradient(180deg, #ffffff, #f8fbff);
}
.doc-import-card h3 { margin-bottom: 8px; }
.upload-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.file-field input[type="file"] { padding: 10px; background: #ffffff; }
.btn-row.compact { margin-top: 12px; gap: 10px; }
.doc-status {
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 16px;
  background: #f4f8ff;
  border-left: 5px solid var(--mgt-medium-blue);
  color: var(--mgt-ink);
  line-height: 1.45;
}
.doc-status.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.doc-status.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.doc-status.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.source-review { margin-top: 14px; }
.source-review summary {
  cursor: pointer;
  color: var(--mgt-blue);
  font-weight: 700;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-size: 18px;
}
.source-note {
  margin-top: 8px;
  padding: 9px 10px;
  border-radius: 12px;
  border-left: 4px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-muted);
  font-size: 12px;
  line-height: 1.35;
}
.source-note.adjusted { border-left-color: var(--mgt-purple); background: #fff7fd; }
.source-note strong { color: var(--mgt-blue); }
.source-note button, .mini-button {
  margin-top: 8px;
  padding: 7px 10px;
  border-radius: 999px;
  font-size: 12px;
  box-shadow: none;
}
.source-review-table { margin-top: 10px; }
.source-review-table table { min-width: 980px; }
.source-review-table td, .source-review-table th { font-size: 12px; }
.source-review-table .citation-cell { max-width: 340px; line-height: 1.35; }
.status-pill {
  display: inline-flex;
  border-radius: 999px;
  padding: 4px 9px;
  font-size: 11px;
  font-weight: 700;
  background: #edf4ff;
  color: var(--mgt-blue);
  white-space: nowrap;
}
.status-pill.adjusted { background: #fce7f3; color: #9d174d; }
.status-pill.missing { background: #f3f4f6; color: #4b5563; }
.status-pill.high { background: #dcfce7; color: #166534; }
.status-pill.medium { background: #fef3c7; color: #92400e; }
.status-pill.low { background: #fee2e2; color: #991b1b; }
.audit-note { color: var(--mgt-muted); font-size: 12px; line-height: 1.45; margin: 10px 0 0; }
@media (max-width: 900px) { .upload-grid { grid-template-columns: 1fr; } }

</style>
</head>
<body>
  <div class="page-shell">
    <div class="site-header">
      <div class="brand-lockup">
        <img class="mgt-logo" src="data:image/png;base64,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" alt="MGT" />
        <div class="site-tagline">
          <div class="eyebrow">Strategic Financial Planning</div>
          <div>Impacting communities for good.</div>
        </div>
      </div>
    </div>
    <header class="hero">
      <h1>Volume Sensitivity Calculator</h1>
      <p>Model how workload swings affect fee revenue, cost coverage, and net position when fixed costs do not move with volume.</p>
    </header>

    <main class="tool-grid">
      <section class="panel">
        <h2>Enter volume and cost behavior</h2>
        
        
        <div class="doc-import-card">
          <h3>Optional Budget / ACFR Import</h3>
          <p class="help-text">Upload PDF versions of a budget and/or ACFR. Extraction runs in the user's browser, pre-fills likely fields, cites source pages, and keeps every input editable for scenario planning.</p>
          <div class="upload-grid">
            <label class="field file-field"><span>Budget PDF(s)</span><input id="budgetFiles" type="file" accept="application/pdf" multiple></label>
            <label class="field file-field"><span>ACFR PDF(s)</span><input id="acfrFiles" type="file" accept="application/pdf" multiple></label>
          </div>
          <div class="btn-row compact">
            <button id="extractDocsBtn" type="button">Extract and Pre-Fill</button>
            <button id="resetSourceBtn" class="secondary" type="button">Reset to Source Values</button>
            <button id="downloadAuditBtn" class="secondary" type="button">Download Source Audit</button>
            <button id="clearSourceBtn" class="secondary" type="button">Clear Source Data</button>
          </div>
          <div id="docStatus" class="doc-status">No document import has been run. Manual entry and scenario overrides are always available.</div>
          <details class="source-review" open>
            <summary>Source values and scenario overrides</summary>
            <div id="sourceReview" class="source-review-table"></div>
            <p class="audit-note">The calculator uses the scenario value in the editable input field. Source values are retained for citation, reset, and audit trail purposes.</p>
          </details>
        </div>
<p class="help-text">Best for development review, permits, inspections, parks programs, health permits, and other demand-sensitive services.</p>
        <div class="field-grid">
          <label class="field"><span>Current annual volume</span><input id="volume" type="number" value="4200" min="0" step="1"></label>
          <label class="field"><span>Current fee per unit ($)</span><input id="fee" type="number" value="185" min="0" step="1"></label>
          <label class="field"><span>Annual fixed cost ($)</span><input id="fixedCost" type="number" value="950000" min="0" step="1000"></label>
          <label class="field"><span>Variable cost per unit ($)</span><input id="variableCost" type="number" value="65" min="0" step="1"></label>
          <label class="field"><span>Custom volume change (%)</span><input id="customChange" type="number" value="-15" min="-90" max="200" step="1"></label>
        </div>
    
        <div class="btn-row">
          <button id="runBtn" type="button">Run Calculation</button>
          <button class="secondary" type="button" onclick="window.print()">Print / Save PDF</button>
        </div>
        <p class="small-note">This calculator is a directional estimate only. It is not a fee study, legal opinion, or rate adoption recommendation.</p>
      </section>
      <section class="panel">
        <h2>Results</h2>
        
        <div class="metric-grid">
          <div class="metric"><span>Current net position</span><strong id="currentNet">$0</strong></div>
          <div class="metric"><span>Current recovery rate</span><strong id="currentRecovery">0%</strong></div>
          <div class="metric"><span>Custom scenario net</span><strong id="customNet">$0</strong></div>
          <div class="metric"><span>Custom recovery rate</span><strong id="customRecovery">0%</strong></div>
        </div>
        <div id="notice" class="notice"></div>
        <h3 style="margin-top:20px;">Scenario Table</h3>
        <div class="table-wrap"><table><thead><tr><th>Scenario</th><th>Volume</th><th>Revenue</th><th>Total Cost</th><th>Net Position</th><th>Recovery</th></tr></thead><tbody id="scenarioRows"></tbody></table></div>
        <div class="chart-wrap"><canvas id="chart"></canvas></div>
    
      </section>
    </main>

    <footer class="footer">
      <strong>MGT</strong> | Estimate-only user fee diagnostic. Copy this standalone HTML file into GitHub Pages as index.html.
    </footer>
  </div>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script>
const $ = (id) => document.getElementById(id);
const MGT_COLORS = ['#000F9E', '#0061C8', '#89B7E8', '#B54096', '#5f6675', '#E6E6E6'];
let mgtChart;
function num(id) {
  const el = $(id);
  if (!el) return 0;
  const raw = String(el.value || '0').replace(/,/g, '').trim();
  const n = Number(raw);
  return Number.isFinite(n) ? n : 0;
}
function money(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(n);
}
function money1(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 1 }).format(n);
}
function pct(value) {
  const n = Number.isFinite(value) ? value : 0;
  return `${(n * 100).toFixed(1)}%`;
}
function pctInput(id) { return num(id) / 100; }
function safeDiv(a, b) { return b ? a / b : 0; }
function setText(id, value) { const el = $(id); if (el) el.textContent = value; }
function setNotice(id, level, html) {
  const el = $(id);
  if (!el) return;
  el.className = `notice ${level || ''}`.trim();
  el.innerHTML = html;
}
function makeChart(config) {
  const canvas = $('chart');
  if (!canvas || !window.Chart) return;
  if (mgtChart) mgtChart.destroy();
  Chart.defaults.font.family = "Roboto, Arial, sans-serif";
  Chart.defaults.color = '#141827';
  mgtChart = new Chart(canvas, config);
}
function getCurrentYear() { return new Date().getFullYear(); }
function initCalculator(run) {
  document.querySelectorAll('input, select, textarea').forEach((el) => {
    el.addEventListener('input', run);
    el.addEventListener('change', run);
  });
  const btn = $('runBtn');
  if (btn) btn.addEventListener('click', run);
  run();
}


function scenario(change) {
  const volume = Math.max(0, num('volume') * (1 + change));
  const revenue = volume * num('fee');
  const cost = num('fixedCost') + volume * num('variableCost');
  return { change, volume, revenue, cost, net: revenue - cost, recovery: safeDiv(revenue, cost) };
}
const DOCUMENT_FIELD_MAP = {
  "volume": {
    "label": "Current annual volume",
    "source": [
      "budget",
      "acfr"
    ],
    "terms": [
      "permits issued",
      "applications received",
      "inspections performed",
      "annual volume",
      "service volume"
    ],
    "type": "number",
    "min": 1,
    "max": 1000000,
    "pick": "last"
  },
  "fee": {
    "label": "Current fee per unit",
    "source": [
      "budget",
      "acfr"
    ],
    "terms": [
      "building permit fee",
      "plan review fee",
      "inspection fee",
      "application fee",
      "permit fee"
    ],
    "type": "money",
    "min": 1,
    "max": 100000,
    "pick": "last"
  },
  "fixedCost": {
    "label": "Annual fixed cost",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "fixed cost",
      "personnel services",
      "salaries and benefits",
      "operating expenditures"
    ],
    "type": "money",
    "pick": "last"
  },
  "variableCost": {
    "label": "Variable cost per unit",
    "source": [
      "budget"
    ],
    "terms": [
      "variable cost",
      "cost per permit",
      "cost per inspection",
      "unit cost"
    ],
    "type": "money",
    "min": 1,
    "max": 100000,
    "pick": "last"
  }
};


const MGT_DOC_STATE = { records: {}, run: null, importedAt: null };

function initDocumentAssistant(run) {
  MGT_DOC_STATE.run = run;
  setupPdfJsWorker();
  const extractBtn = $('extractDocsBtn');
  const resetBtn = $('resetSourceBtn');
  const clearBtn = $('clearSourceBtn');
  const auditBtn = $('downloadAuditBtn');
  if (extractBtn) extractBtn.addEventListener('click', extractDocumentsAndPopulate);
  if (resetBtn) resetBtn.addEventListener('click', resetAllSourceValues);
  if (clearBtn) clearBtn.addEventListener('click', clearSourceData);
  if (auditBtn) auditBtn.addEventListener('click', downloadSourceAudit);
  document.addEventListener('input', (event) => {
    const el = event.target;
    if (el && el.dataset && el.dataset.docKey) {
      refreshSourceNote(el);
      renderSourceReview();
    }
  }, true);
  renderSourceReview();
}

function setupPdfJsWorker() {
  if (window.pdfjsLib && window.pdfjsLib.GlobalWorkerOptions) {
    window.pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
  }
}

function setDocStatus(html, level = '') {
  const el = $('docStatus');
  if (!el) return;
  el.className = `doc-status ${level}`.trim();
  el.innerHTML = html;
}

function getFieldEl(key, def) {
  if (def && def.selector) return document.querySelector(def.selector);
  return $(def && def.id ? def.id : key);
}

function normalizeText(text) {
  return String(text || '').toLowerCase().replace(/&/g, ' and ').replace(/[^a-z0-9%$.,()\-\s]/g, ' ').replace(/\s+/g, ' ').trim();
}

function escapeHtml(value) {
  return String(value ?? '').replace(/[&<>'"]/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;' }[ch]));
}

function csvEscape(value) {
  const s = String(value ?? '');
  return /[",\n]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
}

async function extractDocumentsAndPopulate() {
  if (!window.pdfjsLib) {
    setDocStatus('<strong>PDF parser unavailable:</strong> PDF.js did not load. Check the browser connection or CDN policy.', 'bad');
    return;
  }
  const budgetFiles = [...(($('budgetFiles') || {}).files || [])].map(file => ({ file, docType: 'budget' }));
  const acfrFiles = [...(($('acfrFiles') || {}).files || [])].map(file => ({ file, docType: 'acfr' }));
  const files = [...budgetFiles, ...acfrFiles];
  if (!files.length) {
    setDocStatus('<strong>No files selected.</strong> Upload at least one Budget or ACFR PDF, or keep using manual scenario inputs.', 'warn');
    return;
  }
  if (!Object.keys(DOCUMENT_FIELD_MAP || {}).length) {
    setDocStatus('<strong>No document-mapped fields on this calculator.</strong> Use manual inputs for service-level assumptions and scenarios.', 'warn');
    return;
  }
  try {
    setDocStatus(`<strong>Reading ${files.length} PDF file(s)...</strong> This may take a minute for large ACFR or budget books.`);
    const docs = [];
    for (const item of files) {
      docs.push(await extractPdfFile(item.file, item.docType));
    }
    const records = {};
    let matched = 0;
    for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
      const field = getFieldEl(key, def);
      if (!field) continue;
      const candidate = findBestCandidate(docs, def);
      if (candidate) {
        applyCandidateToField(key, def, field, candidate);
        records[key] = buildRecord(key, def, field, candidate);
        matched += 1;
      } else {
        records[key] = buildMissingRecord(key, def, field);
      }
    }
    MGT_DOC_STATE.records = records;
    MGT_DOC_STATE.importedAt = new Date().toISOString();
    renderSourceReview();
    if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
    setDocStatus(`<strong>Extraction complete:</strong> ${matched} of ${Object.keys(records).length} mapped field(s) were pre-filled. Review the source table and override scenario values as needed.`, matched ? 'good' : 'warn');
  } catch (error) {
    console.error(error);
    setDocStatus(`<strong>Extraction failed:</strong> ${escapeHtml(error.message || error)}. Manual entry still works.`, 'bad');
  }
}

async function extractPdfFile(file, docType) {
  const data = await file.arrayBuffer();
  const pdf = await window.pdfjsLib.getDocument({ data }).promise;
  const pages = [];
  for (let pageNumber = 1; pageNumber <= pdf.numPages; pageNumber += 1) {
    const page = await pdf.getPage(pageNumber);
    const content = await page.getTextContent();
    const lines = groupTextIntoLines(content.items || []);
    pages.push({ docName: file.name, docType, pageNumber, lines, text: lines.join('\n') });
  }
  return { docName: file.name, docType, pages };
}

function groupTextIntoLines(items) {
  const points = items
    .filter(item => String(item.str || '').trim())
    .map(item => ({ str: String(item.str).trim(), x: Number(item.transform && item.transform[4]) || 0, y: Number(item.transform && item.transform[5]) || 0 }))
    .sort((a, b) => Math.abs(b.y - a.y) > 3 ? b.y - a.y : a.x - b.x);
  const rows = [];
  for (const point of points) {
    let row = rows.find(r => Math.abs(r.y - point.y) <= 3);
    if (!row) {
      row = { y: point.y, items: [] };
      rows.push(row);
    }
    row.items.push(point);
  }
  return rows
    .sort((a, b) => b.y - a.y)
    .map(row => row.items.sort((a, b) => a.x - b.x).map(item => item.str).join(' ').replace(/\s+/g, ' ').trim())
    .filter(Boolean);
}

function findBestCandidate(docs, def) {
  if (def.components && def.components.length) return findCompositeCandidate(docs, def);
  return findSingleCandidate(docs, def);
}

function findCompositeCandidate(docs, def) {
  const pieces = [];
  const used = new Set();
  for (const component of def.components) {
    const candidate = findSingleCandidate(docs, { ...def, ...component, components: null });
    if (!candidate) continue;
    const key = `${candidate.docName}|${candidate.page}|${candidate.lineIndex}|${candidate.value}`;
    if (used.has(key)) continue;
    used.add(key);
    candidate.componentLabel = component.label || component.terms?.[0] || def.label;
    pieces.push(candidate);
  }
  if (!pieces.length) return null;
  const value = pieces.reduce((sum, item) => sum + item.value, 0);
  const confidence = pieces.length >= 2 && pieces.every(p => p.confidence === 'High') ? 'High' : pieces.some(p => p.confidence === 'Low') ? 'Low' : 'Medium';
  return {
    value,
    confidence,
    docName: pieces.map(p => p.docName).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    docType: pieces.map(p => p.docType).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    page: pieces.map(p => p.page).join(', '),
    lineIndex: -1,
    matchedTerm: pieces.map(p => p.componentLabel).join(' + '),
    snippet: pieces.map(p => `${p.componentLabel}: ${p.snippet}`).join(' | '),
    citation: pieces.map(p => `${p.componentLabel}: ${p.citation}`).join('; '),
    pieces
  };
}

function findSingleCandidate(docs, def) {
  const candidates = [];
  const allowedSources = (def.source || ['budget', 'acfr']).map(s => String(s).toLowerCase());
  const preferredSource = String(def.preferredSource || '').toLowerCase();
  const terms = (def.terms || []).map(normalizeText).filter(Boolean);
  if (!terms.length) return null;
  for (const doc of docs) {
    if (!allowedSources.includes(String(doc.docType).toLowerCase())) continue;
    for (const page of doc.pages) {
      for (let i = 0; i < page.lines.length; i += 1) {
        const line = page.lines[i];
        const normLine = normalizeText(line);
        const matchedTerm = terms.find(term => normLine.includes(term));
        if (!matchedTerm) continue;
        const contextLines = page.lines.slice(Math.max(0, i - 1), Math.min(page.lines.length, i + 3));
        const lineOnlyValues = extractValuesByType(line, def);
        const contextValues = lineOnlyValues.length ? lineOnlyValues : extractValuesByType(contextLines.join(' '), def);
        if (!contextValues.length) continue;
        const value = selectCandidateValue(contextValues, def, doc.docType);
        if (value === null || value === undefined || Number.isNaN(value)) continue;
        if (typeof def.min === 'number' && value < def.min) continue;
        if (typeof def.max === 'number' && value > def.max) continue;
        const confidence = lineOnlyValues.length ? 'High' : 'Medium';
        let score = 50 + matchedTerm.length;
        if (lineOnlyValues.length) score += 20;
        if (preferredSource && preferredSource === doc.docType) score += 18;
        if (!preferredSource && doc.docType === 'budget') score += 4;
        if (def.type === 'money' || !def.type) score += Math.min(Math.abs(value) / 1000000, 12);
        candidates.push({
          value: roundCandidateValue(value, def),
          confidence,
          score,
          docName: doc.docName,
          docType: doc.docType,
          page: page.pageNumber,
          lineIndex: i + 1,
          matchedTerm,
          snippet: contextLines.join(' ').slice(0, 420),
          citation: `${doc.docName}, p. ${page.pageNumber}, near "${line.slice(0, 140)}"`
        });
      }
    }
  }
  if (!candidates.length) return null;
  return candidates.sort((a, b) => b.score - a.score)[0];
}

function extractValuesByType(text, def) {
  const type = def.type || 'money';
  if (type === 'year') return extractYears(text, def);
  if (type === 'percent') return extractPercents(text, def);
  if (type === 'number' || type === 'fte' || type === 'hours') return extractPlainNumbers(text, def);
  return extractMoneyAmounts(text, def);
}

function extractMoneyAmounts(text, def = {}) {
  const regex = /(\(\s*\$?\s*\d{1,3}(?:,\d{3})+(?:\.\d+)?\s*\)|-?\$\s*\d+(?:,\d{3})*(?:\.\d+)?|-?\d{1,3}(?:,\d{3})+(?:\.\d+)?)/g;
  const matches = String(text || '').match(regex) || [];
  const min = typeof def.min === 'number' ? def.min : 1000;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(token => {
    const negative = /\(/.test(token) || /^\s*-/.test(token);
    const n = Number(token.replace(/[^0-9.]/g, ''));
    return negative ? -n : n;
  }).filter(n => Number.isFinite(n) && Math.abs(n) >= min && Math.abs(n) <= max);
}

function extractYears(text, def = {}) {
  const current = getCurrentYear();
  const min = typeof def.min === 'number' ? def.min : 1990;
  const max = typeof def.max === 'number' ? def.max : current + 1;
  const matches = String(text || '').match(/\b(?:19|20)\d{2}\b/g) || [];
  return [...new Set(matches.map(Number))].filter(n => n >= min && n <= max);
}

function extractPercents(text, def = {}) {
  const matches = String(text || '').match(/-?\d{1,3}(?:\.\d+)?\s*%/g) || [];
  const min = typeof def.min === 'number' ? def.min : -100;
  const max = typeof def.max === 'number' ? def.max : 300;
  return matches.map(token => Number(token.replace(/[^0-9.-]/g, ''))).filter(n => Number.isFinite(n) && n >= min && n <= max);
}

function extractPlainNumbers(text, def = {}) {
  const matches = String(text || '').match(/\b-?\d{1,6}(?:\.\d+)?\b/g) || [];
  const min = typeof def.min === 'number' ? def.min : 0;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(Number).filter(n => Number.isFinite(n) && n >= min && n <= max && (n < 1900 || n > 2100));
}

function selectCandidateValue(values, def, docType) {
  if (!values.length) return null;
  if (def.pick === 'largest') return values.slice().sort((a, b) => Math.abs(b) - Math.abs(a))[0];
  if (def.pick === 'smallest') return values.slice().sort((a, b) => Math.abs(a) - Math.abs(b))[0];
  if (def.pick === 'first') return values[0];
  if (def.pick === 'latestYear') return values.slice().sort((a, b) => b - a)[0];
  if (def.pick === 'earliestYear') return values.slice().sort((a, b) => a - b)[0];
  if ((def.type || 'money') === 'year') return values.slice().sort((a, b) => b - a)[0];
  if (docType === 'acfr') return values[0];
  return values[values.length - 1];
}

function roundCandidateValue(value, def) {
  if (def.type === 'percent') return Math.round(value * 10) / 10;
  if (def.type === 'number' || def.type === 'fte' || def.type === 'hours') return Math.round(value * 100) / 100;
  return Math.round(value);
}

function applyCandidateToField(key, def, field, candidate) {
  field.value = candidate.value;
  field.dataset.docKey = key;
  field.dataset.sourceValue = String(candidate.value);
  field.dataset.sourceCitation = candidate.citation;
  field.dataset.sourceConfidence = candidate.confidence;
  field.dataset.sourceLabel = def.label || field.closest('label')?.querySelector('span')?.textContent || key;
  field.dataset.sourceDoc = candidate.docName;
  field.dataset.sourcePage = String(candidate.page || '');
  field.dataset.sourceSnippet = candidate.snippet || '';
  annotateField(field);
  field.dispatchEvent(new Event('input', { bubbles: true }));
}

function buildRecord(key, def, field, candidate) {
  return {
    key,
    label: def.label || field.dataset.sourceLabel || key,
    type: def.type || 'money',
    found: true,
    sourceValue: candidate.value,
    scenarioValue: field.value,
    citation: candidate.citation,
    confidence: candidate.confidence,
    docName: candidate.docName,
    page: candidate.page,
    snippet: candidate.snippet || ''
  };
}

function buildMissingRecord(key, def, field) {
  return {
    key,
    label: def.label || field.closest('label')?.querySelector('span')?.textContent || key,
    type: def.type || 'money',
    found: false,
    sourceValue: '',
    scenarioValue: field ? field.value : '',
    citation: 'No confident match found in uploaded PDFs.',
    confidence: 'Missing',
    docName: '',
    page: '',
    snippet: ''
  };
}

function annotateField(field) {
  const label = field.closest('label.field');
  if (!label) return;
  let note = label.querySelector('.source-note');
  if (!note) {
    note = document.createElement('div');
    note.className = 'source-note';
    label.appendChild(note);
  }
  refreshSourceNote(field);
}

function refreshSourceNote(field) {
  const label = field.closest('label.field');
  if (!label) return;
  const note = label.querySelector('.source-note');
  if (!note || !field.dataset.sourceValue) return;
  const adjusted = isFieldAdjusted(field);
  note.className = `source-note ${adjusted ? 'adjusted' : ''}`.trim();
  note.innerHTML = `<strong>${adjusted ? 'Scenario override' : 'Source value'}:</strong> ${escapeHtml(formatAuditValue(field.dataset.sourceValue, field.dataset.docKey))}<br>${escapeHtml(field.dataset.sourceCitation || '')}<br><button class="secondary mini-button" type="button" data-reset-field="${escapeHtml(field.dataset.docKey)}">Reset to source</button>`;
  const reset = note.querySelector('[data-reset-field]');
  if (reset) reset.addEventListener('click', () => resetFieldToSource(field));
}

function isFieldAdjusted(field) {
  if (!field || !field.dataset || field.dataset.sourceValue === undefined) return false;
  const current = Number(String(field.value || '0').replace(/,/g, ''));
  const source = Number(String(field.dataset.sourceValue || '0').replace(/,/g, ''));
  if (Number.isFinite(current) && Number.isFinite(source)) return Math.abs(current - source) > Math.max(1, Math.abs(source) * 0.0001);
  return String(field.value || '') !== String(field.dataset.sourceValue || '');
}

function resetFieldToSource(field) {
  if (!field || field.dataset.sourceValue === undefined) return;
  field.value = field.dataset.sourceValue;
  field.dispatchEvent(new Event('input', { bubbles: true }));
  refreshSourceNote(field);
  renderSourceReview();
  if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
}

function resetAllSourceValues() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (field && field.dataset.sourceValue !== undefined) resetFieldToSource(field);
  }
  setDocStatus('<strong>Scenario values reset:</strong> all matched fields now equal the extracted source values.', 'good');
}

function clearSourceData() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (!field) continue;
    delete field.dataset.docKey;
    delete field.dataset.sourceValue;
    delete field.dataset.sourceCitation;
    delete field.dataset.sourceConfidence;
    delete field.dataset.sourceLabel;
    delete field.dataset.sourceDoc;
    delete field.dataset.sourcePage;
    delete field.dataset.sourceSnippet;
    const note = field.closest('label.field')?.querySelector('.source-note');
    if (note) note.remove();
  }
  MGT_DOC_STATE.records = {};
  renderSourceReview();
  setDocStatus('<strong>Source data cleared.</strong> Current inputs remain in place as manual scenario values.', 'warn');
}

function renderSourceReview() {
  const container = $('sourceReview');
  if (!container) return;
  const defs = DOCUMENT_FIELD_MAP || {};
  const keys = Object.keys(defs);
  if (!keys.length) {
    container.innerHTML = '<p class="small-note">This calculator relies primarily on service-specific assumptions. Use the editable fields for scenario planning.</p>';
    return;
  }
  const rows = keys.map(key => {
    const def = defs[key];
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const scenario = field ? field.value : record.scenarioValue;
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    const confidenceClass = String(record.confidence || 'Missing').toLowerCase();
    const status = !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value';
    const statusClass = !record.found ? 'missing' : adjusted ? 'adjusted' : 'high';
    return `<tr>
      <td>${escapeHtml(record.label)}</td>
      <td>${record.found ? escapeHtml(formatAuditValue(record.sourceValue, key)) : '<span class="status-pill missing">Not found</span>'}</td>
      <td>${escapeHtml(formatAuditValue(scenario, key))}</td>
      <td><span class="status-pill ${confidenceClass}">${escapeHtml(record.confidence || 'Missing')}</span></td>
      <td><span class="status-pill ${statusClass}">${status}</span></td>
      <td class="citation-cell">${escapeHtml(record.citation || '')}</td>
      <td>${record.found && field ? `<button class="secondary mini-button" type="button" onclick="resetSourceFieldByKey('${escapeHtml(key)}')">Reset</button>` : ''}</td>
    </tr>`;
  }).join('');
  container.innerHTML = `<div class="table-wrap"><table><thead><tr><th>Field</th><th>Source Value</th><th>Scenario Value Used</th><th>Confidence</th><th>Status</th><th>Source Citation</th><th>Action</th></tr></thead><tbody>${rows}</tbody></table></div>`;
}

function resetSourceFieldByKey(key) {
  const def = DOCUMENT_FIELD_MAP[key];
  const field = getFieldEl(key, def);
  resetFieldToSource(field);
}

function formatAuditValue(value, key) {
  const def = (DOCUMENT_FIELD_MAP || {})[key] || {};
  const n = Number(String(value || '0').replace(/,/g, ''));
  if ((def.type || 'money') === 'money' && Number.isFinite(n)) return money(n);
  if (def.type === 'percent' && Number.isFinite(n)) return `${n.toFixed(1)}%`;
  if (def.type === 'year' && Number.isFinite(n)) return String(Math.round(n));
  if (Number.isFinite(n)) return new Intl.NumberFormat('en-US', { maximumFractionDigits: 2 }).format(n);
  return String(value ?? '');
}

function downloadSourceAudit() {
  const defs = DOCUMENT_FIELD_MAP || {};
  const rows = [['Field', 'Source Value', 'Scenario Value Used', 'Confidence', 'Status', 'Citation', 'Source Snippet']];
  for (const [key, def] of Object.entries(defs)) {
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    rows.push([
      record.label,
      record.found ? formatAuditValue(record.sourceValue, key) : '',
      field ? formatAuditValue(field.value, key) : record.scenarioValue,
      record.confidence || 'Missing',
      !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value',
      record.citation || '',
      record.snippet || ''
    ]);
  }
  const csv = rows.map(row => row.map(csvEscape).join(',')).join('\n');
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = 'mgt-user-fee-source-audit.csv';
  document.body.appendChild(link);
  link.click();
  URL.revokeObjectURL(link.href);
  link.remove();
}


function runCalc() {
  const current = scenario(0);
  const custom = scenario(pctInput('customChange'));
  setText('currentNet', money(current.net));
  setText('currentRecovery', pct(current.recovery));
  setText('customNet', money(custom.net));
  setText('customRecovery', pct(custom.recovery));

  const scenarios = [-.20, -.10, 0, .10, .20, pctInput('customChange')];
  const labels = ['-20%', '-10%', 'Flat', '+10%', '+20%', 'Custom'];
  const data = scenarios.map(scenario);
  $('scenarioRows').innerHTML = data.map((r, idx) => `<tr><td>${labels[idx]}</td><td>${Math.round(r.volume).toLocaleString()}</td><td>${money(r.revenue)}</td><td>${money(r.cost)}</td><td>${money(r.net)}</td><td>${pct(r.recovery)}</td></tr>`).join('');

  const level = custom.net >= 0 ? 'good' : custom.recovery < .7 ? 'bad' : 'warn';
  setNotice('notice', level, custom.net >= 0
    ? `<strong>Custom scenario is solvent:</strong> projected fee revenue covers costs under the selected volume change.`
    : `<strong>Volume risk:</strong> the custom scenario creates a ${money(Math.abs(custom.net))} net deficit because fixed costs remain in place.`);

  makeChart({
    type: 'bar',
    data: { labels, datasets: [{ label: 'Net Position', data: data.map(r => r.net), backgroundColor: data.map(r => r.net >= 0 ? MGT_COLORS[1] : MGT_COLORS[3]), borderRadius: 10 }] },
    options: { responsive: true, plugins: { legend: { display: false } }, scales: { y: { ticks: { callback: v => money(v) } } } }
  });
}
initCalculator(runCalc);
initDocumentAssistant(runCalc);
    </script>
</body>
</html>

```


## 09_fund_balance_working_capital.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MGT | Fund Balance and Working Capital Calculator</title>
  <style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&family=Roboto+Condensed:wght@400;700&display=swap');
:root {
  --mgt-blue: #000F9E;
  --mgt-medium-blue: #0061C8;
  --mgt-soft-blue: #89B7E8;
  --mgt-purple: #B54096;
  --mgt-grey: #E6E6E6;
  --mgt-ink: #141827;
  --mgt-muted: #5f6675;
  --mgt-card: #ffffff;
  --mgt-bg: #f6f8fc;
  --mgt-good: #0f7b45;
  --mgt-warn: #a16207;
  --mgt-bad: #b42318;
  --radius-xl: 28px;
  --radius-md: 16px;
  --shadow: 0 22px 60px rgba(0, 15, 158, 0.16);
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(137,183,232,.45), transparent 34rem),
    linear-gradient(180deg, #ffffff 0%, var(--mgt-bg) 70%, #eef3ff 100%);
  color: var(--mgt-ink);
  font-family: 'Roboto', Arial, sans-serif;
  min-height: 100vh;
}
.page-shell { width: min(1180px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 42px; }
.hero {
  position: relative;
  overflow: hidden;
  color: #ffffff;
  padding: 32px;
  border-radius: var(--radius-xl);
  background: linear-gradient(135deg, var(--mgt-blue) 0%, var(--mgt-medium-blue) 58%, var(--mgt-purple) 116%);
  box-shadow: var(--shadow);
}
.hero::after {
  content: '';
  position: absolute;
  right: -80px;
  bottom: -100px;
  width: 330px;
  height: 330px;
  border-radius: 55% 45% 55% 45%;
  background: rgba(255,255,255,.12);
  transform: rotate(18deg);
}
.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  margin-bottom: 18px;
  padding: 18px 22px;
  background: #ffffff;
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: 24px;
  box-shadow: 0 14px 34px rgba(20, 24, 39, .07);
}
.brand-lockup {
  display: flex;
  align-items: center;
  gap: 18px;
  min-width: 0;
}
.mgt-logo {
  width: 150px;
  max-width: 38vw;
  height: auto;
  display: block;
  flex: 0 0 auto;
}
.site-tagline {
  border-left: 1px solid rgba(0, 15, 158, .22);
  padding-left: 18px;
  color: var(--mgt-blue);
  line-height: 1.25;
  font-weight: 500;
}
.site-tagline .eyebrow {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  text-transform: uppercase;
  letter-spacing: .08em;
  font-size: 14px;
  color: var(--mgt-muted);
  margin-bottom: 4px;
}

h1 {
  position: relative;
  z-index: 1;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-weight: 700;
  font-size: clamp(38px, 6vw, 70px);
  line-height: .92;
  margin: 0 0 16px;
  max-width: 780px;
}
.hero p { position: relative; z-index: 1; max-width: 820px; font-size: 18px; line-height: 1.55; margin: 0; color: rgba(255,255,255,.88); }
.tool-grid { display: grid; grid-template-columns: minmax(340px, .82fr) minmax(360px, 1fr); gap: 22px; margin-top: 22px; align-items: start; }
.panel {
  background: rgba(255,255,255,.94);
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: var(--radius-xl);
  box-shadow: 0 18px 48px rgba(20, 24, 39, .08);
  padding: 24px;
}
.panel h2, .panel h3 {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  color: var(--mgt-blue);
  line-height: 1;
  margin: 0 0 16px;
}
.panel h2 { font-size: 34px; }
.panel h3 { font-size: 26px; }
.help-text { color: var(--mgt-muted); line-height: 1.45; margin: -4px 0 18px; }
.field-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.field-grid.one { grid-template-columns: 1fr; }
label.field { display: grid; gap: 7px; }
label.field span, .table-label {
  font-size: 13px;
  color: var(--mgt-ink);
  font-weight: 700;
  letter-spacing: .01em;
}
input, select, textarea {
  width: 100%;
  border: 1px solid #d8deee;
  background: #fff;
  color: var(--mgt-ink);
  border-radius: 13px;
  padding: 12px 12px;
  font: 500 15px 'Roboto', Arial, sans-serif;
  outline: none;
  transition: border-color .18s ease, box-shadow .18s ease, transform .18s ease;
}
input:focus, select:focus, textarea:focus { border-color: var(--mgt-medium-blue); box-shadow: 0 0 0 4px rgba(0, 97, 200, .12); }
.btn-row { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 18px; }
button, .button-link {
  appearance: none;
  border: 0;
  border-radius: 999px;
  padding: 12px 18px;
  background: linear-gradient(135deg, var(--mgt-blue), var(--mgt-medium-blue));
  color: #fff;
  font: 700 15px 'Roboto', Arial, sans-serif;
  cursor: pointer;
  box-shadow: 0 12px 22px rgba(0, 15, 158, .22);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
button.secondary, .button-link.secondary { background: #fff; color: var(--mgt-blue); border: 1px solid rgba(0,15,158,.2); box-shadow: none; }
button:hover, .button-link:hover { transform: translateY(-1px); }
.metric-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
.metric {
  min-height: 102px;
  border-radius: 20px;
  padding: 16px;
  background: linear-gradient(180deg, #fff, #f8fbff);
  border: 1px solid rgba(0, 15, 158, .10);
}
.metric span { display: block; color: var(--mgt-muted); font-size: 13px; font-weight: 700; margin-bottom: 8px; }
.metric strong { display: block; font-family: 'Roboto Condensed', Arial, sans-serif; font-size: 34px; line-height: 1; color: var(--mgt-blue); }
.metric.full { grid-column: 1 / -1; }
.notice {
  margin-top: 16px;
  border-radius: 18px;
  padding: 16px;
  border-left: 6px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-ink);
  line-height: 1.45;
}
.notice.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.notice.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.notice.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.notice strong { color: var(--mgt-blue); }
.chart-wrap { margin-top: 18px; min-height: 260px; }
canvas { max-width: 100%; }
.small-note { font-size: 12px; color: var(--mgt-muted); line-height: 1.45; margin-top: 14px; }
.table-wrap { width: 100%; overflow-x: auto; border: 1px solid rgba(0,15,158,.1); border-radius: 18px; }
table { width: 100%; border-collapse: collapse; min-width: 760px; background: #fff; }
th, td { border-bottom: 1px solid #edf1f8; padding: 10px; text-align: left; vertical-align: middle; }
th { color: var(--mgt-blue); font: 700 13px 'Roboto Condensed', Arial, sans-serif; letter-spacing: .06em; text-transform: uppercase; background: #f8fbff; }
td input, td select { min-width: 110px; padding: 9px; border-radius: 10px; }
td:first-child input { min-width: 180px; }
.badge { display: inline-flex; align-items: center; border-radius: 999px; padding: 5px 10px; font-size: 12px; font-weight: 700; background: #edf4ff; color: var(--mgt-blue); }
.badge.good { background: #dcfce7; color: #166534; }
.badge.warn { background: #fef3c7; color: #92400e; }
.badge.bad { background: #fee2e2; color: #991b1b; }
.footer {
  margin-top: 18px;
  color: var(--mgt-muted);
  text-align: center;
  font-size: 12px;
  line-height: 1.5;
}
.footer strong { color: var(--mgt-blue); }
@media (max-width: 900px) {
  .tool-grid { grid-template-columns: 1fr; }
  .field-grid, .metric-grid { grid-template-columns: 1fr; }
  .hero { padding: 26px; }
  .site-header { align-items: flex-start; }
  .brand-lockup { align-items: flex-start; }
  .mgt-logo { width: 128px; max-width: 42vw; }
}
@media (max-width: 620px) {
  .site-header { padding: 16px; }
  .brand-lockup { gap: 14px; }
  .site-tagline { font-size: 14px; padding-left: 14px; }
}
@media print {
  body { background: #fff; }
  .page-shell { width: 100%; padding: 0; }
  .hero, .panel { box-shadow: none; }
  button, .btn-row { display: none; }
}


/* Document import, source citation, and scenario override layer */
.doc-import-card {
  margin: 0 0 22px;
  padding: 18px;
  border: 1px solid rgba(0, 15, 158, .13);
  border-radius: 22px;
  background: linear-gradient(180deg, #ffffff, #f8fbff);
}
.doc-import-card h3 { margin-bottom: 8px; }
.upload-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.file-field input[type="file"] { padding: 10px; background: #ffffff; }
.btn-row.compact { margin-top: 12px; gap: 10px; }
.doc-status {
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 16px;
  background: #f4f8ff;
  border-left: 5px solid var(--mgt-medium-blue);
  color: var(--mgt-ink);
  line-height: 1.45;
}
.doc-status.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.doc-status.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.doc-status.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.source-review { margin-top: 14px; }
.source-review summary {
  cursor: pointer;
  color: var(--mgt-blue);
  font-weight: 700;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-size: 18px;
}
.source-note {
  margin-top: 8px;
  padding: 9px 10px;
  border-radius: 12px;
  border-left: 4px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-muted);
  font-size: 12px;
  line-height: 1.35;
}
.source-note.adjusted { border-left-color: var(--mgt-purple); background: #fff7fd; }
.source-note strong { color: var(--mgt-blue); }
.source-note button, .mini-button {
  margin-top: 8px;
  padding: 7px 10px;
  border-radius: 999px;
  font-size: 12px;
  box-shadow: none;
}
.source-review-table { margin-top: 10px; }
.source-review-table table { min-width: 980px; }
.source-review-table td, .source-review-table th { font-size: 12px; }
.source-review-table .citation-cell { max-width: 340px; line-height: 1.35; }
.status-pill {
  display: inline-flex;
  border-radius: 999px;
  padding: 4px 9px;
  font-size: 11px;
  font-weight: 700;
  background: #edf4ff;
  color: var(--mgt-blue);
  white-space: nowrap;
}
.status-pill.adjusted { background: #fce7f3; color: #9d174d; }
.status-pill.missing { background: #f3f4f6; color: #4b5563; }
.status-pill.high { background: #dcfce7; color: #166534; }
.status-pill.medium { background: #fef3c7; color: #92400e; }
.status-pill.low { background: #fee2e2; color: #991b1b; }
.audit-note { color: var(--mgt-muted); font-size: 12px; line-height: 1.45; margin: 10px 0 0; }
@media (max-width: 900px) { .upload-grid { grid-template-columns: 1fr; } }

</style>
</head>
<body>
  <div class="page-shell">
    <div class="site-header">
      <div class="brand-lockup">
        <img class="mgt-logo" src="data:image/png;base64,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" alt="MGT" />
        <div class="site-tagline">
          <div class="eyebrow">Strategic Financial Planning</div>
          <div>Impacting communities for good.</div>
        </div>
      </div>
    </div>
    <header class="hero">
      <h1>Fund Balance and Working Capital Calculator</h1>
      <p>Estimate working capital adequacy, projected fund balance, and years to depletion for fee-supported funds.</p>
    </header>

    <main class="tool-grid">
      <section class="panel">
        <h2>Enter fund balance and reserve assumptions</h2>
        
        
        <div class="doc-import-card">
          <h3>Optional Budget / ACFR Import</h3>
          <p class="help-text">Upload PDF versions of a budget and/or ACFR. Extraction runs in the user's browser, pre-fills likely fields, cites source pages, and keeps every input editable for scenario planning.</p>
          <div class="upload-grid">
            <label class="field file-field"><span>Budget PDF(s)</span><input id="budgetFiles" type="file" accept="application/pdf" multiple></label>
            <label class="field file-field"><span>ACFR PDF(s)</span><input id="acfrFiles" type="file" accept="application/pdf" multiple></label>
          </div>
          <div class="btn-row compact">
            <button id="extractDocsBtn" type="button">Extract and Pre-Fill</button>
            <button id="resetSourceBtn" class="secondary" type="button">Reset to Source Values</button>
            <button id="downloadAuditBtn" class="secondary" type="button">Download Source Audit</button>
            <button id="clearSourceBtn" class="secondary" type="button">Clear Source Data</button>
          </div>
          <div id="docStatus" class="doc-status">No document import has been run. Manual entry and scenario overrides are always available.</div>
          <details class="source-review" open>
            <summary>Source values and scenario overrides</summary>
            <div id="sourceReview" class="source-review-table"></div>
            <p class="audit-note">The calculator uses the scenario value in the editable input field. Source values are retained for citation, reset, and audit trail purposes.</p>
          </details>
        </div>
<p class="help-text">Use this for enterprise funds, permitting funds, inspection funds, special revenue funds, health funds, and other fee-supported operations.</p>
        <div class="field-grid">
          <label class="field"><span>Current fund balance ($)</span><input id="fundBalance" type="number" value="1850000" min="0" step="1000"></label>
          <label class="field"><span>Annual operating expenses ($)</span><input id="expenses" type="number" value="4200000" min="0" step="1000"></label>
          <label class="field"><span>Annual fee revenue ($)</span><input id="feeRevenue" type="number" value="3700000" min="0" step="1000"></label>
          <label class="field"><span>Annual non-fee revenue ($)</span><input id="nonFeeRevenue" type="number" value="150000" min="0" step="1000"></label>
          <label class="field"><span>Annual capital / debt transfer ($)</span><input id="capitalTransfer" type="number" value="250000" min="0" step="1000"></label>
          <label class="field"><span>Reserve target months</span><input id="reserveMonths" type="number" value="3" min="0" max="24" step="0.5"></label>
          <label class="field"><span>Projection years</span><input id="years" type="number" value="5" min="1" max="20" step="1"></label>
          <label class="field"><span>Annual expense growth (%)</span><input id="expenseGrowth" type="number" value="4" min="-10" max="25" step="0.1"></label>
          <label class="field"><span>Annual revenue growth (%)</span><input id="revenueGrowth" type="number" value="2" min="-10" max="25" step="0.1"></label>
        </div>
    
        <div class="btn-row">
          <button id="runBtn" type="button">Run Calculation</button>
          <button class="secondary" type="button" onclick="window.print()">Print / Save PDF</button>
        </div>
        <p class="small-note">This calculator is a directional estimate only. It is not a fee study, legal opinion, or rate adoption recommendation.</p>
      </section>
      <section class="panel">
        <h2>Results</h2>
        
        <div class="metric-grid">
          <div class="metric"><span>Required working capital</span><strong id="requiredReserve">$0</strong></div>
          <div class="metric"><span>Reserve surplus / shortfall</span><strong id="reserveGap">$0</strong></div>
          <div class="metric"><span>Current annual net position</span><strong id="annualNet">$0</strong></div>
          <div class="metric"><span>Years to depletion</span><strong id="depletionYears">N/A</strong></div>
          <div class="metric full"><span>Final projected fund balance</span><strong id="finalBalance">$0</strong></div>
        </div>
        <div id="notice" class="notice"></div>
        <div class="chart-wrap"><canvas id="chart"></canvas></div>
    
      </section>
    </main>

    <footer class="footer">
      <strong>MGT</strong> | Estimate-only user fee diagnostic. Copy this standalone HTML file into GitHub Pages as index.html.
    </footer>
  </div>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script>
const $ = (id) => document.getElementById(id);
const MGT_COLORS = ['#000F9E', '#0061C8', '#89B7E8', '#B54096', '#5f6675', '#E6E6E6'];
let mgtChart;
function num(id) {
  const el = $(id);
  if (!el) return 0;
  const raw = String(el.value || '0').replace(/,/g, '').trim();
  const n = Number(raw);
  return Number.isFinite(n) ? n : 0;
}
function money(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(n);
}
function money1(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 1 }).format(n);
}
function pct(value) {
  const n = Number.isFinite(value) ? value : 0;
  return `${(n * 100).toFixed(1)}%`;
}
function pctInput(id) { return num(id) / 100; }
function safeDiv(a, b) { return b ? a / b : 0; }
function setText(id, value) { const el = $(id); if (el) el.textContent = value; }
function setNotice(id, level, html) {
  const el = $(id);
  if (!el) return;
  el.className = `notice ${level || ''}`.trim();
  el.innerHTML = html;
}
function makeChart(config) {
  const canvas = $('chart');
  if (!canvas || !window.Chart) return;
  if (mgtChart) mgtChart.destroy();
  Chart.defaults.font.family = "Roboto, Arial, sans-serif";
  Chart.defaults.color = '#141827';
  mgtChart = new Chart(canvas, config);
}
function getCurrentYear() { return new Date().getFullYear(); }
function initCalculator(run) {
  document.querySelectorAll('input, select, textarea').forEach((el) => {
    el.addEventListener('input', run);
    el.addEventListener('change', run);
  });
  const btn = $('runBtn');
  if (btn) btn.addEventListener('click', run);
  run();
}


const DOCUMENT_FIELD_MAP = {
  "fundBalance": {
    "label": "Current fund balance / working capital",
    "source": [
      "acfr",
      "budget"
    ],
    "preferredSource": "acfr",
    "terms": [
      "fund balance",
      "net position",
      "working capital",
      "unrestricted net position"
    ],
    "type": "money",
    "pick": "first"
  },
  "expenses": {
    "label": "Annual operating expenses",
    "source": [
      "acfr",
      "budget"
    ],
    "preferredSource": "acfr",
    "terms": [
      "operating expenses",
      "total expenses",
      "total expenditures",
      "operating expenditures"
    ],
    "type": "money",
    "pick": "first"
  },
  "feeRevenue": {
    "label": "Annual fee revenue",
    "source": [
      "acfr",
      "budget"
    ],
    "preferredSource": "acfr",
    "type": "money",
    "components": [
      {
        "label": "Charges for services",
        "terms": [
          "charges for services",
          "charges services"
        ]
      },
      {
        "label": "Licenses and permits",
        "terms": [
          "licenses and permits",
          "permits and licenses"
        ]
      }
    ],
    "pick": "first"
  },
  "nonFeeRevenue": {
    "label": "Annual non-fee revenue",
    "source": [
      "acfr",
      "budget"
    ],
    "preferredSource": "acfr",
    "terms": [
      "intergovernmental",
      "investment income",
      "miscellaneous revenue",
      "other revenues",
      "grants"
    ],
    "type": "money",
    "pick": "first"
  },
  "capitalTransfer": {
    "label": "Annual capital / transfer need",
    "source": [
      "budget",
      "acfr"
    ],
    "preferredSource": "budget",
    "terms": [
      "capital transfer",
      "transfer out",
      "transfers out",
      "capital outlay",
      "capital projects"
    ],
    "type": "money",
    "pick": "last"
  }
};


const MGT_DOC_STATE = { records: {}, run: null, importedAt: null };

function initDocumentAssistant(run) {
  MGT_DOC_STATE.run = run;
  setupPdfJsWorker();
  const extractBtn = $('extractDocsBtn');
  const resetBtn = $('resetSourceBtn');
  const clearBtn = $('clearSourceBtn');
  const auditBtn = $('downloadAuditBtn');
  if (extractBtn) extractBtn.addEventListener('click', extractDocumentsAndPopulate);
  if (resetBtn) resetBtn.addEventListener('click', resetAllSourceValues);
  if (clearBtn) clearBtn.addEventListener('click', clearSourceData);
  if (auditBtn) auditBtn.addEventListener('click', downloadSourceAudit);
  document.addEventListener('input', (event) => {
    const el = event.target;
    if (el && el.dataset && el.dataset.docKey) {
      refreshSourceNote(el);
      renderSourceReview();
    }
  }, true);
  renderSourceReview();
}

function setupPdfJsWorker() {
  if (window.pdfjsLib && window.pdfjsLib.GlobalWorkerOptions) {
    window.pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
  }
}

function setDocStatus(html, level = '') {
  const el = $('docStatus');
  if (!el) return;
  el.className = `doc-status ${level}`.trim();
  el.innerHTML = html;
}

function getFieldEl(key, def) {
  if (def && def.selector) return document.querySelector(def.selector);
  return $(def && def.id ? def.id : key);
}

function normalizeText(text) {
  return String(text || '').toLowerCase().replace(/&/g, ' and ').replace(/[^a-z0-9%$.,()\-\s]/g, ' ').replace(/\s+/g, ' ').trim();
}

function escapeHtml(value) {
  return String(value ?? '').replace(/[&<>'"]/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;' }[ch]));
}

function csvEscape(value) {
  const s = String(value ?? '');
  return /[",\n]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
}

async function extractDocumentsAndPopulate() {
  if (!window.pdfjsLib) {
    setDocStatus('<strong>PDF parser unavailable:</strong> PDF.js did not load. Check the browser connection or CDN policy.', 'bad');
    return;
  }
  const budgetFiles = [...(($('budgetFiles') || {}).files || [])].map(file => ({ file, docType: 'budget' }));
  const acfrFiles = [...(($('acfrFiles') || {}).files || [])].map(file => ({ file, docType: 'acfr' }));
  const files = [...budgetFiles, ...acfrFiles];
  if (!files.length) {
    setDocStatus('<strong>No files selected.</strong> Upload at least one Budget or ACFR PDF, or keep using manual scenario inputs.', 'warn');
    return;
  }
  if (!Object.keys(DOCUMENT_FIELD_MAP || {}).length) {
    setDocStatus('<strong>No document-mapped fields on this calculator.</strong> Use manual inputs for service-level assumptions and scenarios.', 'warn');
    return;
  }
  try {
    setDocStatus(`<strong>Reading ${files.length} PDF file(s)...</strong> This may take a minute for large ACFR or budget books.`);
    const docs = [];
    for (const item of files) {
      docs.push(await extractPdfFile(item.file, item.docType));
    }
    const records = {};
    let matched = 0;
    for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
      const field = getFieldEl(key, def);
      if (!field) continue;
      const candidate = findBestCandidate(docs, def);
      if (candidate) {
        applyCandidateToField(key, def, field, candidate);
        records[key] = buildRecord(key, def, field, candidate);
        matched += 1;
      } else {
        records[key] = buildMissingRecord(key, def, field);
      }
    }
    MGT_DOC_STATE.records = records;
    MGT_DOC_STATE.importedAt = new Date().toISOString();
    renderSourceReview();
    if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
    setDocStatus(`<strong>Extraction complete:</strong> ${matched} of ${Object.keys(records).length} mapped field(s) were pre-filled. Review the source table and override scenario values as needed.`, matched ? 'good' : 'warn');
  } catch (error) {
    console.error(error);
    setDocStatus(`<strong>Extraction failed:</strong> ${escapeHtml(error.message || error)}. Manual entry still works.`, 'bad');
  }
}

async function extractPdfFile(file, docType) {
  const data = await file.arrayBuffer();
  const pdf = await window.pdfjsLib.getDocument({ data }).promise;
  const pages = [];
  for (let pageNumber = 1; pageNumber <= pdf.numPages; pageNumber += 1) {
    const page = await pdf.getPage(pageNumber);
    const content = await page.getTextContent();
    const lines = groupTextIntoLines(content.items || []);
    pages.push({ docName: file.name, docType, pageNumber, lines, text: lines.join('\n') });
  }
  return { docName: file.name, docType, pages };
}

function groupTextIntoLines(items) {
  const points = items
    .filter(item => String(item.str || '').trim())
    .map(item => ({ str: String(item.str).trim(), x: Number(item.transform && item.transform[4]) || 0, y: Number(item.transform && item.transform[5]) || 0 }))
    .sort((a, b) => Math.abs(b.y - a.y) > 3 ? b.y - a.y : a.x - b.x);
  const rows = [];
  for (const point of points) {
    let row = rows.find(r => Math.abs(r.y - point.y) <= 3);
    if (!row) {
      row = { y: point.y, items: [] };
      rows.push(row);
    }
    row.items.push(point);
  }
  return rows
    .sort((a, b) => b.y - a.y)
    .map(row => row.items.sort((a, b) => a.x - b.x).map(item => item.str).join(' ').replace(/\s+/g, ' ').trim())
    .filter(Boolean);
}

function findBestCandidate(docs, def) {
  if (def.components && def.components.length) return findCompositeCandidate(docs, def);
  return findSingleCandidate(docs, def);
}

function findCompositeCandidate(docs, def) {
  const pieces = [];
  const used = new Set();
  for (const component of def.components) {
    const candidate = findSingleCandidate(docs, { ...def, ...component, components: null });
    if (!candidate) continue;
    const key = `${candidate.docName}|${candidate.page}|${candidate.lineIndex}|${candidate.value}`;
    if (used.has(key)) continue;
    used.add(key);
    candidate.componentLabel = component.label || component.terms?.[0] || def.label;
    pieces.push(candidate);
  }
  if (!pieces.length) return null;
  const value = pieces.reduce((sum, item) => sum + item.value, 0);
  const confidence = pieces.length >= 2 && pieces.every(p => p.confidence === 'High') ? 'High' : pieces.some(p => p.confidence === 'Low') ? 'Low' : 'Medium';
  return {
    value,
    confidence,
    docName: pieces.map(p => p.docName).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    docType: pieces.map(p => p.docType).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    page: pieces.map(p => p.page).join(', '),
    lineIndex: -1,
    matchedTerm: pieces.map(p => p.componentLabel).join(' + '),
    snippet: pieces.map(p => `${p.componentLabel}: ${p.snippet}`).join(' | '),
    citation: pieces.map(p => `${p.componentLabel}: ${p.citation}`).join('; '),
    pieces
  };
}

function findSingleCandidate(docs, def) {
  const candidates = [];
  const allowedSources = (def.source || ['budget', 'acfr']).map(s => String(s).toLowerCase());
  const preferredSource = String(def.preferredSource || '').toLowerCase();
  const terms = (def.terms || []).map(normalizeText).filter(Boolean);
  if (!terms.length) return null;
  for (const doc of docs) {
    if (!allowedSources.includes(String(doc.docType).toLowerCase())) continue;
    for (const page of doc.pages) {
      for (let i = 0; i < page.lines.length; i += 1) {
        const line = page.lines[i];
        const normLine = normalizeText(line);
        const matchedTerm = terms.find(term => normLine.includes(term));
        if (!matchedTerm) continue;
        const contextLines = page.lines.slice(Math.max(0, i - 1), Math.min(page.lines.length, i + 3));
        const lineOnlyValues = extractValuesByType(line, def);
        const contextValues = lineOnlyValues.length ? lineOnlyValues : extractValuesByType(contextLines.join(' '), def);
        if (!contextValues.length) continue;
        const value = selectCandidateValue(contextValues, def, doc.docType);
        if (value === null || value === undefined || Number.isNaN(value)) continue;
        if (typeof def.min === 'number' && value < def.min) continue;
        if (typeof def.max === 'number' && value > def.max) continue;
        const confidence = lineOnlyValues.length ? 'High' : 'Medium';
        let score = 50 + matchedTerm.length;
        if (lineOnlyValues.length) score += 20;
        if (preferredSource && preferredSource === doc.docType) score += 18;
        if (!preferredSource && doc.docType === 'budget') score += 4;
        if (def.type === 'money' || !def.type) score += Math.min(Math.abs(value) / 1000000, 12);
        candidates.push({
          value: roundCandidateValue(value, def),
          confidence,
          score,
          docName: doc.docName,
          docType: doc.docType,
          page: page.pageNumber,
          lineIndex: i + 1,
          matchedTerm,
          snippet: contextLines.join(' ').slice(0, 420),
          citation: `${doc.docName}, p. ${page.pageNumber}, near "${line.slice(0, 140)}"`
        });
      }
    }
  }
  if (!candidates.length) return null;
  return candidates.sort((a, b) => b.score - a.score)[0];
}

function extractValuesByType(text, def) {
  const type = def.type || 'money';
  if (type === 'year') return extractYears(text, def);
  if (type === 'percent') return extractPercents(text, def);
  if (type === 'number' || type === 'fte' || type === 'hours') return extractPlainNumbers(text, def);
  return extractMoneyAmounts(text, def);
}

function extractMoneyAmounts(text, def = {}) {
  const regex = /(\(\s*\$?\s*\d{1,3}(?:,\d{3})+(?:\.\d+)?\s*\)|-?\$\s*\d+(?:,\d{3})*(?:\.\d+)?|-?\d{1,3}(?:,\d{3})+(?:\.\d+)?)/g;
  const matches = String(text || '').match(regex) || [];
  const min = typeof def.min === 'number' ? def.min : 1000;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(token => {
    const negative = /\(/.test(token) || /^\s*-/.test(token);
    const n = Number(token.replace(/[^0-9.]/g, ''));
    return negative ? -n : n;
  }).filter(n => Number.isFinite(n) && Math.abs(n) >= min && Math.abs(n) <= max);
}

function extractYears(text, def = {}) {
  const current = getCurrentYear();
  const min = typeof def.min === 'number' ? def.min : 1990;
  const max = typeof def.max === 'number' ? def.max : current + 1;
  const matches = String(text || '').match(/\b(?:19|20)\d{2}\b/g) || [];
  return [...new Set(matches.map(Number))].filter(n => n >= min && n <= max);
}

function extractPercents(text, def = {}) {
  const matches = String(text || '').match(/-?\d{1,3}(?:\.\d+)?\s*%/g) || [];
  const min = typeof def.min === 'number' ? def.min : -100;
  const max = typeof def.max === 'number' ? def.max : 300;
  return matches.map(token => Number(token.replace(/[^0-9.-]/g, ''))).filter(n => Number.isFinite(n) && n >= min && n <= max);
}

function extractPlainNumbers(text, def = {}) {
  const matches = String(text || '').match(/\b-?\d{1,6}(?:\.\d+)?\b/g) || [];
  const min = typeof def.min === 'number' ? def.min : 0;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(Number).filter(n => Number.isFinite(n) && n >= min && n <= max && (n < 1900 || n > 2100));
}

function selectCandidateValue(values, def, docType) {
  if (!values.length) return null;
  if (def.pick === 'largest') return values.slice().sort((a, b) => Math.abs(b) - Math.abs(a))[0];
  if (def.pick === 'smallest') return values.slice().sort((a, b) => Math.abs(a) - Math.abs(b))[0];
  if (def.pick === 'first') return values[0];
  if (def.pick === 'latestYear') return values.slice().sort((a, b) => b - a)[0];
  if (def.pick === 'earliestYear') return values.slice().sort((a, b) => a - b)[0];
  if ((def.type || 'money') === 'year') return values.slice().sort((a, b) => b - a)[0];
  if (docType === 'acfr') return values[0];
  return values[values.length - 1];
}

function roundCandidateValue(value, def) {
  if (def.type === 'percent') return Math.round(value * 10) / 10;
  if (def.type === 'number' || def.type === 'fte' || def.type === 'hours') return Math.round(value * 100) / 100;
  return Math.round(value);
}

function applyCandidateToField(key, def, field, candidate) {
  field.value = candidate.value;
  field.dataset.docKey = key;
  field.dataset.sourceValue = String(candidate.value);
  field.dataset.sourceCitation = candidate.citation;
  field.dataset.sourceConfidence = candidate.confidence;
  field.dataset.sourceLabel = def.label || field.closest('label')?.querySelector('span')?.textContent || key;
  field.dataset.sourceDoc = candidate.docName;
  field.dataset.sourcePage = String(candidate.page || '');
  field.dataset.sourceSnippet = candidate.snippet || '';
  annotateField(field);
  field.dispatchEvent(new Event('input', { bubbles: true }));
}

function buildRecord(key, def, field, candidate) {
  return {
    key,
    label: def.label || field.dataset.sourceLabel || key,
    type: def.type || 'money',
    found: true,
    sourceValue: candidate.value,
    scenarioValue: field.value,
    citation: candidate.citation,
    confidence: candidate.confidence,
    docName: candidate.docName,
    page: candidate.page,
    snippet: candidate.snippet || ''
  };
}

function buildMissingRecord(key, def, field) {
  return {
    key,
    label: def.label || field.closest('label')?.querySelector('span')?.textContent || key,
    type: def.type || 'money',
    found: false,
    sourceValue: '',
    scenarioValue: field ? field.value : '',
    citation: 'No confident match found in uploaded PDFs.',
    confidence: 'Missing',
    docName: '',
    page: '',
    snippet: ''
  };
}

function annotateField(field) {
  const label = field.closest('label.field');
  if (!label) return;
  let note = label.querySelector('.source-note');
  if (!note) {
    note = document.createElement('div');
    note.className = 'source-note';
    label.appendChild(note);
  }
  refreshSourceNote(field);
}

function refreshSourceNote(field) {
  const label = field.closest('label.field');
  if (!label) return;
  const note = label.querySelector('.source-note');
  if (!note || !field.dataset.sourceValue) return;
  const adjusted = isFieldAdjusted(field);
  note.className = `source-note ${adjusted ? 'adjusted' : ''}`.trim();
  note.innerHTML = `<strong>${adjusted ? 'Scenario override' : 'Source value'}:</strong> ${escapeHtml(formatAuditValue(field.dataset.sourceValue, field.dataset.docKey))}<br>${escapeHtml(field.dataset.sourceCitation || '')}<br><button class="secondary mini-button" type="button" data-reset-field="${escapeHtml(field.dataset.docKey)}">Reset to source</button>`;
  const reset = note.querySelector('[data-reset-field]');
  if (reset) reset.addEventListener('click', () => resetFieldToSource(field));
}

function isFieldAdjusted(field) {
  if (!field || !field.dataset || field.dataset.sourceValue === undefined) return false;
  const current = Number(String(field.value || '0').replace(/,/g, ''));
  const source = Number(String(field.dataset.sourceValue || '0').replace(/,/g, ''));
  if (Number.isFinite(current) && Number.isFinite(source)) return Math.abs(current - source) > Math.max(1, Math.abs(source) * 0.0001);
  return String(field.value || '') !== String(field.dataset.sourceValue || '');
}

function resetFieldToSource(field) {
  if (!field || field.dataset.sourceValue === undefined) return;
  field.value = field.dataset.sourceValue;
  field.dispatchEvent(new Event('input', { bubbles: true }));
  refreshSourceNote(field);
  renderSourceReview();
  if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
}

function resetAllSourceValues() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (field && field.dataset.sourceValue !== undefined) resetFieldToSource(field);
  }
  setDocStatus('<strong>Scenario values reset:</strong> all matched fields now equal the extracted source values.', 'good');
}

function clearSourceData() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (!field) continue;
    delete field.dataset.docKey;
    delete field.dataset.sourceValue;
    delete field.dataset.sourceCitation;
    delete field.dataset.sourceConfidence;
    delete field.dataset.sourceLabel;
    delete field.dataset.sourceDoc;
    delete field.dataset.sourcePage;
    delete field.dataset.sourceSnippet;
    const note = field.closest('label.field')?.querySelector('.source-note');
    if (note) note.remove();
  }
  MGT_DOC_STATE.records = {};
  renderSourceReview();
  setDocStatus('<strong>Source data cleared.</strong> Current inputs remain in place as manual scenario values.', 'warn');
}

function renderSourceReview() {
  const container = $('sourceReview');
  if (!container) return;
  const defs = DOCUMENT_FIELD_MAP || {};
  const keys = Object.keys(defs);
  if (!keys.length) {
    container.innerHTML = '<p class="small-note">This calculator relies primarily on service-specific assumptions. Use the editable fields for scenario planning.</p>';
    return;
  }
  const rows = keys.map(key => {
    const def = defs[key];
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const scenario = field ? field.value : record.scenarioValue;
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    const confidenceClass = String(record.confidence || 'Missing').toLowerCase();
    const status = !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value';
    const statusClass = !record.found ? 'missing' : adjusted ? 'adjusted' : 'high';
    return `<tr>
      <td>${escapeHtml(record.label)}</td>
      <td>${record.found ? escapeHtml(formatAuditValue(record.sourceValue, key)) : '<span class="status-pill missing">Not found</span>'}</td>
      <td>${escapeHtml(formatAuditValue(scenario, key))}</td>
      <td><span class="status-pill ${confidenceClass}">${escapeHtml(record.confidence || 'Missing')}</span></td>
      <td><span class="status-pill ${statusClass}">${status}</span></td>
      <td class="citation-cell">${escapeHtml(record.citation || '')}</td>
      <td>${record.found && field ? `<button class="secondary mini-button" type="button" onclick="resetSourceFieldByKey('${escapeHtml(key)}')">Reset</button>` : ''}</td>
    </tr>`;
  }).join('');
  container.innerHTML = `<div class="table-wrap"><table><thead><tr><th>Field</th><th>Source Value</th><th>Scenario Value Used</th><th>Confidence</th><th>Status</th><th>Source Citation</th><th>Action</th></tr></thead><tbody>${rows}</tbody></table></div>`;
}

function resetSourceFieldByKey(key) {
  const def = DOCUMENT_FIELD_MAP[key];
  const field = getFieldEl(key, def);
  resetFieldToSource(field);
}

function formatAuditValue(value, key) {
  const def = (DOCUMENT_FIELD_MAP || {})[key] || {};
  const n = Number(String(value || '0').replace(/,/g, ''));
  if ((def.type || 'money') === 'money' && Number.isFinite(n)) return money(n);
  if (def.type === 'percent' && Number.isFinite(n)) return `${n.toFixed(1)}%`;
  if (def.type === 'year' && Number.isFinite(n)) return String(Math.round(n));
  if (Number.isFinite(n)) return new Intl.NumberFormat('en-US', { maximumFractionDigits: 2 }).format(n);
  return String(value ?? '');
}

function downloadSourceAudit() {
  const defs = DOCUMENT_FIELD_MAP || {};
  const rows = [['Field', 'Source Value', 'Scenario Value Used', 'Confidence', 'Status', 'Citation', 'Source Snippet']];
  for (const [key, def] of Object.entries(defs)) {
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    rows.push([
      record.label,
      record.found ? formatAuditValue(record.sourceValue, key) : '',
      field ? formatAuditValue(field.value, key) : record.scenarioValue,
      record.confidence || 'Missing',
      !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value',
      record.citation || '',
      record.snippet || ''
    ]);
  }
  const csv = rows.map(row => row.map(csvEscape).join(',')).join('\n');
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = 'mgt-user-fee-source-audit.csv';
  document.body.appendChild(link);
  link.click();
  URL.revokeObjectURL(link.href);
  link.remove();
}


function runCalc() {
  const fundBalance = num('fundBalance');
  const expenses = num('expenses');
  const revenue = num('feeRevenue') + num('nonFeeRevenue');
  const capitalTransfer = num('capitalTransfer');
  const requiredReserve = expenses * num('reserveMonths') / 12;
  const reserveGap = fundBalance - requiredReserve;
  const annualNet = revenue - expenses - capitalTransfer;
  const depletion = annualNet < 0 ? safeDiv(fundBalance, Math.abs(annualNet)) : Infinity;
  const years = Math.max(1, Math.round(num('years')));
  const eg = pctInput('expenseGrowth');
  const rg = pctInput('revenueGrowth');

  let balance = fundBalance;
  const labels = ['Current'];
  const balances = [fundBalance];
  for (let t = 1; t <= years; t++) {
    const e = expenses * Math.pow(1 + eg, t);
    const r = revenue * Math.pow(1 + rg, t);
    const c = capitalTransfer * Math.pow(1 + eg, t);
    balance += r - e - c;
    labels.push(`Year ${t}`);
    balances.push(balance);
  }

  setText('requiredReserve', money(requiredReserve));
  setText('reserveGap', money(reserveGap));
  setText('annualNet', money(annualNet));
  setText('depletionYears', Number.isFinite(depletion) ? depletion.toFixed(1) : 'N/A');
  setText('finalBalance', money(balance));

  const level = balance < 0 || reserveGap < -requiredReserve * .25 ? 'bad' : reserveGap < 0 || annualNet < 0 ? 'warn' : 'good';
  setNotice('notice', level, balance < 0
    ? `<strong>Fund stress:</strong> projected fund balance turns negative within the projection period.`
    : reserveGap < 0
      ? `<strong>Reserve shortfall:</strong> current fund balance is ${money(Math.abs(reserveGap))} below the selected working capital target.`
      : `<strong>Reserve target met:</strong> current fund balance exceeds the selected working capital target.`);

  makeChart({
    type: 'line',
    data: { labels, datasets: [{ label: 'Projected Fund Balance', data: balances, borderColor: MGT_COLORS[0], backgroundColor: 'rgba(0,15,158,.10)', fill: true, tension: .25 }] },
    options: { responsive: true, scales: { y: { ticks: { callback: v => money(v) } } } }
  });
}
initCalculator(runCalc);
initDocumentAssistant(runCalc);
    </script>
</body>
</html>

```


## 10_fee_increase_scenario_builder.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MGT | Fee Increase Scenario Builder</title>
  <style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&family=Roboto+Condensed:wght@400;700&display=swap');
:root {
  --mgt-blue: #000F9E;
  --mgt-medium-blue: #0061C8;
  --mgt-soft-blue: #89B7E8;
  --mgt-purple: #B54096;
  --mgt-grey: #E6E6E6;
  --mgt-ink: #141827;
  --mgt-muted: #5f6675;
  --mgt-card: #ffffff;
  --mgt-bg: #f6f8fc;
  --mgt-good: #0f7b45;
  --mgt-warn: #a16207;
  --mgt-bad: #b42318;
  --radius-xl: 28px;
  --radius-md: 16px;
  --shadow: 0 22px 60px rgba(0, 15, 158, 0.16);
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(137,183,232,.45), transparent 34rem),
    linear-gradient(180deg, #ffffff 0%, var(--mgt-bg) 70%, #eef3ff 100%);
  color: var(--mgt-ink);
  font-family: 'Roboto', Arial, sans-serif;
  min-height: 100vh;
}
.page-shell { width: min(1180px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 42px; }
.hero {
  position: relative;
  overflow: hidden;
  color: #ffffff;
  padding: 32px;
  border-radius: var(--radius-xl);
  background: linear-gradient(135deg, var(--mgt-blue) 0%, var(--mgt-medium-blue) 58%, var(--mgt-purple) 116%);
  box-shadow: var(--shadow);
}
.hero::after {
  content: '';
  position: absolute;
  right: -80px;
  bottom: -100px;
  width: 330px;
  height: 330px;
  border-radius: 55% 45% 55% 45%;
  background: rgba(255,255,255,.12);
  transform: rotate(18deg);
}
.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  margin-bottom: 18px;
  padding: 18px 22px;
  background: #ffffff;
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: 24px;
  box-shadow: 0 14px 34px rgba(20, 24, 39, .07);
}
.brand-lockup {
  display: flex;
  align-items: center;
  gap: 18px;
  min-width: 0;
}
.mgt-logo {
  width: 150px;
  max-width: 38vw;
  height: auto;
  display: block;
  flex: 0 0 auto;
}
.site-tagline {
  border-left: 1px solid rgba(0, 15, 158, .22);
  padding-left: 18px;
  color: var(--mgt-blue);
  line-height: 1.25;
  font-weight: 500;
}
.site-tagline .eyebrow {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  text-transform: uppercase;
  letter-spacing: .08em;
  font-size: 14px;
  color: var(--mgt-muted);
  margin-bottom: 4px;
}

h1 {
  position: relative;
  z-index: 1;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-weight: 700;
  font-size: clamp(38px, 6vw, 70px);
  line-height: .92;
  margin: 0 0 16px;
  max-width: 780px;
}
.hero p { position: relative; z-index: 1; max-width: 820px; font-size: 18px; line-height: 1.55; margin: 0; color: rgba(255,255,255,.88); }
.tool-grid { display: grid; grid-template-columns: minmax(340px, .82fr) minmax(360px, 1fr); gap: 22px; margin-top: 22px; align-items: start; }
.panel {
  background: rgba(255,255,255,.94);
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: var(--radius-xl);
  box-shadow: 0 18px 48px rgba(20, 24, 39, .08);
  padding: 24px;
}
.panel h2, .panel h3 {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  color: var(--mgt-blue);
  line-height: 1;
  margin: 0 0 16px;
}
.panel h2 { font-size: 34px; }
.panel h3 { font-size: 26px; }
.help-text { color: var(--mgt-muted); line-height: 1.45; margin: -4px 0 18px; }
.field-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.field-grid.one { grid-template-columns: 1fr; }
label.field { display: grid; gap: 7px; }
label.field span, .table-label {
  font-size: 13px;
  color: var(--mgt-ink);
  font-weight: 700;
  letter-spacing: .01em;
}
input, select, textarea {
  width: 100%;
  border: 1px solid #d8deee;
  background: #fff;
  color: var(--mgt-ink);
  border-radius: 13px;
  padding: 12px 12px;
  font: 500 15px 'Roboto', Arial, sans-serif;
  outline: none;
  transition: border-color .18s ease, box-shadow .18s ease, transform .18s ease;
}
input:focus, select:focus, textarea:focus { border-color: var(--mgt-medium-blue); box-shadow: 0 0 0 4px rgba(0, 97, 200, .12); }
.btn-row { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 18px; }
button, .button-link {
  appearance: none;
  border: 0;
  border-radius: 999px;
  padding: 12px 18px;
  background: linear-gradient(135deg, var(--mgt-blue), var(--mgt-medium-blue));
  color: #fff;
  font: 700 15px 'Roboto', Arial, sans-serif;
  cursor: pointer;
  box-shadow: 0 12px 22px rgba(0, 15, 158, .22);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
button.secondary, .button-link.secondary { background: #fff; color: var(--mgt-blue); border: 1px solid rgba(0,15,158,.2); box-shadow: none; }
button:hover, .button-link:hover { transform: translateY(-1px); }
.metric-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
.metric {
  min-height: 102px;
  border-radius: 20px;
  padding: 16px;
  background: linear-gradient(180deg, #fff, #f8fbff);
  border: 1px solid rgba(0, 15, 158, .10);
}
.metric span { display: block; color: var(--mgt-muted); font-size: 13px; font-weight: 700; margin-bottom: 8px; }
.metric strong { display: block; font-family: 'Roboto Condensed', Arial, sans-serif; font-size: 34px; line-height: 1; color: var(--mgt-blue); }
.metric.full { grid-column: 1 / -1; }
.notice {
  margin-top: 16px;
  border-radius: 18px;
  padding: 16px;
  border-left: 6px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-ink);
  line-height: 1.45;
}
.notice.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.notice.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.notice.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.notice strong { color: var(--mgt-blue); }
.chart-wrap { margin-top: 18px; min-height: 260px; }
canvas { max-width: 100%; }
.small-note { font-size: 12px; color: var(--mgt-muted); line-height: 1.45; margin-top: 14px; }
.table-wrap { width: 100%; overflow-x: auto; border: 1px solid rgba(0,15,158,.1); border-radius: 18px; }
table { width: 100%; border-collapse: collapse; min-width: 760px; background: #fff; }
th, td { border-bottom: 1px solid #edf1f8; padding: 10px; text-align: left; vertical-align: middle; }
th { color: var(--mgt-blue); font: 700 13px 'Roboto Condensed', Arial, sans-serif; letter-spacing: .06em; text-transform: uppercase; background: #f8fbff; }
td input, td select { min-width: 110px; padding: 9px; border-radius: 10px; }
td:first-child input { min-width: 180px; }
.badge { display: inline-flex; align-items: center; border-radius: 999px; padding: 5px 10px; font-size: 12px; font-weight: 700; background: #edf4ff; color: var(--mgt-blue); }
.badge.good { background: #dcfce7; color: #166534; }
.badge.warn { background: #fef3c7; color: #92400e; }
.badge.bad { background: #fee2e2; color: #991b1b; }
.footer {
  margin-top: 18px;
  color: var(--mgt-muted);
  text-align: center;
  font-size: 12px;
  line-height: 1.5;
}
.footer strong { color: var(--mgt-blue); }
@media (max-width: 900px) {
  .tool-grid { grid-template-columns: 1fr; }
  .field-grid, .metric-grid { grid-template-columns: 1fr; }
  .hero { padding: 26px; }
  .site-header { align-items: flex-start; }
  .brand-lockup { align-items: flex-start; }
  .mgt-logo { width: 128px; max-width: 42vw; }
}
@media (max-width: 620px) {
  .site-header { padding: 16px; }
  .brand-lockup { gap: 14px; }
  .site-tagline { font-size: 14px; padding-left: 14px; }
}
@media print {
  body { background: #fff; }
  .page-shell { width: 100%; padding: 0; }
  .hero, .panel { box-shadow: none; }
  button, .btn-row { display: none; }
}


/* Document import, source citation, and scenario override layer */
.doc-import-card {
  margin: 0 0 22px;
  padding: 18px;
  border: 1px solid rgba(0, 15, 158, .13);
  border-radius: 22px;
  background: linear-gradient(180deg, #ffffff, #f8fbff);
}
.doc-import-card h3 { margin-bottom: 8px; }
.upload-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.file-field input[type="file"] { padding: 10px; background: #ffffff; }
.btn-row.compact { margin-top: 12px; gap: 10px; }
.doc-status {
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 16px;
  background: #f4f8ff;
  border-left: 5px solid var(--mgt-medium-blue);
  color: var(--mgt-ink);
  line-height: 1.45;
}
.doc-status.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.doc-status.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.doc-status.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.source-review { margin-top: 14px; }
.source-review summary {
  cursor: pointer;
  color: var(--mgt-blue);
  font-weight: 700;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-size: 18px;
}
.source-note {
  margin-top: 8px;
  padding: 9px 10px;
  border-radius: 12px;
  border-left: 4px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-muted);
  font-size: 12px;
  line-height: 1.35;
}
.source-note.adjusted { border-left-color: var(--mgt-purple); background: #fff7fd; }
.source-note strong { color: var(--mgt-blue); }
.source-note button, .mini-button {
  margin-top: 8px;
  padding: 7px 10px;
  border-radius: 999px;
  font-size: 12px;
  box-shadow: none;
}
.source-review-table { margin-top: 10px; }
.source-review-table table { min-width: 980px; }
.source-review-table td, .source-review-table th { font-size: 12px; }
.source-review-table .citation-cell { max-width: 340px; line-height: 1.35; }
.status-pill {
  display: inline-flex;
  border-radius: 999px;
  padding: 4px 9px;
  font-size: 11px;
  font-weight: 700;
  background: #edf4ff;
  color: var(--mgt-blue);
  white-space: nowrap;
}
.status-pill.adjusted { background: #fce7f3; color: #9d174d; }
.status-pill.missing { background: #f3f4f6; color: #4b5563; }
.status-pill.high { background: #dcfce7; color: #166534; }
.status-pill.medium { background: #fef3c7; color: #92400e; }
.status-pill.low { background: #fee2e2; color: #991b1b; }
.audit-note { color: var(--mgt-muted); font-size: 12px; line-height: 1.45; margin: 10px 0 0; }
@media (max-width: 900px) { .upload-grid { grid-template-columns: 1fr; } }

</style>
</head>
<body>
  <div class="page-shell">
    <div class="site-header">
      <div class="brand-lockup">
        <img class="mgt-logo" src="data:image/png;base64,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" alt="MGT" />
        <div class="site-tagline">
          <div class="eyebrow">Strategic Financial Planning</div>
          <div>Impacting communities for good.</div>
        </div>
      </div>
    </div>
    <header class="hero">
      <h1>Fee Increase Scenario Builder</h1>
      <p>Calculate the one-time or phased fee adjustment needed to reach a stated cost recovery target.</p>
    </header>

    <main class="tool-grid">
      <section class="panel">
        <h2>Enter target and phase-in assumptions</h2>
        
        
        <div class="doc-import-card">
          <h3>Optional Budget / ACFR Import</h3>
          <p class="help-text">Upload PDF versions of a budget and/or ACFR. Extraction runs in the user's browser, pre-fills likely fields, cites source pages, and keeps every input editable for scenario planning.</p>
          <div class="upload-grid">
            <label class="field file-field"><span>Budget PDF(s)</span><input id="budgetFiles" type="file" accept="application/pdf" multiple></label>
            <label class="field file-field"><span>ACFR PDF(s)</span><input id="acfrFiles" type="file" accept="application/pdf" multiple></label>
          </div>
          <div class="btn-row compact">
            <button id="extractDocsBtn" type="button">Extract and Pre-Fill</button>
            <button id="resetSourceBtn" class="secondary" type="button">Reset to Source Values</button>
            <button id="downloadAuditBtn" class="secondary" type="button">Download Source Audit</button>
            <button id="clearSourceBtn" class="secondary" type="button">Clear Source Data</button>
          </div>
          <div id="docStatus" class="doc-status">No document import has been run. Manual entry and scenario overrides are always available.</div>
          <details class="source-review" open>
            <summary>Source values and scenario overrides</summary>
            <div id="sourceReview" class="source-review-table"></div>
            <p class="audit-note">The calculator uses the scenario value in the editable input field. Source values are retained for citation, reset, and audit trail purposes.</p>
          </details>
        </div>
<p class="help-text">This does not recommend adopting an across-the-board increase. It shows the size of the problem before a defensible fee study allocates costs by service.</p>
        <div class="field-grid">
          <label class="field"><span>Current recoverable cost ($)</span><input id="cost" type="number" value="5400000" min="0" step="1000"></label>
          <label class="field"><span>Current fee revenue ($)</span><input id="revenue" type="number" value="3300000" min="0" step="1000"></label>
          <label class="field"><span>Target recovery (%)</span><input id="target" type="number" value="85" min="0" max="125" step="1"></label>
          <label class="field"><span>Implementation years</span><input id="years" type="number" value="3" min="1" max="10" step="1"></label>
          <label class="field"><span>Annual cost inflation (%)</span><input id="costInflation" type="number" value="4" min="-10" max="25" step="0.1"></label>
          <label class="field"><span>Annual workload / volume growth (%)</span><input id="volumeGrowth" type="number" value="1" min="-25" max="25" step="0.1"></label>
        </div>
    
        <div class="btn-row">
          <button id="runBtn" type="button">Run Calculation</button>
          <button class="secondary" type="button" onclick="window.print()">Print / Save PDF</button>
        </div>
        <p class="small-note">This calculator is a directional estimate only. It is not a fee study, legal opinion, or rate adoption recommendation.</p>
      </section>
      <section class="panel">
        <h2>Results</h2>
        
        <div class="metric-grid">
          <div class="metric"><span>Current recovery</span><strong id="currentRecovery">0%</strong></div>
          <div class="metric"><span>One-time increase needed now</span><strong id="oneTimeIncrease">0%</strong></div>
          <div class="metric"><span>Average annual phase-in</span><strong id="annualIncrease">0%</strong></div>
          <div class="metric"><span>Final-year target revenue</span><strong id="finalTargetRevenue">$0</strong></div>
          <div class="metric full"><span>Additional annual revenue needed now</span><strong id="additionalRevenue">$0</strong></div>
        </div>
        <div id="notice" class="notice"></div>
        <div class="chart-wrap"><canvas id="chart"></canvas></div>
    
      </section>
    </main>

    <footer class="footer">
      <strong>MGT</strong> | Estimate-only user fee diagnostic. Copy this standalone HTML file into GitHub Pages as index.html.
    </footer>
  </div>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script>
const $ = (id) => document.getElementById(id);
const MGT_COLORS = ['#000F9E', '#0061C8', '#89B7E8', '#B54096', '#5f6675', '#E6E6E6'];
let mgtChart;
function num(id) {
  const el = $(id);
  if (!el) return 0;
  const raw = String(el.value || '0').replace(/,/g, '').trim();
  const n = Number(raw);
  return Number.isFinite(n) ? n : 0;
}
function money(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(n);
}
function money1(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 1 }).format(n);
}
function pct(value) {
  const n = Number.isFinite(value) ? value : 0;
  return `${(n * 100).toFixed(1)}%`;
}
function pctInput(id) { return num(id) / 100; }
function safeDiv(a, b) { return b ? a / b : 0; }
function setText(id, value) { const el = $(id); if (el) el.textContent = value; }
function setNotice(id, level, html) {
  const el = $(id);
  if (!el) return;
  el.className = `notice ${level || ''}`.trim();
  el.innerHTML = html;
}
function makeChart(config) {
  const canvas = $('chart');
  if (!canvas || !window.Chart) return;
  if (mgtChart) mgtChart.destroy();
  Chart.defaults.font.family = "Roboto, Arial, sans-serif";
  Chart.defaults.color = '#141827';
  mgtChart = new Chart(canvas, config);
}
function getCurrentYear() { return new Date().getFullYear(); }
function initCalculator(run) {
  document.querySelectorAll('input, select, textarea').forEach((el) => {
    el.addEventListener('input', run);
    el.addEventListener('change', run);
  });
  const btn = $('runBtn');
  if (btn) btn.addEventListener('click', run);
  run();
}


const DOCUMENT_FIELD_MAP = {
  "cost": {
    "label": "Current recoverable cost",
    "source": [
      "budget"
    ],
    "preferredSource": "budget",
    "terms": [
      "total expenditures",
      "total expenses",
      "operating expenditures",
      "community development",
      "development services"
    ],
    "type": "money",
    "pick": "last"
  },
  "revenue": {
    "label": "Current fee revenue",
    "source": [
      "acfr",
      "budget"
    ],
    "preferredSource": "acfr",
    "type": "money",
    "components": [
      {
        "label": "Charges for services",
        "terms": [
          "charges for services",
          "charges services"
        ]
      },
      {
        "label": "Licenses and permits",
        "terms": [
          "licenses and permits",
          "permits and licenses"
        ]
      }
    ],
    "pick": "first"
  }
};


const MGT_DOC_STATE = { records: {}, run: null, importedAt: null };

function initDocumentAssistant(run) {
  MGT_DOC_STATE.run = run;
  setupPdfJsWorker();
  const extractBtn = $('extractDocsBtn');
  const resetBtn = $('resetSourceBtn');
  const clearBtn = $('clearSourceBtn');
  const auditBtn = $('downloadAuditBtn');
  if (extractBtn) extractBtn.addEventListener('click', extractDocumentsAndPopulate);
  if (resetBtn) resetBtn.addEventListener('click', resetAllSourceValues);
  if (clearBtn) clearBtn.addEventListener('click', clearSourceData);
  if (auditBtn) auditBtn.addEventListener('click', downloadSourceAudit);
  document.addEventListener('input', (event) => {
    const el = event.target;
    if (el && el.dataset && el.dataset.docKey) {
      refreshSourceNote(el);
      renderSourceReview();
    }
  }, true);
  renderSourceReview();
}

function setupPdfJsWorker() {
  if (window.pdfjsLib && window.pdfjsLib.GlobalWorkerOptions) {
    window.pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
  }
}

function setDocStatus(html, level = '') {
  const el = $('docStatus');
  if (!el) return;
  el.className = `doc-status ${level}`.trim();
  el.innerHTML = html;
}

function getFieldEl(key, def) {
  if (def && def.selector) return document.querySelector(def.selector);
  return $(def && def.id ? def.id : key);
}

function normalizeText(text) {
  return String(text || '').toLowerCase().replace(/&/g, ' and ').replace(/[^a-z0-9%$.,()\-\s]/g, ' ').replace(/\s+/g, ' ').trim();
}

function escapeHtml(value) {
  return String(value ?? '').replace(/[&<>'"]/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;' }[ch]));
}

function csvEscape(value) {
  const s = String(value ?? '');
  return /[",\n]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
}

async function extractDocumentsAndPopulate() {
  if (!window.pdfjsLib) {
    setDocStatus('<strong>PDF parser unavailable:</strong> PDF.js did not load. Check the browser connection or CDN policy.', 'bad');
    return;
  }
  const budgetFiles = [...(($('budgetFiles') || {}).files || [])].map(file => ({ file, docType: 'budget' }));
  const acfrFiles = [...(($('acfrFiles') || {}).files || [])].map(file => ({ file, docType: 'acfr' }));
  const files = [...budgetFiles, ...acfrFiles];
  if (!files.length) {
    setDocStatus('<strong>No files selected.</strong> Upload at least one Budget or ACFR PDF, or keep using manual scenario inputs.', 'warn');
    return;
  }
  if (!Object.keys(DOCUMENT_FIELD_MAP || {}).length) {
    setDocStatus('<strong>No document-mapped fields on this calculator.</strong> Use manual inputs for service-level assumptions and scenarios.', 'warn');
    return;
  }
  try {
    setDocStatus(`<strong>Reading ${files.length} PDF file(s)...</strong> This may take a minute for large ACFR or budget books.`);
    const docs = [];
    for (const item of files) {
      docs.push(await extractPdfFile(item.file, item.docType));
    }
    const records = {};
    let matched = 0;
    for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
      const field = getFieldEl(key, def);
      if (!field) continue;
      const candidate = findBestCandidate(docs, def);
      if (candidate) {
        applyCandidateToField(key, def, field, candidate);
        records[key] = buildRecord(key, def, field, candidate);
        matched += 1;
      } else {
        records[key] = buildMissingRecord(key, def, field);
      }
    }
    MGT_DOC_STATE.records = records;
    MGT_DOC_STATE.importedAt = new Date().toISOString();
    renderSourceReview();
    if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
    setDocStatus(`<strong>Extraction complete:</strong> ${matched} of ${Object.keys(records).length} mapped field(s) were pre-filled. Review the source table and override scenario values as needed.`, matched ? 'good' : 'warn');
  } catch (error) {
    console.error(error);
    setDocStatus(`<strong>Extraction failed:</strong> ${escapeHtml(error.message || error)}. Manual entry still works.`, 'bad');
  }
}

async function extractPdfFile(file, docType) {
  const data = await file.arrayBuffer();
  const pdf = await window.pdfjsLib.getDocument({ data }).promise;
  const pages = [];
  for (let pageNumber = 1; pageNumber <= pdf.numPages; pageNumber += 1) {
    const page = await pdf.getPage(pageNumber);
    const content = await page.getTextContent();
    const lines = groupTextIntoLines(content.items || []);
    pages.push({ docName: file.name, docType, pageNumber, lines, text: lines.join('\n') });
  }
  return { docName: file.name, docType, pages };
}

function groupTextIntoLines(items) {
  const points = items
    .filter(item => String(item.str || '').trim())
    .map(item => ({ str: String(item.str).trim(), x: Number(item.transform && item.transform[4]) || 0, y: Number(item.transform && item.transform[5]) || 0 }))
    .sort((a, b) => Math.abs(b.y - a.y) > 3 ? b.y - a.y : a.x - b.x);
  const rows = [];
  for (const point of points) {
    let row = rows.find(r => Math.abs(r.y - point.y) <= 3);
    if (!row) {
      row = { y: point.y, items: [] };
      rows.push(row);
    }
    row.items.push(point);
  }
  return rows
    .sort((a, b) => b.y - a.y)
    .map(row => row.items.sort((a, b) => a.x - b.x).map(item => item.str).join(' ').replace(/\s+/g, ' ').trim())
    .filter(Boolean);
}

function findBestCandidate(docs, def) {
  if (def.components && def.components.length) return findCompositeCandidate(docs, def);
  return findSingleCandidate(docs, def);
}

function findCompositeCandidate(docs, def) {
  const pieces = [];
  const used = new Set();
  for (const component of def.components) {
    const candidate = findSingleCandidate(docs, { ...def, ...component, components: null });
    if (!candidate) continue;
    const key = `${candidate.docName}|${candidate.page}|${candidate.lineIndex}|${candidate.value}`;
    if (used.has(key)) continue;
    used.add(key);
    candidate.componentLabel = component.label || component.terms?.[0] || def.label;
    pieces.push(candidate);
  }
  if (!pieces.length) return null;
  const value = pieces.reduce((sum, item) => sum + item.value, 0);
  const confidence = pieces.length >= 2 && pieces.every(p => p.confidence === 'High') ? 'High' : pieces.some(p => p.confidence === 'Low') ? 'Low' : 'Medium';
  return {
    value,
    confidence,
    docName: pieces.map(p => p.docName).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    docType: pieces.map(p => p.docType).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    page: pieces.map(p => p.page).join(', '),
    lineIndex: -1,
    matchedTerm: pieces.map(p => p.componentLabel).join(' + '),
    snippet: pieces.map(p => `${p.componentLabel}: ${p.snippet}`).join(' | '),
    citation: pieces.map(p => `${p.componentLabel}: ${p.citation}`).join('; '),
    pieces
  };
}

function findSingleCandidate(docs, def) {
  const candidates = [];
  const allowedSources = (def.source || ['budget', 'acfr']).map(s => String(s).toLowerCase());
  const preferredSource = String(def.preferredSource || '').toLowerCase();
  const terms = (def.terms || []).map(normalizeText).filter(Boolean);
  if (!terms.length) return null;
  for (const doc of docs) {
    if (!allowedSources.includes(String(doc.docType).toLowerCase())) continue;
    for (const page of doc.pages) {
      for (let i = 0; i < page.lines.length; i += 1) {
        const line = page.lines[i];
        const normLine = normalizeText(line);
        const matchedTerm = terms.find(term => normLine.includes(term));
        if (!matchedTerm) continue;
        const contextLines = page.lines.slice(Math.max(0, i - 1), Math.min(page.lines.length, i + 3));
        const lineOnlyValues = extractValuesByType(line, def);
        const contextValues = lineOnlyValues.length ? lineOnlyValues : extractValuesByType(contextLines.join(' '), def);
        if (!contextValues.length) continue;
        const value = selectCandidateValue(contextValues, def, doc.docType);
        if (value === null || value === undefined || Number.isNaN(value)) continue;
        if (typeof def.min === 'number' && value < def.min) continue;
        if (typeof def.max === 'number' && value > def.max) continue;
        const confidence = lineOnlyValues.length ? 'High' : 'Medium';
        let score = 50 + matchedTerm.length;
        if (lineOnlyValues.length) score += 20;
        if (preferredSource && preferredSource === doc.docType) score += 18;
        if (!preferredSource && doc.docType === 'budget') score += 4;
        if (def.type === 'money' || !def.type) score += Math.min(Math.abs(value) / 1000000, 12);
        candidates.push({
          value: roundCandidateValue(value, def),
          confidence,
          score,
          docName: doc.docName,
          docType: doc.docType,
          page: page.pageNumber,
          lineIndex: i + 1,
          matchedTerm,
          snippet: contextLines.join(' ').slice(0, 420),
          citation: `${doc.docName}, p. ${page.pageNumber}, near "${line.slice(0, 140)}"`
        });
      }
    }
  }
  if (!candidates.length) return null;
  return candidates.sort((a, b) => b.score - a.score)[0];
}

function extractValuesByType(text, def) {
  const type = def.type || 'money';
  if (type === 'year') return extractYears(text, def);
  if (type === 'percent') return extractPercents(text, def);
  if (type === 'number' || type === 'fte' || type === 'hours') return extractPlainNumbers(text, def);
  return extractMoneyAmounts(text, def);
}

function extractMoneyAmounts(text, def = {}) {
  const regex = /(\(\s*\$?\s*\d{1,3}(?:,\d{3})+(?:\.\d+)?\s*\)|-?\$\s*\d+(?:,\d{3})*(?:\.\d+)?|-?\d{1,3}(?:,\d{3})+(?:\.\d+)?)/g;
  const matches = String(text || '').match(regex) || [];
  const min = typeof def.min === 'number' ? def.min : 1000;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(token => {
    const negative = /\(/.test(token) || /^\s*-/.test(token);
    const n = Number(token.replace(/[^0-9.]/g, ''));
    return negative ? -n : n;
  }).filter(n => Number.isFinite(n) && Math.abs(n) >= min && Math.abs(n) <= max);
}

function extractYears(text, def = {}) {
  const current = getCurrentYear();
  const min = typeof def.min === 'number' ? def.min : 1990;
  const max = typeof def.max === 'number' ? def.max : current + 1;
  const matches = String(text || '').match(/\b(?:19|20)\d{2}\b/g) || [];
  return [...new Set(matches.map(Number))].filter(n => n >= min && n <= max);
}

function extractPercents(text, def = {}) {
  const matches = String(text || '').match(/-?\d{1,3}(?:\.\d+)?\s*%/g) || [];
  const min = typeof def.min === 'number' ? def.min : -100;
  const max = typeof def.max === 'number' ? def.max : 300;
  return matches.map(token => Number(token.replace(/[^0-9.-]/g, ''))).filter(n => Number.isFinite(n) && n >= min && n <= max);
}

function extractPlainNumbers(text, def = {}) {
  const matches = String(text || '').match(/\b-?\d{1,6}(?:\.\d+)?\b/g) || [];
  const min = typeof def.min === 'number' ? def.min : 0;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(Number).filter(n => Number.isFinite(n) && n >= min && n <= max && (n < 1900 || n > 2100));
}

function selectCandidateValue(values, def, docType) {
  if (!values.length) return null;
  if (def.pick === 'largest') return values.slice().sort((a, b) => Math.abs(b) - Math.abs(a))[0];
  if (def.pick === 'smallest') return values.slice().sort((a, b) => Math.abs(a) - Math.abs(b))[0];
  if (def.pick === 'first') return values[0];
  if (def.pick === 'latestYear') return values.slice().sort((a, b) => b - a)[0];
  if (def.pick === 'earliestYear') return values.slice().sort((a, b) => a - b)[0];
  if ((def.type || 'money') === 'year') return values.slice().sort((a, b) => b - a)[0];
  if (docType === 'acfr') return values[0];
  return values[values.length - 1];
}

function roundCandidateValue(value, def) {
  if (def.type === 'percent') return Math.round(value * 10) / 10;
  if (def.type === 'number' || def.type === 'fte' || def.type === 'hours') return Math.round(value * 100) / 100;
  return Math.round(value);
}

function applyCandidateToField(key, def, field, candidate) {
  field.value = candidate.value;
  field.dataset.docKey = key;
  field.dataset.sourceValue = String(candidate.value);
  field.dataset.sourceCitation = candidate.citation;
  field.dataset.sourceConfidence = candidate.confidence;
  field.dataset.sourceLabel = def.label || field.closest('label')?.querySelector('span')?.textContent || key;
  field.dataset.sourceDoc = candidate.docName;
  field.dataset.sourcePage = String(candidate.page || '');
  field.dataset.sourceSnippet = candidate.snippet || '';
  annotateField(field);
  field.dispatchEvent(new Event('input', { bubbles: true }));
}

function buildRecord(key, def, field, candidate) {
  return {
    key,
    label: def.label || field.dataset.sourceLabel || key,
    type: def.type || 'money',
    found: true,
    sourceValue: candidate.value,
    scenarioValue: field.value,
    citation: candidate.citation,
    confidence: candidate.confidence,
    docName: candidate.docName,
    page: candidate.page,
    snippet: candidate.snippet || ''
  };
}

function buildMissingRecord(key, def, field) {
  return {
    key,
    label: def.label || field.closest('label')?.querySelector('span')?.textContent || key,
    type: def.type || 'money',
    found: false,
    sourceValue: '',
    scenarioValue: field ? field.value : '',
    citation: 'No confident match found in uploaded PDFs.',
    confidence: 'Missing',
    docName: '',
    page: '',
    snippet: ''
  };
}

function annotateField(field) {
  const label = field.closest('label.field');
  if (!label) return;
  let note = label.querySelector('.source-note');
  if (!note) {
    note = document.createElement('div');
    note.className = 'source-note';
    label.appendChild(note);
  }
  refreshSourceNote(field);
}

function refreshSourceNote(field) {
  const label = field.closest('label.field');
  if (!label) return;
  const note = label.querySelector('.source-note');
  if (!note || !field.dataset.sourceValue) return;
  const adjusted = isFieldAdjusted(field);
  note.className = `source-note ${adjusted ? 'adjusted' : ''}`.trim();
  note.innerHTML = `<strong>${adjusted ? 'Scenario override' : 'Source value'}:</strong> ${escapeHtml(formatAuditValue(field.dataset.sourceValue, field.dataset.docKey))}<br>${escapeHtml(field.dataset.sourceCitation || '')}<br><button class="secondary mini-button" type="button" data-reset-field="${escapeHtml(field.dataset.docKey)}">Reset to source</button>`;
  const reset = note.querySelector('[data-reset-field]');
  if (reset) reset.addEventListener('click', () => resetFieldToSource(field));
}

function isFieldAdjusted(field) {
  if (!field || !field.dataset || field.dataset.sourceValue === undefined) return false;
  const current = Number(String(field.value || '0').replace(/,/g, ''));
  const source = Number(String(field.dataset.sourceValue || '0').replace(/,/g, ''));
  if (Number.isFinite(current) && Number.isFinite(source)) return Math.abs(current - source) > Math.max(1, Math.abs(source) * 0.0001);
  return String(field.value || '') !== String(field.dataset.sourceValue || '');
}

function resetFieldToSource(field) {
  if (!field || field.dataset.sourceValue === undefined) return;
  field.value = field.dataset.sourceValue;
  field.dispatchEvent(new Event('input', { bubbles: true }));
  refreshSourceNote(field);
  renderSourceReview();
  if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
}

function resetAllSourceValues() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (field && field.dataset.sourceValue !== undefined) resetFieldToSource(field);
  }
  setDocStatus('<strong>Scenario values reset:</strong> all matched fields now equal the extracted source values.', 'good');
}

function clearSourceData() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (!field) continue;
    delete field.dataset.docKey;
    delete field.dataset.sourceValue;
    delete field.dataset.sourceCitation;
    delete field.dataset.sourceConfidence;
    delete field.dataset.sourceLabel;
    delete field.dataset.sourceDoc;
    delete field.dataset.sourcePage;
    delete field.dataset.sourceSnippet;
    const note = field.closest('label.field')?.querySelector('.source-note');
    if (note) note.remove();
  }
  MGT_DOC_STATE.records = {};
  renderSourceReview();
  setDocStatus('<strong>Source data cleared.</strong> Current inputs remain in place as manual scenario values.', 'warn');
}

function renderSourceReview() {
  const container = $('sourceReview');
  if (!container) return;
  const defs = DOCUMENT_FIELD_MAP || {};
  const keys = Object.keys(defs);
  if (!keys.length) {
    container.innerHTML = '<p class="small-note">This calculator relies primarily on service-specific assumptions. Use the editable fields for scenario planning.</p>';
    return;
  }
  const rows = keys.map(key => {
    const def = defs[key];
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const scenario = field ? field.value : record.scenarioValue;
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    const confidenceClass = String(record.confidence || 'Missing').toLowerCase();
    const status = !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value';
    const statusClass = !record.found ? 'missing' : adjusted ? 'adjusted' : 'high';
    return `<tr>
      <td>${escapeHtml(record.label)}</td>
      <td>${record.found ? escapeHtml(formatAuditValue(record.sourceValue, key)) : '<span class="status-pill missing">Not found</span>'}</td>
      <td>${escapeHtml(formatAuditValue(scenario, key))}</td>
      <td><span class="status-pill ${confidenceClass}">${escapeHtml(record.confidence || 'Missing')}</span></td>
      <td><span class="status-pill ${statusClass}">${status}</span></td>
      <td class="citation-cell">${escapeHtml(record.citation || '')}</td>
      <td>${record.found && field ? `<button class="secondary mini-button" type="button" onclick="resetSourceFieldByKey('${escapeHtml(key)}')">Reset</button>` : ''}</td>
    </tr>`;
  }).join('');
  container.innerHTML = `<div class="table-wrap"><table><thead><tr><th>Field</th><th>Source Value</th><th>Scenario Value Used</th><th>Confidence</th><th>Status</th><th>Source Citation</th><th>Action</th></tr></thead><tbody>${rows}</tbody></table></div>`;
}

function resetSourceFieldByKey(key) {
  const def = DOCUMENT_FIELD_MAP[key];
  const field = getFieldEl(key, def);
  resetFieldToSource(field);
}

function formatAuditValue(value, key) {
  const def = (DOCUMENT_FIELD_MAP || {})[key] || {};
  const n = Number(String(value || '0').replace(/,/g, ''));
  if ((def.type || 'money') === 'money' && Number.isFinite(n)) return money(n);
  if (def.type === 'percent' && Number.isFinite(n)) return `${n.toFixed(1)}%`;
  if (def.type === 'year' && Number.isFinite(n)) return String(Math.round(n));
  if (Number.isFinite(n)) return new Intl.NumberFormat('en-US', { maximumFractionDigits: 2 }).format(n);
  return String(value ?? '');
}

function downloadSourceAudit() {
  const defs = DOCUMENT_FIELD_MAP || {};
  const rows = [['Field', 'Source Value', 'Scenario Value Used', 'Confidence', 'Status', 'Citation', 'Source Snippet']];
  for (const [key, def] of Object.entries(defs)) {
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    rows.push([
      record.label,
      record.found ? formatAuditValue(record.sourceValue, key) : '',
      field ? formatAuditValue(field.value, key) : record.scenarioValue,
      record.confidence || 'Missing',
      !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value',
      record.citation || '',
      record.snippet || ''
    ]);
  }
  const csv = rows.map(row => row.map(csvEscape).join(',')).join('\n');
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = 'mgt-user-fee-source-audit.csv';
  document.body.appendChild(link);
  link.click();
  URL.revokeObjectURL(link.href);
  link.remove();
}


function runCalc() {
  const cost = num('cost');
  const revenue = num('revenue');
  const target = pctInput('target');
  const years = Math.max(1, Math.round(num('years')));
  const ci = pctInput('costInflation');
  const vg = pctInput('volumeGrowth');
  const currentTargetRevenue = cost * target;
  const additional = Math.max(currentTargetRevenue - revenue, 0);
  const hasRevenue = revenue > 0;
  const oneTime = hasRevenue ? (currentTargetRevenue / revenue) - 1 : Infinity;
  const finalCost = cost * Math.pow(1 + ci, years);
  const finalTargetRevenue = finalCost * target;
  const annualIncrease = hasRevenue ? Math.pow(finalTargetRevenue / (revenue * Math.pow(1 + vg, years)), 1 / years) - 1 : Infinity;
  const safeAnnualIncrease = Number.isFinite(annualIncrease) ? Math.max(annualIncrease, 0) : 0;

  setText('currentRecovery', pct(safeDiv(revenue, cost)));
  setText('oneTimeIncrease', Number.isFinite(oneTime) ? `${(Math.max(oneTime, 0) * 100).toFixed(1)}%` : 'N/A');
  setText('annualIncrease', Number.isFinite(annualIncrease) ? `${(Math.max(annualIncrease, 0) * 100).toFixed(1)}%` : 'N/A');
  setText('finalTargetRevenue', money(finalTargetRevenue));
  setText('additionalRevenue', money(additional));

  const level = !hasRevenue || oneTime > .5 ? 'bad' : oneTime <= .1 ? 'good' : 'warn';
  setNotice('notice', level, !hasRevenue
    ? `<strong>No current fee revenue:</strong> build a cost-based fee schedule before using a percentage increase scenario.`
    : oneTime > 0
      ? `<strong>Scenario result:</strong> reaching ${pct(target)} recovery requires about ${(Math.max(oneTime, 0) * 100).toFixed(1)}% immediately, or ${(Math.max(annualIncrease, 0) * 100).toFixed(1)}% annually over ${years} years before any service-level policy decisions.`
      : `<strong>Target met:</strong> current revenue appears to meet the selected recovery target.`);

  const labels = ['Current'];
  const currentPath = [revenue];
  const targetPath = [currentTargetRevenue];
  let phasedRevenue = revenue;
  for (let t = 1; t <= years; t++) {
    labels.push(`Year ${t}`);
    phasedRevenue = phasedRevenue * (1 + safeAnnualIncrease) * (1 + vg);
    currentPath.push(phasedRevenue);
    targetPath.push(cost * Math.pow(1 + ci, t) * target);
  }
  makeChart({
    type: 'line',
    data: { labels, datasets: [
      { label: 'Phased Revenue Path', data: currentPath, borderColor: MGT_COLORS[1], tension: .25 },
      { label: 'Target Revenue Path', data: targetPath, borderColor: MGT_COLORS[3], tension: .25 }
    ] },
    options: { responsive: true, scales: { y: { ticks: { callback: v => money(v) } } } }
  });
}
initCalculator(runCalc);
initDocumentAssistant(runCalc);
    </script>
</body>
</html>

```


## 11_fee_policy_defensibility_risk_flag.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MGT | Fee Policy Defensibility Risk Flag</title>
  <style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&family=Roboto+Condensed:wght@400;700&display=swap');
:root {
  --mgt-blue: #000F9E;
  --mgt-medium-blue: #0061C8;
  --mgt-soft-blue: #89B7E8;
  --mgt-purple: #B54096;
  --mgt-grey: #E6E6E6;
  --mgt-ink: #141827;
  --mgt-muted: #5f6675;
  --mgt-card: #ffffff;
  --mgt-bg: #f6f8fc;
  --mgt-good: #0f7b45;
  --mgt-warn: #a16207;
  --mgt-bad: #b42318;
  --radius-xl: 28px;
  --radius-md: 16px;
  --shadow: 0 22px 60px rgba(0, 15, 158, 0.16);
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(137,183,232,.45), transparent 34rem),
    linear-gradient(180deg, #ffffff 0%, var(--mgt-bg) 70%, #eef3ff 100%);
  color: var(--mgt-ink);
  font-family: 'Roboto', Arial, sans-serif;
  min-height: 100vh;
}
.page-shell { width: min(1180px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 42px; }
.hero {
  position: relative;
  overflow: hidden;
  color: #ffffff;
  padding: 32px;
  border-radius: var(--radius-xl);
  background: linear-gradient(135deg, var(--mgt-blue) 0%, var(--mgt-medium-blue) 58%, var(--mgt-purple) 116%);
  box-shadow: var(--shadow);
}
.hero::after {
  content: '';
  position: absolute;
  right: -80px;
  bottom: -100px;
  width: 330px;
  height: 330px;
  border-radius: 55% 45% 55% 45%;
  background: rgba(255,255,255,.12);
  transform: rotate(18deg);
}
.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  margin-bottom: 18px;
  padding: 18px 22px;
  background: #ffffff;
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: 24px;
  box-shadow: 0 14px 34px rgba(20, 24, 39, .07);
}
.brand-lockup {
  display: flex;
  align-items: center;
  gap: 18px;
  min-width: 0;
}
.mgt-logo {
  width: 150px;
  max-width: 38vw;
  height: auto;
  display: block;
  flex: 0 0 auto;
}
.site-tagline {
  border-left: 1px solid rgba(0, 15, 158, .22);
  padding-left: 18px;
  color: var(--mgt-blue);
  line-height: 1.25;
  font-weight: 500;
}
.site-tagline .eyebrow {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  text-transform: uppercase;
  letter-spacing: .08em;
  font-size: 14px;
  color: var(--mgt-muted);
  margin-bottom: 4px;
}

h1 {
  position: relative;
  z-index: 1;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-weight: 700;
  font-size: clamp(38px, 6vw, 70px);
  line-height: .92;
  margin: 0 0 16px;
  max-width: 780px;
}
.hero p { position: relative; z-index: 1; max-width: 820px; font-size: 18px; line-height: 1.55; margin: 0; color: rgba(255,255,255,.88); }
.tool-grid { display: grid; grid-template-columns: minmax(340px, .82fr) minmax(360px, 1fr); gap: 22px; margin-top: 22px; align-items: start; }
.panel {
  background: rgba(255,255,255,.94);
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: var(--radius-xl);
  box-shadow: 0 18px 48px rgba(20, 24, 39, .08);
  padding: 24px;
}
.panel h2, .panel h3 {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  color: var(--mgt-blue);
  line-height: 1;
  margin: 0 0 16px;
}
.panel h2 { font-size: 34px; }
.panel h3 { font-size: 26px; }
.help-text { color: var(--mgt-muted); line-height: 1.45; margin: -4px 0 18px; }
.field-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.field-grid.one { grid-template-columns: 1fr; }
label.field { display: grid; gap: 7px; }
label.field span, .table-label {
  font-size: 13px;
  color: var(--mgt-ink);
  font-weight: 700;
  letter-spacing: .01em;
}
input, select, textarea {
  width: 100%;
  border: 1px solid #d8deee;
  background: #fff;
  color: var(--mgt-ink);
  border-radius: 13px;
  padding: 12px 12px;
  font: 500 15px 'Roboto', Arial, sans-serif;
  outline: none;
  transition: border-color .18s ease, box-shadow .18s ease, transform .18s ease;
}
input:focus, select:focus, textarea:focus { border-color: var(--mgt-medium-blue); box-shadow: 0 0 0 4px rgba(0, 97, 200, .12); }
.btn-row { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 18px; }
button, .button-link {
  appearance: none;
  border: 0;
  border-radius: 999px;
  padding: 12px 18px;
  background: linear-gradient(135deg, var(--mgt-blue), var(--mgt-medium-blue));
  color: #fff;
  font: 700 15px 'Roboto', Arial, sans-serif;
  cursor: pointer;
  box-shadow: 0 12px 22px rgba(0, 15, 158, .22);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
button.secondary, .button-link.secondary { background: #fff; color: var(--mgt-blue); border: 1px solid rgba(0,15,158,.2); box-shadow: none; }
button:hover, .button-link:hover { transform: translateY(-1px); }
.metric-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
.metric {
  min-height: 102px;
  border-radius: 20px;
  padding: 16px;
  background: linear-gradient(180deg, #fff, #f8fbff);
  border: 1px solid rgba(0, 15, 158, .10);
}
.metric span { display: block; color: var(--mgt-muted); font-size: 13px; font-weight: 700; margin-bottom: 8px; }
.metric strong { display: block; font-family: 'Roboto Condensed', Arial, sans-serif; font-size: 34px; line-height: 1; color: var(--mgt-blue); }
.metric.full { grid-column: 1 / -1; }
.notice {
  margin-top: 16px;
  border-radius: 18px;
  padding: 16px;
  border-left: 6px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-ink);
  line-height: 1.45;
}
.notice.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.notice.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.notice.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.notice strong { color: var(--mgt-blue); }
.chart-wrap { margin-top: 18px; min-height: 260px; }
canvas { max-width: 100%; }
.small-note { font-size: 12px; color: var(--mgt-muted); line-height: 1.45; margin-top: 14px; }
.table-wrap { width: 100%; overflow-x: auto; border: 1px solid rgba(0,15,158,.1); border-radius: 18px; }
table { width: 100%; border-collapse: collapse; min-width: 760px; background: #fff; }
th, td { border-bottom: 1px solid #edf1f8; padding: 10px; text-align: left; vertical-align: middle; }
th { color: var(--mgt-blue); font: 700 13px 'Roboto Condensed', Arial, sans-serif; letter-spacing: .06em; text-transform: uppercase; background: #f8fbff; }
td input, td select { min-width: 110px; padding: 9px; border-radius: 10px; }
td:first-child input { min-width: 180px; }
.badge { display: inline-flex; align-items: center; border-radius: 999px; padding: 5px 10px; font-size: 12px; font-weight: 700; background: #edf4ff; color: var(--mgt-blue); }
.badge.good { background: #dcfce7; color: #166534; }
.badge.warn { background: #fef3c7; color: #92400e; }
.badge.bad { background: #fee2e2; color: #991b1b; }
.footer {
  margin-top: 18px;
  color: var(--mgt-muted);
  text-align: center;
  font-size: 12px;
  line-height: 1.5;
}
.footer strong { color: var(--mgt-blue); }
@media (max-width: 900px) {
  .tool-grid { grid-template-columns: 1fr; }
  .field-grid, .metric-grid { grid-template-columns: 1fr; }
  .hero { padding: 26px; }
  .site-header { align-items: flex-start; }
  .brand-lockup { align-items: flex-start; }
  .mgt-logo { width: 128px; max-width: 42vw; }
}
@media (max-width: 620px) {
  .site-header { padding: 16px; }
  .brand-lockup { gap: 14px; }
  .site-tagline { font-size: 14px; padding-left: 14px; }
}
@media print {
  body { background: #fff; }
  .page-shell { width: 100%; padding: 0; }
  .hero, .panel { box-shadow: none; }
  button, .btn-row { display: none; }
}


/* Document import, source citation, and scenario override layer */
.doc-import-card {
  margin: 0 0 22px;
  padding: 18px;
  border: 1px solid rgba(0, 15, 158, .13);
  border-radius: 22px;
  background: linear-gradient(180deg, #ffffff, #f8fbff);
}
.doc-import-card h3 { margin-bottom: 8px; }
.upload-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.file-field input[type="file"] { padding: 10px; background: #ffffff; }
.btn-row.compact { margin-top: 12px; gap: 10px; }
.doc-status {
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 16px;
  background: #f4f8ff;
  border-left: 5px solid var(--mgt-medium-blue);
  color: var(--mgt-ink);
  line-height: 1.45;
}
.doc-status.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.doc-status.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.doc-status.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.source-review { margin-top: 14px; }
.source-review summary {
  cursor: pointer;
  color: var(--mgt-blue);
  font-weight: 700;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-size: 18px;
}
.source-note {
  margin-top: 8px;
  padding: 9px 10px;
  border-radius: 12px;
  border-left: 4px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-muted);
  font-size: 12px;
  line-height: 1.35;
}
.source-note.adjusted { border-left-color: var(--mgt-purple); background: #fff7fd; }
.source-note strong { color: var(--mgt-blue); }
.source-note button, .mini-button {
  margin-top: 8px;
  padding: 7px 10px;
  border-radius: 999px;
  font-size: 12px;
  box-shadow: none;
}
.source-review-table { margin-top: 10px; }
.source-review-table table { min-width: 980px; }
.source-review-table td, .source-review-table th { font-size: 12px; }
.source-review-table .citation-cell { max-width: 340px; line-height: 1.35; }
.status-pill {
  display: inline-flex;
  border-radius: 999px;
  padding: 4px 9px;
  font-size: 11px;
  font-weight: 700;
  background: #edf4ff;
  color: var(--mgt-blue);
  white-space: nowrap;
}
.status-pill.adjusted { background: #fce7f3; color: #9d174d; }
.status-pill.missing { background: #f3f4f6; color: #4b5563; }
.status-pill.high { background: #dcfce7; color: #166534; }
.status-pill.medium { background: #fef3c7; color: #92400e; }
.status-pill.low { background: #fee2e2; color: #991b1b; }
.audit-note { color: var(--mgt-muted); font-size: 12px; line-height: 1.45; margin: 10px 0 0; }
@media (max-width: 900px) { .upload-grid { grid-template-columns: 1fr; } }

</style>
</head>
<body>
  <div class="page-shell">
    <div class="site-header">
      <div class="brand-lockup">
        <img class="mgt-logo" src="data:image/png;base64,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" alt="MGT" />
        <div class="site-tagline">
          <div class="eyebrow">Strategic Financial Planning</div>
          <div>Impacting communities for good.</div>
        </div>
      </div>
    </div>
    <header class="hero">
      <h1>Fee Policy Defensibility Risk Flag</h1>
      <p>Create a non-legal risk flag for whether current fees appear to have sufficient cost support and governance discipline.</p>
    </header>

    <main class="tool-grid">
      <section class="panel">
        <h2>Answer policy support questions</h2>
        
        
        <div class="doc-import-card">
          <h3>Optional Budget / ACFR Import</h3>
          <p class="help-text">Upload PDF versions of a budget and/or ACFR. Extraction runs in the user's browser, pre-fills likely fields, cites source pages, and keeps every input editable for scenario planning.</p>
          <div class="upload-grid">
            <label class="field file-field"><span>Budget PDF(s)</span><input id="budgetFiles" type="file" accept="application/pdf" multiple></label>
            <label class="field file-field"><span>ACFR PDF(s)</span><input id="acfrFiles" type="file" accept="application/pdf" multiple></label>
          </div>
          <div class="btn-row compact">
            <button id="extractDocsBtn" type="button">Extract and Pre-Fill</button>
            <button id="resetSourceBtn" class="secondary" type="button">Reset to Source Values</button>
            <button id="downloadAuditBtn" class="secondary" type="button">Download Source Audit</button>
            <button id="clearSourceBtn" class="secondary" type="button">Clear Source Data</button>
          </div>
          <div id="docStatus" class="doc-status">No document import has been run. Manual entry and scenario overrides are always available.</div>
          <details class="source-review" open>
            <summary>Source values and scenario overrides</summary>
            <div id="sourceReview" class="source-review-table"></div>
            <p class="audit-note">The calculator uses the scenario value in the editable input field. Source values are retained for citation, reset, and audit trail purposes.</p>
          </details>
        </div>
<p class="help-text">This is not legal advice. It is a diagnostic to identify when a fee schedule likely needs better cost support.</p>
        <div class="field-grid">
          <label class="field"><span>State</span><input id="state" type="text" value="California"></label>
          <label class="field"><span>Last comprehensive fee study year</span><input id="studyYear" type="number" value="2019" min="1980" max="2100" step="1"></label>
          <label class="field"><span>Current fee schedule supported by cost study?</span><select id="costStudy"><option value="0">Yes</option><option value="18" selected>No / Unknown</option></select></label>
          <label class="field"><span>Indirect costs allocated systematically?</span><select id="indirect"><option value="0">Yes</option><option value="12" selected>No / Unknown</option></select></label>
          <label class="field"><span>Adopted cost recovery policy?</span><select id="policy"><option value="0">Yes</option><option value="10" selected>No / Unknown</option></select></label>
          <label class="field"><span>Annual indexing or update mechanism?</span><select id="indexing"><option value="0">Yes</option><option value="8" selected>No / Unknown</option></select></label>
          <label class="field"><span>Fees may exceed estimated cost?</span><select id="exceedCost"><option value="0">No</option><option value="15" selected>Unknown</option><option value="25">Yes</option></select></label>
          <label class="field"><span>Stakeholder/public process documented?</span><select id="stakeholder"><option value="0">Yes</option><option value="8" selected>No / Unknown</option></select></label>
          <label class="field"><span>Fund balance / reserve policy documented?</span><select id="reservePolicy"><option value="0">Yes</option><option value="6" selected>No / Unknown</option></select></label>
        </div>
    
        <div class="btn-row">
          <button id="runBtn" type="button">Run Calculation</button>
          <button class="secondary" type="button" onclick="window.print()">Print / Save PDF</button>
        </div>
        <p class="small-note">This calculator is a directional estimate only. It is not a fee study, legal opinion, or rate adoption recommendation.</p>
      </section>
      <section class="panel">
        <h2>Results</h2>
        
        <div class="metric-grid">
          <div class="metric"><span>Risk score</span><strong id="riskScore">0</strong></div>
          <div class="metric"><span>Risk level</span><strong id="riskLevel">Low</strong></div>
          <div class="metric"><span>Years since study</span><strong id="yearsSince">0</strong></div>
          <div class="metric"><span>Recommended urgency</span><strong id="urgency">Low</strong></div>
        </div>
        <div id="notice" class="notice"></div>
        <h3 style="margin-top:20px;">Risk Flags</h3>
        <div id="flags" class="notice"></div>
    
      </section>
    </main>

    <footer class="footer">
      <strong>MGT</strong> | Estimate-only user fee diagnostic. Copy this standalone HTML file into GitHub Pages as index.html.
    </footer>
  </div>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script>
const $ = (id) => document.getElementById(id);
const MGT_COLORS = ['#000F9E', '#0061C8', '#89B7E8', '#B54096', '#5f6675', '#E6E6E6'];
let mgtChart;
function num(id) {
  const el = $(id);
  if (!el) return 0;
  const raw = String(el.value || '0').replace(/,/g, '').trim();
  const n = Number(raw);
  return Number.isFinite(n) ? n : 0;
}
function money(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(n);
}
function money1(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 1 }).format(n);
}
function pct(value) {
  const n = Number.isFinite(value) ? value : 0;
  return `${(n * 100).toFixed(1)}%`;
}
function pctInput(id) { return num(id) / 100; }
function safeDiv(a, b) { return b ? a / b : 0; }
function setText(id, value) { const el = $(id); if (el) el.textContent = value; }
function setNotice(id, level, html) {
  const el = $(id);
  if (!el) return;
  el.className = `notice ${level || ''}`.trim();
  el.innerHTML = html;
}
function makeChart(config) {
  const canvas = $('chart');
  if (!canvas || !window.Chart) return;
  if (mgtChart) mgtChart.destroy();
  Chart.defaults.font.family = "Roboto, Arial, sans-serif";
  Chart.defaults.color = '#141827';
  mgtChart = new Chart(canvas, config);
}
function getCurrentYear() { return new Date().getFullYear(); }
function initCalculator(run) {
  document.querySelectorAll('input, select, textarea').forEach((el) => {
    el.addEventListener('input', run);
    el.addEventListener('change', run);
  });
  const btn = $('runBtn');
  if (btn) btn.addEventListener('click', run);
  run();
}


function selectScore(id) { return Number($(id).value) || 0; }
const DOCUMENT_FIELD_MAP = {
  "studyYear": {
    "label": "Last comprehensive fee study year",
    "source": [
      "budget",
      "acfr"
    ],
    "terms": [
      "user fee study",
      "comprehensive fee study",
      "fee study",
      "cost recovery study"
    ],
    "type": "year",
    "pick": "latestYear"
  }
};


const MGT_DOC_STATE = { records: {}, run: null, importedAt: null };

function initDocumentAssistant(run) {
  MGT_DOC_STATE.run = run;
  setupPdfJsWorker();
  const extractBtn = $('extractDocsBtn');
  const resetBtn = $('resetSourceBtn');
  const clearBtn = $('clearSourceBtn');
  const auditBtn = $('downloadAuditBtn');
  if (extractBtn) extractBtn.addEventListener('click', extractDocumentsAndPopulate);
  if (resetBtn) resetBtn.addEventListener('click', resetAllSourceValues);
  if (clearBtn) clearBtn.addEventListener('click', clearSourceData);
  if (auditBtn) auditBtn.addEventListener('click', downloadSourceAudit);
  document.addEventListener('input', (event) => {
    const el = event.target;
    if (el && el.dataset && el.dataset.docKey) {
      refreshSourceNote(el);
      renderSourceReview();
    }
  }, true);
  renderSourceReview();
}

function setupPdfJsWorker() {
  if (window.pdfjsLib && window.pdfjsLib.GlobalWorkerOptions) {
    window.pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
  }
}

function setDocStatus(html, level = '') {
  const el = $('docStatus');
  if (!el) return;
  el.className = `doc-status ${level}`.trim();
  el.innerHTML = html;
}

function getFieldEl(key, def) {
  if (def && def.selector) return document.querySelector(def.selector);
  return $(def && def.id ? def.id : key);
}

function normalizeText(text) {
  return String(text || '').toLowerCase().replace(/&/g, ' and ').replace(/[^a-z0-9%$.,()\-\s]/g, ' ').replace(/\s+/g, ' ').trim();
}

function escapeHtml(value) {
  return String(value ?? '').replace(/[&<>'"]/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;' }[ch]));
}

function csvEscape(value) {
  const s = String(value ?? '');
  return /[",\n]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
}

async function extractDocumentsAndPopulate() {
  if (!window.pdfjsLib) {
    setDocStatus('<strong>PDF parser unavailable:</strong> PDF.js did not load. Check the browser connection or CDN policy.', 'bad');
    return;
  }
  const budgetFiles = [...(($('budgetFiles') || {}).files || [])].map(file => ({ file, docType: 'budget' }));
  const acfrFiles = [...(($('acfrFiles') || {}).files || [])].map(file => ({ file, docType: 'acfr' }));
  const files = [...budgetFiles, ...acfrFiles];
  if (!files.length) {
    setDocStatus('<strong>No files selected.</strong> Upload at least one Budget or ACFR PDF, or keep using manual scenario inputs.', 'warn');
    return;
  }
  if (!Object.keys(DOCUMENT_FIELD_MAP || {}).length) {
    setDocStatus('<strong>No document-mapped fields on this calculator.</strong> Use manual inputs for service-level assumptions and scenarios.', 'warn');
    return;
  }
  try {
    setDocStatus(`<strong>Reading ${files.length} PDF file(s)...</strong> This may take a minute for large ACFR or budget books.`);
    const docs = [];
    for (const item of files) {
      docs.push(await extractPdfFile(item.file, item.docType));
    }
    const records = {};
    let matched = 0;
    for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
      const field = getFieldEl(key, def);
      if (!field) continue;
      const candidate = findBestCandidate(docs, def);
      if (candidate) {
        applyCandidateToField(key, def, field, candidate);
        records[key] = buildRecord(key, def, field, candidate);
        matched += 1;
      } else {
        records[key] = buildMissingRecord(key, def, field);
      }
    }
    MGT_DOC_STATE.records = records;
    MGT_DOC_STATE.importedAt = new Date().toISOString();
    renderSourceReview();
    if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
    setDocStatus(`<strong>Extraction complete:</strong> ${matched} of ${Object.keys(records).length} mapped field(s) were pre-filled. Review the source table and override scenario values as needed.`, matched ? 'good' : 'warn');
  } catch (error) {
    console.error(error);
    setDocStatus(`<strong>Extraction failed:</strong> ${escapeHtml(error.message || error)}. Manual entry still works.`, 'bad');
  }
}

async function extractPdfFile(file, docType) {
  const data = await file.arrayBuffer();
  const pdf = await window.pdfjsLib.getDocument({ data }).promise;
  const pages = [];
  for (let pageNumber = 1; pageNumber <= pdf.numPages; pageNumber += 1) {
    const page = await pdf.getPage(pageNumber);
    const content = await page.getTextContent();
    const lines = groupTextIntoLines(content.items || []);
    pages.push({ docName: file.name, docType, pageNumber, lines, text: lines.join('\n') });
  }
  return { docName: file.name, docType, pages };
}

function groupTextIntoLines(items) {
  const points = items
    .filter(item => String(item.str || '').trim())
    .map(item => ({ str: String(item.str).trim(), x: Number(item.transform && item.transform[4]) || 0, y: Number(item.transform && item.transform[5]) || 0 }))
    .sort((a, b) => Math.abs(b.y - a.y) > 3 ? b.y - a.y : a.x - b.x);
  const rows = [];
  for (const point of points) {
    let row = rows.find(r => Math.abs(r.y - point.y) <= 3);
    if (!row) {
      row = { y: point.y, items: [] };
      rows.push(row);
    }
    row.items.push(point);
  }
  return rows
    .sort((a, b) => b.y - a.y)
    .map(row => row.items.sort((a, b) => a.x - b.x).map(item => item.str).join(' ').replace(/\s+/g, ' ').trim())
    .filter(Boolean);
}

function findBestCandidate(docs, def) {
  if (def.components && def.components.length) return findCompositeCandidate(docs, def);
  return findSingleCandidate(docs, def);
}

function findCompositeCandidate(docs, def) {
  const pieces = [];
  const used = new Set();
  for (const component of def.components) {
    const candidate = findSingleCandidate(docs, { ...def, ...component, components: null });
    if (!candidate) continue;
    const key = `${candidate.docName}|${candidate.page}|${candidate.lineIndex}|${candidate.value}`;
    if (used.has(key)) continue;
    used.add(key);
    candidate.componentLabel = component.label || component.terms?.[0] || def.label;
    pieces.push(candidate);
  }
  if (!pieces.length) return null;
  const value = pieces.reduce((sum, item) => sum + item.value, 0);
  const confidence = pieces.length >= 2 && pieces.every(p => p.confidence === 'High') ? 'High' : pieces.some(p => p.confidence === 'Low') ? 'Low' : 'Medium';
  return {
    value,
    confidence,
    docName: pieces.map(p => p.docName).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    docType: pieces.map(p => p.docType).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    page: pieces.map(p => p.page).join(', '),
    lineIndex: -1,
    matchedTerm: pieces.map(p => p.componentLabel).join(' + '),
    snippet: pieces.map(p => `${p.componentLabel}: ${p.snippet}`).join(' | '),
    citation: pieces.map(p => `${p.componentLabel}: ${p.citation}`).join('; '),
    pieces
  };
}

function findSingleCandidate(docs, def) {
  const candidates = [];
  const allowedSources = (def.source || ['budget', 'acfr']).map(s => String(s).toLowerCase());
  const preferredSource = String(def.preferredSource || '').toLowerCase();
  const terms = (def.terms || []).map(normalizeText).filter(Boolean);
  if (!terms.length) return null;
  for (const doc of docs) {
    if (!allowedSources.includes(String(doc.docType).toLowerCase())) continue;
    for (const page of doc.pages) {
      for (let i = 0; i < page.lines.length; i += 1) {
        const line = page.lines[i];
        const normLine = normalizeText(line);
        const matchedTerm = terms.find(term => normLine.includes(term));
        if (!matchedTerm) continue;
        const contextLines = page.lines.slice(Math.max(0, i - 1), Math.min(page.lines.length, i + 3));
        const lineOnlyValues = extractValuesByType(line, def);
        const contextValues = lineOnlyValues.length ? lineOnlyValues : extractValuesByType(contextLines.join(' '), def);
        if (!contextValues.length) continue;
        const value = selectCandidateValue(contextValues, def, doc.docType);
        if (value === null || value === undefined || Number.isNaN(value)) continue;
        if (typeof def.min === 'number' && value < def.min) continue;
        if (typeof def.max === 'number' && value > def.max) continue;
        const confidence = lineOnlyValues.length ? 'High' : 'Medium';
        let score = 50 + matchedTerm.length;
        if (lineOnlyValues.length) score += 20;
        if (preferredSource && preferredSource === doc.docType) score += 18;
        if (!preferredSource && doc.docType === 'budget') score += 4;
        if (def.type === 'money' || !def.type) score += Math.min(Math.abs(value) / 1000000, 12);
        candidates.push({
          value: roundCandidateValue(value, def),
          confidence,
          score,
          docName: doc.docName,
          docType: doc.docType,
          page: page.pageNumber,
          lineIndex: i + 1,
          matchedTerm,
          snippet: contextLines.join(' ').slice(0, 420),
          citation: `${doc.docName}, p. ${page.pageNumber}, near "${line.slice(0, 140)}"`
        });
      }
    }
  }
  if (!candidates.length) return null;
  return candidates.sort((a, b) => b.score - a.score)[0];
}

function extractValuesByType(text, def) {
  const type = def.type || 'money';
  if (type === 'year') return extractYears(text, def);
  if (type === 'percent') return extractPercents(text, def);
  if (type === 'number' || type === 'fte' || type === 'hours') return extractPlainNumbers(text, def);
  return extractMoneyAmounts(text, def);
}

function extractMoneyAmounts(text, def = {}) {
  const regex = /(\(\s*\$?\s*\d{1,3}(?:,\d{3})+(?:\.\d+)?\s*\)|-?\$\s*\d+(?:,\d{3})*(?:\.\d+)?|-?\d{1,3}(?:,\d{3})+(?:\.\d+)?)/g;
  const matches = String(text || '').match(regex) || [];
  const min = typeof def.min === 'number' ? def.min : 1000;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(token => {
    const negative = /\(/.test(token) || /^\s*-/.test(token);
    const n = Number(token.replace(/[^0-9.]/g, ''));
    return negative ? -n : n;
  }).filter(n => Number.isFinite(n) && Math.abs(n) >= min && Math.abs(n) <= max);
}

function extractYears(text, def = {}) {
  const current = getCurrentYear();
  const min = typeof def.min === 'number' ? def.min : 1990;
  const max = typeof def.max === 'number' ? def.max : current + 1;
  const matches = String(text || '').match(/\b(?:19|20)\d{2}\b/g) || [];
  return [...new Set(matches.map(Number))].filter(n => n >= min && n <= max);
}

function extractPercents(text, def = {}) {
  const matches = String(text || '').match(/-?\d{1,3}(?:\.\d+)?\s*%/g) || [];
  const min = typeof def.min === 'number' ? def.min : -100;
  const max = typeof def.max === 'number' ? def.max : 300;
  return matches.map(token => Number(token.replace(/[^0-9.-]/g, ''))).filter(n => Number.isFinite(n) && n >= min && n <= max);
}

function extractPlainNumbers(text, def = {}) {
  const matches = String(text || '').match(/\b-?\d{1,6}(?:\.\d+)?\b/g) || [];
  const min = typeof def.min === 'number' ? def.min : 0;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(Number).filter(n => Number.isFinite(n) && n >= min && n <= max && (n < 1900 || n > 2100));
}

function selectCandidateValue(values, def, docType) {
  if (!values.length) return null;
  if (def.pick === 'largest') return values.slice().sort((a, b) => Math.abs(b) - Math.abs(a))[0];
  if (def.pick === 'smallest') return values.slice().sort((a, b) => Math.abs(a) - Math.abs(b))[0];
  if (def.pick === 'first') return values[0];
  if (def.pick === 'latestYear') return values.slice().sort((a, b) => b - a)[0];
  if (def.pick === 'earliestYear') return values.slice().sort((a, b) => a - b)[0];
  if ((def.type || 'money') === 'year') return values.slice().sort((a, b) => b - a)[0];
  if (docType === 'acfr') return values[0];
  return values[values.length - 1];
}

function roundCandidateValue(value, def) {
  if (def.type === 'percent') return Math.round(value * 10) / 10;
  if (def.type === 'number' || def.type === 'fte' || def.type === 'hours') return Math.round(value * 100) / 100;
  return Math.round(value);
}

function applyCandidateToField(key, def, field, candidate) {
  field.value = candidate.value;
  field.dataset.docKey = key;
  field.dataset.sourceValue = String(candidate.value);
  field.dataset.sourceCitation = candidate.citation;
  field.dataset.sourceConfidence = candidate.confidence;
  field.dataset.sourceLabel = def.label || field.closest('label')?.querySelector('span')?.textContent || key;
  field.dataset.sourceDoc = candidate.docName;
  field.dataset.sourcePage = String(candidate.page || '');
  field.dataset.sourceSnippet = candidate.snippet || '';
  annotateField(field);
  field.dispatchEvent(new Event('input', { bubbles: true }));
}

function buildRecord(key, def, field, candidate) {
  return {
    key,
    label: def.label || field.dataset.sourceLabel || key,
    type: def.type || 'money',
    found: true,
    sourceValue: candidate.value,
    scenarioValue: field.value,
    citation: candidate.citation,
    confidence: candidate.confidence,
    docName: candidate.docName,
    page: candidate.page,
    snippet: candidate.snippet || ''
  };
}

function buildMissingRecord(key, def, field) {
  return {
    key,
    label: def.label || field.closest('label')?.querySelector('span')?.textContent || key,
    type: def.type || 'money',
    found: false,
    sourceValue: '',
    scenarioValue: field ? field.value : '',
    citation: 'No confident match found in uploaded PDFs.',
    confidence: 'Missing',
    docName: '',
    page: '',
    snippet: ''
  };
}

function annotateField(field) {
  const label = field.closest('label.field');
  if (!label) return;
  let note = label.querySelector('.source-note');
  if (!note) {
    note = document.createElement('div');
    note.className = 'source-note';
    label.appendChild(note);
  }
  refreshSourceNote(field);
}

function refreshSourceNote(field) {
  const label = field.closest('label.field');
  if (!label) return;
  const note = label.querySelector('.source-note');
  if (!note || !field.dataset.sourceValue) return;
  const adjusted = isFieldAdjusted(field);
  note.className = `source-note ${adjusted ? 'adjusted' : ''}`.trim();
  note.innerHTML = `<strong>${adjusted ? 'Scenario override' : 'Source value'}:</strong> ${escapeHtml(formatAuditValue(field.dataset.sourceValue, field.dataset.docKey))}<br>${escapeHtml(field.dataset.sourceCitation || '')}<br><button class="secondary mini-button" type="button" data-reset-field="${escapeHtml(field.dataset.docKey)}">Reset to source</button>`;
  const reset = note.querySelector('[data-reset-field]');
  if (reset) reset.addEventListener('click', () => resetFieldToSource(field));
}

function isFieldAdjusted(field) {
  if (!field || !field.dataset || field.dataset.sourceValue === undefined) return false;
  const current = Number(String(field.value || '0').replace(/,/g, ''));
  const source = Number(String(field.dataset.sourceValue || '0').replace(/,/g, ''));
  if (Number.isFinite(current) && Number.isFinite(source)) return Math.abs(current - source) > Math.max(1, Math.abs(source) * 0.0001);
  return String(field.value || '') !== String(field.dataset.sourceValue || '');
}

function resetFieldToSource(field) {
  if (!field || field.dataset.sourceValue === undefined) return;
  field.value = field.dataset.sourceValue;
  field.dispatchEvent(new Event('input', { bubbles: true }));
  refreshSourceNote(field);
  renderSourceReview();
  if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
}

function resetAllSourceValues() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (field && field.dataset.sourceValue !== undefined) resetFieldToSource(field);
  }
  setDocStatus('<strong>Scenario values reset:</strong> all matched fields now equal the extracted source values.', 'good');
}

function clearSourceData() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (!field) continue;
    delete field.dataset.docKey;
    delete field.dataset.sourceValue;
    delete field.dataset.sourceCitation;
    delete field.dataset.sourceConfidence;
    delete field.dataset.sourceLabel;
    delete field.dataset.sourceDoc;
    delete field.dataset.sourcePage;
    delete field.dataset.sourceSnippet;
    const note = field.closest('label.field')?.querySelector('.source-note');
    if (note) note.remove();
  }
  MGT_DOC_STATE.records = {};
  renderSourceReview();
  setDocStatus('<strong>Source data cleared.</strong> Current inputs remain in place as manual scenario values.', 'warn');
}

function renderSourceReview() {
  const container = $('sourceReview');
  if (!container) return;
  const defs = DOCUMENT_FIELD_MAP || {};
  const keys = Object.keys(defs);
  if (!keys.length) {
    container.innerHTML = '<p class="small-note">This calculator relies primarily on service-specific assumptions. Use the editable fields for scenario planning.</p>';
    return;
  }
  const rows = keys.map(key => {
    const def = defs[key];
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const scenario = field ? field.value : record.scenarioValue;
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    const confidenceClass = String(record.confidence || 'Missing').toLowerCase();
    const status = !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value';
    const statusClass = !record.found ? 'missing' : adjusted ? 'adjusted' : 'high';
    return `<tr>
      <td>${escapeHtml(record.label)}</td>
      <td>${record.found ? escapeHtml(formatAuditValue(record.sourceValue, key)) : '<span class="status-pill missing">Not found</span>'}</td>
      <td>${escapeHtml(formatAuditValue(scenario, key))}</td>
      <td><span class="status-pill ${confidenceClass}">${escapeHtml(record.confidence || 'Missing')}</span></td>
      <td><span class="status-pill ${statusClass}">${status}</span></td>
      <td class="citation-cell">${escapeHtml(record.citation || '')}</td>
      <td>${record.found && field ? `<button class="secondary mini-button" type="button" onclick="resetSourceFieldByKey('${escapeHtml(key)}')">Reset</button>` : ''}</td>
    </tr>`;
  }).join('');
  container.innerHTML = `<div class="table-wrap"><table><thead><tr><th>Field</th><th>Source Value</th><th>Scenario Value Used</th><th>Confidence</th><th>Status</th><th>Source Citation</th><th>Action</th></tr></thead><tbody>${rows}</tbody></table></div>`;
}

function resetSourceFieldByKey(key) {
  const def = DOCUMENT_FIELD_MAP[key];
  const field = getFieldEl(key, def);
  resetFieldToSource(field);
}

function formatAuditValue(value, key) {
  const def = (DOCUMENT_FIELD_MAP || {})[key] || {};
  const n = Number(String(value || '0').replace(/,/g, ''));
  if ((def.type || 'money') === 'money' && Number.isFinite(n)) return money(n);
  if (def.type === 'percent' && Number.isFinite(n)) return `${n.toFixed(1)}%`;
  if (def.type === 'year' && Number.isFinite(n)) return String(Math.round(n));
  if (Number.isFinite(n)) return new Intl.NumberFormat('en-US', { maximumFractionDigits: 2 }).format(n);
  return String(value ?? '');
}

function downloadSourceAudit() {
  const defs = DOCUMENT_FIELD_MAP || {};
  const rows = [['Field', 'Source Value', 'Scenario Value Used', 'Confidence', 'Status', 'Citation', 'Source Snippet']];
  for (const [key, def] of Object.entries(defs)) {
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    rows.push([
      record.label,
      record.found ? formatAuditValue(record.sourceValue, key) : '',
      field ? formatAuditValue(field.value, key) : record.scenarioValue,
      record.confidence || 'Missing',
      !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value',
      record.citation || '',
      record.snippet || ''
    ]);
  }
  const csv = rows.map(row => row.map(csvEscape).join(',')).join('\n');
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = 'mgt-user-fee-source-audit.csv';
  document.body.appendChild(link);
  link.click();
  URL.revokeObjectURL(link.href);
  link.remove();
}


function runCalc() {
  const yearsSince = Math.max(0, getCurrentYear() - num('studyYear'));
  const ageScore = yearsSince >= 7 ? 22 : yearsSince >= 5 ? 16 : yearsSince >= 3 ? 8 : 0;
  const score = ageScore + selectScore('costStudy') + selectScore('indirect') + selectScore('policy') + selectScore('indexing') + selectScore('exceedCost') + selectScore('stakeholder') + selectScore('reservePolicy');
  const level = score >= 60 ? 'High' : score >= 30 ? 'Moderate' : 'Low';
  const urgency = score >= 60 ? 'Immediate review' : score >= 30 ? 'Near-term review' : 'Monitor';
  setText('riskScore', Math.round(score).toString());
  setText('riskLevel', level);
  setText('yearsSince', yearsSince.toString());
  setText('urgency', urgency);

  const cls = level === 'High' ? 'bad' : level === 'Moderate' ? 'warn' : 'good';
  setNotice('notice', cls, `<strong>${level} risk:</strong> This fee schedule has a ${score.toFixed(0)} point diagnostic score for stale, incomplete, or weakly documented cost support.`);

  const flags = [];
  if (ageScore) flags.push(`Last comprehensive fee study appears ${yearsSince} years old.`);
  if (selectScore('costStudy')) flags.push('Current fee schedule may not be tied to a documented cost study.');
  if (selectScore('indirect')) flags.push('Indirect cost allocation support is missing or unknown.');
  if (selectScore('policy')) flags.push('Cost recovery policy is missing or unknown.');
  if (selectScore('indexing')) flags.push('No clear annual indexing or update mechanism.');
  if (selectScore('exceedCost')) flags.push('Some fees may exceed estimated cost or the answer is unknown.');
  if (selectScore('stakeholder')) flags.push('Stakeholder or public process documentation is missing or unknown.');
  if (selectScore('reservePolicy')) flags.push('Fund balance or reserve policy support is missing or unknown.');
  setNotice('flags', cls, flags.length ? `<ul>${flags.map(f => `<li>${f}</li>`).join('')}</ul>` : 'No major risk flags based on the selected inputs.');
}
window.addEventListener('DOMContentLoaded', () => { initCalculator(runCalc); initDocumentAssistant(runCalc); });
    </script>
</body>
</html>

```


## 12_fee_study_prioritization_scorecard.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MGT | Fee Study Prioritization Scorecard</title>
  <style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&family=Roboto+Condensed:wght@400;700&display=swap');
:root {
  --mgt-blue: #000F9E;
  --mgt-medium-blue: #0061C8;
  --mgt-soft-blue: #89B7E8;
  --mgt-purple: #B54096;
  --mgt-grey: #E6E6E6;
  --mgt-ink: #141827;
  --mgt-muted: #5f6675;
  --mgt-card: #ffffff;
  --mgt-bg: #f6f8fc;
  --mgt-good: #0f7b45;
  --mgt-warn: #a16207;
  --mgt-bad: #b42318;
  --radius-xl: 28px;
  --radius-md: 16px;
  --shadow: 0 22px 60px rgba(0, 15, 158, 0.16);
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(137,183,232,.45), transparent 34rem),
    linear-gradient(180deg, #ffffff 0%, var(--mgt-bg) 70%, #eef3ff 100%);
  color: var(--mgt-ink);
  font-family: 'Roboto', Arial, sans-serif;
  min-height: 100vh;
}
.page-shell { width: min(1180px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 42px; }
.hero {
  position: relative;
  overflow: hidden;
  color: #ffffff;
  padding: 32px;
  border-radius: var(--radius-xl);
  background: linear-gradient(135deg, var(--mgt-blue) 0%, var(--mgt-medium-blue) 58%, var(--mgt-purple) 116%);
  box-shadow: var(--shadow);
}
.hero::after {
  content: '';
  position: absolute;
  right: -80px;
  bottom: -100px;
  width: 330px;
  height: 330px;
  border-radius: 55% 45% 55% 45%;
  background: rgba(255,255,255,.12);
  transform: rotate(18deg);
}
.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  margin-bottom: 18px;
  padding: 18px 22px;
  background: #ffffff;
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: 24px;
  box-shadow: 0 14px 34px rgba(20, 24, 39, .07);
}
.brand-lockup {
  display: flex;
  align-items: center;
  gap: 18px;
  min-width: 0;
}
.mgt-logo {
  width: 150px;
  max-width: 38vw;
  height: auto;
  display: block;
  flex: 0 0 auto;
}
.site-tagline {
  border-left: 1px solid rgba(0, 15, 158, .22);
  padding-left: 18px;
  color: var(--mgt-blue);
  line-height: 1.25;
  font-weight: 500;
}
.site-tagline .eyebrow {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  text-transform: uppercase;
  letter-spacing: .08em;
  font-size: 14px;
  color: var(--mgt-muted);
  margin-bottom: 4px;
}

h1 {
  position: relative;
  z-index: 1;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-weight: 700;
  font-size: clamp(38px, 6vw, 70px);
  line-height: .92;
  margin: 0 0 16px;
  max-width: 780px;
}
.hero p { position: relative; z-index: 1; max-width: 820px; font-size: 18px; line-height: 1.55; margin: 0; color: rgba(255,255,255,.88); }
.tool-grid { display: grid; grid-template-columns: minmax(340px, .82fr) minmax(360px, 1fr); gap: 22px; margin-top: 22px; align-items: start; }
.panel {
  background: rgba(255,255,255,.94);
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: var(--radius-xl);
  box-shadow: 0 18px 48px rgba(20, 24, 39, .08);
  padding: 24px;
}
.panel h2, .panel h3 {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  color: var(--mgt-blue);
  line-height: 1;
  margin: 0 0 16px;
}
.panel h2 { font-size: 34px; }
.panel h3 { font-size: 26px; }
.help-text { color: var(--mgt-muted); line-height: 1.45; margin: -4px 0 18px; }
.field-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.field-grid.one { grid-template-columns: 1fr; }
label.field { display: grid; gap: 7px; }
label.field span, .table-label {
  font-size: 13px;
  color: var(--mgt-ink);
  font-weight: 700;
  letter-spacing: .01em;
}
input, select, textarea {
  width: 100%;
  border: 1px solid #d8deee;
  background: #fff;
  color: var(--mgt-ink);
  border-radius: 13px;
  padding: 12px 12px;
  font: 500 15px 'Roboto', Arial, sans-serif;
  outline: none;
  transition: border-color .18s ease, box-shadow .18s ease, transform .18s ease;
}
input:focus, select:focus, textarea:focus { border-color: var(--mgt-medium-blue); box-shadow: 0 0 0 4px rgba(0, 97, 200, .12); }
.btn-row { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 18px; }
button, .button-link {
  appearance: none;
  border: 0;
  border-radius: 999px;
  padding: 12px 18px;
  background: linear-gradient(135deg, var(--mgt-blue), var(--mgt-medium-blue));
  color: #fff;
  font: 700 15px 'Roboto', Arial, sans-serif;
  cursor: pointer;
  box-shadow: 0 12px 22px rgba(0, 15, 158, .22);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
button.secondary, .button-link.secondary { background: #fff; color: var(--mgt-blue); border: 1px solid rgba(0,15,158,.2); box-shadow: none; }
button:hover, .button-link:hover { transform: translateY(-1px); }
.metric-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
.metric {
  min-height: 102px;
  border-radius: 20px;
  padding: 16px;
  background: linear-gradient(180deg, #fff, #f8fbff);
  border: 1px solid rgba(0, 15, 158, .10);
}
.metric span { display: block; color: var(--mgt-muted); font-size: 13px; font-weight: 700; margin-bottom: 8px; }
.metric strong { display: block; font-family: 'Roboto Condensed', Arial, sans-serif; font-size: 34px; line-height: 1; color: var(--mgt-blue); }
.metric.full { grid-column: 1 / -1; }
.notice {
  margin-top: 16px;
  border-radius: 18px;
  padding: 16px;
  border-left: 6px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-ink);
  line-height: 1.45;
}
.notice.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.notice.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.notice.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.notice strong { color: var(--mgt-blue); }
.chart-wrap { margin-top: 18px; min-height: 260px; }
canvas { max-width: 100%; }
.small-note { font-size: 12px; color: var(--mgt-muted); line-height: 1.45; margin-top: 14px; }
.table-wrap { width: 100%; overflow-x: auto; border: 1px solid rgba(0,15,158,.1); border-radius: 18px; }
table { width: 100%; border-collapse: collapse; min-width: 760px; background: #fff; }
th, td { border-bottom: 1px solid #edf1f8; padding: 10px; text-align: left; vertical-align: middle; }
th { color: var(--mgt-blue); font: 700 13px 'Roboto Condensed', Arial, sans-serif; letter-spacing: .06em; text-transform: uppercase; background: #f8fbff; }
td input, td select { min-width: 110px; padding: 9px; border-radius: 10px; }
td:first-child input { min-width: 180px; }
.badge { display: inline-flex; align-items: center; border-radius: 999px; padding: 5px 10px; font-size: 12px; font-weight: 700; background: #edf4ff; color: var(--mgt-blue); }
.badge.good { background: #dcfce7; color: #166534; }
.badge.warn { background: #fef3c7; color: #92400e; }
.badge.bad { background: #fee2e2; color: #991b1b; }
.footer {
  margin-top: 18px;
  color: var(--mgt-muted);
  text-align: center;
  font-size: 12px;
  line-height: 1.5;
}
.footer strong { color: var(--mgt-blue); }
@media (max-width: 900px) {
  .tool-grid { grid-template-columns: 1fr; }
  .field-grid, .metric-grid { grid-template-columns: 1fr; }
  .hero { padding: 26px; }
  .site-header { align-items: flex-start; }
  .brand-lockup { align-items: flex-start; }
  .mgt-logo { width: 128px; max-width: 42vw; }
}
@media (max-width: 620px) {
  .site-header { padding: 16px; }
  .brand-lockup { gap: 14px; }
  .site-tagline { font-size: 14px; padding-left: 14px; }
}
@media print {
  body { background: #fff; }
  .page-shell { width: 100%; padding: 0; }
  .hero, .panel { box-shadow: none; }
  button, .btn-row { display: none; }
}


/* Document import, source citation, and scenario override layer */
.doc-import-card {
  margin: 0 0 22px;
  padding: 18px;
  border: 1px solid rgba(0, 15, 158, .13);
  border-radius: 22px;
  background: linear-gradient(180deg, #ffffff, #f8fbff);
}
.doc-import-card h3 { margin-bottom: 8px; }
.upload-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.file-field input[type="file"] { padding: 10px; background: #ffffff; }
.btn-row.compact { margin-top: 12px; gap: 10px; }
.doc-status {
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 16px;
  background: #f4f8ff;
  border-left: 5px solid var(--mgt-medium-blue);
  color: var(--mgt-ink);
  line-height: 1.45;
}
.doc-status.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.doc-status.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.doc-status.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.source-review { margin-top: 14px; }
.source-review summary {
  cursor: pointer;
  color: var(--mgt-blue);
  font-weight: 700;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-size: 18px;
}
.source-note {
  margin-top: 8px;
  padding: 9px 10px;
  border-radius: 12px;
  border-left: 4px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-muted);
  font-size: 12px;
  line-height: 1.35;
}
.source-note.adjusted { border-left-color: var(--mgt-purple); background: #fff7fd; }
.source-note strong { color: var(--mgt-blue); }
.source-note button, .mini-button {
  margin-top: 8px;
  padding: 7px 10px;
  border-radius: 999px;
  font-size: 12px;
  box-shadow: none;
}
.source-review-table { margin-top: 10px; }
.source-review-table table { min-width: 980px; }
.source-review-table td, .source-review-table th { font-size: 12px; }
.source-review-table .citation-cell { max-width: 340px; line-height: 1.35; }
.status-pill {
  display: inline-flex;
  border-radius: 999px;
  padding: 4px 9px;
  font-size: 11px;
  font-weight: 700;
  background: #edf4ff;
  color: var(--mgt-blue);
  white-space: nowrap;
}
.status-pill.adjusted { background: #fce7f3; color: #9d174d; }
.status-pill.missing { background: #f3f4f6; color: #4b5563; }
.status-pill.high { background: #dcfce7; color: #166534; }
.status-pill.medium { background: #fef3c7; color: #92400e; }
.status-pill.low { background: #fee2e2; color: #991b1b; }
.audit-note { color: var(--mgt-muted); font-size: 12px; line-height: 1.45; margin: 10px 0 0; }
@media (max-width: 900px) { .upload-grid { grid-template-columns: 1fr; } }

</style>
</head>
<body>
  <div class="page-shell">
    <div class="site-header">
      <div class="brand-lockup">
        <img class="mgt-logo" src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAfAAAADcCAYAAACPtfMfAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAAHYcAAB2HAY/l8WUAADxLSURBVHhe7d13gBzFmfD/71PdMxskrXIECRAggogSYKJIAiQQEsnghM8+n/074A6fzfnufe/sl3PA+XxOh8EEkwQIARIiB4HISQiECBJBEeWslTbMTNfz+6Nn12IMSNrdmenZfT52G9PVuzuhu56u6qqnRFUVY4wxxlQUV7jDGGOMMclnAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmApkAdwYY4ypQBbAjTHGmAokqqqFO40x5rOoKiICgPce75X6+m1s2dLEtoZmsplcfBxx9ZJOhXTvXk1dXQ09etTinGv9+U/6ncaYHbMAboz5VJlMlkWLVjL/vVUsWrSBxYvXk83Vsm1bwOo1ASvXNLJufY6tWyEXNaEeWmoUzQdlAIcjcBFBoFSlahk0uIY9hgqDBkF1uomhQ3swcuQgDj54d4YM7otzceegBXRjPp0FcGO6oO0ve1Ulm82x4L3FLF6yiede2MjcuduY99YGttRDFKXwCIIiLgM+AAEVRdQhKiAeTwQSACDEgbf1z2gA4kCykP9toEgc5uNyQIlwQY49htZw3DH9OP7oOg44oC/77rs7vXrVISKtr92Cu+nqLIAb08WoKs3NGZ5//m3eemcDM2dt5YVXttGwTREiVCPAoeKJVEHzg2U0AFHAg0r+GFBp+fcQR9x1/rei+B/qQDxoKt9Gz/9863Cc+Pc7ApwIOedxGlKTEsYc34MTx9RywAF1nHLSKNLp1F9/vTFdUKICeBRFbNy4henTXyWby7Ve4KUVtwxQx0knHcABB+xZeID5BKqKqvLUU2/y3vsr40q+LOJWWb9+3Thn0nGEYdClW2rbX97ZbI5HH53Lk0+tYNqDW1i9RlH9tICbQOpAQFzEsN2quPC8OiadvS+jRo1obZm3dL0nlarivWfOnA+Y/dr7+b1d9/zcWbmcp6Gx+a89OiWwz/BBTJx4FGEYJva8SlQAX7z4Iyae+yTvLw5RmuILtuQk7uKTgIGDYN4r59GjR/fCg0wBVeXxJ+Zw/hffIuu1jPE7BxoiIpx5ei1TJp9LGIaFR3V6LTdUM2fOBWDajEU88XQzi5c34jREI4+TliFmlSJ/cy0+DtgOJAo5alQ3zhhbw8UXj2Lo7oMSPRhOVfnxj+/j17/fQjbyJQ1IlUjL9jUqITVcdJ5w3Z8vIAjiRzxJk6gAfuWV0/jlH7bgfYRTynNnqgISxX9bHb/62XAuveT4xN6BJYX3nrGnT+eZOVtI57SMF16ASi7fZet4bMZoxow5rPCgTktVmT9/MX++7k0ef7KJD5c2QHyhg28J2AFOPSoen39mXRlaqiqJ4zigrjn+dxdSm6pj9GHCP/5/QznvnKMSGcTffnshR415Ce+3gW+pU6Q8dV2FKE9d4lEEEXjpqeM47LD9Cg9IhERFpXUbQtR7BEURvFCGTfHi8BL//f/542qampoLX6rZjqrywkvv8OrcdYQ+QF30CZ9rqbYciqKE4EI2bdpa+HI7lZYu2S1b6vnLzc9w9JhbGH3sk1xz40Y+WLoNfEvgdkTi4nMbJeeESBJ1+e8SFcULqK9BNY1G0NBcz7Mvb+Er33iX4QfcwlU/e4gFC5a09kYkwZq1m/E0ohrk65iWrfA8tq1l0/ytW2k3h9P4xmrlqk2FX2NiJOsKlvh/VBREW+9LS7rJ9v9fWbl6K0899VbhKzXbUVXuvudDcrlq0LiV9zefa8k2QXBI/nXFl2Pn1djYxG9++zijDn+Kb1+xkLnzPF5dPP/aS36cd/x8uPUzaj3HpfDXJVzLO2j5nkHE5/e6uKmmgqiyejVc9at1HHvKM1z108dpbGwq/GVlIwiq8TtofR+2JW5TiRL/iCNZATyBIpfl7nuXJuYOPokymSzTH2hEveYfP9hpVSwtrclsNsuNf3mKE057gP/7o/Us3biC5ijufejqvI8f6UQ+R31Djp/+ZjljTnyIq69+lKamZqIoPyLemApnNe0OiKZ58OEmNmzYXFhk8h57fA6rVmdb5/i2zOk1HasleF9/41Mc9rkpXPYvS3j33S0ENCBRDfh0vu3Qtal4VMD5kDCKP7d3PtzKv35/JUcefQ+PPf5m4Y8YU5EsgO9ITqhvyDLl7lesFf4pbrl9MaIeCOJTSso1BL3z8t4z6+m5HHHU3Xz7Xxfx4cJs/BzYOyCIu5IlsvANf32E4iK8A/XSmu71w6WNXPDFOZx88l289PJb1ho3Fc0C+A5oPgPV3dM2FBZ1ed571q7dyBNPZhCxirCjee9RVVavXs/l//wwEy58lXmLtthl2x6REPluvPDmOk4ZN4+f/fIJstks3ttNp6k8VhPsgHcZnDpeeS3LosXLC4u7vD/96VmacyFIprDItJOqMuWuZzlh7ENcf9cayKZIZYM4O5ppE4/Du3qIahAa+fl/L+eLX7mbNWvsBt1UHgvgOxBoQOQ8Poq45dY5dqe+nW3bGrj2ls2Qy+J9VWGxaSPvPYsWr2DShXfz95csYumyHGTjtKbeUYGjxxNEFKchAkQq5HKOh59o4qgxjzJjxmvWpW4qigXwXXDnnQ1ksxWUerLIpk17lY0bs0AUT/0z7aaq3DnlZY485mFmPtmcT3Uap/Y1HU2B+Nn4mrXNfOlr8/j1fz9kQdxUDKsVdoIqeK8sWZnlkUffKCzusu66Zw2qLh4lYAG83XK5HFf97FG+cdkCmrKgNKJE+eBtre7i0Hiurzq8KD/61Rp+ctWj1tNmKoIF8F0gkuPq6z7o8he3qrJy1TqefbEJaVkcsjz5Ditey8yGjz5axZe/Oo2f/no54IhyAfhq8FXxCmA2sr+IJA7kkSOXc/zif9bwT9+extat2woPNCZRLIDvAvXCsy80Mm/eh11+Stkdd8ymORN3PyL2XLY95sxZwPhJjzD94Xq8d6iP4oQs4rcL3Pb5djz5WBWoeETBq/KXW+v5/EUPsGVL507FayqbBfBd4FE0G3LDzW916QDuveeWydY6aQ/N5zC//4GXOfXMF5m/ML/UtkkEJceTL2zmtDNnsHr1utYkOsYkiQXwXSAouAz3PlBPLtd1B7PNmTOfBYusZdIeqsq902bzlW++Q1MGQu8RG6iWHL4aUcebb+X46j88Qn391kSubma6NqsxdoFTiCRg3VrPrKe7ZjpGVeXuexfGKVNNm3jvufbPT/L1b71DpgnUKyo2EDBRXDZempaIp59r4qtff4iNGy2dskkWC+C7wOMQjXDiufW2rrfAiarS1NTMlLsbbVpTG7R0m193/dN85/sriLyPV9EyCZfi4Vn1/N3fzSSbzRYWGlM2VnvsAhWfTwKhPPBoE6tXr+9SQVxEmHzHS6xc14j3Nld2V6kqN944i//zgyW4XESk8drcJuG8h1zIY89u4oc/fLiw1JiysQC+C+L5zhB5R0NzM1df81rhIZ1aFEVc/Yd6HM0IFsB3lveeKIq4Y8oLXP5/PqKxWfH5MRX2VDX5VJRQlUCFGydvLCw2pmwsgLdRIAGT71hFY2NTYVGn9eKLb/Peh1tBQtBUYbH5FCLCI4/O5tJ/+YAwsrEDlceRC5qIEBoaoi49gNUkiwXwNlLNsWINzLh/dpfoRvfec9vkD4lcM17j5RrNZ2uZejRnzgK+eckiGjNZMmqVf+VRRKtw5DjphBqCwNa7N8lgAbzNPErIrbev7RKZ2bZubeDe+7egEsWpuW0U+g6JCCtXruPLX32JjVu24HwVnrDwMJNAKjnQAKc5HCHOCcOH1vDb/x5j08lMYlgAbyNVh2ozs57byvr1mzp9K/zBh+awpSFeVENQsEpshzKZLBPPfZAlKxyqKZAIZ4PWKoJEteC24knjpZm9h6Z5cuZ4hg0dXHioMWVjAbyt1CGSI1Lhrrte69R35arK3fest3Seu0BV+d6/PcC8DzJEFrQrjkgT+O44F3DWqd148flz6devF85ZlWmSw87GNlPwaVQibrtjTWFhp6GqLF6ygseeqi8sMp/hrqnPc93N29AojesCj1g6A80vLyoAkgaX4ZJvdmfKHRdQW1ttwdskjp2RbSWAKIHCm/OzvDmv865SNv2BN8lmFfXWktwRVWXt2g386w/eBRSn2EpiFUIRRKvBeXDw7Uv68KufTySVSlnwNolkZ2U7ee9BYdq0+YVFnUKcs3szogFqgWinXPnDWaxfW4X3FrwrSYigQROpsIpf/mg3rvrRRAvcJtHs7Gw3wXu4bUojmUznS7P4wovv8Nob2xAyqJ0un8l7z51TXuSmO7fiIw+SARVQm3ZUEZzSq64b9911EJddehJhaDMGTLJZjdxBli3fyrT7Zhfurlgtc5h//dv5CCm8gOvkI+3b6/0PlvLP312E5HL5lnfLoD/73JJIVVA8ThScsucetTx07+GcfNJh1vI2FcHO0g7iXMDV1y7vVNPJFi9ZwcxZW1H1IGJj0D+DqvKzq95mS1NzftS5xFv+HyZ5ROKkOlkXsN+wKu66dRSHHbZv4WHGJJYF8A6imuWVNzLMmfNepwniU+9+k2wOvA1e+0zee1548W3ufXh5PEfeuswrgpOQdApOPz7No4+czkEH7Wstb1NR7GztKFGKnGzlllsWFJZUJO89t9y62bp/d0IURfzHf84jm63Gee2cC71ovPSKR1GJ+xjiTfPP+V3cJa2udfM4fP6YeIKW4iXeykY9aNxD4sVzwcTeTJt6PgMG9C08skgE0ZzlQUo6lXgWiYBocr8sC+AdRbIEURXTZ2xl27aGwtKKoqo88+xcFi1rRixl6g5Nn/4qr77RiGqEEqDS2S4rBcmCZFBxOJ/CqcNpHNLJbyIRTnJ/3cjiiHAqrVsYCalcOT+fgEgCenSDX/94N67/8yTS6XTJWt5hAJ5aW4cu6SRCSRGJp6YmuQs3leas7QJUIpyvYsPmDI8/Mbeiu9FVlbunLsLnrP39WVQV7z2/+c2iThi0txcgUkMgVQQ+wLsIH2TwLgCpw4VV9OiZYtDgHuy5Ry92370nPXvWkAqrCIJqCCJ80IyGAaQFn/KIlCcbrwrUpAOu+cOBXHrJaSVfmOTAA/egZ22Ac/H7L+eWZIWvteQbAeIievfozcGH7FX48hJDNEGR5rLL7+eGW9ajkkPUVdToH1XB4ZFAuWDSQG664cyS3dV3tMbGJvY7+C7WrfFErnLbCirC1Jv3ZuLEEwqLOoT3nnvvfZW/+9Zb5AiQzjpWQCKcpDhgRB0nnlDNiOE1dK/zDBvWh2FDB9CvXy+qq6sQAedc6wyGTCbL2rWbWL5iPUuWrGXDhixvz8/y3MtZPnh/I95r3JtdQjU1ITdcvReTJh6Dc67kKZBVlSeeeIN//8G7vP9htuTvv0X82Zf+899Z8bkkO/X9tATdDn0vDvYe3ocf/2d/zjrzqMTW5RbAi6C2JuStOaczZPDAwqKKMHXqs1x8yXx8rgZHpmK/h2IH8E2bNnPMsQ+wcEWWQCN8hbfCReO50JBCxLP/CDj1xAFMOGsQ++67G0MGDyj8kTZRVZYuW8lbb63inumLePHVLSxZEhBpM6Jh/DzdZeLW/k5U4DukiguEvXYL+fM1h3HMMSPLXiF776mv31a4u2Qam5qYPXsR/3zFO6xaLYiPiASSMNek/0Dl6l8fxNFH70M6vePu6zAMSKfThbvbRUQIgtLf4O0qC+BFIM7z8yuH8e1vn1ZYlHiqyqRz7+XxZzbjfcs3UJnfQ7ED+G9++yjf/+EKcijiHVLOwVnt0FJHRS7HgB7duOjCGr70hQMZdfiIguM6/jxoeQwxbfrLXH/Tcp55LgM0kyNEvLRO9WqPUIQTT+jDrTedSO/edVCk97KrklD13nb7M3zz8g+QbBXeZcoawDVOZss9kw9i/PjRrb05OyMJ32c5lPc2tJMSDZhy78bC3YnnvWfZR6t46oUGnAZIPHzJFFBVoiji+ps24MQReKnolKlK3EL9xhcH8eJzp/DLn01k9Kj9EIm7MFu2YohbOgEXnH8sD04/jztv3o+D9++B02y8Ilg7icBJx9cw9c7T6NOnZ1Hfy64q/HzLsR2w/wAiTaEuOVkkR43eE8l/R4Wv99O2rsoCeFFkef3dbbzxxvs7fQeZBCLC9Te+TSabwavPT6XouhfHpxERnnl2HouWNhB5QHKJnmqyPc2vt6UoIh4JHGef0YPH7z+Kq/8wgd13G1jygV0tnHNMnHgEM6afzBfP64Fz3RCNp6Dt8CpSlz8qQkQRB+IcE06vY/Jt46mtrSn8CZP/zEVByzr1Mf8Nb1ffdOWgvCssgBeDOqJcml//trJSq27eXM+1N65E1MUVplj4/jQ33PhhPN8ZjxJWzAflNE7xqqL0qOnGX64ewZTbz+eYow8oe2um5W8PGNCX6/58Hj+9she4NOpyrVPVPpVE8QmrKfDVhEEz/3nFIG656Sx69oy7zc0nE4mQRIQCsZC0i+zTKoIIwUVZpj/UxKLFywuLE+ueaa+ztb58FXglUFWWL1/DjIeaKyVmf4wEISknjD22O6/PPpkvXFSe0difRUQIw5B/+faZzHpkNHsMqMVJNZ89RtCDBgSh0LNnM7ddP5rv/+cZ1NRUFx5oTKfxmZeEaSuHI0M2cky56/XCwsRpmfYz+c5VKMl5FpZEqsq06fPIamZnOnbLS1uypAkqESIO75R//Ic6Ztx3foeNKi+mI4/cj+n3HMPAgYoX99c2mpLvcvUo4MQhQUj3blluv/lwzj57dOGvMqbTsQBeBKLgSeM0yz0zGomiKPHPwpcsXcGrr9fjo/I8/6wk99y3Ho0Un/DvFAR1WdRlcUEKJ8plX+/LL346gTAME9Xq/jTOOUaOHM6UW0bRt65b6xN8JL9ca8txAgP6Oe685ShOOvGQsk8TM6YU7CwvBvHx5lO8/XaG2a/NLzwiUUSE2yfPI5tNIVLZaWCL7b33lvHKnKb8Wt8JXy/aARKABIRe+NEPBvKLn40v2yC19jjqyAOYdudIetZUEzmPuBDVKgQhLcKoUSEvPn0yJ514kAVv02XYmV4MGnf0KRFKMzff+kGiW+C5XI4779yMx+O8PTP8NKrKtX9+nax6RIPkd6ETkXYhaRfyi6sG851vn1ExLe9CIsJRRx3IrFknMGRANwIFXDOB1jDp7O48/uAXGDSwf0W+N2PaygJ4MQj5yj0O5DMeriebbX9CimJQVWY+9RYfrmiMbzlc0oNSeagq2WyOex9eR+AdqiGSwLnfXjyinrQ4nHNMOrsHk87uwaWXnFbxLVMRYf/9hnHzdYdQ1yckna7hm99I8ZcbJlFVVboFSYxJCjvjS2DD+ojHH0/uYLb//d9FRDlf1ixMlWD2a/NZuzoV97BIOefNfrr45qKGjMux957V/PZXJ/LbX52Y6B6gXXX88Qfy9uyzWfD6OP771+dV5CMBYzqCBfBScDn+cuvi1tHeSTJv3vs88WxjPOApWS8tcR5+dAk+AiUXXzpJTN6iaTTcTLWkufGaw+jXrw/9+vXpVF3LIkLv3nUMGdIf5+KeBmO6IjvzS8GneOzJHEuWriosKbtbb1+A9+1PWdkVPDUrC5JPKpLE4A3gGhHpwW9+uRujRu1XWGqM6UQsgJeA91myUZbrrn8zUS2hKIqYdv9WHNYFuSP19duY9/a2/CXj4rmCyfkq/0qUE4+p5atfHWMtU2M6ObvCS0EEIeLWyc1s3botEd3oqsrTz8xl2QpQteQtOzJ79ntkc8kciLg9kSqu/I8RFTva3Biz8yyAl4DiEA1ZvXkt982Yk4gADnDb5GV4aUrkaOqkeemldfnu8+RRND/pQTlrfIrPfe6AwkOMMZ2QBfASEBSvHokcN9yyrLC4LNat28i9D2wjjDzeVxUWm+2oKi++ujletCSRPAGOdMrx//7vkdbyNqaLsABeYi+/HK+5XW4PPfgWmagRtBp1jYXFZjuqypvvNn3mYljlJBqiAsceWctBI/e2Z9/GdBF2pZdYJBnumVbe1Kqqyl33Lifyml9vOVV4iMlTVVatWsfytVG8OEgiedR5Lv7KboUFxphOzAJ4iQmO2+7cgPe+LM/CVZV35y/hmReyOB/gXRZROw0+yzvzPyL0OXxCR+tLIAzsB+dMPLywyBjTiVnNXXLCuws288QTc8sSwAF++7vXyeZycYNSkjkbKknefnsdDteSIzdxnDj+4Wu7U1NTbc+/jelCLICXmPcR6uE3f1hUlsp27doNTJ1WX5a/XYlEhA8+bMQrQDLTpzrnufgrtgqXMV2NXfHloMJzLzTzwQdLCkuKSlW5Z/psmqNsgp/nJs+SJdk4+1pCp9sdsF8VQ3cfWLjbGNPJWQAvtfxcYsl5Jt8+r7C06G6/czMaxesom52zcGE2Tp2a0LECp53c3XpUjOmCklkjdWLi06Bpcm4rk+/cSDZbuixor7++gDlv1CM05LuEzY40N2dYvS6KU6cm1AnHDyrcZYzpAiyAl5p4CLbgtZplK4Vnn3un8IiiuWfaQrxPQVSNJrQ7OGnWrd/I1kYF8SS1kTt61D7WAjemC7IAXnICWoPggSx33f1+0Ueje+/JZDJMm7aaACFyWdCkZhVLlhUrtgCZRH1emv+fQJShw7rTv3+fwkOMMV2ABfByEsf0GY1s2bK16EH8yVlzWbYcfMta1pLMEdVJ89FH6+Pn30I8kC0BBA8S4TXFYSMtDa4xXZUF8LJSNm7Lcu+014oawEWEm2/9iIwXIhUEb0PYdtKatc2Ay39eCQng+bXINVD23zcZr8kYU3oWwMtIvcMRMeXedUUN4Js21fPYE1vzA7Hy2VsshO+QqrJuXTZe70tJzOWiAmgaT4Y997Duc2O6qmTUSF2VeNQLz71Yz5KlKwtLO8wNNz1PU1MUh23BgvdOEhE2bWpZ6CU5Nz1KBL4KyDJkt+rCYmNMF2EBvKwURdBI+N3vXyssbDdVZdu2Bq65bmNiR1AnmaqyaXNjAnPepCDYhIt6MHT3/oWFxpguwgJ4WcWtOu+VO6ZuYOXKNYUHtNvDD7/BslVb8d4ieFs0NJRunv7O8/GoeMkyYEBdYaExpouwAF5GcfiORzhvaxTum/FGhz4LFxHuvHsl4sF34O/tSpqbkhfARR0iEASO7t1rC4uNMV2EaEdGjHa67PL7ueGW9ajk8ktcdo1WY0v39jFHpJn52Jc6LCnHunUb2e+gh2lsyBAFOUSTuRxmsagIU2/em4kTTygs2imqysRzb+TxWQm7z1WH4KntnmbV4otIpZIzR70jqSobNm4il8t12DWRBKqKqtKrZx3V1eUdwzDn9QUcc+oLiNf88NZyfM5xCFJ1iDgWzR/P4EH2aGhnWABPkDBI8epzx3LAAcMLi9rk6quf4LvfX0aQE7JOu1x3S0cE8Enn3chjTyXsk1NByNF3QBVLF3y5U65CtnDRUmYtVNbl0khrFd95LF2d4dTBmzj3tEMLi0rKAnhl63xXfgVTmrh58oIO6UaPooibb18NHqIuGLw7u8gpaZFOFby990RRxBvz5nPfe8qaTC2qDq8OrcDNt25CpA4hxOOY/fYmpr+wgmxkc/hN+3Seq78TUITp0zomK9v8+YuZNy9e+cx0TlXpoEPOlSSZ+84inlvVmwZ6gCRv/MGuafluApwCeJ55dQXPvrOF5lw5Wrqms7EAniA+F7JsxVaefa79y4zefc+7+LjWMJ1UNtc5WnCqShRFPDTrNR5fMYD6SBAynSbdr3rIRI4nZ6/gtQ9yZH1y15Y3lcUCeIIIGXLiueXWFW1uWakqjY1N3HpnQ1meZnU2YZDAS0QinE+T1coOcC2DuXK5HNNmvcObzcNRqcepEngHvqbwR5JPBU/8PDlueXuaMvDwc0t5fVEWDTOEqvkxPsa0j51FCSI4IODhRzexdWtDYfFOe/SxuaxY09zmmwDzV9U1qcJdCSCIBjQ1x2MdKlkul+OumXNZHPXFSYREQX5+pSIV2AL3AqIhgXocDazfBtOf/JCF6wT1HvEBKi0DdO36NO1jATxBPIJ42FTfxB1T2rbAiaryxz99hM9l/zo/zbSJqlJVlcApWhqvJtfURAKzxO0cVWXDho1MefJDlstwmtWh5HAV3zJVAlVUU6zZlGLG00tYti3As63wQGPardKvlk5FBZzkUPH87vcb2tS6mjv3fZ6bvQ3RuJI0bSci9OpZjUiy7oXibzVLc3OWpqbmwuKKsHzFKu56ZTPLpDcaNRN6AUIiqbBzVhXi/+aDt0Mlw6J1jUydtZSNDZ5Qs0hky76ajmcBPEEEwWuAescHy7fw8MOzdzkI33rbO7gogxIiVPoo3vLr3asGEUlWS1cUNI1znvXrNxWWJpr3nrnvvM/09wK2SA0uEhAHAg5N1I3SzvNx/5l6cuSY/V4DDzy7lIZmRdXFj8Zs0JopAgvgxhhjTAWyAL4TWrpQS9k6EB9xz7RVhbs/UyaT5d7pWVQ8ceqW4jcby/HZlFKf3lUg2jquOBk8uAzqq1i3rr6wMLFUlSdfmMcjH/VlW5OPB3KJr+iEiyrxe3B4PFU8M3sVs+atpSGXomslLjblYAF8B+LgJCXPxSya5aGZW9m8eecqaFXliZlzWb1hM5GmEMmAlibPcqk/m1IREXr3TaGatBsUB3hUlVWrNhQWJtaTL8/n1aZBOJ+N34OSv8ms5O5lRVTI+BoefXU5cxdlEVUCyaGVfGdiKoIF8EIqQAQuJHCOs8/owTOPHcVLTx/LP/5DL0IXxhNAir0wiFM2bw6YNn1OYcknEhEm37EErwGi0vpcrph69wy48er9eG7mkdx2w/4MHBDiRXDF/bMlNXBALWh1nCdak1IhK+DQQFi2LPmjm7333PX467y+qQ+S8/mzsqVHQ/Jb5Yh7Y7LgQ0SyrG9w3DnzA95ZvI1IcuADRF1clRhTRBbA/4bmV3uKGLl/NXdMPpdRo/bn4IP25dc/n8gJx3QDCeIWbhFplEalgb/cvGanBrKtWbOeBx/ZhiAICuTn0xZBS5f5f/98OF/4wjGMOnwk5517NDOmHk0YCJHb9dHzSTVsWB+cNCMaluSRxM5R0BBR5cPFbc8XUAqrVq/hllmrWeKHENGS62D7uF2BAdwpqjWoa2LZmoApj73L2k0+fhqg8YA84lWCjSkqC+CFJB/8NMO+w1MEQYBzDskvHHHhBQPQEqzZE1d0EXPmZli8ZEVh8cd475lx/xs0Z0sXYFIpx+mnjfzYzcUhh+xDXXdFS9R1Xwr9+/Ui5RSRXH5cQfl5ATTAqbJwcWFp+bVkWFu9Zi33vZllaRTiOlFafhdVoUGWjzZGPPD0MhoyNeAFrbQpcKbiJaNGSpD4EoxvoT8pE9SECQdSVdWIo7awqEMpimhIJBnumjq3sPhv3DV1HQRNhbs7Vv6ZpTpl9GG19O3bq3U1rJZxAkJ3hM5TW/fqVUePHtWo5AddJUD8KuIg+cHCZH7Wi5d+xINvNbPRh9Rmc2SCSg5uCkRECKKCI2Lh0gwPPLWKbUT52sLHN1bGlJAF8E/kUVJ/MwhFROjXrzenjumFL/Yca8m381W46bYN5HK5T+1Kn/vmhzz/UgbNFjdZhIqCD1HnmHRWr78ZvKaqKCH6CTc+lUpEGDbMAQEqyQiWTh3qIsQJHy6sZ926DZ96bpRaFEW8Nu89Hnw3YG0mRBQi53AJuflpi3h50CoClyEr8OTsldz//GK25SCI4r5yFcFZdWpKzM64XSQinDWuP6UaqaVeWbIsx7TpLxUWtfr5L98gchmkyIPW4kFxAc57xo8bUVjYKakqw/dKxUtKFf3z3TWqivfKa3M+LCwqOe89uVyOx154l4dXDWCLtHZndQIelWYyuZAHn17G64uaiVwaUY9WfOpXU8ns7GuDsWP3J5BS5cgWIvVcf/0nZ9xauXItjz4W4Qnzg9eKR3Hgmtl7jypGjBhWWNwpiQjDdu+OkzAxz8BbqMbba6+vLywqOVXlwWfeYW5jX2q0mVSUxEVg2kZEyWaF+59ezftrmlFpIozi4aJR0Hl6m0zlSVaNVCGG7j6Q/fYr7jPw7TmU516p5513F35sv/eeqffMJqtNBOrxUtyvMxSPBrWMPbk2MV22pbDvPmkijRK70MYLL+1croBi8N6TyWS4/5n5vJsdhHhHpIJ3PmmT53dJPE3U4zVibb0ydeYilq5pwvkAfIh3ChLnPjemXOzsawMR4azTq0qXgUxDPE1MvuPtjwVOVeX2OzZ/7NBiUjyBNHPWuGGtg9e6ghH79S1670Z7vPxKPZs2bSncXXSqyrr1G7j18UW8k+uHoxO1RqUZ8bBibZZpM5ewbktAThyRi2x+t0mMrlMLd7BzJu6Dc6W5klU9kYfJd22iufmv889feWU+b87fShRpaRbb0DSD+tVw4okHF5Z0WqrKgQfsgZPkhvBtjY47puxcwp+ONP/9hUyd28j6oBdhTvAlOQlLQ6Sat5Zt477n1rAto0QKSJbAJymhj+nqLIC3gYhw2GEjGDrY4UNf/ME6ogQ+YNXaiFlPv4n3cRrNe6ctRnyRM8JtxwtMGJcinU4XFnVqdXXd2Wt4GpfQ7Naqnutv+qhNy8+2hary3odLmLm0lvpciogIj0vsI4adpRqgeHI+xex31vLES6toiqI4lS4ep1iVaRLFzsY2cs5x/jl98ZEDBC3mCGUVRLKIpph69yJEhMbGJu57aB2+hNNzHCGfP3+fwt2dWsv89oP374EERZ462EYapXh3QcSrry4oLCqK1996jyeWCPVRgAMcASJRvLBHJZMc5JSn5yzj6XkbiQjivE7iQCS/LChJSQdgjAXw9vjylw4kRVj0JB8qms/+luX+h7NcffWTfPc7M1i8LMRraVpdIrDn7gHHHTeysKjTExGOHF2DT2iCGnGNePFc++d3ijq4UFV58Ok5zFzZi02Z6jija/H+XEkJkMvCPS+uZ87CpnzgLt41bUxHsADeDvvvvweHHFiTT7pSzO5VRTUEyVDfmOOKH6zg1rs3g+SK/jwuzgin4ITx43p0qcFr2zvqiEFAqaYO7iJNgYbMeKCZJUtXFC2IL/hgEW83D8VHEKon0CjOva+VuoGqgHo2NcKUWcv4aGU9gWr+ptyYZOuatXEHERFOO6UWF8TPyIpFcOAi1KfRyIPPEUUpHMWfqqMSp4dXHGecNqiwuMs48sj9SIfF/azbSgUcEU1Rlj/+78uFxR3GR1GcMtTliFxE5DyRyxG5bEVuOZfFS8SaLcIdD73P2o0en+8mL+4NuTEdwwJ4O4gI484YisMV9xl4GYkKKkJdN+X44w4sLO4yqqurGHVI98LdiaEK3is3T25k6bKVhcUdYv8Re7NPsJR9eqc7xbZv7zS+wTNl5oc0+DBxmfaM2RHRYvW3tcFll9/PDbesRyUXL8tXxOfKnybuMnbg4PwJ3Zl86wWFh3xMLpdj35HTWLl6S+e8H1IFESac2ZOpk8/9m/zn21NVBu91Hxs2rU9EXmgVYerNezNx4gmFRW3yo588xE9/vbpwd6JIoFw0sSc3/eX8wqJ20/wqY591DlSan14/k/95qQ/pqIGcpJASrSimTvjjBSkuHDeqsKik5ry+gGNOfQHx8SrnxV9n8ZPEn7mqQ8SxaP54Bg/qX3iQ+QTlr2UrXBiGjB+b7rRLCQpK1nkmje9TWNSlqCpjTxkGLiCQOEuXFnn8QVu4nOPO+7Yy+fYX8b5jW5SSX1K3ZWR+p9jwhOTIugCx596mwlgA7wAnn9wb0YQOcGonFzhCX8Wpp3bd7vMWo0ePoH9P8CoocSrNpIlchEe5/LsLWLZsdWur2RjT+VgAbydVZeyph1KV7pyVpKpj9CFpBg/uj3SirtNdJSJUVaU5Z0I3NMiixEtlJo46xAuZKMu3LplJc3OG5uaMBXFjOiEL4O0kIvTqVcexR3dDQoeoL2lylWLz4jnrjG5dOnhv7+tfPxhEcBo/M0wcBSFDlO3G0y9m+f5/Pcr3/+tRa4kb0wlZAO8AIsI5E/rHgzCgdVBGZ6BemDBh38LdXdahh+7N4QfWxt9zEu9pBCDE04yocu21m7n22s386n8esQBuTCdjAbyDnH7avogS54TuRAF8xPAqDjnEAngLEeG8ib0gEEq0lk2bKZ6sz5H1Oa68aj1XX/1Max59Y0zlswDeQfbcczcOP7hbPBo9gaOTd4WqIOJRgfMm1VmFvx0RYeLE/XGuBIvYtJPi8BJvARm+9/8W84tfPNbho9ONMeVhAbwDXfzF/kAElZ7FScCpxwUpvvKlg+3593ZEhBH7DuOEz/XBJzzxR7z8hsfhibxDvXLVb5bz3Ssepqmp2W7MjKlwFsA7iIhw4ecPoUdVDbhkLnqxs4Qc0I0jDkqx777DLIB/gq98qTeOoGRrwneUKBtyza1rOW3cQ7z55gfWGjemglkA70B9+/bkyNEBPpHzi3aeqCPSLKeclCosMi2DFicdQd8+RU9F3+EiBKfNzHmznjPPnc1DD88uPMQYUyEsgHewM8f1RZK6atWuCHKMH7d/4V6T1717Ny66oC9eIrzkV2yrAEIOjarwmmXdxq18/ssL+O4V97Bq1Vob4GZMhbEA3sHGj98fJ6VZo7toxDF0YB1HHDGisMRs57J/PJzuYRWixV0PviNJvNQWqg7nU6hGXHPzZg498iF+8cuZbN5cX/gjxpiEsgDewfbeZygj96sq3F1RgjDgtFMcQVDhg/GKbM89h/C1i/viXA5fGfG7QA5EyeSq2VgPP/nlKo47fga//PUDbNq0xZ6PG5NwFsA7mKpy+il1SOAR7/BSeQPavEacccYQG7y2A845/uM/jqN7bQ9cBS6EoYQoEYFsJqAZpZlFy5Urf7KRQ0c/xHeveJR16zZ9/Gesi92YxLAA3sGcc5xy0mDEkV9Ss/KCYDpwjDlhZOFu8wl6967jW1/vA67yAjiiCAGi1SgpvA/wmkPJsW5jA9fetI6DR8/g3AumcuvkF6173ZiEsQBeBCeddBj9eqfxQYRo5XVDnzymO7169SjcbT7FFd85hgF96ypuStln8hGqnvX1wiMzt/KPl85nyF5TGHXsHfzXlY9z++3PsHDhRyUd+Fb4d1S1pH/fmKSxAF4EYRgy9uSeeJetiNHJ8SvML8EinvHjelr3+S7o1auO7/xTHYISLzSa/O98RyJNo3hclAXvyTgl8mnem5/lF7//iL+/7ANGHjWTg4+YxsVfe4h//vbd/PwXM7j33peZ8/r7LF+xhubmTJufo0dRRGNjE8s+Wsu8eQuZ+eRcpt79CldfM5Of/Ow+rvj3O/iX79zO//7xMbZu3QafEOCN6exEE3TWX3b5/dxwy3pUcoiWp/tZ0fhvOzh/Qncm33pB4SE7ZcrUp/m7f1gaT9sp/dvYJYogZAikCh943n5lLMOHDy08bIdUlcF73ceGTevzjw/KS0WYevPeTJx4QmFRh2toaOSQw+/lozWN4F3lTRDvICK09kQEKaVv7zp61eXo1TNHKpVqXeznrzc5giAoEEXKtoYsm+ph47oUDU2NRFF8XolIfkW1+KdUQSRLqN05crTy2KMXEgQBzu3aeffT6x7j9y/1ItIof8aW5ntTJ/zxghQXjhtVWFRSc15fwDGnvoD4+BuREr3/j4u/VFWHiGPR/PEMHtS/8CDzCXbtbDc77eQTD6Ym7cAlf0qZkAXfHYIMo0f2Ya+9di88xOxATU01/3TpQCJJkZKufVl5HwfaTDOsWrWJ+e818uIrnmeeb+Dp5xt4+vlGnn6hOb818fTzDTzzfAMvvNzEG2/mWLLIs6U+Qy6Xa21V/207Q/DiiIJGXn49Yvr0FwvKjen8unZNU0T9+/dm7FhBK+AjdqqoeCIf8uUv9rDu8zYQES69ZAzHjw7JBm3rNu4MVOPNe0W8oCpEZPHShBIPkFNyiGZbt5Z9XrMoUX7LoD7V+vtathYiHucDNErhvfDu/I3bvwxjuoTkR5cKJSJ842sjEJf8QWw5qcKRoVttyEUXji4sNjspnU5z0/WnMqBfFaItj2OCihgHUQyKB3WITyEaIrjWTbfb2G5/3IUbd+byWYvFtDyXkgxIJn5ev4vd58ZUOjvji+jkkw6hT13y06qKxj0Fx4yupWfP7oXFZhcMHTqA710+CEXxrplIq9AKnCPeIUTiqWqi+Ser0roV/mf7stbtszqCWg4jsGrMdFl25hdROp1izHHJz8oWSg4NhVNPrrXu83ZSVb7x9WM57KAaQu2GSKZ1kI4xxnQkC+BFNnHC4HzCDIAITeCQdMHjQuXsCSMtgLdTEATU1FRz7dWj6VEFocvisFXdTKEu2itjOpQF8CI7bewBVKXTiOQS+3F7SbP/8IB99rG1vzuCiHDQQXvzg+8PwgVSoXnSTTE5jafOGdMeyYwonYSI0K9fH44eVUPUOssyeXfekQqnn9StcLdphyAIuPSSUzl1TI/4UbAFcbM9dfnZ78a0nQXwEjhtbB0i3UGa8wlqEibIcfrYvQr3mnZyznHTjadzyAGWltZ8nOCpStldnWmfBEaTzmfCWfvg3DYk6k6UkE9c8XjAEzCkT5oTbPGSDici9OpVx123H82g3tV4ifBddUR6V6eKqsPjEIXetQHHHLJn4VHG7JKEhJPObcSIPRi+ex0aNiZn2UmJO/QDyXHuxDpSKRtoVSx77LEbv/3t3gTSDeniWdq6Ks1fa87lqK5yXHW2o1/fXoWHGbNLrDYpARHhxDEpIvEECRnRpBogRKSccP55e9ngtSKbNPEo/udnu1EV2CXXFYlTnDh271nNLX/fjXPPGG2JZ0y72RlUAiLCpLP3REijkoyBK4GCimOP3as4+ugDCotNEXzrm8dz1ZVD4twjbJd31HRKokoknjQBijBycIq7Lx/ACUceWHioMW1iAbxExpwwksF9axKTG12IEAfjzuhJECQ/3Wtncdmlp/Kj/zMYCVziV6kz7aMIqciTdcK4fRq447vD2WuP3a23y3SYZESTLqCqKs1ZY2tQSUZqVUXAR4w9ddAnrPRkisE5h3OOf73idC7/Vm8CSX12ulBT2ZygYTWfP7ie6684nr59ehceYUy7WAAvoS98YTg4n8/GVubuUxfQs3s1xx23f2GJKYGrfnwm376sB3Hnh8SZucp4OpiO0bLOuYggEvG9Exr53T+faINETVFYAC+hY489gKGDa+KsHiplTeSgeMaMqaZbt9rCIlNkzjnCMOQnPzyb3/9qb6rSLl/xl+98MB0j8Io6qA6y/Obcar5z8XE456zb3BSFBfASERHCMGTCuGqcZFHKm2LTEXD2uD75lkIZX0gXpaoEQcDff30Mk/9yAN2q4+51y9pW2TQQeqfgxq/14otnHm7XlikqC+AldvrYgYjWgGtGKd/z8MDB6acdXLjblEhLxS4inDl+NA9NP5bqaiWwaWYVbUid8uSV+3DS0fFIcwvgppistiix448bSV3PZtAqkGxhcckcfHDAwIH9CnebMnDOcfTR+zNv9gSOP7o7kVNCAuJh6jnEO+teTyqFwEdEgePQgc3c/2/7MHiA9WyZ0rAAXmLdu9cy5tg+iIJo6advxXWKMmF8n8IiU2ZDhvRjxr1n8++XDERCRVwWkZDIRa2Do0xyiIAGEZkw4EuHeO783iEMGdTfgrcpGQvgZXDWmX1wZZwE7Jxw9pkjCnebMhMR0uk0P/zReKZNOZTdBlTjNMgPdrRLNWkESKvwo7ERv/unz9GnT28L3qakrFYog1NP2Q8J4/SKJaMg6lEHew51jBxp6VOTSkQ49ZRDeWfeFzh/Ug0iId4pgQhOs6iWb+xEV6QoHs33mnmcBPhwKykXctWkai656Fi7lkxZWAAvgyGD+3PsMb3RUg5DF4/gUHVcdN5Ay8OcYC2tuDAMuOkv53PNb/dgz0EpNIiIqEXc1sIfMUUmKF4iIglRMvQPenPV2TkunnCYBW9TNlaLl5iI4Jzj4i/0I1XCR+CKQzVFOmzii1+0XMyVoCVz29f+7iTeePV8/u3y3elZFxFotU03KyFRwXlBA0coyt79Utx0aXcunni03QibsrKzr0w+f8EoutdW5f+tJYlH8brURTwEGQ4bWcu++w4tLDYJV1tbw5U/OJ3ZL5zGFy/qjZBDxMX/BEQ0fwrZJd0hNB554PHgQEURrebowfXc92/7MvrAfQp/wpiSs6u9TKqq0hx7bDo/FIY4lWYRCaBOOH1s38IiUwFautWHDR3CdddM4q3XzuKow9MEYQAEoCnUNaMSFf6oaQvJ4iWKBxBGgguFzw1p5vbvH0+/vr1tASCTCBbAy+i0U+riZ9NC8b8KFRyOsafsUVhiKoyIsNdeg3ny8YuYetsoDj8kjG8DJQUi1rXeAXJUEfgg/kwDz1kjMtzx74dQXdXSa2ZM+RU5apjPMuGsQ0mFLWuauO1a48XgGDQgxdFHH2iDbjqBlrEU48cdxrNPXcQTD43mqxf2oq5WcM6+3/YSPAHNSAg/HAfXfvd4utXW2LVjEsUCeJmICEN3H8ihI7tDkMJpVNRn4CoR407tXrjbdAJBEHDssQdy3TXn8+oLp/Oj/9yd/fepIwgEJUKJQFz+7Mqi6vAaFvmhTeVRdeCFCKhWIajuwZ/OU7553lEEQWDB2ySOBfAyaakMzji9GjSLuubiDkDSkNNP62eVUCe3x7DBfPc7p/Lay+fwyPQjOOesQZxz1iDSKGHkwHfDSROhbCHUXOGPd2kqccs7G2aIah1/uTjNOacdaSPNTWLZmVlmZ4zdGxdVge+GFqkL3Tmhtlo5+SRbvKSzaxnsFgQBJ5xwEFMmT2DK5AksX/p5/vSnEYwfl2LQoO5o0IsoqLLn5dsR9eCUw2pSPPUv/Rl77EG2FKhJtEQFcCHAaYT48GMTq0q5xTyOLFKCO+9Ro/ZjyJA0Ih4n/m9eT7s2FcQLaMSYMd3p0aNb4Z/vcOKUluSf5dla/nY5V1tPnh49uvHVrxzDtLsuZMGbF/LYfYdyxaU9OHNsb7rVdENTTagoOEVdFnEST0/TOAOZaoAnwANePB5FJZvPUebR1v/4eK17pWVwR/uo5mdoRPktPq+15d9VCCWktiaNtuHvOXGIKqEGhAQcsZvn7h/sx377DCs8tFMSJB59oyFo8AnXUyk2iefauxwBIYEUv97tLBL1Se29l0ND8M7j1BOolnxz6olciHcphu9R/KkiYRgy8awADfIDZz7hNbV1E/HkwhyqtUw8s1dJugL33K0ZUtHfvJZSbU7BaXwDFpBl2LCBbarYO7N0OsUJxx/EVT8+h7vvmsTi987igcmf4w+/3ItvXjyQA4f3IeUAp+ScEDlPQBOB5nB4nHc4n8JpgPMpAh8QeIfzDiXo0JsnlQA0BE0hGiIa4cgR+BSiAd5FpGuVc85pW+/SKaOHUJtK4VOecQc2cvv3DqV/v3g1sa5g2LD+9KiqJucyiGRxccqnkm6iELkILyFDh0LvPnWFL9N8CtEE1W6bNm3h5PH38978HKpQykyjLSRuY7DHHt2Z9cgpDBrUv/CQDrds2UrGn/kS7y/bnJ8O1DFvPFBPjpAzT+3GbbeMo1u32sJDOtzMJ1/jvC99QHNzU2FRieQQDXBO+MqXunH17861ObufQVU/MVitWbOe9977iOUrmnjp5Q3MfWsb77zbzJZ6RcmihGjQCD4gcEKkDu+VQLOIU7xP40QQ0daGuIi03kx90t9s0fKaVJUIl6/oIzxp1HlEM4gIEQED62q49up9OHP8EZ/6Xj6LqrJw8XLWbdrK6IP3IQy7Vp55VeXaPz/FFf+xjEgdqqUf2igoTnJUp7pz6037cNb4IwoPMZ8iUQE8iiI2b67ngw9Wxkv1FR5QAqrgRNhzzwH07VuaVquqsnlzPe+//xFeP7ty2xWSH6F84IF7kE6nSvZePlz4EevX18MOKupiiDt+wTnPwfkKuRTvu7NqCYree6LIs2LFajZu3EI2Cxs3N7F2dSPr1jewabOnfquyZXMjmRxsra8hIqChIYv30NiYI5PxNDVHNDVFRJHS2JTDR397lafSjprqkO7dQrp3T9O3t9K/r2fQoDRDBtew25BuDBzYjdrakD33HEK3brUlP886C1VFVZk/fzHbGjId1XbYRYKg9OxVy/C9drfrdRckKoAbY4wxZufYrY4xxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgSyAG2OMMRXIArgxxhhTgf5/LTcfnPUDALQAAAAASUVORK5CYII=" alt="MGT" />
        <div class="site-tagline">
          <div class="eyebrow">Strategic Financial Planning</div>
          <div>Impacting communities for good.</div>
        </div>
      </div>
    </div>
    <header class="hero">
      <h1>Fee Study Prioritization Scorecard</h1>
      <p>Rank which fee areas should be studied first based on materiality, under-recovery, age, complexity, and political sensitivity.</p>
    </header>

    <main class="tool-grid">
      <section class="panel">
        <h2>Enter candidate fee categories</h2>
        
        
        <div class="doc-import-card">
          <h3>Optional Budget / ACFR Import</h3>
          <p class="help-text">Upload PDF versions of a budget and/or ACFR. Extraction runs in the user's browser, pre-fills likely fields, cites source pages, and keeps every input editable for scenario planning.</p>
          <div class="upload-grid">
            <label class="field file-field"><span>Budget PDF(s)</span><input id="budgetFiles" type="file" accept="application/pdf" multiple></label>
            <label class="field file-field"><span>ACFR PDF(s)</span><input id="acfrFiles" type="file" accept="application/pdf" multiple></label>
          </div>
          <div class="btn-row compact">
            <button id="extractDocsBtn" type="button">Extract and Pre-Fill</button>
            <button id="resetSourceBtn" class="secondary" type="button">Reset to Source Values</button>
            <button id="downloadAuditBtn" class="secondary" type="button">Download Source Audit</button>
            <button id="clearSourceBtn" class="secondary" type="button">Clear Source Data</button>
          </div>
          <div id="docStatus" class="doc-status">No document import has been run. Manual entry and scenario overrides are always available.</div>
          <details class="source-review" open>
            <summary>Source values and scenario overrides</summary>
            <div id="sourceReview" class="source-review-table"></div>
            <p class="audit-note">The calculator uses the scenario value in the editable input field. Source values are retained for citation, reset, and audit trail purposes.</p>
          </details>
        </div>
<p class="help-text">This turns a broad fee schedule into a practical study roadmap. High score means higher review priority.</p>
        <div class="table-wrap">
          <table id="priorityTable">
            <thead><tr><th>Fee Category</th><th>Annual Revenue ($)</th><th>Estimated Gap ($)</th><th>Last Updated Year</th><th>Complexity 1-5</th><th>Political Sensitivity 1-5</th><th></th></tr></thead>
            <tbody id="priorityRows">
              <tr><td><input value="Building permits"></td><td><input type="number" value="2100000"></td><td><input type="number" value="450000"></td><td><input type="number" value="2022"></td><td><input type="number" value="4" min="1" max="5"></td><td><input type="number" value="3" min="1" max="5"></td><td><button class="secondary" type="button" onclick="removePriorityRow(this)">Remove</button></td></tr>
              <tr><td><input value="Planning review"></td><td><input type="number" value="525000"></td><td><input type="number" value="435000"></td><td><input type="number" value="2018"></td><td><input type="number" value="5" min="1" max="5"></td><td><input type="number" value="5" min="1" max="5"></td><td><button class="secondary" type="button" onclick="removePriorityRow(this)">Remove</button></td></tr>
              <tr><td><input value="Fire prevention"></td><td><input type="number" value="320000"></td><td><input type="number" value="275000"></td><td><input type="number" value="2017"></td><td><input type="number" value="3" min="1" max="5"></td><td><input type="number" value="3" min="1" max="5"></td><td><button class="secondary" type="button" onclick="removePriorityRow(this)">Remove</button></td></tr>
            </tbody>
          </table>
        </div>
        <div class="btn-row"><button class="secondary" type="button" onclick="addPriorityRow()">Add Fee Category</button></div>
    
        <div class="btn-row">
          <button id="runBtn" type="button">Run Calculation</button>
          <button class="secondary" type="button" onclick="window.print()">Print / Save PDF</button>
        </div>
        <p class="small-note">This calculator is a directional estimate only. It is not a fee study, legal opinion, or rate adoption recommendation.</p>
      </section>
      <section class="panel">
        <h2>Results</h2>
        
        <div class="metric-grid">
          <div class="metric"><span>Highest priority</span><strong id="topCategory">N/A</strong></div>
          <div class="metric"><span>Top score</span><strong id="topScore">0</strong></div>
          <div class="metric"><span>Total estimated gap</span><strong id="totalGap">$0</strong></div>
          <div class="metric"><span>Categories entered</span><strong id="categoryCount">0</strong></div>
        </div>
        <div id="notice" class="notice"></div>
        <h3 style="margin-top:20px;">Ranked Output</h3>
        <div class="table-wrap"><table><thead><tr><th>Rank</th><th>Category</th><th>Score</th><th>Annual Revenue</th><th>Gap</th><th>Review Priority</th></tr></thead><tbody id="rankRows"></tbody></table></div>
        <div class="chart-wrap"><canvas id="chart"></canvas></div>
    
      </section>
    </main>

    <footer class="footer">
      <strong>MGT</strong> | Estimate-only user fee diagnostic. Copy this standalone HTML file into GitHub Pages as index.html.
    </footer>
  </div>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script>
const $ = (id) => document.getElementById(id);
const MGT_COLORS = ['#000F9E', '#0061C8', '#89B7E8', '#B54096', '#5f6675', '#E6E6E6'];
let mgtChart;
function num(id) {
  const el = $(id);
  if (!el) return 0;
  const raw = String(el.value || '0').replace(/,/g, '').trim();
  const n = Number(raw);
  return Number.isFinite(n) ? n : 0;
}
function money(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(n);
}
function money1(value) {
  const n = Number.isFinite(value) ? value : 0;
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 1 }).format(n);
}
function pct(value) {
  const n = Number.isFinite(value) ? value : 0;
  return `${(n * 100).toFixed(1)}%`;
}
function pctInput(id) { return num(id) / 100; }
function safeDiv(a, b) { return b ? a / b : 0; }
function setText(id, value) { const el = $(id); if (el) el.textContent = value; }
function setNotice(id, level, html) {
  const el = $(id);
  if (!el) return;
  el.className = `notice ${level || ''}`.trim();
  el.innerHTML = html;
}
function makeChart(config) {
  const canvas = $('chart');
  if (!canvas || !window.Chart) return;
  if (mgtChart) mgtChart.destroy();
  Chart.defaults.font.family = "Roboto, Arial, sans-serif";
  Chart.defaults.color = '#141827';
  mgtChart = new Chart(canvas, config);
}
function getCurrentYear() { return new Date().getFullYear(); }
function initCalculator(run) {
  document.querySelectorAll('input, select, textarea').forEach((el) => {
    el.addEventListener('input', run);
    el.addEventListener('change', run);
  });
  const btn = $('runBtn');
  if (btn) btn.addEventListener('click', run);
  run();
}


function priorityData() {
  return [...document.querySelectorAll('#priorityRows tr')].map((tr) => {
    const cells = tr.querySelectorAll('input');
    return {
      name: cells[0].value || 'Unnamed',
      revenue: Number(cells[1].value) || 0,
      gap: Number(cells[2].value) || 0,
      year: Number(cells[3].value) || getCurrentYear(),
      complexity: Math.max(1, Math.min(5, Number(cells[4].value) || 1)),
      political: Math.max(1, Math.min(5, Number(cells[5].value) || 1))
    };
  });
}
function addPriorityRow() {
  const tr = document.createElement('tr');
  tr.innerHTML = `<td><input value="New fee category"></td><td><input type="number" value="250000"></td><td><input type="number" value="100000"></td><td><input type="number" value="2020"></td><td><input type="number" value="3" min="1" max="5"></td><td><input type="number" value="3" min="1" max="5"></td><td><button class="secondary" type="button" onclick="removePriorityRow(this)">Remove</button></td>`;
  $('priorityRows').appendChild(tr);
  tr.querySelectorAll('input').forEach(el => el.addEventListener('input', runCalc));
  runCalc();
}
function removePriorityRow(btn) {
  if (document.querySelectorAll('#priorityRows tr').length > 1) btn.closest('tr').remove();
  runCalc();
}
const DOCUMENT_FIELD_MAP = {
  "buildingRevenue": {
    "label": "Building permits annual revenue",
    "selector": "#priorityRows tr:nth-child(1) td:nth-child(2) input",
    "source": [
      "budget",
      "acfr"
    ],
    "preferredSource": "budget",
    "terms": [
      "building permit fees",
      "building permits",
      "permit revenue",
      "licenses and permits"
    ],
    "type": "money",
    "pick": "last"
  },
  "buildingGap": {
    "label": "Building permits estimated gap",
    "selector": "#priorityRows tr:nth-child(1) td:nth-child(3) input",
    "source": [
      "budget"
    ],
    "terms": [
      "building permit gap",
      "building permit subsidy",
      "building permit cost recovery"
    ],
    "type": "money",
    "pick": "last"
  },
  "buildingYear": {
    "label": "Building permits last update year",
    "selector": "#priorityRows tr:nth-child(1) td:nth-child(4) input",
    "source": [
      "budget",
      "acfr"
    ],
    "terms": [
      "building permit fee study",
      "building fee update",
      "building permit fee"
    ],
    "type": "year",
    "pick": "latestYear"
  },
  "planningRevenue": {
    "label": "Planning review annual revenue",
    "selector": "#priorityRows tr:nth-child(2) td:nth-child(2) input",
    "source": [
      "budget",
      "acfr"
    ],
    "preferredSource": "budget",
    "terms": [
      "planning fees",
      "planning revenue",
      "development review fees",
      "zoning fees"
    ],
    "type": "money",
    "pick": "last"
  },
  "planningGap": {
    "label": "Planning review estimated gap",
    "selector": "#priorityRows tr:nth-child(2) td:nth-child(3) input",
    "source": [
      "budget"
    ],
    "terms": [
      "planning gap",
      "planning subsidy",
      "planning cost recovery"
    ],
    "type": "money",
    "pick": "last"
  },
  "planningYear": {
    "label": "Planning review last update year",
    "selector": "#priorityRows tr:nth-child(2) td:nth-child(4) input",
    "source": [
      "budget",
      "acfr"
    ],
    "terms": [
      "planning fee study",
      "planning fee update",
      "development review fee"
    ],
    "type": "year",
    "pick": "latestYear"
  },
  "fireRevenue": {
    "label": "Fire prevention annual revenue",
    "selector": "#priorityRows tr:nth-child(3) td:nth-child(2) input",
    "source": [
      "budget",
      "acfr"
    ],
    "preferredSource": "budget",
    "terms": [
      "fire prevention fees",
      "fire inspection fees",
      "fire permit fees"
    ],
    "type": "money",
    "pick": "last"
  },
  "fireGap": {
    "label": "Fire prevention estimated gap",
    "selector": "#priorityRows tr:nth-child(3) td:nth-child(3) input",
    "source": [
      "budget"
    ],
    "terms": [
      "fire prevention gap",
      "fire inspection subsidy",
      "fire cost recovery"
    ],
    "type": "money",
    "pick": "last"
  },
  "fireYear": {
    "label": "Fire prevention last update year",
    "selector": "#priorityRows tr:nth-child(3) td:nth-child(4) input",
    "source": [
      "budget",
      "acfr"
    ],
    "terms": [
      "fire prevention fee study",
      "fire fee update",
      "fire inspection fee"
    ],
    "type": "year",
    "pick": "latestYear"
  }
};


const MGT_DOC_STATE = { records: {}, run: null, importedAt: null };

function initDocumentAssistant(run) {
  MGT_DOC_STATE.run = run;
  setupPdfJsWorker();
  const extractBtn = $('extractDocsBtn');
  const resetBtn = $('resetSourceBtn');
  const clearBtn = $('clearSourceBtn');
  const auditBtn = $('downloadAuditBtn');
  if (extractBtn) extractBtn.addEventListener('click', extractDocumentsAndPopulate);
  if (resetBtn) resetBtn.addEventListener('click', resetAllSourceValues);
  if (clearBtn) clearBtn.addEventListener('click', clearSourceData);
  if (auditBtn) auditBtn.addEventListener('click', downloadSourceAudit);
  document.addEventListener('input', (event) => {
    const el = event.target;
    if (el && el.dataset && el.dataset.docKey) {
      refreshSourceNote(el);
      renderSourceReview();
    }
  }, true);
  renderSourceReview();
}

function setupPdfJsWorker() {
  if (window.pdfjsLib && window.pdfjsLib.GlobalWorkerOptions) {
    window.pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
  }
}

function setDocStatus(html, level = '') {
  const el = $('docStatus');
  if (!el) return;
  el.className = `doc-status ${level}`.trim();
  el.innerHTML = html;
}

function getFieldEl(key, def) {
  if (def && def.selector) return document.querySelector(def.selector);
  return $(def && def.id ? def.id : key);
}

function normalizeText(text) {
  return String(text || '').toLowerCase().replace(/&/g, ' and ').replace(/[^a-z0-9%$.,()\-\s]/g, ' ').replace(/\s+/g, ' ').trim();
}

function escapeHtml(value) {
  return String(value ?? '').replace(/[&<>'"]/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;' }[ch]));
}

function csvEscape(value) {
  const s = String(value ?? '');
  return /[",\n]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
}

async function extractDocumentsAndPopulate() {
  if (!window.pdfjsLib) {
    setDocStatus('<strong>PDF parser unavailable:</strong> PDF.js did not load. Check the browser connection or CDN policy.', 'bad');
    return;
  }
  const budgetFiles = [...(($('budgetFiles') || {}).files || [])].map(file => ({ file, docType: 'budget' }));
  const acfrFiles = [...(($('acfrFiles') || {}).files || [])].map(file => ({ file, docType: 'acfr' }));
  const files = [...budgetFiles, ...acfrFiles];
  if (!files.length) {
    setDocStatus('<strong>No files selected.</strong> Upload at least one Budget or ACFR PDF, or keep using manual scenario inputs.', 'warn');
    return;
  }
  if (!Object.keys(DOCUMENT_FIELD_MAP || {}).length) {
    setDocStatus('<strong>No document-mapped fields on this calculator.</strong> Use manual inputs for service-level assumptions and scenarios.', 'warn');
    return;
  }
  try {
    setDocStatus(`<strong>Reading ${files.length} PDF file(s)...</strong> This may take a minute for large ACFR or budget books.`);
    const docs = [];
    for (const item of files) {
      docs.push(await extractPdfFile(item.file, item.docType));
    }
    const records = {};
    let matched = 0;
    for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
      const field = getFieldEl(key, def);
      if (!field) continue;
      const candidate = findBestCandidate(docs, def);
      if (candidate) {
        applyCandidateToField(key, def, field, candidate);
        records[key] = buildRecord(key, def, field, candidate);
        matched += 1;
      } else {
        records[key] = buildMissingRecord(key, def, field);
      }
    }
    MGT_DOC_STATE.records = records;
    MGT_DOC_STATE.importedAt = new Date().toISOString();
    renderSourceReview();
    if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
    setDocStatus(`<strong>Extraction complete:</strong> ${matched} of ${Object.keys(records).length} mapped field(s) were pre-filled. Review the source table and override scenario values as needed.`, matched ? 'good' : 'warn');
  } catch (error) {
    console.error(error);
    setDocStatus(`<strong>Extraction failed:</strong> ${escapeHtml(error.message || error)}. Manual entry still works.`, 'bad');
  }
}

async function extractPdfFile(file, docType) {
  const data = await file.arrayBuffer();
  const pdf = await window.pdfjsLib.getDocument({ data }).promise;
  const pages = [];
  for (let pageNumber = 1; pageNumber <= pdf.numPages; pageNumber += 1) {
    const page = await pdf.getPage(pageNumber);
    const content = await page.getTextContent();
    const lines = groupTextIntoLines(content.items || []);
    pages.push({ docName: file.name, docType, pageNumber, lines, text: lines.join('\n') });
  }
  return { docName: file.name, docType, pages };
}

function groupTextIntoLines(items) {
  const points = items
    .filter(item => String(item.str || '').trim())
    .map(item => ({ str: String(item.str).trim(), x: Number(item.transform && item.transform[4]) || 0, y: Number(item.transform && item.transform[5]) || 0 }))
    .sort((a, b) => Math.abs(b.y - a.y) > 3 ? b.y - a.y : a.x - b.x);
  const rows = [];
  for (const point of points) {
    let row = rows.find(r => Math.abs(r.y - point.y) <= 3);
    if (!row) {
      row = { y: point.y, items: [] };
      rows.push(row);
    }
    row.items.push(point);
  }
  return rows
    .sort((a, b) => b.y - a.y)
    .map(row => row.items.sort((a, b) => a.x - b.x).map(item => item.str).join(' ').replace(/\s+/g, ' ').trim())
    .filter(Boolean);
}

function findBestCandidate(docs, def) {
  if (def.components && def.components.length) return findCompositeCandidate(docs, def);
  return findSingleCandidate(docs, def);
}

function findCompositeCandidate(docs, def) {
  const pieces = [];
  const used = new Set();
  for (const component of def.components) {
    const candidate = findSingleCandidate(docs, { ...def, ...component, components: null });
    if (!candidate) continue;
    const key = `${candidate.docName}|${candidate.page}|${candidate.lineIndex}|${candidate.value}`;
    if (used.has(key)) continue;
    used.add(key);
    candidate.componentLabel = component.label || component.terms?.[0] || def.label;
    pieces.push(candidate);
  }
  if (!pieces.length) return null;
  const value = pieces.reduce((sum, item) => sum + item.value, 0);
  const confidence = pieces.length >= 2 && pieces.every(p => p.confidence === 'High') ? 'High' : pieces.some(p => p.confidence === 'Low') ? 'Low' : 'Medium';
  return {
    value,
    confidence,
    docName: pieces.map(p => p.docName).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    docType: pieces.map(p => p.docType).filter((v, i, a) => a.indexOf(v) === i).join(' + '),
    page: pieces.map(p => p.page).join(', '),
    lineIndex: -1,
    matchedTerm: pieces.map(p => p.componentLabel).join(' + '),
    snippet: pieces.map(p => `${p.componentLabel}: ${p.snippet}`).join(' | '),
    citation: pieces.map(p => `${p.componentLabel}: ${p.citation}`).join('; '),
    pieces
  };
}

function findSingleCandidate(docs, def) {
  const candidates = [];
  const allowedSources = (def.source || ['budget', 'acfr']).map(s => String(s).toLowerCase());
  const preferredSource = String(def.preferredSource || '').toLowerCase();
  const terms = (def.terms || []).map(normalizeText).filter(Boolean);
  if (!terms.length) return null;
  for (const doc of docs) {
    if (!allowedSources.includes(String(doc.docType).toLowerCase())) continue;
    for (const page of doc.pages) {
      for (let i = 0; i < page.lines.length; i += 1) {
        const line = page.lines[i];
        const normLine = normalizeText(line);
        const matchedTerm = terms.find(term => normLine.includes(term));
        if (!matchedTerm) continue;
        const contextLines = page.lines.slice(Math.max(0, i - 1), Math.min(page.lines.length, i + 3));
        const lineOnlyValues = extractValuesByType(line, def);
        const contextValues = lineOnlyValues.length ? lineOnlyValues : extractValuesByType(contextLines.join(' '), def);
        if (!contextValues.length) continue;
        const value = selectCandidateValue(contextValues, def, doc.docType);
        if (value === null || value === undefined || Number.isNaN(value)) continue;
        if (typeof def.min === 'number' && value < def.min) continue;
        if (typeof def.max === 'number' && value > def.max) continue;
        const confidence = lineOnlyValues.length ? 'High' : 'Medium';
        let score = 50 + matchedTerm.length;
        if (lineOnlyValues.length) score += 20;
        if (preferredSource && preferredSource === doc.docType) score += 18;
        if (!preferredSource && doc.docType === 'budget') score += 4;
        if (def.type === 'money' || !def.type) score += Math.min(Math.abs(value) / 1000000, 12);
        candidates.push({
          value: roundCandidateValue(value, def),
          confidence,
          score,
          docName: doc.docName,
          docType: doc.docType,
          page: page.pageNumber,
          lineIndex: i + 1,
          matchedTerm,
          snippet: contextLines.join(' ').slice(0, 420),
          citation: `${doc.docName}, p. ${page.pageNumber}, near "${line.slice(0, 140)}"`
        });
      }
    }
  }
  if (!candidates.length) return null;
  return candidates.sort((a, b) => b.score - a.score)[0];
}

function extractValuesByType(text, def) {
  const type = def.type || 'money';
  if (type === 'year') return extractYears(text, def);
  if (type === 'percent') return extractPercents(text, def);
  if (type === 'number' || type === 'fte' || type === 'hours') return extractPlainNumbers(text, def);
  return extractMoneyAmounts(text, def);
}

function extractMoneyAmounts(text, def = {}) {
  const regex = /(\(\s*\$?\s*\d{1,3}(?:,\d{3})+(?:\.\d+)?\s*\)|-?\$\s*\d+(?:,\d{3})*(?:\.\d+)?|-?\d{1,3}(?:,\d{3})+(?:\.\d+)?)/g;
  const matches = String(text || '').match(regex) || [];
  const min = typeof def.min === 'number' ? def.min : 1000;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(token => {
    const negative = /\(/.test(token) || /^\s*-/.test(token);
    const n = Number(token.replace(/[^0-9.]/g, ''));
    return negative ? -n : n;
  }).filter(n => Number.isFinite(n) && Math.abs(n) >= min && Math.abs(n) <= max);
}

function extractYears(text, def = {}) {
  const current = getCurrentYear();
  const min = typeof def.min === 'number' ? def.min : 1990;
  const max = typeof def.max === 'number' ? def.max : current + 1;
  const matches = String(text || '').match(/\b(?:19|20)\d{2}\b/g) || [];
  return [...new Set(matches.map(Number))].filter(n => n >= min && n <= max);
}

function extractPercents(text, def = {}) {
  const matches = String(text || '').match(/-?\d{1,3}(?:\.\d+)?\s*%/g) || [];
  const min = typeof def.min === 'number' ? def.min : -100;
  const max = typeof def.max === 'number' ? def.max : 300;
  return matches.map(token => Number(token.replace(/[^0-9.-]/g, ''))).filter(n => Number.isFinite(n) && n >= min && n <= max);
}

function extractPlainNumbers(text, def = {}) {
  const matches = String(text || '').match(/\b-?\d{1,6}(?:\.\d+)?\b/g) || [];
  const min = typeof def.min === 'number' ? def.min : 0;
  const max = typeof def.max === 'number' ? def.max : Number.POSITIVE_INFINITY;
  return matches.map(Number).filter(n => Number.isFinite(n) && n >= min && n <= max && (n < 1900 || n > 2100));
}

function selectCandidateValue(values, def, docType) {
  if (!values.length) return null;
  if (def.pick === 'largest') return values.slice().sort((a, b) => Math.abs(b) - Math.abs(a))[0];
  if (def.pick === 'smallest') return values.slice().sort((a, b) => Math.abs(a) - Math.abs(b))[0];
  if (def.pick === 'first') return values[0];
  if (def.pick === 'latestYear') return values.slice().sort((a, b) => b - a)[0];
  if (def.pick === 'earliestYear') return values.slice().sort((a, b) => a - b)[0];
  if ((def.type || 'money') === 'year') return values.slice().sort((a, b) => b - a)[0];
  if (docType === 'acfr') return values[0];
  return values[values.length - 1];
}

function roundCandidateValue(value, def) {
  if (def.type === 'percent') return Math.round(value * 10) / 10;
  if (def.type === 'number' || def.type === 'fte' || def.type === 'hours') return Math.round(value * 100) / 100;
  return Math.round(value);
}

function applyCandidateToField(key, def, field, candidate) {
  field.value = candidate.value;
  field.dataset.docKey = key;
  field.dataset.sourceValue = String(candidate.value);
  field.dataset.sourceCitation = candidate.citation;
  field.dataset.sourceConfidence = candidate.confidence;
  field.dataset.sourceLabel = def.label || field.closest('label')?.querySelector('span')?.textContent || key;
  field.dataset.sourceDoc = candidate.docName;
  field.dataset.sourcePage = String(candidate.page || '');
  field.dataset.sourceSnippet = candidate.snippet || '';
  annotateField(field);
  field.dispatchEvent(new Event('input', { bubbles: true }));
}

function buildRecord(key, def, field, candidate) {
  return {
    key,
    label: def.label || field.dataset.sourceLabel || key,
    type: def.type || 'money',
    found: true,
    sourceValue: candidate.value,
    scenarioValue: field.value,
    citation: candidate.citation,
    confidence: candidate.confidence,
    docName: candidate.docName,
    page: candidate.page,
    snippet: candidate.snippet || ''
  };
}

function buildMissingRecord(key, def, field) {
  return {
    key,
    label: def.label || field.closest('label')?.querySelector('span')?.textContent || key,
    type: def.type || 'money',
    found: false,
    sourceValue: '',
    scenarioValue: field ? field.value : '',
    citation: 'No confident match found in uploaded PDFs.',
    confidence: 'Missing',
    docName: '',
    page: '',
    snippet: ''
  };
}

function annotateField(field) {
  const label = field.closest('label.field');
  if (!label) return;
  let note = label.querySelector('.source-note');
  if (!note) {
    note = document.createElement('div');
    note.className = 'source-note';
    label.appendChild(note);
  }
  refreshSourceNote(field);
}

function refreshSourceNote(field) {
  const label = field.closest('label.field');
  if (!label) return;
  const note = label.querySelector('.source-note');
  if (!note || !field.dataset.sourceValue) return;
  const adjusted = isFieldAdjusted(field);
  note.className = `source-note ${adjusted ? 'adjusted' : ''}`.trim();
  note.innerHTML = `<strong>${adjusted ? 'Scenario override' : 'Source value'}:</strong> ${escapeHtml(formatAuditValue(field.dataset.sourceValue, field.dataset.docKey))}<br>${escapeHtml(field.dataset.sourceCitation || '')}<br><button class="secondary mini-button" type="button" data-reset-field="${escapeHtml(field.dataset.docKey)}">Reset to source</button>`;
  const reset = note.querySelector('[data-reset-field]');
  if (reset) reset.addEventListener('click', () => resetFieldToSource(field));
}

function isFieldAdjusted(field) {
  if (!field || !field.dataset || field.dataset.sourceValue === undefined) return false;
  const current = Number(String(field.value || '0').replace(/,/g, ''));
  const source = Number(String(field.dataset.sourceValue || '0').replace(/,/g, ''));
  if (Number.isFinite(current) && Number.isFinite(source)) return Math.abs(current - source) > Math.max(1, Math.abs(source) * 0.0001);
  return String(field.value || '') !== String(field.dataset.sourceValue || '');
}

function resetFieldToSource(field) {
  if (!field || field.dataset.sourceValue === undefined) return;
  field.value = field.dataset.sourceValue;
  field.dispatchEvent(new Event('input', { bubbles: true }));
  refreshSourceNote(field);
  renderSourceReview();
  if (typeof MGT_DOC_STATE.run === 'function') MGT_DOC_STATE.run();
}

function resetAllSourceValues() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (field && field.dataset.sourceValue !== undefined) resetFieldToSource(field);
  }
  setDocStatus('<strong>Scenario values reset:</strong> all matched fields now equal the extracted source values.', 'good');
}

function clearSourceData() {
  for (const [key, def] of Object.entries(DOCUMENT_FIELD_MAP || {})) {
    const field = getFieldEl(key, def);
    if (!field) continue;
    delete field.dataset.docKey;
    delete field.dataset.sourceValue;
    delete field.dataset.sourceCitation;
    delete field.dataset.sourceConfidence;
    delete field.dataset.sourceLabel;
    delete field.dataset.sourceDoc;
    delete field.dataset.sourcePage;
    delete field.dataset.sourceSnippet;
    const note = field.closest('label.field')?.querySelector('.source-note');
    if (note) note.remove();
  }
  MGT_DOC_STATE.records = {};
  renderSourceReview();
  setDocStatus('<strong>Source data cleared.</strong> Current inputs remain in place as manual scenario values.', 'warn');
}

function renderSourceReview() {
  const container = $('sourceReview');
  if (!container) return;
  const defs = DOCUMENT_FIELD_MAP || {};
  const keys = Object.keys(defs);
  if (!keys.length) {
    container.innerHTML = '<p class="small-note">This calculator relies primarily on service-specific assumptions. Use the editable fields for scenario planning.</p>';
    return;
  }
  const rows = keys.map(key => {
    const def = defs[key];
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const scenario = field ? field.value : record.scenarioValue;
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    const confidenceClass = String(record.confidence || 'Missing').toLowerCase();
    const status = !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value';
    const statusClass = !record.found ? 'missing' : adjusted ? 'adjusted' : 'high';
    return `<tr>
      <td>${escapeHtml(record.label)}</td>
      <td>${record.found ? escapeHtml(formatAuditValue(record.sourceValue, key)) : '<span class="status-pill missing">Not found</span>'}</td>
      <td>${escapeHtml(formatAuditValue(scenario, key))}</td>
      <td><span class="status-pill ${confidenceClass}">${escapeHtml(record.confidence || 'Missing')}</span></td>
      <td><span class="status-pill ${statusClass}">${status}</span></td>
      <td class="citation-cell">${escapeHtml(record.citation || '')}</td>
      <td>${record.found && field ? `<button class="secondary mini-button" type="button" onclick="resetSourceFieldByKey('${escapeHtml(key)}')">Reset</button>` : ''}</td>
    </tr>`;
  }).join('');
  container.innerHTML = `<div class="table-wrap"><table><thead><tr><th>Field</th><th>Source Value</th><th>Scenario Value Used</th><th>Confidence</th><th>Status</th><th>Source Citation</th><th>Action</th></tr></thead><tbody>${rows}</tbody></table></div>`;
}

function resetSourceFieldByKey(key) {
  const def = DOCUMENT_FIELD_MAP[key];
  const field = getFieldEl(key, def);
  resetFieldToSource(field);
}

function formatAuditValue(value, key) {
  const def = (DOCUMENT_FIELD_MAP || {})[key] || {};
  const n = Number(String(value || '0').replace(/,/g, ''));
  if ((def.type || 'money') === 'money' && Number.isFinite(n)) return money(n);
  if (def.type === 'percent' && Number.isFinite(n)) return `${n.toFixed(1)}%`;
  if (def.type === 'year' && Number.isFinite(n)) return String(Math.round(n));
  if (Number.isFinite(n)) return new Intl.NumberFormat('en-US', { maximumFractionDigits: 2 }).format(n);
  return String(value ?? '');
}

function downloadSourceAudit() {
  const defs = DOCUMENT_FIELD_MAP || {};
  const rows = [['Field', 'Source Value', 'Scenario Value Used', 'Confidence', 'Status', 'Citation', 'Source Snippet']];
  for (const [key, def] of Object.entries(defs)) {
    const field = getFieldEl(key, def);
    const record = MGT_DOC_STATE.records[key] || buildMissingRecord(key, def, field);
    const adjusted = field && field.dataset.sourceValue !== undefined ? isFieldAdjusted(field) : false;
    rows.push([
      record.label,
      record.found ? formatAuditValue(record.sourceValue, key) : '',
      field ? formatAuditValue(field.value, key) : record.scenarioValue,
      record.confidence || 'Missing',
      !record.found ? 'Not found' : adjusted ? 'User adjusted' : 'Source value',
      record.citation || '',
      record.snippet || ''
    ]);
  }
  const csv = rows.map(row => row.map(csvEscape).join(',')).join('\n');
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = 'mgt-user-fee-source-audit.csv';
  document.body.appendChild(link);
  link.click();
  URL.revokeObjectURL(link.href);
  link.remove();
}


function runCalc() {
  const rows = priorityData();
  const maxRevenue = Math.max(...rows.map(r => r.revenue), 1);
  const scored = rows.map(r => {
    const revenueScore = (r.revenue / maxRevenue) * 5;
    const gapSeverity = Math.min(safeDiv(r.gap, Math.max(r.revenue, 1)) * 5, 5);
    const ageScore = Math.min(Math.max(getCurrentYear() - r.year, 0) / 2, 5);
    const score = (revenueScore * .30 + gapSeverity * .30 + ageScore * .20 + r.complexity * .10 + r.political * .10) * 20;
    return { ...r, score };
  }).sort((a, b) => b.score - a.score);
  const top = scored[0];
  const totalGap = rows.reduce((s, r) => s + r.gap, 0);
  setText('topCategory', top ? top.name : 'N/A');
  setText('topScore', top ? top.score.toFixed(0) : '0');
  setText('totalGap', money(totalGap));
  setText('categoryCount', rows.length.toString());
  $('rankRows').innerHTML = scored.map((r, idx) => {
    const cls = r.score >= 70 ? 'bad' : r.score >= 45 ? 'warn' : 'good';
    const label = r.score >= 70 ? 'High' : r.score >= 45 ? 'Medium' : 'Lower';
    return `<tr><td>${idx + 1}</td><td>${r.name}</td><td>${r.score.toFixed(0)}</td><td>${money(r.revenue)}</td><td>${money(r.gap)}</td><td><span class="badge ${cls}">${label}</span></td></tr>`;
  }).join('');
  setNotice('notice', top && top.score >= 70 ? 'bad' : top && top.score >= 45 ? 'warn' : 'good', top
    ? `<strong>Recommended first review:</strong> ${top.name} has the highest score based on materiality, estimated gap, fee age, complexity, and sensitivity.`
    : 'Add at least one fee category.');

  makeChart({
    type: 'bar',
    data: { labels: scored.map(r => r.name), datasets: [{ label: 'Priority Score', data: scored.map(r => r.score), backgroundColor: MGT_COLORS[0], borderRadius: 10 }] },
    options: { indexAxis: 'y', responsive: true, plugins: { legend: { display: false } }, scales: { x: { max: 100 } } }
  });
}
initCalculator(runCalc);
initDocumentAssistant(runCalc);
    </script>
</body>
</html>

```


## index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MGT | User Fee Calculator Suite</title>
  <style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&family=Roboto+Condensed:wght@400;700&display=swap');
:root {
  --mgt-blue: #000F9E;
  --mgt-medium-blue: #0061C8;
  --mgt-soft-blue: #89B7E8;
  --mgt-purple: #B54096;
  --mgt-grey: #E6E6E6;
  --mgt-ink: #141827;
  --mgt-muted: #5f6675;
  --mgt-card: #ffffff;
  --mgt-bg: #f6f8fc;
  --mgt-good: #0f7b45;
  --mgt-warn: #a16207;
  --mgt-bad: #b42318;
  --radius-xl: 28px;
  --radius-md: 16px;
  --shadow: 0 22px 60px rgba(0, 15, 158, 0.16);
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(137,183,232,.45), transparent 34rem),
    linear-gradient(180deg, #ffffff 0%, var(--mgt-bg) 70%, #eef3ff 100%);
  color: var(--mgt-ink);
  font-family: 'Roboto', Arial, sans-serif;
  min-height: 100vh;
}
.page-shell { width: min(1180px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 42px; }
.hero {
  position: relative;
  overflow: hidden;
  color: #ffffff;
  padding: 32px;
  border-radius: var(--radius-xl);
  background: linear-gradient(135deg, var(--mgt-blue) 0%, var(--mgt-medium-blue) 58%, var(--mgt-purple) 116%);
  box-shadow: var(--shadow);
}
.hero::after {
  content: '';
  position: absolute;
  right: -80px;
  bottom: -100px;
  width: 330px;
  height: 330px;
  border-radius: 55% 45% 55% 45%;
  background: rgba(255,255,255,.12);
  transform: rotate(18deg);
}
.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  margin-bottom: 18px;
  padding: 18px 22px;
  background: #ffffff;
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: 24px;
  box-shadow: 0 14px 34px rgba(20, 24, 39, .07);
}
.brand-lockup {
  display: flex;
  align-items: center;
  gap: 18px;
  min-width: 0;
}
.mgt-logo {
  width: 150px;
  max-width: 38vw;
  height: auto;
  display: block;
  flex: 0 0 auto;
}
.site-tagline {
  border-left: 1px solid rgba(0, 15, 158, .22);
  padding-left: 18px;
  color: var(--mgt-blue);
  line-height: 1.25;
  font-weight: 500;
}
.site-tagline .eyebrow {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  text-transform: uppercase;
  letter-spacing: .08em;
  font-size: 14px;
  color: var(--mgt-muted);
  margin-bottom: 4px;
}

h1 {
  position: relative;
  z-index: 1;
  font-family: 'Roboto Condensed', Arial, sans-serif;
  font-weight: 700;
  font-size: clamp(38px, 6vw, 70px);
  line-height: .92;
  margin: 0 0 16px;
  max-width: 780px;
}
.hero p { position: relative; z-index: 1; max-width: 820px; font-size: 18px; line-height: 1.55; margin: 0; color: rgba(255,255,255,.88); }
.tool-grid { display: grid; grid-template-columns: minmax(340px, .82fr) minmax(360px, 1fr); gap: 22px; margin-top: 22px; align-items: start; }
.panel {
  background: rgba(255,255,255,.94);
  border: 1px solid rgba(0, 15, 158, .10);
  border-radius: var(--radius-xl);
  box-shadow: 0 18px 48px rgba(20, 24, 39, .08);
  padding: 24px;
}
.panel h2, .panel h3 {
  font-family: 'Roboto Condensed', Arial, sans-serif;
  color: var(--mgt-blue);
  line-height: 1;
  margin: 0 0 16px;
}
.panel h2 { font-size: 34px; }
.panel h3 { font-size: 26px; }
.help-text { color: var(--mgt-muted); line-height: 1.45; margin: -4px 0 18px; }
.field-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.field-grid.one { grid-template-columns: 1fr; }
label.field { display: grid; gap: 7px; }
label.field span, .table-label {
  font-size: 13px;
  color: var(--mgt-ink);
  font-weight: 700;
  letter-spacing: .01em;
}
input, select, textarea {
  width: 100%;
  border: 1px solid #d8deee;
  background: #fff;
  color: var(--mgt-ink);
  border-radius: 13px;
  padding: 12px 12px;
  font: 500 15px 'Roboto', Arial, sans-serif;
  outline: none;
  transition: border-color .18s ease, box-shadow .18s ease, transform .18s ease;
}
input:focus, select:focus, textarea:focus { border-color: var(--mgt-medium-blue); box-shadow: 0 0 0 4px rgba(0, 97, 200, .12); }
.btn-row { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 18px; }
button, .button-link {
  appearance: none;
  border: 0;
  border-radius: 999px;
  padding: 12px 18px;
  background: linear-gradient(135deg, var(--mgt-blue), var(--mgt-medium-blue));
  color: #fff;
  font: 700 15px 'Roboto', Arial, sans-serif;
  cursor: pointer;
  box-shadow: 0 12px 22px rgba(0, 15, 158, .22);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
button.secondary, .button-link.secondary { background: #fff; color: var(--mgt-blue); border: 1px solid rgba(0,15,158,.2); box-shadow: none; }
button:hover, .button-link:hover { transform: translateY(-1px); }
.metric-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
.metric {
  min-height: 102px;
  border-radius: 20px;
  padding: 16px;
  background: linear-gradient(180deg, #fff, #f8fbff);
  border: 1px solid rgba(0, 15, 158, .10);
}
.metric span { display: block; color: var(--mgt-muted); font-size: 13px; font-weight: 700; margin-bottom: 8px; }
.metric strong { display: block; font-family: 'Roboto Condensed', Arial, sans-serif; font-size: 34px; line-height: 1; color: var(--mgt-blue); }
.metric.full { grid-column: 1 / -1; }
.notice {
  margin-top: 16px;
  border-radius: 18px;
  padding: 16px;
  border-left: 6px solid var(--mgt-medium-blue);
  background: #f4f8ff;
  color: var(--mgt-ink);
  line-height: 1.45;
}
.notice.good { border-left-color: var(--mgt-good); background: #f0fbf5; }
.notice.warn { border-left-color: var(--mgt-warn); background: #fffbeb; }
.notice.bad { border-left-color: var(--mgt-bad); background: #fff3f0; }
.notice strong { color: var(--mgt-blue); }
.chart-wrap { margin-top: 18px; min-height: 260px; }
canvas { max-width: 100%; }
.small-note { font-size: 12px; color: var(--mgt-muted); line-height: 1.45; margin-top: 14px; }
.table-wrap { width: 100%; overflow-x: auto; border: 1px solid rgba(0,15,158,.1); border-radius: 18px; }
table { width: 100%; border-collapse: collapse; min-width: 760px; background: #fff; }
th, td { border-bottom: 1px solid #edf1f8; padding: 10px; text-align: left; vertical-align: middle; }
th { color: var(--mgt-blue); font: 700 13px 'Roboto Condensed', Arial, sans-serif; letter-spacing: .06em; text-transform: uppercase; background: #f8fbff; }
td input, td select { min-width: 110px; padding: 9px; border-radius: 10px; }
td:first-child input { min-width: 180px; }
.badge { display: inline-flex; align-items: center; border-radius: 999px; padding: 5px 10px; font-size: 12px; font-weight: 700; background: #edf4ff; color: var(--mgt-blue); }
.badge.good { background: #dcfce7; color: #166534; }
.badge.warn { background: #fef3c7; color: #92400e; }
.badge.bad { background: #fee2e2; color: #991b1b; }
.footer {
  margin-top: 18px;
  color: var(--mgt-muted);
  text-align: center;
  font-size: 12px;
  line-height: 1.5;
}
.footer strong { color: var(--mgt-blue); }
@media (max-width: 900px) {
  .tool-grid { grid-template-columns: 1fr; }
  .field-grid, .metric-grid { grid-template-columns: 1fr; }
  .hero { padding: 26px; }
  .site-header { align-items: flex-start; }
  .brand-lockup { align-items: flex-start; }
  .mgt-logo { width: 128px; max-width: 42vw; }
}
@media (max-width: 620px) {
  .site-header { padding: 16px; }
  .brand-lockup { gap: 14px; }
  .site-tagline { font-size: 14px; padding-left: 14px; }
}
@media print {
  body { background: #fff; }
  .page-shell { width: 100%; padding: 0; }
  .hero, .panel { box-shadow: none; }
  button, .btn-row { display: none; }
}

  .landing-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 16px; margin-top: 22px; }
  .calc-card { display: grid; gap: 10px; padding: 22px; min-height: 150px; background: #fff; color: var(--mgt-ink); border: 1px solid rgba(0,15,158,.12); border-radius: 22px; text-decoration: none; box-shadow: 0 14px 36px rgba(20,24,39,.08); transition: transform .18s ease, box-shadow .18s ease; }
  .calc-card:hover { transform: translateY(-2px); box-shadow: 0 22px 44px rgba(0,15,158,.16); }
  .calc-card strong { font-family: 'Roboto Condensed', Arial, sans-serif; font-size: 27px; line-height: .98; color: var(--mgt-blue); }
  .calc-card span { color: var(--mgt-muted); line-height: 1.45; }
  @media (max-width: 980px) { .landing-grid { grid-template-columns: 1fr 1fr; } }
  @media (max-width: 640px) { .landing-grid { grid-template-columns: 1fr; } }
  </style>
</head>
<body>
  <div class="page-shell">
    <div class="site-header">
      <div class="brand-lockup">
        <img class="mgt-logo" src="data:image/png;base64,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" alt="MGT" />
        <div class="site-tagline">
          <div class="eyebrow">Strategic Financial Planning</div>
          <div>Impacting communities for good.</div>
        </div>
      </div>
    </div>
    <header class="hero">
      <h1>User Fee Calculator Suite</h1>
      <p>Standalone diagnostic calculators for fee revenue, cost recovery, subsidy exposure, hourly rates, fee gaps, and study prioritization. Each page can run independently on GitHub Pages.</p>
    </header>
    <main class="landing-grid"><a class="calc-card" href="01_current_cost_recovery_snapshot.html"><strong>Current Cost Recovery Snapshot</strong><span>Recoverable cost, current recovery, target revenue gap, and General Fund relief.</span></a>
<a class="calc-card" href="02_fully_burdened_hourly_rate.html"><strong>Fully Burdened Hourly Rate</strong><span>Loaded hourly cost versus the implied hourly rate recovered through fees.</span></a>
<a class="calc-card" href="03_department_recovery_gap.html"><strong>Department Recovery Gap</strong><span>Multi-program cost recovery comparison and gap ranking.</span></a>
<a class="calc-card" href="04_general_fund_subsidy_exposure.html"><strong>General Fund Subsidy Exposure</strong><span>Subsidy need, avoidable subsidy, and multi-year exposure.</span></a>
<a class="calc-card" href="05_cost_recovery_projection.html"><strong>Cost Recovery Projection</strong><span>Multi-year cost, revenue, recovery, and subsidy projection.</span></a>
<a class="calc-card" href="06_cpi_only_adjustment_risk.html"><strong>CPI-Only Adjustment Risk</strong><span>Gap from CPI indexing versus faster actual cost growth.</span></a>
<a class="calc-card" href="07_service_level_fee_gap.html"><strong>Service-Level Fee Gap</strong><span>Per-service cost, target fee, and annual revenue gap.</span></a>
<a class="calc-card" href="08_volume_sensitivity.html"><strong>Volume Sensitivity</strong><span>Impact of workload swings when fixed costs remain.</span></a>
<a class="calc-card" href="09_fund_balance_working_capital.html"><strong>Fund Balance Working Capital</strong><span>Reserve adequacy and fund balance depletion risk.</span></a>
<a class="calc-card" href="10_fee_increase_scenario_builder.html"><strong>Fee Increase Scenario Builder</strong><span>One-time and phased fee adjustment estimates.</span></a>
<a class="calc-card" href="11_fee_policy_defensibility_risk_flag.html"><strong>Fee Policy Defensibility Risk Flag</strong><span>Non-legal diagnostic risk score for weak cost support.</span></a>
<a class="calc-card" href="12_fee_study_prioritization_scorecard.html"><strong>Fee Study Prioritization Scorecard</strong><span>Rank which fee areas to review first.</span></a></main>
        <section class="panel" style="margin-top:22px;">
          <h2>New document-enabled workflow</h2>
          <p class="help-text">Each calculator now supports optional Budget / ACFR PDF upload, browser-side extraction, source citations, and editable scenario values. Users can run a document baseline, override assumptions, then print or export the source audit.</p>
          <div class="metric-grid">
            <div class="metric"><span>Upload</span><strong>PDF</strong></div>
            <div class="metric"><span>Review</span><strong>Cite</strong></div>
            <div class="metric"><span>Override</span><strong>Scenario</strong></div>
            <div class="metric"><span>Output</span><strong>Audit</strong></div>
          </div>
        </section>


    <footer class="footer"><strong>MGT</strong> | Estimate-only user fee diagnostic suite.</footer>
  </div>
</body>
</html>

```
