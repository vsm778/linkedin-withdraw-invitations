# LinkedIn Sent Invitations Withdraw Script (Console)

This repository/document contains a small JavaScript snippet you can run in your browser **DevTools Console** to withdraw your **sent (pending) LinkedIn invitations**.

> Notes you already know but LinkedIn likes to “forget”: their DOM changes often, so the script is designed to rely on **aria-label / button text** rather than brittle CSS class names.

---

## What it does

* Opens the **Sent invitations** page
* Finds **Withdraw** buttons
* Clicks **Withdraw**
* Waits for the confirmation dialog
* Clicks the confirm **Withdraw** button
* Repeats until no more sent invitations are found (or until `MAX_LIMIT` is reached)

---

## Where to run

Go to:

* `https://www.linkedin.com/mynetwork/invitation-manager/sent/`

Then open:

* Chrome/Edge/Brave: **DevTools → Console**

Paste the script and press **Enter**.

---

## Script (EN-only)

```js
(async () => {
  // ===== CONFIG =====
  const MAX_LIMIT = undefined;      // e.g. 200, or undefined = as many as available
  const BETWEEN_MS = 400;           // delay between withdrawals
  const JITTER_MS = 300;            // small randomness
  const CONFIRM_TIMEOUT_MS = 1500;  // wait for confirm button
  const POLL_MS = 50;

  const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
  const jitter = () => Math.floor(Math.random() * JITTER_MS);
  const norm = (s) => (s || "").trim().toLowerCase();

  // LinkedIn usually uses aria-label like "Withdraw invitation"
  const isWithdrawBtn = (btn) => {
    if (!btn || btn.disabled) return false;
    const label = norm(btn.getAttribute("aria-label"));
    const text = norm(btn.textContent);
    return label.includes("withdraw") || text === "withdraw";
  };

  const getWithdrawButtons = () =>
    Array.from(document.querySelectorAll("button")).filter(isWithdrawBtn);

  const findConfirmBtn = () => {
    // Confirm is usually inside a dialog and contains "Withdraw"
    const dialogs = Array.from(document.querySelectorAll('[role="dialog"]'));
    for (const d of dialogs) {
      const btns = Array.from(d.querySelectorAll("button"));
      const b = btns.find((x) => {
        const t = norm(x.textContent);
        const a = norm(x.getAttribute("aria-label"));
        return t === "withdraw" || a.includes("withdraw");
      });
      if (b) return b;
    }
    return null;
  };

  console.log("▶️ Fast LinkedIn invitation withdrawer started (EN only).");

  let done = 0;

  while (true) {
    const btns = getWithdrawButtons();
    if (!btns.length) break;
    if (MAX_LIMIT !== undefined && done >= MAX_LIMIT) break;

    const btn = btns[0];
    btn.scrollIntoView({ block: "center" });
    btn.click();

    // Wait for confirm
    const start = Date.now();
    let confirm = null;
    while (Date.now() - start < CONFIRM_TIMEOUT_MS) {
      confirm = findConfirmBtn();
      if (confirm) break;
      await sleep(POLL_MS);
    }

    if (!confirm) {
      console.log("⚠️ Confirm button not found (skipping this one).");
      await sleep(BETWEEN_MS + jitter());
      continue;
    }

    confirm.click();
    done++;

    await sleep(BETWEEN_MS + jitter());
  }

  console.log(`✅ Done. Withdrawn: ${done}`);
})();
```

---

## Tuning speed

If you want it faster (and you accept a higher chance LinkedIn shows a captcha / rate-limits you):

* Set `BETWEEN_MS = 200`
* Set `JITTER_MS = 150`
* Set `CONFIRM_TIMEOUT_MS = 1000`
* Set `POLL_MS = 25`

If LinkedIn starts complaining, do the opposite: increase `BETWEEN_MS` to ~800–1200.

---

## Troubleshooting

### 1) It finds 0 buttons

* Make sure you are on:

  * `.../invitation-manager/sent/`
* LinkedIn may have changed labels.

  * Inspect the Withdraw button and confirm dialog button.
  * Update `isWithdrawBtn()` and `findConfirmBtn()` to match the new `aria-label` / text.

### 2) It clicks Withdraw but can’t find confirm

* LinkedIn may render the dialog differently (or delay it).
* Increase `CONFIRM_TIMEOUT_MS` to 2500.

### 3) It stops mid-way

* LinkedIn might be rate-limiting you.
* Increase `BETWEEN_MS`, refresh the page, and re-run.

---

## Disclaimer

You run this in your own browser session. If LinkedIn decides to be dramatic about automation, that’s between you and LinkedIn.
