<template>
  <div class="search-sort-container">
    <div class="search-box">
      <input
        type="text"
        v-model="localSearchTerm"
        placeholder="Search by title or location..."
        class="search-input"
      />
      <span class="search-icon">🔍</span>
    </div>
    
    <div class="sort-controls">
      <button 
        @click="$emit('toggle-sort')" 
        class="sort-btn"
        :class="{ active: sortOrder === 'high-to-low' }"
      >
        Price: {{ sortOrder === 'low-to-high' ? 'Low to High' : 'High to Low' }}
        <span class="sort-arrow">{{ sortOrder === 'low-to-high' ? '↑' : '↓' }}</span>
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SearchSort',
  props: {
    searchTerm: String,
    sortOrder: String
  },
  emits: ['update:searchTerm', 'update:sortOrder', 'toggle-sort'],
  computed: {
    localSearchTerm: {
      get() {
        return this.searchTerm;
      },
      set(value) {
        this.$emit('update:searchTerm', value);
      }
    }
  }
}
</script>

<style scoped>
.search-sort-container {
  display: flex;
  gap: 1rem;
  align-items: center;
  flex-wrap: wrap;
}

.search-box {
  position: relative;
  flex: 1;
  min-width: 300px;
}

.search-input {
  width: 100%;
  padding: 12px 20px 12px 45px;
  background: #001f3f;
  border: 2px solid #003366;
  border-radius: 8px;
  color: #ffffff;
  font-size: 1rem;
  transition: all 0.3s ease;
}

.search-input:focus {
  outline: none;
  border-color: #66b3ff;
  box-shadow: 0 0 0 3px rgba(102, 179, 255, 0.1);
}

.search-input::placeholder {
  color: #66b3ff;
  opacity: 0.7;
}

.search-icon {
  position: absolute;
  left: 15px;
  top: 50%;
  transform: translateY(-50%);
  color: #66b3ff;
}

.sort-controls {
  display: flex;
  gap: 1rem;
}

.sort-btn {
  padding: 12px 20px;
  background: #001f3f;
  border: 2px solid #003366;
  border-radius: 8px;
  color: #66b3ff;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.sort-btn:hover {
  background: #003366;
  border-color: #66b3ff;
}

.sort-btn.active {
  background: #003366;
  border-color: #66b3ff;
  color: #ffffff;
}

.sort-arrow {
  font-weight: bold;
}

@media (max-width: 768px) {
  .search-sort-container {
    flex-direction: column;
  }
  
  .search-box {
    min-width: 100%;
  }
  
  .sort-btn {
    width: 100%;
    justify-content: center;
  }
}
</style>