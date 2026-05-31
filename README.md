const products = [
  {
    id: "sun-runner",
    name: "Sun Runner Set",
    season: "summer",
    price: 89.95,
    tag: "Ademend",
    description: "Licht shirt met short voor warme trainingsdagen.",
    image: "assets/summer-products.png",
    focus: "12% center",
    gallery: ["12% center", "18% center", "8% center"],
  },
  {
    id: "court-flow",
    name: "Court Flow Hoodie",
    season: "summer",
    price: 74.95,
    tag: "Street sport",
    description: "Zachte hoodie voor na de training of onderweg.",
    image: "assets/summer-products.png",
    focus: "38% center",
    gallery: ["38% center", "44% center", "32% center"],
  },
  {
    id: "heatwave",
    name: "Heatwave Sneakers",
    season: "summer",
    price: 119.95,
    tag: "Snel",
    description: "Lichte sneakers met grip en felle zomerdetails.",
    image: "assets/summer-products.png",
    focus: "65% center",
    gallery: ["65% center", "70% center", "59% center"],
  },
  {
    id: "aqua-flex",
    name: "Aqua Flex Tee",
    season: "summer",
    price: 44.95,
    tag: "Cooling",
    description: "Sportshirt dat koel blijft tijdens zon, sprint en gym.",
    image: "assets/summer-products.png",
    focus: "88% center",
    gallery: ["88% center", "94% center", "82% center"],
  },
  {
    id: "ice-guard",
    name: "Ice Guard Jacket",
    season: "winter",
    price: 149.95,
    tag: "Warm",
    description: "Sportieve winterjas met hoge kraag en windstopper.",
    image: "assets/winter-products.png",
    focus: "12% center",
    gallery: ["12% center", "18% center", "8% center"],
  },
  {
    id: "thermal-pro",
    name: "Thermal Pro Tight",
    season: "winter",
    price: 69.95,
    tag: "Thermo",
    description: "Warme legging voor buiten trainen in koude maanden.",
    image: "assets/winter-products.png",
    focus: "38% center",
    gallery: ["38% center", "44% center", "32% center"],
  },
  {
    id: "snow-pace",
    name: "Snow Pace Beanie",
    season: "winter",
    price: 29.95,
    tag: "Accessoire",
    description: "Muts met sportfit voor runs en winterse dagen.",
    image: "assets/winter-products.png",
    focus: "65% center",
    gallery: ["65% center", "70% center", "59% center"],
  },
  {
    id: "frost-core",
    name: "Frost Core Gloves",
    season: "winter",
    price: 34.95,
    tag: "Grip",
    description: "Warme handschoenen met grip voor fietsen en trainen.",
    image: "assets/winter-products.png",
    focus: "88% center",
    gallery: ["88% center", "94% center", "82% center"],
  },
];

const paymentMethods = ["iDEAL", "Visa", "Mastercard", "PayPal", "Apple Pay", "Google Pay", "Klarna", "Bancontact"];
const cart = new Map();
const demoOrders = [];
let activeSeason = "summer";
let activeProductId = null;
let zoomed = false;
let ownerLoggedIn = false;

const productGrid = document.querySelector("#productGrid");
const cartPanel = document.querySelector("#cartPanel");
const overlay = document.querySelector("#overlay");
const cartItems = document.querySelector("#cartItems");
const cartCount = document.querySelector("#cartCount");
const subtotal = document.querySelector("#subtotal");
const shipping = document.querySelector("#shipping");
const vat = document.querySelector("#vat");
const total = document.querySelector("#total");
const paymentStrip = document.querySelector("#paymentStrip");
const checkoutMessage = document.querySelector("#checkoutMessage");
const productModal = document.querySelector("#productModal");
const detailImage = document.querySelector("#detailImage");
const detailThumbs = document.querySelector("#detailThumbs");
const ownerLogin = document.querySelector("#owner-login");
const ownerDashboard = document.querySelector("#dashboard");
const loginMessage = document.querySelector("#loginMessage");

const seasonCopy = {
  summer: {
    label: "Zomer editie",
    title: "Licht, snel en klaar voor zon.",
    text: "Ademend materiaal, frisse kleuren en outfits voor hardlopen, training en straatstijl.",
  },
  winter: {
    label: "Winter editie",
    title: "Warm, scherp en gebouwd voor kou.",
    text: "Thermo lagen, gewatteerde jassen en accessoires voor sportieve winterdagen.",
  },
};

function money(value) {
  return new Intl.NumberFormat("nl-NL", {
    style: "currency",
    currency: "EUR",
  }).format(value);
}

function getCartMath() {
  const items = [...cart.values()];
  const subtotalAmount = items.reduce((sum, item) => sum + item.product.price * item.quantity, 0);
  const shippingAmount = subtotalAmount === 0 || subtotalAmount >= 100 ? 0 : 4.95;
  const totalAmount = subtotalAmount + shippingAmount;
  const vatAmount = totalAmount - totalAmount / 1.21;
  return { subtotalAmount, shippingAmount, totalAmount, vatAmount };
}

function renderProducts() {
  productGrid.innerHTML = "";
  products
    .filter((product) => product.season === activeSeason)
    .forEach((product, index) => {
      const card = document.createElement("article");
      card.className = "product-card";
      card.style.setProperty("--delay", `${index * 90}ms`);
      card.innerHTML = `
        <button class="product-image ${product.season}" type="button" data-view="${product.id}" aria-label="Bekijk ${product.name}">
          <img src="${product.image}" alt="${product.name}" style="object-position: ${product.focus}" />
          <span>${product.tag}</span>
        </button>
        <div class="product-info">
          <h3>${product.name}</h3>
          <p>${product.description}</p>
          <div class="buy-row">
            <strong>${money(product.price)}</strong>
            <button type="button" data-view="${product.id}">Bekijk</button>
            <button type="button" data-add="${product.id}">Toevoegen</button>
          </div>
        </div>
      `;
      productGrid.append(card);
    });
}

function renderPayments() {
  paymentStrip.innerHTML = paymentMethods
    .map((method, index) => `<span style="--payment-delay: ${index}">${method}</span>`)
    .join("");
}

function updateSeason(season) {
  activeSeason = season;
  document.querySelectorAll(".tab").forEach((tab) => {
    tab.classList.toggle("active", tab.dataset.season === season);
  });
  document.body.dataset.season = season;
  document.querySelector("#seasonLabel").textContent = seasonCopy[season].label;
  document.querySelector("#seasonTitle").textContent = seasonCopy[season].title;
  document.querySelector("#seasonText").textContent = seasonCopy[season].text;
  renderProducts();
}

function cartQuantity() {
  return [...cart.values()].reduce((sum, item) => sum + item.quantity, 0);
}

function renderCart() {
  cartItems.innerHTML = "";

  if (cart.size === 0) {
    cartItems.innerHTML = `<p class="empty-cart">Je winkelwagen is nog leeg.</p>`;
  }

  cart.forEach(({ product, quantity }) => {
    const row = document.createElement("div");
    row.className = "cart-item";
    row.innerHTML = `
      <img src="${product.image}" alt="${product.name}" style="object-position: ${product.focus}" />
      <div>
        <h3>${product.name}</h3>
        <p>${money(product.price)} per stuk</p>
        <strong>${money(product.price * quantity)}</strong>
      </div>
      <div class="quantity">
        <button type="button" data-minus="${product.id}">-</button>
        <span>${quantity}</span>
        <button type="button" data-plus="${product.id}">+</button>
      </div>
    `;
    cartItems.append(row);
  });

  const math = getCartMath();
  cartCount.textContent = cartQuantity();
  subtotal.textContent = money(math.subtotalAmount);
  shipping.textContent = math.shippingAmount === 0 ? "Gratis" : money(math.shippingAmount);
  vat.textContent = money(math.vatAmount);
  total.textContent = money(math.totalAmount);
  renderDashboard();
}

function addToCart(id, shouldOpenCart = true) {
  const product = products.find((item) => item.id === id);
  const current = cart.get(id);
  cart.set(id, { product, quantity: current ? current.quantity + 1 : 1 });
  renderCart();
  if (shouldOpenCart) openCart();
}

function changeQuantity(id, change) {
  const item = cart.get(id);
  if (!item) return;
  const nextQuantity = item.quantity + change;
  if (nextQuantity <= 0) {
    cart.delete(id);
  } else {
    cart.set(id, { ...item, quantity: nextQuantity });
  }
  renderCart();
}

function openCart() {
  closeProductModal();
  cartPanel.classList.add("open");
  overlay.classList.add("show");
}

function closeCart() {
  cartPanel.classList.remove("open");
  if (!productModal.classList.contains("open")) overlay.classList.remove("show");
}

function openProductModal(id) {
  const product = products.find((item) => item.id === id);
  activeProductId = id;
  zoomed = false;
  document.querySelector("#detailSeason").textContent = product.season === "summer" ? "Zomer editie" : "Winter editie";
  document.querySelector("#detailName").textContent = product.name;
  document.querySelector("#detailDescription").textContent = product.description;
  document.querySelector("#detailPrice").textContent = money(product.price);
  detailImage.src = product.image;
  detailImage.alt = product.name;
  detailImage.style.objectPosition = product.focus;
  detailImage.classList.remove("zoomed");
  detailThumbs.innerHTML = product.gallery
    .map(
      (focus, index) => `
        <button class="${index === 0 ? "active" : ""}" type="button" data-focus="${focus}" aria-label="Foto ${index + 1} van ${product.name}">
          <img src="${product.image}" alt="" style="object-position: ${focus}" />
        </button>
      `,
    )
    .join("");
  productModal.classList.add("open");
  productModal.setAttribute("aria-hidden", "false");
  overlay.classList.add("show");
}

function closeProductModal() {
  productModal.classList.remove("open");
  productModal.setAttribute("aria-hidden", "true");
  if (!cartPanel.classList.contains("open")) overlay.classList.remove("show");
}

function selectedPayment() {
  return document.querySelector('input[name="payment"]:checked')?.parentElement.textContent.trim() || "iDEAL";
}

function placeDemoOrder() {
  if (cart.size === 0) {
    checkoutMessage.textContent = "Voeg eerst een product toe aan je winkelwagen.";
    return;
  }
  const math = getCartMath();
  demoOrders.unshift({
    id: `ORD-${String(demoOrders.length + 1).padStart(3, "0")}`,
    total: math.totalAmount,
    items: cartQuantity(),
    payment: selectedPayment(),
  });
  cart.clear();
  renderCart();
  checkoutMessage.textContent = "Demo order geplaatst. Je ziet hem terug in het eigenaar-dashboard.";
}

function renderDashboard() {
  if (!ownerDashboard) return;
  const revenue = demoOrders.reduce((sum, order) => sum + order.total, 0);
  const soldItems = demoOrders.reduce((sum, order) => sum + order.items, 0);
  const math = getCartMath();

  document.querySelector("#dashRevenue").textContent = money(revenue);
  document.querySelector("#dashOrders").textContent = demoOrders.length;
  document.querySelector("#dashItems").textContent = soldItems;
  document.querySelector("#dashCart").textContent = money(math.totalAmount);

  const productRows = products.map((product) => {
    const inCart = cart.get(product.id)?.quantity || 0;
    return `<div><span>${product.name}</span><strong>${inCart} in winkelwagen</strong></div>`;
  });
  document.querySelector("#dashProducts").innerHTML = productRows.join("");

  document.querySelector("#dashOrdersList").innerHTML =
    demoOrders.length === 0
      ? `<p class="empty-cart">Nog geen demo orders geplaatst.</p>`
      : demoOrders
          .slice(0, 5)
          .map((order) => `<div><span>${order.id} via ${order.payment}</span><strong>${money(order.total)}</strong></div>`)
          .join("");
}

function setOwnerLoggedIn(isLoggedIn, shouldScroll = true) {
  ownerLoggedIn = isLoggedIn;
  ownerDashboard.classList.toggle("locked", !ownerLoggedIn);
  ownerDashboard.setAttribute("aria-hidden", String(!ownerLoggedIn));
  ownerLogin.classList.toggle("logged-in", ownerLoggedIn);
  if (ownerLoggedIn) {
    loginMessage.textContent = "Ingelogd als eigenaar. Dashboard is geopend.";
    renderDashboard();
    if (shouldScroll) ownerDashboard.scrollIntoView({ behavior: "smooth" });
  } else {
    loginMessage.textContent = "Demo login: eigenaar / demo123";
    if (shouldScroll) ownerLogin.scrollIntoView({ behavior: "smooth" });
  }
}

document.querySelector("#cartToggle").addEventListener("click", openCart);
document.querySelector("#cartClose").addEventListener("click", closeCart);
document.querySelector("#modalClose").addEventListener("click", closeProductModal);
overlay.addEventListener("click", () => {
  closeCart();
  closeProductModal();
});

document.querySelector("#seasonJump").addEventListener("click", () => {
  updateSeason(activeSeason === "summer" ? "winter" : "summer");
  document.querySelector("#collecties").scrollIntoView({ behavior: "smooth" });
});

document.querySelectorAll(".tab").forEach((tab) => {
  tab.addEventListener("click", () => updateSeason(tab.dataset.season));
});

productGrid.addEventListener("click", (event) => {
  const addButton = event.target.closest("[data-add]");
  const viewButton = event.target.closest("[data-view]");
  if (addButton) addToCart(addButton.dataset.add);
  if (viewButton) openProductModal(viewButton.dataset.view);
});

cartItems.addEventListener("click", (event) => {
  const plus = event.target.closest("[data-plus]");
  const minus = event.target.closest("[data-minus]");
  if (plus) changeQuantity(plus.dataset.plus, 1);
  if (minus) changeQuantity(minus.dataset.minus, -1);
});

detailThumbs.addEventListener("click", (event) => {
  const thumb = event.target.closest("[data-focus]");
  if (!thumb) return;
  detailThumbs.querySelectorAll("button").forEach((button) => button.classList.remove("active"));
  thumb.classList.add("active");
  detailImage.style.objectPosition = thumb.dataset.focus;
});

document.querySelector("#detailAdd").addEventListener("click", () => {
  if (activeProductId) addToCart(activeProductId);
});

document.querySelector("#detailZoom").addEventListener("click", () => {
  zoomed = !zoomed;
  detailImage.classList.toggle("zoomed", zoomed);
});

document.querySelector("#checkoutButton").addEventListener("click", placeDemoOrder);

document.querySelector("#ownerLoginForm").addEventListener("submit", (event) => {
  event.preventDefault();
  const user = document.querySelector("#ownerUser").value.trim().toLowerCase();
  const password = document.querySelector("#ownerPassword").value;
  if (user === "eigenaar" && password === "demo123") {
    setOwnerLoggedIn(true);
  } else {
    loginMessage.textContent = "Niet gelukt. Gebruik: eigenaar / demo123";
  }
});

document.querySelector("#ownerLogout").addEventListener("click", () => {
  setOwnerLoggedIn(false);
});

document.querySelector("#resetDashboard").addEventListener("click", () => {
  if (!ownerLoggedIn) return;
  demoOrders.length = 0;
  renderDashboard();
});

renderPayments();
updateSeason("summer");
renderCart();
setOwnerLoggedIn(false, false);
