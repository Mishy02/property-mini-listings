<template>
  <div id="app">
    <header class="app-header">
      <div class="container">
        <h1 class="brand">Homes & Beyond</h1>
        <div class="header-stats">
          <span class="total-properties">{{ totalAvailableProperties }} Properties Available</span>
          <span class="total-bookmarks">{{ bookmarkedCount }} Bookmarked</span>
        </div>
      </div>
    </header>

    <main class="main-content">
      <div class="container">
        <SearchSort 
          v-model:searchTerm="searchTerm"
          v-model:sortOrder="sortOrder"
          @toggle-sort="toggleSort"
        />
        
        <div class="properties-grid">
          <PropertyCard
            v-for="property in filteredAndSortedProperties"
            :key="property.id"
            :property="property"
            :is-bookmarked="isBookmarked(property.id)"
            @toggle-bookmark="toggleBookmark"
          />
        </div>
        
        <div v-if="filteredAndSortedProperties.length === 0" class="no-results">
          <h3>No properties found</h3>
          <p>Try adjusting your search criteria</p>
        </div>
      </div>
    </main>
  </div>
</template>

<script>
import PropertyCard from './components/PropertyCard.vue'
import SearchSort from './components/SearchSort.vue'

export default {
  name: 'App',
  components: {
    PropertyCard,
    SearchSort
  },
  data() {
    return {
      searchTerm: '',
      sortOrder: 'low-to-high',
      properties: [
        {
          id: 1,
          title: "Seaside Villa",
          location: "Camps Bay",
          price: 2500,
          type: "Villa",
          image: "https://images.unsplash.com/photo-1613977257363-707ba9348227?w=400",
          available: true
        },
        {
          id: 2,
          title: "City Apartment",
          location: "City Bowl",
          price: 1200,
          type: "Apartment",
          image: "https://images.unsplash.com/photo-1545324418-cc1a3fa10c00?w=400",
          available: true
        },
        {
          id: 3,
          title: "Mountain View House",
          location: "Table Mountain",
          price: 1800,
          type: "House",
          image: "https://images.unsplash.com/photo-1513584684374-8bab748fbf90?w=400",
          available: false
        },
        {
          id: 4,
          title: "Luxury Penthouse",
          location: "Waterfront",
          price: 3500,
          type: "Penthouse",
          image: "https://images.unsplash.com/photo-1502672260266-1c1ef2d93688?w=400",
          available: true
        },
        {
          id: 5,
          title: "Garden Cottage",
          location: "Gardens",
          price: 800,
          type: "Cottage",
          image: "https://images.unsplash.com/photo-1518780664697-55e3ad937233?w=400",
          available: true
        },
        {
          id: 6,
          title: "Beachfront Bungalow",
          location: "Clifton",
          price: 2800,
          type: "Bungalow",
          image: "https://images.unsplash.com/photo-1439066615861-d1af74d74000?w=400",
          available: false
        }
      ],
      bookmarked: []
    }
  },
  computed: {
    filteredAndSortedProperties() {
      let filtered = this.properties.filter(property => {
        const searchLower = this.searchTerm.toLowerCase();
        return (
          property.title.toLowerCase().includes(searchLower) ||
          property.location.toLowerCase().includes(searchLower)
        );
      });

      // Sort by price
      return filtered.sort((a, b) => {
        if (this.sortOrder === 'low-to-high') {
          return a.price - b.price;
        } else {
          return b.price - a.price;
        }
      });
    },
    totalAvailableProperties() {
      return this.properties.filter(p => p.available).length;
    },
    bookmarkedCount() {
      return this.bookmarked.length;
    }
  },
  methods: {
    toggleSort() {
      this.sortOrder = this.sortOrder === 'low-to-high' ? 'high-to-low' : 'low-to-high';
    },
    toggleBookmark(propertyId) {
      const index = this.bookmarked.indexOf(propertyId);
      if (index > -1) {
        this.bookmarked.splice(index, 1);
      } else {
        this.bookmarked.push(propertyId);
      }
      // Save to localStorage (stretch goal)
      localStorage.setItem('bookmarkedProperties', JSON.stringify(this.bookmarked));
    },
    isBookmarked(propertyId) {
      return this.bookmarked.includes(propertyId);
    },
    loadBookmarks() {
      const saved = localStorage.getItem('bookmarkedProperties');
      if (saved) {
        this.bookmarked = JSON.parse(saved);
      }
    }
  },
  mounted() {
    this.loadBookmarks();
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #0a0a0a;
  color: #ffffff;
  line-height: 1.6;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.app-header {
  background: linear-gradient(135deg, #001f3f 0%, #0a0a0a 100%);
  padding: 2rem 0;
  border-bottom: 2px solid #003366;
}

.brand {
  font-size: 2.5rem;
  font-weight: 700;
  color: #ffffff;
  margin-bottom: 0.5rem;
  text-align: center;
}

.header-stats {
  display: flex;
  justify-content: center;
  gap: 2rem;
  font-size: 1.1rem;
  color: #66b3ff;
}

.main-content {
  padding: 2rem 0;
}

.properties-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
  gap: 2rem;
  margin-top: 2rem;
}

.no-results {
  text-align: center;
  padding: 4rem 2rem;
  color: #66b3ff;
}

.no-results h3 {
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
}

@media (max-width: 768px) {
  .properties-grid {
    grid-template-columns: 1fr;
  }
  
  .brand {
    font-size: 2rem;
  }
  
  .header-stats {
    flex-direction: column;
    gap: 0.5rem;
    text-align: center;
  }
}
</style>