<template>
  <IonPage>
    <IonHeader class="header-clean">
      <IonToolbar>
        <IonTitle class="app-title">
          <i class="ri-footprint-fill footprint"></i> Crypto Track
        </IonTitle>
      </IonToolbar>
    </IonHeader>

    <IonContent class="ion-padding-horizontal content-bg">
      <!-- Baris judul Daftar + waktu update -->
      <div class="list-head">
        <div class="list-head-left">
          <i class="ri-list-check list-icon"></i>
          <span class="list-title">Daftar</span>
        </div>
        <span class="updated-text">Updated : {{ updatedTime }}</span>
      </div>

      <!-- Loading -->
      <div v-if="loading" class="state-center">
        <IonSpinner name="crescent"></IonSpinner>
        <p>Memuat data...</p>
      </div>

      <!-- Error -->
      <div v-else-if="error" class="state-center">
        <p class="error-text">{{ error }}</p>
        <IonButton size="small" @click="fetchData">Coba Lagi</IonButton>
      </div>

      <!-- Daftar coin -->
      <IonList v-else lines="none" class="coin-list">
        <div v-for="coin in coins" :key="coin.id" class="coin-row">
          <!-- Kolom kiri: rank + symbol badge -->
          <div class="col-rank">
            <span class="rank-label">Rank</span>
            <span class="rank-number">{{ coin.rank }}</span>
            <span class="symbol-badge">{{ coin.symbol }}</span>
          </div>

          <!-- Kolom tengah: name + symbol -->
          <div class="col-name">
            <span class="coin-name">{{ coin.name }}</span>
            <span class="coin-symbol">{{ coin.symbol }}</span>
          </div>

          <!-- Kolom kanan: harga + perubahan -->
          <div class="col-price">
            <span class="usd-label">USD</span>
            <span class="price-value">${{ formatPrice(coin.price_usd) }}</span>
            <span
              class="change-badge"
              :class="{ negative: Number(coin.percent_change_24h) < 0 }"
            >
              <i
                :class="Number(coin.percent_change_24h) >= 0 ? 'ri-arrow-up-s-fill' : 'ri-arrow-down-s-fill'"
              ></i>
              {{ coin.percent_change_24h }}%
            </span>
          </div>
        </div>
      </IonList>

      <!-- Tombol refresh melayang -->
      <IonFab vertical="bottom" horizontal="end" slot="fixed">
        <IonFabButton class="refresh-fab" @click="fetchData">
          <i class="ri-refresh-line refresh-icon" :class="{ spinning: loading }"></i>
        </IonFabButton>
      </IonFab>
    </IonContent>
  </IonPage>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonList,
  IonButton,
  IonSpinner,
  IonFab,
  IonFabButton,
} from '@ionic/vue';

interface Coin {
  id: string;
  rank: number;
  name: string;
  symbol: string;
  price_usd: string;
  percent_change_24h: string;
}

const coins = ref<Coin[]>([]);
const loading = ref(true);
const error = ref('');
const updatedTime = ref('');

const formatPrice = (price: string): string => {
  const num = Number(price);
  if (isNaN(num)) return price;
  // Tampilkan dengan pemisah ribuan dan 2 angka desimal
  return num.toLocaleString('en-US', {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2,
  });
};

const setUpdatedTime = () => {
  const now = new Date();
  const pad = (n: number) => n.toString().padStart(2, '0');
  updatedTime.value = `${pad(now.getHours())} : ${pad(now.getMinutes())} : ${pad(now.getSeconds())}`;
};

const fetchData = async () => {
  loading.value = true;
  error.value = '';
  try {
    const response = await fetch('https://api.coinlore.net/api/tickers/');
    if (!response.ok) throw new Error('Gagal mengambil data');
    const result = await response.json();
    coins.value = result.data;
    setUpdatedTime();
  } catch (e) {
    error.value = 'Tidak dapat memuat data. Periksa koneksi internet Anda.';
    console.error(e);
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  fetchData();
});
</script>

<style scoped>
/* Terapkan Outfit ke seluruh halaman */
ion-page,
.content-bg,
.app-title,
.coin-row,
.list-head {
  font-family: 'Outfit', sans-serif;
}

.content-bg {
  --background: #ffffff;
  font-family: 'Outfit', sans-serif;
}

.header-clean {
  box-shadow: none;
}

.header-clean ion-toolbar {
  --background: #ffffff;
  --border-width: 0 0 0 0;
  --border-color: #ecebeb;
}

.app-title {
  font-weight: bold;
  font-size: 16px;
  color: #1a1a1a;
  text-align: center;
}

.footprint {
  color: #2dd4a7;
}

/* Baris judul Daftar */
.list-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 18px 4px 0;
}

.list-head-left {
  display: flex;
  align-items: center;
  gap: 8px;
}

.list-icon {
  color: #2dd4a7;
  font-size: 1.2rem;
}

.list-title {
  font-weight: bold;
  font-size: 13px;
  color: #1a1a1a;
}

.updated-text {
  color: #9aa0a6;
  font-size: 10px;
}

/* List */
.coin-list {
  background: transparent;
}

.coin-row {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  padding: 16px 4px;
  border-bottom: 1px solid #efefef;
}

/* Kolom rank */
.col-rank {
  display: flex;
  flex-direction: column;
  /* align-items: flex-start; */
  min-width: 56px;
  text-align: center !important;
}

.rank-label {
  color: #9aa0a6;
  font-size: 10px;
}

.rank-number {
  font-weight: bold;
  font-size: 16px;
  color: #1a1a1a;
  /* line-height: 1.1; */
}

.symbol-badge {
  margin-top: 6px;
  background: #eef2ff;
  color: #6b7cff;
  font-size: 10px;
  font-weight: 600;
  padding: 3px 10px;
  border-radius: 20px;
}

/* Kolom nama */
.col-name {
  display: flex;
  flex-direction: column;
  flex: 1;
  padding-left: 18px;
  padding-top: 10px
}

.coin-name {
  font-weight: var(--border-color);
  font-size: 16px;
  color: #1a1a1a;
}

.coin-symbol {
  color: #9aa0a6;
  font-size: 10px;
  margin-top: 2px;
}

/* Kolom harga */
.col-price {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
}

.usd-label {
  color: #9aa0a6;
  font-size: 10px;
}

.price-value {
  font-weight: bold;
  font-size: 13px;
  color: #1a1a1a;
  margin-top: 2px;
}

.change-badge {
  margin-top: 6px;
  background: #d8f6ea;
  color: #1aab78;
  font-size: 10px;
  font-weight: 700;
  padding: 3px 10px;
  border-radius: 8px;
  display: inline-flex;
  align-items: center;
  gap: 2px;
}

.change-badge.negative {
  background: #fde8e8;
  color: #e53935;
}

/* FAB refresh */
.refresh-fab {
  --background: #1a1a1a;
  --background-activated: #000000;
  --color: #ffffff;
}

.refresh-icon {
  font-size: 1.5rem;
  color: #ffffff;
}

.refresh-icon.spinning {
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

/* State loading / error */
.state-center {
  text-align: center;
  margin-top: 40px;
  color: #555;
}

.error-text {
  color: #e53935;
}
</style>