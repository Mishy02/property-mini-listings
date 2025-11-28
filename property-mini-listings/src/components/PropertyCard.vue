<template>
  <div class="property-card" :class="{ unavailable: !property.available }">
    <div class="card-image">
      <img :src="property.image" :alt="property.title" />
      <div v-if="!property.available" class="unavailable-badge">Not Available</div>
      <button 
        @click="$emit('toggle-bookmark', property.id)" 
        class="bookmark-btn"
        :class="{ bookmarked: isBookmarked }"
      >
        ♥
      </button>
    </div>
    
    <div class="card-content">
      <div class="property-header">
        <h3 class="property-title">{{ property.title }}</h3>
        <span class="property-price">R{{ property.price }}/night</span>
      </div>
      
      <div class="property-location">
        📍 {{ property.location }}
      </div>
      
      <div class="property-type">
        {{ property.type }}
      </div>
      
      <div class="property-status" :class="property.available ? 'available' : 'unavailable'">
        {{ property.available ? 'Available' : 'Currently Unavailable' }}
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'PropertyCard',
  props: {
    property: {
      type: Object,
      required: true
    },
    isBookmarked: {
      type: Boolean,
      default: false
    }
  },
  emits: ['toggle-bookmark']
}
</script>

<style scoped>
.property-card {
  background: #001f3f;
  border-radius: 12px;
  overflow: hidden;
  transition: all 0.3s ease;
  border: 2px solid #003366;
  position: relative;
}

.property-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0, 31, 63, 0.3);
  border-color: #66b3ff;
}

.property-card.unavailable {
  opacity: 0.7;
}

.card-image {
  position: relative;
  height: 200px;
  overflow: hidden;
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.property-card:hover .card-image img {
  transform: scale(1.05);
}

.unavailable-badge {
  position: absolute;
  top: 15px;
  right: 15px;
  background: #ff4444;
  color: white;
  padding: 5px 10px;
  border-radius: 4px;
  font-size: 0.8rem;
  font-weight: bold;
}

.bookmark-btn {
  position: absolute;
  top: 15px;
  left: 15px;
  background: rgba(0, 0, 0, 0.7);
  border: none;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  color: white;
  font-size: 1.2rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.bookmark-btn:hover {
  background: rgba(102, 179, 255, 0.9);
  transform: scale(1.1);
}

.bookmark-btn.bookmarked {
  background: #ff4444;
  color: white;
}

.card-content {
  padding: 1.5rem;
}

.property-header {
  display: flex;
  justify-content: between;
  align-items: flex-start;
  margin-bottom: 0.5rem;
}

.property-title {
  font-size: 1.3rem;
  font-weight: 600;
  color: #ffffff;
  flex: 1;
  margin-right: 1rem;
}

.property-price {
  font-size: 1.2rem;
  font-weight: 700;
  color: #66b3ff;
  white-space: nowrap;
}

.property-location {
  color: #66b3ff;
  margin-bottom: 0.5rem;
  font-size: 1rem;
}

.property-type {
  display: inline-block;
  background: #003366;
  color: #66b3ff;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.9rem;
  margin-bottom: 1rem;
}

.property-status {
  font-size: 0.9rem;
  font-weight: 600;
  padding: 8px 12px;
  border-radius: 6px;
  text-align: center;
}

.property-status.available {
  background: rgba(0, 255, 0, 0.1);
  color: #00ff00;
  border: 1px solid #00ff00;
}

.property-status.unavailable {
  background: rgba(255, 68, 68, 0.1);
  color: #ff4444;
  border: 1px solid #ff4444;
}

@media (max-width: 480px) {
  .property-header {
    flex-direction: column;
  }
  
  .property-price {
    margin-top: 0.5rem;
  }
}
</style>