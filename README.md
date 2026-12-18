<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>رسالة ليكِ</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: Tahoma, Arial, sans-serif; }
    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px 16px 40px;
      background: #140d16;
      color: #fff;
    }
    .card {
      width: 100%;
      max-width: 460px;
      background: #211524;
      border: 1px solid rgba(255,255,255,0.12);
      border-radius: 22px;
      padding: 26px 20px;
      text-align: center;
    }
    .hidden { display: none; }
    .emoji { font-size: 42px; margin-bottom: 10px; display: block; }
    h1 { font-size: 22px; margin-bottom: 10px; }
    p, .msg { font-size: 15px; line-height: 1.9; color: #f1e6ee; margin-bottom: 18px; white-space: pre-line; text-align: right; }
    p { text-align: center; }
    .msg { background: #160e18; padding: 16px; border-radius: 14px; }
    label { display: block; text-align: right; font-size: 13px; color: #d8c6d4; margin-bottom: 8px; }
    textarea {
      width: 100%;
      min-height: 95px;
      border-radius: 12px;
      border: 1px solid rgba(255,255,255,0.18);
      background: #160e18;
      color: #fff;
      padding: 12px;
      font-size: 14px;
      margin-bottom: 10px;
      resize: vertical;
    }
    button {
      width: 100%;
      border: 0;
      border-radius: 12px;
      padding: 13px;
      font-size: 15px;
      font-weight: bold;
      color: #fff;
      background: #d63e6c;
      cursor: pointer;
    }
    .status { margin-top: 10px; font-size: 13px; color: #ffb8ce; min-height: 18px; }
    .visits-footer {
      position: fixed;
      bottom: 6px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 10px;
      color: rgba(255,255,255,0.22);
      pointer-events: none;
      user-select: none;
    }
  </style>
</head>
<body>
  <div class="card" id="step1">
    <span class="emoji">🥺</span>
    <h1>..عارف إنك زعلانة جداً</h1>
    <p>وتقري الكلمتين دول من غير أي زعل أو حواجز؟</p>
    <button type="button" id="openBtn">هقرأ الكلام</button>
  </div>

  <div class="card hidden" id="step2">
    <span class="emoji">💌</span>
    <h1>من قلبي بجد</h1>
    <div class="msg">تخسرت فيكِ حاجة ولا كنت هقصر عشانك في أي حاجة

أنا آسف على أي لحظة ضايقتك فيها أو خلتك تحسي إنك لوحدك، ومهما حصل مكانتك عندي ثابتة.</div>
    <label for="replyInput">سيبيلي رسالة قبل ما تمشي</label>
    <textarea id="replyInput" placeholder="اكتبي اللي في قلبك هنا..."></textarea>
    <button type="button" id="saveBtn">حفظ الرسالة</button>
    <div class="status" id="statusMsg"></div>
  </div>

  <div class="visits-footer">عدد الزيارات: <span id="visitsCount">0</span></div>

  <script>
    (function () {
      const openBtn = document.getElementById("openBtn");
      const saveBtn = document.getElementById("saveBtn");
      const step1 = document.getElementById("step1");
      const step2 = document.getElementById("step2");
      const replyInput = document.getElementById("replyInput");
      const statusMsg = document.getElementById("statusMsg");
      const visitsCount = document.getElementById("visitsCount");

      openBtn.addEventListener("click", function () {
        step1.classList.add("hidden");
        step2.classList.remove("hidden");
      });

      saveBtn.addEventListener("click", function () {
        const text = replyInput.value.trim();
        if (!text) {
          statusMsg.textContent = "اكتبي رسالة الأول.";
          return;
        }
        try {
          const list = JSON.parse(localStorage.getItem("sorry_note_replies") || "[]");
          list.push({ text: text, date: new Date().toISOString() });
          localStorage.setItem("sorry_note_replies", JSON.stringify(list));
          replyInput.value = "";
          statusMsg.textContent = "تم حفظ رسالتك.";
        } catch (e) {
          statusMsg.textContent = "تعذر الحفظ.";
        }
      });

      try {
        const key = "sorry_note_visits";
        const count = Number(localStorage.getItem(key) || "0") + 1;
        localStorage.setItem(key, String(count));
        visitsCount.textContent = String(count);
      } catch (e) {
        visitsCount.textContent = "1";
      }
    })();
  </script>
</body>
</html>
