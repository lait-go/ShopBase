<template>
  <div class="container">
    <header>
      <h1>Сравнение цен</h1>
      <p>Лучшие предложения из Пятёрочки, Магнита и Ленты</p>
    </header>

    <div class="controls">
      <!-- Фильтры -->
      <div class="filters">
        <h3>Выберите магазины</h3>
        <div class="shop-list">
          <label
            v-for="shop in shops"
            :key="shop.id"
            class="shop-label"
          >
            <input
              type="checkbox"
              :value="shop.id"
              v-model="selectedShopIds"
            />
            <img :src="shop.icon" @error="handleImageError" />
            <span>{{ shop.name }}</span>
          </label>
        </div>
      </div>

      <!-- Сортировка -->
      <div class="sort-block">
        <label>Сортировать по</label>
        <select v-model="sortOption">
          <option value="minPrice">Минимальной цене ↑</option>
          <option value="name">Названию (А-Я)</option>
        </select>
      </div>
    </div>

    <!-- Загрузка -->
    <div v-if="loading" class="loading">
      <div class="spinner"></div>
      Загрузка товаров...
    </div>

    <!-- Товары -->
    <div v-else class="products-grid">
      <div
        v-for="product in visibleProducts"
        :key="product.id"
        class="product-card"
      >
        <img
          :src="product.image"
          class="product-image"
          @error="handleImageError"
        />

        <div class="card-body">
          <h2>{{ product.name }}</h2>
          <p>{{ product.description }}</p>

          <div class="prices-title">
            Цены в магазинах
          </div>

          <div
            v-for="price in product.shop_prices"
            :key="price.shop_id"
            class="price-item"
          >
            <img
              :src="shopMap[price.shop_id].icon"
              @error="handleImageError"
            />
            <div class="shop-name">
              {{ shopMap[price.shop_id].name }}
            </div>
            <div class="price">
              {{ price.price }} ₽
            </div>
          </div>
        </div>
      </div>

      <div v-if="visibleProducts.length === 0" class="no-results">
        😕 По выбранным магазинам товаров не найдено.<br />
        Снимите некоторые галочки или выберите все магазины.
      </div>
    </div>

    <div class="footer">
      Vue 3 • Composition API • SPA
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from "vue";

const products = ref([]);
const shops = ref([]);
const loading = ref(true);

const selectedShopIds = ref([]);
const sortOption = ref("minPrice");

const placeholderImage =
  "https://picsum.photos/id/870/400/300?text=Нет+фото";

const shopMap = computed(() => {
  const map = {};
  shops.value.forEach((shop) => {
    map[shop.id] = shop;
  });
  return map;
});

const visibleProducts = computed(() => {
  let list = [...products.value];

  const hasFilter = selectedShopIds.value.length > 0;

  if (hasFilter) {
    list = list.filter((product) =>
      product.shop_prices.some((price) =>
        selectedShopIds.value.includes(price.shop_id)
      )
    );
  }

  list = list
    .map((product) => {
      let filteredPrices = product.shop_prices;

      if (hasFilter) {
        filteredPrices = product.shop_prices.filter((price) =>
          selectedShopIds.value.includes(price.shop_id)
        );
      }

      return {
        ...product,
        shop_prices: filteredPrices,
      };
    })
    .filter((p) => p.shop_prices.length > 0);

  if (sortOption.value === "minPrice") {
    list.sort((a, b) => {
      const minA = Math.min(...a.shop_prices.map((p) => p.price));
      const minB = Math.min(...b.shop_prices.map((p) => p.price));
      return minA - minB;
    });
  } else if (sortOption.value === "name") {
    list.sort((a, b) =>
      a.name.localeCompare(b.name, "ru")
    );
  }

  return list;
});

const handleImageError = (e) => {
  e.target.src = placeholderImage;
};

onMounted(async () => {
  try {
    const [pRes, sRes] = await Promise.all([
      fetch("/data/products.json"),
      fetch("/data/shops.json"),
    ]);

    products.value = await pRes.json();
    shops.value = await sRes.json();
  } catch (err) {
    console.error(err);
  } finally {
    loading.value = false;
  }
});
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap');

:root {
  --accent: #10b981;
  --text: #475569;
  --text-light: #94a3b8;
  --bg: #f8fafc;
  --card: #ffffff;
  --border: #e2e8f0;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 24px;
  font-family: 'Inter', system-ui, sans-serif;
  background: var(--bg);
  color: var(--text);
}

header {
  text-align: center;
  margin-bottom: 40px;
}

header h1 {
  font-size: 2.75rem;
  font-weight: 600;
  color: var(--accent);
  margin-bottom: 8px;
}

header p {
  font-size: 1.2rem;
  color: var(--text-light);
}

.controls {
  display: flex;
  flex-wrap: wrap;
  gap: 24px;
  background: var(--card);
  padding: 24px;
  border-radius: 20px;
  border: 1px solid var(--border);
  margin-bottom: 40px;
  align-items: end;
}

.filters h3 {
  font-size: 1.05rem;
  margin-bottom: 12px;
  color: var(--text);
  font-weight: 500;
}

.shop-list {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.shop-label {
  display: flex;
  align-items: center;
  gap: 10px;
  background: #f1f5f9;
  padding: 10px 16px;
  border-radius: 9999px;
  cursor: pointer;
  transition: all 0.2s;
}

.shop-label:hover {
  background: #e2e8f0;
}

.shop-label input {
  width: 16px;
  height: 16px;
  accent-color: var(--accent);
}

.shop-label img {
  width: 26px;
  height: 26px;
  border-radius: 50%;
}

.shop-label span {
  font-size: 0.95rem;
  color: var(--text);
}

.sort-block {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.sort-block label {
  font-size: 0.95rem;
  color: var(--text);
}

.sort-block select {
  padding: 10px 14px;
  border: 1px solid var(--border);
  border-radius: 10px;
  font-size: 0.95rem;
  background: white;
  color: var(--text);
}

.loading {
  text-align: center;
  padding: 80px;
  display: flex;
  justify-content: center;
  gap: 12px;
  color: var(--text-light);
}

.spinner {
  width: 24px;
  height: 24px;
  border: 3px solid var(--border);
  border-top: 3px solid var(--accent);
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
  gap: 24px;
}

.product-card {
  background: var(--card);
  border-radius: 18px;
  overflow: hidden;
  border: 1px solid var(--border);
  transition: all 0.25s ease;
}

.product-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 25px rgba(16, 185, 129, 0.08);
}

.product-image {
  width: 100%;
  height: 220px;
  object-fit: cover;
}

.card-body {
  padding: 20px;
}

.card-body h2 {
  font-size: 1.3rem;
  margin-bottom: 6px;
  color: var(--text);
}

.card-body p {
  color: var(--text-light);
  margin-bottom: 18px;
  font-size: 0.95rem;
}

.prices-title {
  font-size: 0.95rem;
  font-weight: 500;
  margin-bottom: 10px;
  color: var(--text);
}

.price-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 14px;
  background: #f8fafc;
  border-radius: 12px;
  margin-bottom: 8px;
}

.price-item img {
  width: 36px;
  height: 36px;
  border-radius: 50%;
}

.shop-name {
  flex: 1;
  font-size: 0.95rem;
  color: var(--text);
}

.price {
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--accent);
}

.no-results {
  text-align: center;
  padding: 60px;
  background: var(--card);
  border-radius: 16px;
  color: var(--text-light);
}

.footer {
  text-align: center;
  margin-top: 50px;
  color: var(--text-light);
  font-size: 0.85rem;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
</style>