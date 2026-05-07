<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Sushi Maps</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <div class="filters">
        <ion-searchbar v-model="searchText" placeholder="Buscar restaurante" />

        <ion-segment v-model="selectedType">
          <ion-segment-button value="Todos">
            <ion-label>Todos</ion-label>
          </ion-segment-button>
          <ion-segment-button value="Sushi">
            <ion-label>Sushi</ion-label>
          </ion-segment-button>
          <ion-segment-button value="Ramen">
            <ion-label>Ramen</ion-label>
          </ion-segment-button>
        </ion-segment>
      </div>

      <div class="form-box">
        <h3>Agregar restaurante</h3>

        <ion-input v-model="newRestaurant.name" label="Nombre" label-placement="floating" fill="outline" />
        <ion-input v-model="newRestaurant.type" label="Tipo" label-placement="floating" fill="outline" />
        <ion-input v-model="newRestaurant.address" label="Dirección" label-placement="floating" fill="outline" />

        <ion-textarea
          v-model="locationText"
          label="Coordenadas o link"
          label-placement="floating"
          fill="outline"
        />

        <ion-button expand="block" color="medium" @click="extractCoordinates">
          Extraer coordenadas
        </ion-button>

        <div class="coords">
          <ion-input v-model="newRestaurant.lat" label="Latitud" fill="outline" />
          <ion-input v-model="newRestaurant.lng" label="Longitud" fill="outline" />
        </div>

        <ion-input v-model="newRestaurant.rating" label="Calificación" fill="outline" />
        <ion-input v-model="newRestaurant.price" label="Precio" fill="outline" />
        <ion-input v-model="newRestaurant.menu" label="Menú (coma)" fill="outline" />

        <ion-button expand="block" @click="addRestaurant">
          Guardar
        </ion-button>
      </div>

      <div id="map"></div>

      <div class="restaurant-list">
        <div
          v-for="restaurant in filteredRestaurants"
          :key="restaurant.id"
          class="restaurant-card"
          @click="focusRestaurant(restaurant)"
        >
          <h3>{{ restaurant.name }}</h3>
          <p>{{ restaurant.type }} · ⭐ {{ restaurant.rating }} · {{ restaurant.price }}</p>
          <p>📍 {{ restaurant.address }}</p>

          <div class="menu">
            <strong>Menú:</strong>
            <span>{{ restaurant.menu.join(', ') }}</span>
          </div>

          <div class="actions" @click.stop>
            <ion-button size="small" @click="openGoogleMaps(restaurant)">
              Maps
            </ion-button>

            <ion-button size="small" color="success" @click="openWaze(restaurant)">
              Waze
            </ion-button>

            <ion-button size="small" color="danger" @click="deleteRestaurant(restaurant.id)">
              Eliminar
            </ion-button>
          </div>
        </div>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { computed, onMounted, ref, watch } from 'vue';
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonSearchbar,
  IonSegment,
  IonSegmentButton,
  IonLabel,
  IonButton,
  IonInput,
  IonTextarea
} from '@ionic/vue';

import L from 'leaflet';
import 'leaflet/dist/leaflet.css';

type Restaurant = {
  id: number;
  name: string;
  type: string;
  rating: number;
  price: string;
  address: string;
  lat: number;
  lng: number;
  menu: string[];
};

const searchText = ref('');
const selectedType = ref('Todos');
const locationText = ref('');

let map: L.Map;
let markers: L.Marker[] = [];

const restaurants = ref<Restaurant[]>([]);

const newRestaurant = ref({
  name: '',
  type: 'Sushi',
  address: '',
  lat: '',
  lng: '',
  rating: '5',
  price: '$$',
  menu: ''
});

const filteredRestaurants = computed(() => {
  return restaurants.value.filter(r =>
    (selectedType.value === 'Todos' || r.type === selectedType.value) &&
    (r.name.toLowerCase().includes(searchText.value.toLowerCase()) ||
     r.address.toLowerCase().includes(searchText.value.toLowerCase()))
  );
});

const extractCoordinates = () => {
  const match = locationText.value.match(/(-?\d+\.\d+)\s*,\s*(-?\d+\.\d+)/);
  if (match) {
    newRestaurant.value.lat = match[1];
    newRestaurant.value.lng = match[2];
  } else {
    alert('No se detectaron coordenadas');
  }
};

const addRestaurant = () => {
  const lat = Number(newRestaurant.value.lat);
  const lng = Number(newRestaurant.value.lng);

  if (!newRestaurant.value.name || isNaN(lat) || isNaN(lng)) return;

  restaurants.value.push({
    id: Date.now(),
    name: newRestaurant.value.name,
    type: newRestaurant.value.type,
    address: newRestaurant.value.address,
    lat,
    lng,
    rating: Number(newRestaurant.value.rating),
    price: newRestaurant.value.price,
    menu: newRestaurant.value.menu.split(',').map(m => m.trim())
  });

  createMarkers();
};

const deleteRestaurant = (id: number) => {
  restaurants.value = restaurants.value.filter(r => r.id !== id);
  createMarkers();
};

const createMarkers = () => {
  markers.forEach(m => m.remove());
  markers = [];

  filteredRestaurants.value.forEach(r => {
    markers.push(L.marker([r.lat, r.lng]).addTo(map).bindPopup(r.name));
  });
};

const focusRestaurant = (r: Restaurant) => {
  map.setView([r.lat, r.lng], 15);
};

const openGoogleMaps = (r: Restaurant) => {
  window.open(`https://www.google.com/maps/dir/?api=1&destination=${r.lat},${r.lng}`, '_blank');
};

const openWaze = (r: Restaurant) => {
  window.open(`https://waze.com/ul?ll=${r.lat},${r.lng}&navigate=yes`, '_blank');
};

watch([searchText, selectedType], createMarkers);

onMounted(() => {
  map = L.map('map').setView([25.6866, -100.3161], 12);

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png')
    .addTo(map);

  setTimeout(() => map.invalidateSize(), 300);
});
</script>