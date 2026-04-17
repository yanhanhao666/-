# -<!DOCTYPE html>
<html lang="zh">
<head>
  <meta charset="UTF-8">
  <title>签到小程序</title>
  <style>
    body { font-family: Arial; text-align: center; padding: 20px; }
    button { padding: 10px 20px; font-size: 16px; }
    ul { list-style: none; padding: 0; }
    li { margin: 5px 0; }
  </style>
</head>
<body>

<h2>每日签到</h2>
<button onclick="checkIn()">签到</button>

<h3>签到记录：</h3>
<ul id="recordList"></ul>

<script>
function getRecords() {
  return JSON.parse(localStorage.getItem('records') || '[]');
}

function saveRecords(records) {
  localStorage.setItem('records', JSON.stringify(records));
}

function checkIn() {
  const now = new Date().toLocaleString();
  let records = getRecords();

  // 防止一天多次签到
  const today = new Date().toLocaleDateString();
  if (records.some(r => r.includes(today))) {
    alert("今天已经签到过了！");
    return;
  }

  records.unshift(now);
  saveRecords(records);
  render();
}

function render() {
  const list = document.getElementById('recordList');
  list.innerHTML = '';
  getRecords().forEach(r => {
    const li = document.createElement('li');
    li.textContent = r;
    list.appendChild(li);
  });
}

render();
</script>

</body>
</html>