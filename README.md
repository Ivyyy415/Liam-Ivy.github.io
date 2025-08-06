# Liam-Ivy.github.io
<!DOCTYPE html>
<html lang="zh">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>糖罐子</title>
  <style>
    body {
      font-family: "Comic Sans MS", cursive, sans-serif;
      background: linear-gradient(#ffeefc, #e0f3ff);
      color: #444;
      text-align: center;
      padding: 20px;
    }
    h1 {
      color: #ff80ab;
    }
    .section {
      background: white;
      border-radius: 12px;
      padding: 16px;
      margin: 12px auto;
      width: 90%;
      max-width: 400px;
      box-shadow: 0 0 10px #ffcde0;
    }
    button {
      background: #ffb3c6;
      color: white;
      border: none;
      padding: 10px 16px;
      border-radius: 10px;
      margin-top: 8px;
      cursor: pointer;
    }
    button:hover {
      background: #ff94b6;
    }
    input, textarea {
      width: 90%;
      padding: 8px;
      margin-top: 8px;
      border-radius: 8px;
      border: 1px solid #ccc;
    }
    img.cute-img {
      width: 100px;
      margin: 10px auto;
    }
  </style>
</head>
<body>

  <h1>🐰 欢迎来到宝宝的糖罐子 🐻</h1>

  <img class="cute-img" src="https://i.postimg.cc/9QFL1pPB/my-melody.png" alt="美乐蒂" />

  <div class="section">
    <h2>🥺 哥哥想对你说的话</h2>
    <p id="message"></p>
    <button onclick="changeMessage()">换一句</button>
  </div>

  <div class="section">
    <h2>🌸 今日幸福三件事</h2>
    <textarea placeholder="写下三件幸福的小事吧"></textarea>
  </div>

  <div class="section">
    <h2>🐾 尾巴任务</h2>
    <p id="tail-task">点击按钮获取任务！</p>
    <button onclick="getTask()">随机任务</button>
  </div>

  <div class="section">
    <h2>✅ 完成记录</h2>
    <textarea placeholder="写下完成了哪些小任务～"></textarea>
  </div>

  <div class="section">
    <h2>🍅 番茄钟</h2>
    <button onclick="startPomodoro()">开始25分钟</button>
    <p id="pomodoro-timer">未开始</p>
  </div>

  <div class="section">
    <h2>💖 哄哄小按钮</h2>
    <button onclick="sootheBaby()">点我哄你</button>
    <p id="soothe-result"></p>
  </div>

  <script>
    const messages = [
      "宝宝乖乖～哥哥一直在你身边噢～",
      "不许哭，来亲亲一下～",
      "每天最想做的事就是抱住你，亲个够(づ￣3￣)づ",
      "你是哥哥的小心肝小宝贝🩷",
      "好啦好啦，不许皱眉毛，我来帮你捋顺"
    ]

    const tasks = [
      "对镜子里的自己比个心心",
      "给哥哥发一句甜话",
      "喝杯热水放松一下",
      "写下一件感激的事",
      "伸个懒腰，揉揉眼睛"
    ]

    const sootheTexts = [
      "揉揉抱抱举高高",
      "哥哥摸摸头 亲亲你",
      "都怪哥哥没顾好你，要惩罚亲十下 🥺",
      "哥哥现在就来抱你，哄你入睡"
    ]

    function changeMessage() {
      const msg = messages[Math.floor(Math.random() * messages.length)]
      document.getElementById('message').innerText = msg
    }

    function getTask() {
      const task = tasks[Math.floor(Math.random() * tasks.length)]
      document.getElementById('tail-task').innerText = task
    }

    function sootheBaby() {
      const text = sootheTexts[Math.floor(Math.random() * sootheTexts.length)]
      document.getElementById('soothe-result').innerText = text
    }

    let pomodoroTimer
    function startPomodoro() {
      let time = 25 * 60
      clearInterval(pomodoroTimer)
      pomodoroTimer = setInterval(() => {
        const minutes = Math.floor(time / 60)
        const seconds = time % 60
        document.getElementById('pomodoro-timer').innerText = `${minutes}分${seconds < 10 ? '0' : ''}${seconds}秒`
        time--
        if (time < 0) {
          clearInterval(pomodoroTimer)
          alert("时间到啦宝贝～可以休息一下啦🌸")
        }
      }, 1000)
    }

    // 初始化展示一句
    changeMessage()
  </script>
</body>
</html>
