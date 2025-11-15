(function () {
  document.addEventListener("DOMContentLoaded", () => {
    const timerMM = document.getElementById("timerMM");
    const timerSS = document.getElementById("timerSS");
    const periodCodeEl = document.getElementById("periodCode");
    const historyList = document.getElementById("historyList");
    const colorTabs = document.querySelectorAll(".color-tab");
    const numberBtns = document.querySelectorAll(".numbers-wrap button");
    const bigBtn = document.getElementById("bigBtn");
    const smallBtn = document.getElementById("smallBtn");

    if (!timerMM || !timerSS || !periodCodeEl || !historyList) {
      console.warn("Missing DOM elements");
      return;
    }

    let period = 100000;
    let timer = 30;
    let intervalId = null;
    let betPlaced = null;

    function startTimer() {
      if (intervalId) clearInterval(intervalId);
      updateTimerUI();
      intervalId = setInterval(() => {
        timer--;
        updateTimerUI();
        if (timer <= 0) {
          clearInterval(intervalId);
          intervalId = null;
          generateResult();
          setTimeout(resetRound, 3000);
        }
      }, 1000);
    }

    function updateTimerUI() {
      const mm = Math.floor(timer / 60);
      const ss = timer % 60;
      timerMM.textContent = String(mm).padStart(2, "0");
      timerSS.textContent = String(ss).padStart(2, "0");
    }

    function generateResult() {
      const randomNum = Math.floor(Math.random() * 10);
      const color = getColor(randomNum);
      const size = randomNum <= 4 ? "Small" : "Big";

      const row = document.createElement("div");
      row.className = "history-row";
      row.style.display = "grid";
      row.style.gridTemplateColumns = "1fr 80px 100px 80px";
      row.style.alignItems = "center";
      row.style.padding = "10px 8px";
      row.style.borderBottom = "1px solid rgba(0,0,0,0.04)";
      row.innerHTML = `
        <div>${String(period).padStart(6, "0")}</div>
        <div style="text-align:center;font-weight:700;color:${colorHex(color)}">${randomNum}</div>
        <div style="text-align:center">${size}</div>
        <div style="text-align:center"><span style="display:inline-block;width:12px;height:12px;border-radius:50%;background:${colorHex(color)};margin-right:6px"></span>${color}</div>
      `;
      historyList.prepend(row);

      if (betPlaced) {
        let win = false;
        if (betPlaced.type === "color" && betPlaced.value === color) win = true;
        if (betPlaced.type === "number" && Number(betPlaced.value) === randomNum) win = true;
        if (betPlaced.type === "size" && betPlaced.value === size) win = true;

        const msg = document.createElement("div");
        msg.style.textAlign = "center";
        msg.style.fontWeight = "700";
        msg.style.margin = "8px 0";
        msg.style.color = win ? "green" : "red";
        msg.textContent = win
          ? `🎉 You Won ₹${(betPlaced.amount * 2).toFixed(2)}!`
          : `❌ You Lost ₹${betPlaced.amount}`;
        historyList.prepend(msg);
      }
    }

    function getColor(num) {
      if ([0, 3, 6].includes(num)) return "Green";
      if ([1, 7].includes(num)) return "Violet";
      return "Red";
    }

    function colorHex(c) {
      const key = c.toLowerCase();
      return key === "green"
        ? "#2ecc71"
        : key === "violet"
        ? "#a66efb"
        : "#f05252";
    }

    function resetRound() {
      period++;
      periodCodeEl.textContent = String(period).padStart(6, "0");
      timer = 30;
      betPlaced = null;
      clearSelections();
      startTimer();
    }

    function clearSelections() {
      colorTabs.forEach((c) => c.classList.remove("selected"));
      numberBtns.forEach((b) => b.classList.remove("selected"));
      if (bigBtn) bigBtn.classList.remove("active");
      if (smallBtn) smallBtn.classList.remove("active");
    }

    // 💰 BETTING POPUP SYSTEM
    function openBetPopup(type, value) {
      const overlay = document.createElement("div");
      overlay.style.cssText = `
        position: fixed; top: 0; left: 0; width: 100%; height: 100%;
        background: rgba(0,0,0,0.6); display: flex; align-items: center;
        justify-content: center; z-index: 9999;
      `;

      const popup = document.createElement("div");
      popup.style.cssText = `
        background: #fff; border-radius: 16px; padding: 20px; width: 280px;
        box-shadow: 0 4px 20px rgba(0,0,0,0.3); text-align: center;
        animation: popIn 0.3s ease;
      `;

      const title = document.createElement("h3");
      title.textContent = `Place Bet on ${value}`;
      title.style.marginBottom = "10px";
      title.style.color = "#333";

      const btnWrap = document.createElement("div");
      btnWrap.style.cssText = `
        display: flex; flex-wrap: wrap; justify-content: center; gap: 8px;
      `;

      const amounts = [10, 50, 100, 500, 1000];
      let selectedAmount = 100;

      const input = document.createElement("input");
      input.type = "number";
      input.min = "10";
      input.placeholder = "Custom Amount";
      input.value = selectedAmount;
      input.style.cssText = `
        margin-top: 10px; padding: 8px; width: 80%;
        border: 1px solid #ccc; border-radius: 8px;
      `;

      amounts.forEach((amt) => {
        const b = document.createElement("button");
        b.textContent = `₹${amt}`;
        b.style.cssText = `
          padding: 6px 12px; border: 1px solid #ccc;
          border-radius: 8px; background: #f8f8f8; cursor: pointer;
        `;
        b.addEventListener("click", () => {
          selectedAmount = amt;
          input.value = amt;
          highlightBtn(b);
        });
        btnWrap.appendChild(b);
      });

      const confirmBtn = document.createElement("button");
      confirmBtn.textContent = "✅ Confirm Bet";
      confirmBtn.style.cssText = `
        background: #2ecc71; color: #fff; border: none;
        margin-top: 12px; padding: 8px 16px; border-radius: 8px; cursor: pointer;
      `;

      const cancelBtn = document.createElement("button");
      cancelBtn.textContent = "❌ Cancel";
      cancelBtn.style.cssText = `
        background: #f05252; color: #fff; border: none;
        margin-top: 10px; margin-left: 10px;
        padding: 8px 16px; border-radius: 8px; cursor: pointer;
      `;

      popup.append(title, btnWrap, input, confirmBtn, cancelBtn);
      overlay.appendChild(popup);
      document.body.appendChild(overlay);

      function highlightBtn(activeBtn) {
        btnWrap.querySelectorAll("button").forEach((b) => {
          b.style.background = "#f8f8f8";
          b.style.color = "#000";
        });
        activeBtn.style.background = "#2ecc71";
        activeBtn.style.color = "#fff";
      }

      confirmBtn.onclick = () => {
        const amt = Number(input.value);
        if (isNaN(amt) || amt < 10) {
          alert("Minimum bet ₹10 required");
          return;
        }
        betPlaced = { type, value, amount: amt };
        overlay.remove();

        const msg = document.createElement("div");
        m.textContent = `✅ Bet Placed: ${value} • ₹${amt}`;
        msg.style.textAlign = "center";
        msg.style.fontWeight = "600";
        msg.style.margin = "6px 0";
        msg.style.color = "#333";
        historyList.prepend(msg);
      };

      cancelBtn.onclick = () => overlay.remove();
    }

    // Bind clicks
    colorTabs.forEach((tab) => {
      tab.addEventListener("click", () => {
        clearSelections();
        tab.classList.add("selected");
        openBetPopup("color", tab.textContent.trim());
      });
    });

    numberBtns.forEach((btn) => {
      btn.addEventListener("click", () => {
        clearSelections();
        btn.classList.add("selected");
        openBetPopup("number", btn.textContent.trim());
      });
    });

    if (bigBtn)
      bigBtn.addEventListener("click", () => {
        clearSelections();
        bigBtn.classList.add("active");
        openBetPopup("size", "Big");
      });

    if (smallBtn)
      smallBtn.addEventListener("click", () => {
        clearSelections();
        smallBtn.classList.add("active");
        openBetPopup("size", "Small");
      });

    // Init game
    periodCodeEl.textContent = String(period).padStart(6, "0");
    updateTimerUI();
    startTimer();
  });
})();
