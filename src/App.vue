<template>
  <div id="app">
    <header class="app-header">
      <h1>🛒 Boutique en ligne</h1>
    </header>

    <main class="app-layout">
      <ProductList
        :products="products"
        @add-to-cart="ajoutezPanier"
      />

      <Cart
        :cart-items="cartItems"
        @increase-qty="augprod"
        @decrease-qty="dimprod"
        @remove-item="supprod"
      >
        <template #empty>
          <p class="cart-empty">🛒 Votre panier est vide.</p>
        </template>
      </Cart>
    </main>
  </div>
</template>

<script>
import ProductList from './components/ProductList.vue'
import Cart from './components/Cart.vue'

export default {
  name: 'App',
  components: { ProductList, Cart },

  data() {
    return {
      products: [
        { id: 1, name: 'Casque audio',      price: 25.000, stock: 5, image: 'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=400&q=80' },
        { id: 2, name: 'Clavier mécanique', price: 15.000, stock: 3, image: 'https://images.unsplash.com/photo-1587829741301-dc798b83add3?w=400&q=80' },
        { id: 3, name: 'Souris sans fil',   price: 34.500, stock: 8, image: 'https://images.unsplash.com/photo-1527864550417-7fd91fc51a46?w=400&q=80' },
        { id: 4, name: 'Webcam HD',         price: 49.000, stock: 2, image: 'https://images.unsplash.com/photo-1611532736597-de2d4265fba3?w=400&q=80' },
      ],
      cartItems: [],
    }
  },

  methods: {
    ajoutezPanier(productId) {
      const product = this.products.find(p => p.id === productId)
      if (!product || product.stock === 0) return
      product.stock--
      const existing = this.cartItems.find(i => i.id === productId)
      if (existing) {
        existing.qty++
      } else {
        this.cartItems.push({ id: product.id, name: product.name, price: product.price, qty: 1 })
      }
    },

    augprod(productId) {
      const product = this.products.find(p => p.id === productId)
      const item = this.cartItems.find(i => i.id === productId)
      if (!product || !item || product.stock === 0) return
      product.stock--
      item.qty++
    },

    dimprod(productId) {
      const item = this.cartItems.find(i => i.id === productId)
      if (!item) return
      if (item.qty <= 1) {
        this.supprod(productId)
      } else {
        item.qty--
        const product = this.products.find(p => p.id === productId)
        if (product) product.stock++
      }
    },

    supprod(productId) {
      const item = this.cartItems.find(i => i.id === productId)
      const product = this.products.find(p => p.id === productId)
      if (!item) return
      if (product) product.stock += item.qty
      this.cartItems = this.cartItems.filter(i => i.id !== productId)
    },
  },

}
</script>

<style>
* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: 'Segoe UI', sans-serif;
  background: #f4f6f9;
  color: #1a1a2e;
}

#app {
  max-width: 1100px;
  margin: 0 auto;
  padding: 1.5rem 1rem;
}

.app-header { margin-bottom: 1.5rem; }
.app-header h1 { font-size: 1.6rem; font-weight: 700; }

.app-layout {
  display: grid;
  grid-template-columns: 1fr 340px;
  gap: 1.5rem;
  align-items: start;
}

@media (max-width: 768px) {
  .app-layout { grid-template-columns: 1fr; }
}
</style>