# thi-hoa-hoc
Vào thi đi ní
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Kiểm Tra Hóa Học - Làm Bài & Chấm Điểm</title>
  <style>
    :root {
      --bg: #f4f7fb;
      --card: #ffffff;
      --primary: #1d4ed8;
      --primary-hover: #1e40af;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
      --success-bg: #dcfce7;
      --success-text: #166534;
      --danger-bg: #fee2e2;
      --danger-text: #991b1b;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      padding: 20px 14px 60px;
    }

    .container {
      max-width: 820px;
      margin: 0 auto;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 22px;
      margin-bottom: 16px;
      box-shadow: 0 2px 10px rgba(15, 23, 42, 0.04);
    }

    h1 {
      margin: 0 0 8px;
      font-size: 1.5rem;
    }

    .sub {
      color: var(--muted);
      margin: 0;
      font-size: 0.95rem;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-top: 16px;
    }

    @media (max-width: 600px) {
      .grid-2 { grid-template-columns: 1fr; }
    }

    label {
      display: block;
      font-weight: 600;
      font-size: 0.9rem;
      margin-bottom: 6px;
    }

    input[type="text"],
    input[type="number"] {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 0.95rem;
    }

    .btn {
      background: var(--primary);
      color: #fff;
      border: none;
      border-radius: 10px;
      padding: 12px 20px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.15s;
    }

    .btn:hover { background: var(--primary-hover); }

    .btn-secondary {
      background: #e2e8f0;
      color: var(--text);
    }

    .btn-secondary:hover { background: #cbd5e1; }

    .q-header {
      font-weight: 700;
      margin-bottom: 12px;
      font-size: 1rem;
    }

    .q-badge {
      display: inline-block;
      background: #eff6ff;
      color: var(--primary);
      padding: 2px 8px;
      border-radius: 6px;
      font-size: 0.82rem;
      margin-right: 6px;
    }

    .options {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .option-item {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      padding: 10px 12px;
      border: 1px solid var(--border);
      border-radius: 9px;
      cursor: pointer;
      transition: border-color 0.15s, background 0.15s;
    }

    .option-item:hover {
      border-color: #93c5fd;
      background: #f8fafc;
    }

    .option-item input { margin-top: 3px; }

    .result-box {
      display: none;
    }

    .score-banner {
      background: #eff6ff;
      border: 1px solid #bfdbfe;
      border-radius: 12px;
      padding: 18px;
      margin-bottom: 16px;
    }

    .score-big {
      font-size: 1.8rem;
      font-weight: 800;
      color: var(--primary);
    }

    .status-tag {
      display: inline-block;
      padding: 3px 10px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 700;
      margin-top: 8px;
    }

    .tag-ok { background: var(--success-bg); color: var(--success-text); }
    .tag-no { background: var(--danger-bg); color: var(--danger-text); }

    .explain {
      margin-top: 10px;
      padding: 10px 12px;
      border-radius: 8px;
      background: #f8fafc;
      font-size: 0.9rem;
      border-left: 3px solid var(--primary);
    }

    .hidden { display: none; }

    .actions {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
      margin-top: 18px;
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="card">
      <h1>Bài Thi Trắc Nghiệm Hóa Học</h1>
      <p class="sub">Điền thông tin để bắt đầu làm bài. Hệ thống sẽ tự động chấm điểm và hiển thị giải thích sau khi nộp.</p>

      <div class="grid-2">
        <div>
          <label for="studentName">Họ và tên</label>
          <input id="studentName" type="text" placeholder="Ví dụ: Nguyễn Minh Anh" />
        </div>
        <div>
          <label for="studentClass">Lớp / Nhóm</label>
          <input id="studentClass" type="text" placeholder="Ví dụ: 11A1" />
        </div>
      </div>

      <div class="actions">
        <button id="startBtn" class="btn">Bắt đầu làm bài</button>
      </div>
    </div>

    <form id="quizForm" class="hidden">
      <div id="questionsContainer"></div>
      <div class="card">
        <p class="sub" id="progressText"></p>
        <div class="actions">
          <button type="submit" class="btn">Nộp bài & Chấm điểm</button>
        </div>
      </div>
    </form>

    <div id="resultSection" class="result-box">
      <div class="card score-banner">
        <div id="studentSummary" style="font-weight: 600; margin-bottom: 6px;"></div>
        <div class="score-big" id="scoreText"></div>
        <div id="detailSummary" class="sub" style="margin-top: 4px;"></div>
      </div>
      <div id="reviewContainer"></div>
      <div class="card">
        <div class="actions">
          <button id="retryBtn" type="button" class="btn btn-secondary">Làm lại bài này</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    const QUESTIONS = [
      {
        id: 1,
        type: "mcq",
        q: "Câu 1. Cân bằng hóa học là một trạng thái của phản ứng thuận nghịch khi:",
        options: [
          "A. Tốc độ phản ứng thuận bằng hai lần tốc độ phản ứng nghịch.",
          "B. Tốc độ phản ứng thuận bằng tốc độ phản ứng nghịch.",
          "C. Tốc độ phản ứng thuận bằng một nửa tốc độ phản ứng nghịch.",
          "D. Tốc độ phản ứng thuận bằng k lần tốc độ phản ứng nghịch."
        ],
        answer: 1,
        explain: "Cân bằng hóa học thiết lập khi tốc độ phản ứng thuận bằng tốc độ phản ứng nghịch (v_thuận = v_nghịch)."
      },
      {
        id: 2,
        type: "mcq",
        q: "Câu 2. Biểu thức tính giá trị pH là:",
        options: [
          "A. pH = -lg[H+].",
          "B. pH = -lg[OH+].",
          "C. pH = -lg[OH-].",
          "D. pH = -ln[H+]."
        ],
        answer: 0,
        explain: "Theo định nghĩa, pH = -lg[H+] (hoặc -log[H+])."
      },
      {
        id: 3,
        type: "mcq",
        q: "Câu 3. Trong tự nhiên, đơn chất nitrogen có nhiều trong:",
        options: [
          "A. nước biển.",
          "B. không khí.",
          "C. cơ thể người.",
          "D. mỏ khoáng."
        ],
        answer: 1,
        explain: "Khí nitrogen (N2) chiếm khoảng 78% thể tích không khí."
      },
      {
        id: 4,
        type: "mcq",
        q: "Câu 4. Phản ứng nào sau đây chứng minh ammonia có tính base?",
        options: [
          "A. 4NH3(g) + 5O2(g) -> 4NO(g) + 6H2O(g)",
          "B. 4NO2(g) + 2H2O(l) + O2(g) -> 4HNO3(aq)",
          "C. N2(g) + 3H2(g) ⇌ 2NH3(g)",
          "D. NH3(aq) + HCl(aq) -> NH4Cl(aq)"
        ],
        answer: 3,
        explain: "NH3 nhận proton H+ từ HCl tạo muối ammonium NH4Cl, thể hiện tính base theo thuyết Brønsted–Lowry."
      },
      {
        id: 5,
        type: "mcq",
        q: "Câu 5. Trong công nghiệp, ammonia được tổng hợp theo quá trình Haber: N2(g) + 3H2(g) ⇌ 2NH3(g), ΔrH°298 = -92 kJ. Phát biểu KHÔNG đúng là:",
        options: [
          "A. Phản ứng trên là một phản ứng tỏa nhiệt theo chiều thuận.",
          "B. Khi tăng áp suất cân bằng trên chuyển dịch theo chiều nghịch.",
          "C. Khi giảm nhiệt độ cân bằng trên chuyển dịch theo chiều thuận.",
          "D. Trong thực tế để phản ứng đạt hiệu suất cao người ta cần thực hiện phản ứng trên ở áp suất cao, nhiệt độ vừa phải."
        ],
        answer: 1,
        explain: "Tổng số mol khí vế trái là 4, vế phải là 2; tăng áp suất làm cân bằng chuyển dịch theo chiều giảm số mol khí (chiều thuận)."
      },
      {
        id: 6,
        type: "mcq",
        q: "Câu 6. HNO3 đặc, nóng thường được dùng để hòa tan, phá mẫu quặng hoặc làm sạch bề mặt kim loại (như đồng, bạc). Cơ sở chính của ứng dụng này là gì?",
        options: [
          "A. HNO3 là acid yếu nhưng dễ bay hơi.",
          "B. Nitrogen trong HNO3 có số oxi hóa +5 (cao nhất), dễ nhận electron nên có tính oxi hóa mạnh.",
          "C. HNO3 tác dụng với mọi kim loại kể cả Au và Pt.",
          "D. HNO3 làm thụ động hóa mọi kim loại ở nhiệt độ cao."
        ],
        answer: 1,
        explain: "N trong HNO3 ở mức oxi hóa +5 nên HNO3 đặc, nóng có tính oxi hóa rất mạnh, oxi hóa được nhiều kim loại (trừ Au, Pt...)."
      },
      {
        id: 7,
        type: "mcq",
        q: "Câu 7. Dạng hợp chất nào sau đây phổ biến trong tự nhiên của sulfur?",
        options: [
          "A. Muối clorua và muối nitrat.",
          "B. Muối sulfide và muối sulfate.",
          "C. Oxit axit và muối cacbonat.",
          "D. Hợp chất halogenua."
        ],
        answer: 1,
        explain: "Trong tự nhiên, sulfur tồn tại nhiều dưới dạng đơn chất và các hợp chất như muối sulfide (FeS2, PbS...) và muối sulfate (CaSO4, BaSO4...)."
      },
      {
        id: 8,
        type: "mcq",
        q: "Câu 8. Trong sản xuất SO3: 2SO2(g) + O2(g) ⇌ 2SO3(g), ΔrH°298 < 0. Vì sao duy trì khoảng 420°C–450°C với xúc tác V2O5 thay vì hạ nhiệt độ thật thấp?",
        options: [
          "A. Nhiệt độ càng thấp thì cân bằng càng chuyển dịch theo chiều nghịch nên hiệu suất giảm.",
          "B. Nhiệt độ khoảng 420°C–450°C giúp cân bằng dịch chuyển theo chiều thuận và tốc độ phản ứng đủ nhanh để đạt hiệu quả kinh tế.",
          "C. Ở nhiệt độ thấp, chất xúc tác V2O5 làm cân bằng chuyển dịch theo chiều thuận mạnh nhất.",
          "D. Phản ứng thu nhiệt nên cần giữ nhiệt độ cao để cung cấp năng lượng cho SO3 tạo thành."
        ],
        answer: 1,
        explain: "Nhiệt độ quá thấp làm phản ứng xảy ra rất chậm; mức 420°C–450°C kết hợp xúc tác V2O5 đảm bảo tốc độ phản ứng nhanh và hiệu suất phù hợp thực tế."
      },
      {
        id: 9,
        type: "mcq",
        q: "Câu 9. Đặc điểm chung của các phân tử hợp chất hữu cơ gồm các ý: (1) Thành phần nguyên tố chủ yếu là C và H; (2) Có thể chứa nguyên tố khác như Cl, N, P, O; (3) Liên kết hóa học chủ yếu là liên kết cộng hóa trị; (4) Liên kết hóa học chủ yếu là liên kết ion; (5) Dễ bay hơi, dễ tan trong nước, khó cháy; (6) Phản ứng hóa học thường xảy ra nhanh và hoàn toàn theo một hướng. Nhóm các ý đúng là:",
        options: [
          "A. 4, 5, 6.",
          "B. 1, 2, 3.",
          "C. 1, 3, 5.",
          "D. 2, 4, 6."
        ],
        answer: 1,
        explain: "Hợp chất hữu cơ chủ yếu gồm C, H (có thể có O, N, halogen, S, P...), liên kết chủ yếu là cộng hóa trị; thường dễ cháy và phản ứng thường chậm, tạo nhiều sản phẩm phụ."
      },
      {
        id: 10,
        type: "mcq",
        q: "Câu 12. Ethanol CH3-CH2-OH và dimethyl ether CH3-O-CH3 là đồng phân cấu tạo của nhau vì lý do nào sau đây?",
        options: [
          "A. Chúng có cùng công thức phân tử C2H6O nhưng khác nhau về công thức cấu tạo, dẫn đến tính chất khác nhau.",
          "B. Chúng có công thức phân tử hơn kém nhau một nhóm -CH2- nhưng tính chất hóa học tương tự nhau.",
          "C. Chúng có cùng công thức cấu tạo nhưng khác nhau về cách sắp xếp trong không gian.",
          "D. Chúng có cùng khối lượng mol nhưng khác nhau về thành phần nguyên tố."
        ],
        answer: 0,
        explain: "Đồng phân cấu tạo là những chất có cùng công thức phân tử nhưng cấu tạo hóa học khác nhau."
      },
      {
        id: 11,
        type: "mcq",
        q: "Câu 23. Trong phản ứng: HNO3 + NH3 -> NH4NO3. HNO3 thể hiện tính chất nào?",
        options: [
          "A. Tính oxi hóa mạnh.",
          "B. Tính acid.",
          "C. Tính khử.",
          "D. Tính háo nước."
        ],
        answer: 1,
        explain: "HNO3 tác dụng với base NH3 tạo muối NH4NO3, thể hiện tính acid."
      },
      {
        id: 12,
        type: "mcq",
        q: "Câu 24. Dung dịch chất nào sau đây làm xanh quỳ tím?",
        options: [
          "A. HCl.",
          "B. Na2SO4.",
          "C. NaOH.",
          "D. KCl."
        ],
        answer: 2,
        explain: "NaOH là base tan (kiềm), làm quỳ tím chuyển màu xanh."
      },
      {
        id: 13,
        type: "mcq",
        q: "Câu 26. Tính base của NH3 là do:",
        options: [
          "A. Trên nguyên tử nitrogen còn cặp electron tự do.",
          "B. Phân tử có 3 liên kết cộng hóa trị phân cực.",
          "C. NH3 tan được nhiều trong nước.",
          "D. NH3 tác dụng với nước tạo NH4OH."
        ],
        answer: 0,
        explain: "Cặp electron chưa liên kết trên nguyên tử N giúp NH3 dễ dàng nhận ion H+."
      },
      {
        id: 14,
        type: "mcq",
        q: "Câu 27. Hợp chất hữu cơ là:",
        options: [
          "A. hợp chất của carbon.",
          "B. hợp chất của carbon và một số nguyên tố khác trừ N, Cl, O.",
          "C. hợp chất của carbon (trừ CO, CO2, muối carbonate, cyanide, carbide...).",
          "D. hợp chất có chứa nguyên tử carbon."
        ],
        answer: 2,
        explain: "Hợp chất hữu cơ là hợp chất của carbon, trừ một số hợp chất vô cơ quen thuộc như CO, CO2, carbonate, cyanide, carbide..."
      },
      {
        id: 15,
        type: "mcq",
        q: "Câu 29. Phản ứng thuận nghịch là:",
        options: [
          "A. Phản ứng trong đó ở cùng điều kiện, xảy ra đồng thời sự chuyển chất phản ứng thành chất sản phẩm và sự chuyển chất sản phẩm thành chất phản ứng.",
          "B. Phản ứng trong đó ở điều kiện khắc nghiệt, xảy ra đồng thời...",
          "C. Phản ứng trong đó ở cùng điều kiện, xảy ra lần lượt...",
          "D. Phản ứng trong đó ở điều kiện khắc nghiệt, xảy ra lần lượt..."
        ],
        answer: 0,
        explain: "Phản ứng thuận nghịch xảy ra theo hai chiều ngược nhau đồng thời trong cùng điều kiện."
      },
      {
        id: 16,
        type: "short",
        q: "Câu 35. Khi đốt bột sulfur trên ngọn lửa đèn cồn rồi đưa vào bình chứa khí oxygen (O2). Số oxi hóa của sulfur trong hợp chất thu được (SO2) là bao nhiêu? (Nhập số, ví dụ: +4 hoặc 4)",
        acceptedAnswers: ["+4", "4"],
        displayAnswer: "+4",
        explain: "S + O2 -> SO2. Trong SO2, O có số oxi hóa -2 nên S có số oxi hóa +4."
      },
      {
        id: 17,
        type: "short",
        q: "Câu 36. Cho các dung dịch: HCl, H2SO4, NaOH, Na2CO3, HNO3, CH3COONa, CaCl2, AlCl3, NH4Cl. Số dung dịch làm phenolphthalein hóa màu hồng là bao nhiêu? (Nhập số)",
        acceptedAnswers: ["3", "ba"],
        displayAnswer: "3",
        explain: "Các dung dịch có môi trường base (pH > 7) làm phenolphthalein hóa hồng gồm: NaOH, Na2CO3 và CH3COONa (3 chất)."
      }
    ];

    const startBtn = document.getElementById("startBtn");
    const quizForm = document.getElementById("quizForm");
    const questionsContainer = document.getElementById("questionsContainer");
    const resultSection = document.getElementById("resultSection");
    const retryBtn = document.getElementById("retryBtn");

    function renderQuestions() {
      questionsContainer.innerHTML = "";
      QUESTIONS.forEach((item, idx) => {
        const card = document.createElement("div");
        card.className = "card";

        let bodyHtml = `<div class="q-header"><span class="q-badge">Câu ${idx + 1}/${QUESTIONS.length}</span>${item.q}</div>`;

        if (item.type === "mcq") {
          bodyHtml += `<div class="options">`;
          item.options.forEach((opt, optIdx) => {
            const inputId = `q_${item.id}_opt_${optIdx}`;
            bodyHtml += `
              <label class="option-item" for="${inputId}">
                <input type="radio" id="${inputId}" name="q_${item.id}" value="${optIdx}" />
                <span>${opt}</span>
              </label>
            `;
          });
          bodyHtml += `</div>`;
        } else {
          bodyHtml += `
            <div>
              <input type="text" id="short_${item.id}" name="q_${item.id}" placeholder="Nhập đáp án của bạn..." autocomplete="off" />
            </div>
          `;
        }

        card.innerHTML = bodyHtml;
        questionsContainer.appendChild(card);
      });

      updateProgress();
      quizForm.addEventListener("change", updateProgress);
      quizForm.addEventListener("input", updateProgress);
    }

    function updateProgress() {
      let answered = 0;
      QUESTIONS.forEach((item) => {
        if (item.type === "mcq") {
          if (document.querySelector(`input[name="q_${item.id}"]:checked`)) answered++;
        } else {
          const el = document.getElementById(`short_${item.id}`);
          if (el && el.value.trim() !== "") answered++;
        }
      });
      document.getElementById("progressText").textContent = `Đã trả lời: ${answered}/${QUESTIONS.length} câu`;
    }

    startBtn.addEventListener("click", () => {
      const name = document.getElementById("studentName").value.trim();
      if (!name) {
        alert("Vui lòng nhập họ và tên trước khi bắt đầu làm bài nhé!");
        document.getElementById("studentName").focus();
        return;
      }
      renderQuestions();
      quizForm.classList.remove("hidden");
      resultSection.style.display = "none";
      quizForm.scrollIntoView({ behavior: "smooth" });
    });

    quizForm.addEventListener("submit", (e) => {
      e.preventDefault();

      const name = document.getElementById("studentName").value.trim() || "Thí sinh";
      const cls = document.getElementById("studentClass").value.trim();

      let correctCount = 0;
      const reviewContainer = document.getElementById("reviewContainer");
      reviewContainer.innerHTML = "";

      QUESTIONS.forEach((item, idx) => {
        let isCorrect = false;
        let userText = "Chưa trả lời";
        let rightText = "";

        if (item.type === "mcq") {
          const checked = document.querySelector(`input[name="q_${item.id}"]:checked`);
          rightText = item.options[item.answer];
          if (checked) {
            const chosenIdx = Number(checked.value);
            userText = item.options[chosenIdx];
            isCorrect = chosenIdx === item.answer;
          }
        } else {
          const el = document.getElementById(`short_${item.id}`);
          const raw = el ? el.value.trim() : "";
          rightText = item.displayAnswer;
          if (raw !== "") {
            userText = raw;
            const norm = raw.toLowerCase().replace(/\s+/g, "");
            isCorrect = item.acceptedAnswers.some((a) => a.toLowerCase().replace(/\s+/g, "") === norm);
          }
        }

        if (isCorrect) correctCount++;

        const revCard = document.createElement("div");
        revCard.className = "card";
        revCard.innerHTML = `
          <div class="q-header">${idx + 1}. ${item.q}</div>
          <div><strong>Bạn chọn:</strong> ${userText}</div>
          <div><strong>Đáp án đúng:</strong> ${rightText}</div>
          <span class="status-tag ${isCorrect ? "tag-ok" : "tag-no"}">
            ${isCorrect ? "Đúng" : "Sai"}
          </span>
          <div class="explain">${item.explain}</div>
        `;
        reviewContainer.appendChild(revCard);
      });

      const score10 = ((correctCount / QUESTIONS.length) * 10).toFixed(2);
      document.getElementById("studentSummary").textContent =
        `Thí sinh: ${name}${cls ? " — Lớp: " + cls : ""}`;
      document.getElementById("scoreText").textContent = `Điểm số: ${score10} / 10`;
      document.getElementById("detailSummary").textContent =
        `Số câu đúng: ${correctCount} / ${QUESTIONS.length} câu`;

      quizForm.classList.add("hidden");
      resultSection.style.display = "block";
      resultSection.scrollIntoView({ behavior: "smooth" });
    });

    retryBtn.addEventListener("click", () => {
      resultSection.style.display = "none";
      renderQuestions();
      quizForm.classList.remove("hidden");
      quizForm.scrollIntoView({ behavior: "smooth" });
    });
  </script>
</body>
</html>
