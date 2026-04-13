<template>
  <div class="container">
    <h1>🛒 Товары</h1>

    <!-- Фильтры -->
    <div class="filters">
      <div class="shops-filter">
        <label v-for="shop in shops" :key="shop.id">
          <input
            type="checkbox"
            :value="shop.id"
            v-model="selectedShops"
          />
          {{ shop.name }}
        </label>
      </div>

      <button @click="toggleSort">
        Сортировка: {{ sortAsc ? "дешевые → дорогие" : "дорогие → дешевые" }}
      </button>
    </div>

    <!-- Загрузка -->
    <div v-if="loading" class="loading">Загрузка...</div>

    <!-- Товары -->
    <div v-else class="grid">
      <div
        v-for="product in filteredProducts"
        :key="product.id"
        class="card"
      >
        <img
          :src="product.image"
          @error="onImageError"
          class="product-image"
        />

        <h2>{{ product.name }}</h2>
        <p>{{ product.description }}</p>

        <div class="prices">
          <div
            v-for="sp in getFilteredPrices(product)"
            :key="sp.shop_id"
            class="price-row"
          >
            <img
              :src="getShop(sp.shop_id)?.icon"
              class="shop-icon"
              @error="onImageError"
            />
            <span>{{ getShop(sp.shop_id)?.name }}</span>
            <strong>{{ sp.price }} ₽</strong>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from "vue";

const products = ref([]);
const shops = ref([]);
const loading = ref(true);

const selectedShops = ref([]);
const sortAsc = ref(true);

const placeholder = "https://picsum.photos/200/150?grayscale";

// загрузка данных
onMounted(async () => {
  try {
    const [pRes, sRes] = await Promise.all([
      fetch("/data/products.json"),
      fetch("/data/shops.json"),
    ]);

    products.value = await pRes.json();
    shops.value = await sRes.json();
  } catch (e) {
    console.error("Ошибка загрузки:", e);
  } finally {
    loading.value = false;
  }
});

// получить магазин
const getShop = (id) => {
  return shops.value.find((s) => s.id === id);
};

// фильтрация цен
const getFilteredPrices = (product) => {
  if (!selectedShops.value.length) return product.shop_prices;

  return product.shop_prices.filter((sp) =>
    selectedShops.value.includes(sp.shop_id)
  );
};

// минимальная цена
const getMinPrice = (product) => {
  const prices = getFilteredPrices(product).map((p) => p.price);
  return prices.length ? Math.min(...prices) : Infinity;
};

// фильтрация + сортировка
const filteredProducts = computed(() => {
  let list = products.value
    .map((p) => ({
      ...p,
      shop_prices: getFilteredPrices(p),
    }))
    .filter((p) => p.shop_prices.length > 0);

  list.sort((a, b) =>
    sortAsc.value
      ? getMinPrice(a) - getMinPrice(b)
      : getMinPrice(b) - getMinPrice(a)
  );

  return list;
});

// сортировка
const toggleSort = () => {
  sortAsc.value = !sortAsc.value;
};

// fallback картинки
const onImageError = (e) => {
  e.target.src = placeholder;
};
</script>

<style scoped>
.container {
  max-width: 1100px;
  margin: auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
}

.filters {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  margin-bottom: 20px;
  gap: 10px;
}

.shops-filter label {
  margin-right: 10px;
}

button {
  background: #2ecc71;
  border: none;
  padding: 10px 15px;
  border-radius: 8px;
  color: white;
  cursor: pointer;
}

button:hover {
  background: #27ae60;
}

.loading {
  text-align: center;
  font-size: 20px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 16px;
}

.card {
  background: #f9f9f9;
  padding: 15px;
  border-radius: 12px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.08);
}

.product-image {
  width: 100%;
  height: 150px;
  object-fit: cover;
  border-radius: 10px;
}

.prices {
  margin-top: 10px;
}

.price-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 6px;
}

.shop-icon {
  width: 24px;
  height: 24px;
  border-radius: 50%;
}
</style>