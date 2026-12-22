<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>cart</title>
  <style>
    :root {
      --primary-color: #E8BD59;
      --secondary-color: #372C24;
      --background-color: #FAF5E9;
      --line-muted: #C9C0B2;
      --third-color: #566044;
      --card-bg: #F6F4EC;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: #FAF5E9;
      color: #372C24; /* Diperbaiki agar teks terlihat */
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
      padding: 32px 18px 110px;
    }

    .cart-shell {
      max-width: 920px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .cart-card {
      background-color: #F6F4EC;
      border: 1px solid #C9C0B2;
      border-radius: 18px;
      padding: 24px 28px;
      box-shadow: 0 10px 28px rgba(55, 44, 36, 0.05);
    }

    .cart-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-bottom: 16px;
      border-bottom: 1px solid #C9C0B2;
    }

    .cart-title {
      font-size: 1.35rem;
      font-weight: 700;
      color: #372C24;
    }

    .cart-count-label {
      font-size: 0.9rem;
      color: #566044;
      font-weight: 600;
    }

    .cart-list {
      display: flex;
      flex-direction: column;
    }

    .cart-product {
      display: grid;
      grid-template-columns: 28px 88px 1fr auto;
      align-items: start;
      gap: 16px;
      padding: 20px 4px;
      border-bottom: 1px solid #C9C0B2;
    }

    .cart-product:last-child {
      border-bottom: none;
    }

    .item-check {
      width: 20px;
      height: 20px;
      margin-top: 34px;
      accent-color: #566044;
      cursor: pointer;
    }

    .product-thumb {
      width: 88px;
      height: 88px;
      object-fit: cover;
      border-radius: 12px;
      border: 1px solid #C9C0B2;
      background-color: #FAF8F2;
      display: block;
    }

    .product-details {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .item-name,
    .product-name {
      font-weight: 700;
      font-size: 1rem;
      color: #372C24;
    }

    .product-desc {
      font-size: 0.88rem;
      color: #566044;
    }

    .product-tag {
      display: inline-block;
      width: fit-content;
      margin-top: 4px;
      padding: 2px 8px;
      border-radius: 6px;
      font-size: 0.76rem;
      font-weight: 600;
      color: #372C24;
      background-color: rgba(232, 189, 89, 0.25);
      border: 1px solid #E8BD59;
    }

    .item-price {
      margin-top: 8px;
      font-weight: 700;
      font-size: 1rem;
      color: #372C24;
    }

    .qty-pill {
      align-self: center;
      display: inline-flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      min-width: 104px;
      padding: 6px 12px;
      border-radius: 999px;
      border: 1px solid #C9C0B2;
      background-color: #FAF5E9;
    }

    .qty-btn {
      background: none;
      border: none;
      color: #566044;
      font-size: 1.05rem;
      font-weight: 700;
      cursor: pointer;
      padding: 0 4px;
      line-height: 1;
    }

    .qty-btn:hover {
      color: #372C24;
    }

    .qty-count {
      font-size: 0.95rem;
      font-weight: 600;
      min-width: 16px;
      text-align: center;
      color: #372C24;
    }

    .checkout-bar {
      position: fixed;
      left: 0;
      right: 0;
      bottom: 0;
      background-color: #F6F4EC;
      border-top: 1px solid #C9C0B2;
      box-shadow: 0 -8px 24px rgba(55, 44, 36, 0.08);
      z-index: 20;
    }

    .checkout-bar-inner {
      max-width: 920px;
      margin: 0 auto;
      padding: 14px 24px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
    }

    .select-all-wrap {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 600;
      font-size: 0.95rem;
      color: #372C24;
      cursor: pointer;
    }

    .select-all-wrap input {
      width: 20px;
      height: 20px;
      accent-color: #566044;
    }

    .checkout-right {
      display: flex;
      align-items: center;
      gap: 16px;
    }

    .total-box {
      text-align: right;
    }

    .total-label {
      display: block;
      font-size: 0.78rem;
      color: #566044;
    }

    .total-amount {
      font-size: 1.08rem;
      font-weight: 700;
      color: #372C24;
    }

    .btn-clear {
      padding: 10px 16px;
      border-radius: 8px;
      font-size: 0.9rem;
      font-weight: 600;
      background-color: #FAF5E9;
      color: #372C24;
      border: 1px solid #C9C0B2;
      cursor: pointer;
    }

    .btn-next {
      padding: 12px 22px;
      border-radius: 8px;
      font-size: 0.95rem;
      font-weight: 700;
      background-color: #566044;
      color: #FAF5E9;
      border: 1px solid #566044;
      cursor: pointer;
      transition: background-color 0.2s ease, color 0.2s ease;
    }

    .btn-next:hover:not(:disabled) {
      background-color: #E8BD59;
      color: #372C24;
      border-color: #372C24;
    }

    .btn-next:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    @media (max-width: 600px) {
      .cart-card {
        padding: 18px 14px;
      }

      .cart-product {
        grid-template-columns: 24px 72px 1fr;
        gap: 12px;
      }

      .product-thumb {
        width: 72px;
        height: 72px;
      }

      .qty-pill {
        grid-column: 3 / 4;
        justify-self: start;
        margin-top: 6px;
      }

      .checkout-bar-inner {
        padding: 12px 14px;
      }

      .btn-clear {
        display: none;
      }
    }
  </style>
</head>
<body>
  <div class="cart-shell">
    <section class="cart-card" aria-label="Cart">
      <div class="cart-header">
        <h2 class="cart-title">Cart</h2>
        <span class="cart-count-label" id="selected-count-label">Selected: 0 items</span>
      </div>

      <div class="cart-list">
        <article class="cart-product" data-name="Candle" data-price="100">
          <input type="checkbox" class="item-check" checked onchange="syncCart()" aria-label="Select Candle for checkout">
          <img src="cart1.jpeg" alt="Candle" class="product-thumb">
          <div class="product-details">
            <div class="item-name">Candle</div>
            <div class="product-desc">Aromatherapy wax</div>
            <span class="product-tag">Ready to CO</span>
            <div class="item-price">100 NTD</div>
          </div>
          <div class="qty-pill">
            <button type="button" class="qty-btn" onclick="changeQty(this, -1)" aria-label="Decrease quantity">-</button>
            <span class="qty-count">1</span>
            <button type="button" class="qty-btn" onclick="changeQty(this, 1)" aria-label="Increase quantity">+</button>
          </div>
        </article>

        <article class="cart-product" data-name="Perfume" data-price="100">
          <input type="checkbox" class="item-check" checked onchange="syncCart()" aria-label="Select Perfume for checkout">
          <img src="cart2.jpeg" alt="Perfume" class="product-thumb">
          <div class="product-details">
            <div class="product-name">Aromatherapy Oil &amp; Stone Set</div>
            <div class="product-desc">3× 10 mL (White Tea, Bergamot, Cedarwood) + porous diffuser stone</div>
            <span class="product-tag">Ready to CO</span>
            <div class="item-price">100 NTD</div>
          </div>
          <div class="qty-pill">
            <button type="button" class="qty-btn" onclick="changeQty(this, -1)" aria-label="Decrease quantity">-</button>
            <span class="qty-count">1</span>
            <button type="button" class="qty-btn" onclick="changeQty(this, 1)" aria-label="Increase quantity">+</button>
          </div>
        </article>

        <article class="cart-product" data-name="Stone" data-price="100">
          <input type="checkbox" class="item-check" checked onchange="syncCart()" aria-label="Select Stone for checkout">
          <img src="cart3 parfume.jpeg" alt="Parfume" class="product-thumb">
          <div class="product-details">
            <div class="product-name">Parfume</div>
            <div class="product-desc">50 ml eau de parfum</div>
            <span class="product-tag">Ready to CO</span>
            <div class="item-price">100 NTD</div>
          </div>
          <div class="qty-pill">
            <button type="button" class="qty-btn" onclick="changeQty(this, -1)" aria-label="Decrease quantity">-</button>
            <span class="qty-count">1</span>
            <button type="button" class="qty-btn" onclick="changeQty(this, 1)" aria-label="Increase quantity">+</button>
          </div>
        </article>
      </div>
    </section>
  </div>

  <div class="checkout-bar">
    <div class="checkout-bar-inner">
      <label class="select-all-wrap">
        <input type="checkbox" id="select-all" checked onchange="toggleSelectAll(this)">
        <span>All</span>
      </label>

      <div class="checkout-right">
        <button type="button" class="btn-clear" onclick="clearCart()">Clear cart</button>
        <div class="total-box">
          <span class="total-label">Selected Total</span>
          <span class="total-amount" id="selected-total">300 NTD</span>
        </div>
        <button type="button" class="btn-next" id="btn-checkout" onclick="goNext()">Checkout (3)</button>
      </div>
    </div>
  </div>

  <script>
    function changeQty(button, delta) {
      const item = button.closest(".cart-product");
      const countEl = item.querySelector(".qty-count");
      const nextQty = Math.max(0, Number(countEl.textContent) + delta);
      countEl.textContent = nextQty;
      syncCart();
    }

    function toggleSelectAll(master) {
      document.querySelectorAll(".item-check").forEach((cb) => {
        cb.checked = master.checked;
      });
      syncCart();
    }

    function clearCart() {
      document.querySelectorAll(".cart-product").forEach((item) => {
        item.querySelector(".qty-count").textContent = "0";
        item.querySelector(".item-check").checked = false;
      });
      syncCart();
    }

    function syncCart() {
      const products = Array.from(document.querySelectorAll(".cart-product"));
      let selectedQty = 0;
      let selectedTotal = 0;
      let checkedCount = 0;

      const fullCart = products.map((item) => {
        const name = item.dataset.name;
        const unitPrice = Number(item.dataset.price) || 0;
        const qty = Number(item.querySelector(".qty-count").textContent) || 0;
        const checked = item.querySelector(".item-check").checked;

        item.querySelector(".item-price").textContent = `${qty * unitPrice} NTD`;

        if (checked) {
          checkedCount += 1;
          selectedQty += qty;
          selectedTotal += qty * unitPrice;
        }

        return { name, price: unitPrice, qty, selected: checked };
      });

      const selectAll = document.getElementById("select-all");
      selectAll.checked = products.length > 0 && checkedCount === products.length;

      document.getElementById("selected-count-label").textContent = `Selected: ${selectedQty} items`;
      document.getElementById("selected-total").textContent = `${selectedTotal} NTD`;

      const btnCheckout = document.getElementById("btn-checkout");
      btnCheckout.textContent = `Checkout (${selectedQty})`;
      btnCheckout.disabled = selectedQty === 0;

      const selectedOnly = fullCart.filter((i) => i.selected && i.qty > 0);
      localStorage.setItem("chapang_cart", JSON.stringify(selectedOnly));
    }

    function loadCart() {
      const saved = JSON.parse(localStorage.getItem("chapang_cart"));
      if (!Array.isArray(saved) || saved.length === 0) {
        syncCart();
        return;
      }

      document.querySelectorAll(".cart-product").forEach((item) => {
        const match = saved.find((s) => s.name === item.dataset.name);
        if (match) {
          item.querySelector(".qty-count").textContent = Math.max(0, Number(match.qty) || 0);
          item.querySelector(".item-check").checked = Boolean(match.selected ?? true);
        } else {
          item.querySelector(".item-check").checked = false;
        }
      });

      syncCart();
    }

    function goNext() {
      syncCart();
      window.location.href = "checkout.html";
    }

    loadCart();
  </script>
</body>
</html>
