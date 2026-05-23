<script setup>
import { ref, computed, onMounted } from 'vue'
import {
  ShoppingBag,
  Search,
  Heart,
  Trash2,
  Plus,
  Minus,
  Check,
  ArrowRight,
  ArrowLeft,
  Info,
  ChevronRight,
  Sun,
  Moon,
  Sparkles,
  QrCode,
  CreditCard,
  Wallet,
  Receipt,
  Download,
  Printer,
  X,
  Share2
} from '@lucide/vue'

// ==========================================
// STATE MANAGEMENT & CONFIGS
// ==========================================

const activeTheme = ref('theme-luxury') // default theme: Obsidian Gold
const currentPage = ref('shop') // 'shop' | 'quiz' | 'checkout' | 'receipt'
const showCartDrawer = ref(false)
const showWishlistDrawer = ref(false)

// Toast Notifications State
const toasts = ref([])
const addToast = (message) => {
  const id = Date.now()
  toasts.value.push({ id, message })
  setTimeout(() => {
    toasts.value = toasts.value.filter(t => t.id !== id)
  }, 3000)
}

// Share Page helper
const shareStore = () => {
  addToast('Link toko berhasil disalin ke papan klip!')
}

// Toggle Theme
const toggleTheme = () => {
  if (activeTheme.value === 'theme-luxury') {
    activeTheme.value = 'theme-warm'
    addToast('Beralih ke tema Warm Ivory Light ✨')
  } else {
    activeTheme.value = 'theme-luxury'
    addToast('Beralih ke tema Luxury Obsidian Dark 🌌')
  }
}

// 6 Premium Heritage Batik Products
const products = ref([
  {
    id: 1,
    title: 'Ksatria Solo Blazer',
    category: 'pria',
    technique: 'Batik Tulis',
    motif: 'Sogogan Solo',
    description: 'Blazer mewah eksklusif pria yang memadukan keanggunan motif Sogogan Solo klasik dengan potongan slim-fit modern. Dibuat dengan metode tulis tangan 100% menggunakan bahan sutra ATBM (Alat Tenun Bukan Mesin) berlapis trikot premium untuk wibawa maksimal.',
    price: 1850000,
    originalPrice: 2200000,
    rating: 4.9,
    reviews: 48,
    stock: 4,
    sizes: ['M', 'L', 'XL'],
    image: 'https://images.unsplash.com/photo-1617137968427-85924c800a22?q=80&w=600&auto=format&fit=crop',
    badge: 'Exclusive',
    popularity: 98
  },
  {
    id: 2,
    title: 'Prameswari Silk Dress',
    category: 'wanita',
    technique: 'Batik Tulis',
    motif: 'Sekar Jagad',
    description: 'Gaun malam sutra premium dengan motif Sekar Jagad yang melambangkan keanekaragaman dan keindahan dunia. Kehalusan sutra premium dipadukan dengan aksen emas canting manual. Dilengkapi detail drapery anggun yang memberikan impresi ningrat yang berkelas.',
    price: 2450000,
    originalPrice: 2850000,
    rating: 5.0,
    reviews: 62,
    stock: 2,
    sizes: ['S', 'M', 'L'],
    image: 'https://images.unsplash.com/photo-1595777457583-95e059d581b8?q=80&w=600&auto=format&fit=crop',
    badge: 'Limited Edition',
    popularity: 95
  },
  {
    id: 3,
    title: 'Parang Rusak Heritage Shawl',
    category: 'kain',
    technique: 'Batik Tulis',
    motif: 'Parang Rusak Barong',
    description: 'Selendang sutra eksklusif bermotif Parang Rusak Barong, motif yang dahulu hanya boleh dikenakan oleh para raja dan keluarga kerajaan. Dibuat secara teliti selama 3 bulan oleh pembatik maestro kami di Yogyakarta menggunakan sutra satin premium.',
    price: 1200000,
    originalPrice: 1200000,
    rating: 4.8,
    reviews: 34,
    stock: 7,
    sizes: ['All Size'],
    image: 'https://images.unsplash.com/photo-1584917865442-de89df76afd3?q=80&w=600&auto=format&fit=crop',
    badge: 'New Season',
    popularity: 88
  },
  {
    id: 4,
    title: 'Sekar Jagad Modern Shirt',
    category: 'pria',
    technique: 'Batik Cap',
    motif: 'Mega Mendung & Parang',
    description: 'Kemeja semi-formal katun primissima super dengan kombinasi motif Mega Mendung yang tenang dan Parang yang dinamis. Dibuat dengan teknik cap tradisional yang presisi, menghasilkan perpaduan kontemporer yang sangat cocok untuk eksekutif muda aktif.',
    price: 750000,
    originalPrice: 850000,
    rating: 4.7,
    reviews: 112,
    stock: 12,
    sizes: ['M', 'L', 'XL', 'XXL'],
    image: 'https://images.unsplash.com/photo-1602810318383-e386cc2a3ccf?q=80&w=600&auto=format&fit=crop',
    badge: 'Best Seller',
    popularity: 92
  },
  {
    id: 5,
    title: 'Mega Mendung Indigo Kimono',
    category: 'wanita',
    technique: 'Batik Kombinasi',
    motif: 'Mega Mendung Cirebon',
    description: 'Kimono outer wanita bernuansa indigo alami dengan motif awan Mega Mendung khas Cirebon. Memadukan keanggunan siluet Jepang dengan motif kebanggaan Nusantara. Menggunakan pewarna alam ramah lingkungan dari tanaman Indigofera.',
    price: 950000,
    originalPrice: 1100000,
    rating: 4.9,
    reviews: 57,
    stock: 5,
    sizes: ['S', 'M', 'L', 'XL'],
    image: 'https://images.unsplash.com/photo-1539008885759-e38827e6e44b?q=80&w=600&auto=format&fit=crop',
    badge: 'Exclusive',
    popularity: 84
  },
  {
    id: 6,
    title: 'Wirasat Noble Brocade',
    category: 'aksesoris',
    technique: 'Batik Cap',
    motif: 'Wirasat Sidomukti',
    description: 'Aksesoris tas genggam formal premium berlapis motif Wirasat Sidomukti yang bermakna doa kemakmuran dan petunjuk hidup. Paduan bahan brokat emas premium dengan kulit sapi asli bagian dalam. Memberikan sentuhan etnik mewah pada penampilan gaun pesta Anda.',
    price: 1350000,
    originalPrice: 1500000,
    rating: 4.9,
    reviews: 19,
    stock: 3,
    sizes: ['Standard'],
    image: 'https://images.unsplash.com/photo-1544816155-12df9643f363?q=80&w=600&auto=format&fit=crop',
    badge: 'Limited Edition',
    popularity: 76
  }
])

// Showcase Slider index
const heroShowcaseIndex = ref(0)
const nextShowcase = () => {
  heroShowcaseIndex.value = (heroShowcaseIndex.value + 1) % products.value.slice(0, 3).length
}
const prevShowcase = () => {
  const len = products.value.slice(0, 3).length
  heroShowcaseIndex.value = (heroShowcaseIndex.value - 1 + len) % len
}

// Selected Showcase Product
const currentShowcaseProduct = computed(() => {
  return products.value[heroShowcaseIndex.value]
})

// ==========================================
// SEARCH, FILTER, SORT LOGIC
// ==========================================

const searchQuery = ref('')
const selectedCategory = ref('all')
const sortBy = ref('popular')
const selectedTechnique = ref('all')

const filteredProducts = computed(() => {
  return products.value.filter(product => {
    const matchSearch = product.title.toLowerCase().includes(searchQuery.value.toLowerCase()) || 
                        product.description.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
                        product.motif.toLowerCase().includes(searchQuery.value.toLowerCase())
    
    const matchCategory = selectedCategory.value === 'all' || product.category === selectedCategory.value
    const matchTechnique = selectedTechnique.value === 'all' || product.technique === selectedTechnique.value
    
    return matchSearch && matchCategory && matchTechnique
  }).sort((a, b) => {
    if (sortBy.value === 'popular') return b.popularity - a.popularity
    if (sortBy.value === 'price-low') return a.price - b.price
    if (sortBy.value === 'price-high') return b.price - a.price
    if (sortBy.value === 'rating') return b.rating - a.rating
    return 0
  })
})

// ==========================================
// WISHLIST LOGIC (FAVORITES)
// ==========================================

const wishlist = ref([])

const toggleWishlist = (product) => {
  const index = wishlist.value.findIndex(item => item.id === product.id)
  if (index === -1) {
    wishlist.value.push(product)
    addToast(`"${product.title}" ditambahkan ke Favorit ❤️`)
  } else {
    wishlist.value.splice(index, 1)
    addToast(`"${product.title}" dihapus dari Favorit 💔`)
  }
}

const isInWishlist = (productId) => {
  return wishlist.value.some(item => item.id === productId)
}

const removeWishlistItem = (id) => {
  wishlist.value = wishlist.value.filter(item => item.id !== id)
}

// ==========================================
// CART LOGIC
// ==========================================

const cart = ref([])

const addToCart = (product, size) => {
  const finalSize = size || product.sizes[0]
  
  // Check if item already exists in cart with same size
  const existingIndex = cart.value.findIndex(
    item => item.product.id === product.id && item.selectedSize === finalSize
  )

  if (existingIndex !== -1) {
    if (cart.value[existingIndex].quantity >= product.stock) {
      addToast(`Maaf, stok untuk ukuran ${finalSize} telah mencapai batas maksimum!`)
      return
    }
    cart.value[existingIndex].quantity++
  } else {
    cart.value.push({
      product,
      quantity: 1,
      selectedSize: finalSize
    })
  }

  addToast(`"${product.title}" (${finalSize}) berhasil dimasukkan ke Keranjang 🛒`)
}

const removeFromCart = (index) => {
  const item = cart.value[index]
  cart.value.splice(index, 1)
  addToast(`"${item.product.title}" dihapus dari Keranjang`)
}

const updateCartQty = (index, delta) => {
  const item = cart.value[index]
  const newQty = item.quantity + delta
  
  if (newQty <= 0) {
    removeFromCart(index)
  } else if (newQty > item.product.stock) {
    addToast(`Maaf, stok hanya tersedia ${item.product.stock} pcs!`)
  } else {
    item.quantity = newQty
  }
}

// Cart Calculations
const cartSubtotal = computed(() => {
  return cart.value.reduce((sum, item) => sum + (item.product.price * item.quantity), 0)
})

// Promo Discount Logic
const promoCode = ref('')
const activeDiscount = ref(0) // percentage
const appliedVoucher = ref('')

const applyPromo = () => {
  const code = promoCode.value.toUpperCase().trim()
  if (code === 'NINGRAT10') {
    activeDiscount.value = 10
    appliedVoucher.value = 'NINGRAT10 (10% OFF)'
    addToast('Voucher NINGRAT10 berhasil diterapkan! Potongan 10% 🎫')
  } else if (code === 'HERITAGE20') {
    if (cartSubtotal.value >= 1500000) {
      activeDiscount.value = 20
      appliedVoucher.value = 'HERITAGE20 (20% OFF)'
      addToast('Voucher HERITAGE20 berhasil diterapkan! Potongan 20% 🎫')
    } else {
      addToast('Voucher HERITAGE20 hanya berlaku untuk pembelian minimal Rp 1.500.000!')
    }
  } else {
    addToast('Kode voucher tidak valid atau kedaluwarsa!')
  }
  promoCode.value = ''
}

const removePromo = () => {
  activeDiscount.value = 0
  appliedVoucher.value = ''
  addToast('Voucher dibatalkan')
}

// Free Express Shipping Meter
const freeShippingThreshold = 2000000
const shippingProgress = computed(() => {
  const pct = (cartSubtotal.value / freeShippingThreshold) * 100
  return Math.min(pct, 100)
})
const neededForFreeShipping = computed(() => {
  return Math.max(freeShippingThreshold - cartSubtotal.value, 0)
})

const cartDiscountValue = computed(() => {
  return Math.round((cartSubtotal.value * activeDiscount.value) / 100)
})

const shippingFee = computed(() => {
  if (cartSubtotal.value === 0) return 0
  return cartSubtotal.value >= freeShippingThreshold ? 0 : 50000
})

const cartTotal = computed(() => {
  return cartSubtotal.value - cartDiscountValue.value + shippingFee.value
})

const totalItemsInCart = computed(() => {
  return cart.value.reduce((sum, item) => sum + item.quantity, 0)
})

// ==========================================
// HERITAGE QUIZ LOGIC
// ==========================================

const quizStep = ref(1) // 1: Intro, 2: Q1, 3: Q2, 4: Q3, 5: Result
const quizAnswers = ref({
  occasion: '',
  personality: '',
  color: ''
})

const quizQuestions = [
  {
    id: 'occasion',
    title: '1. Acara utama apa yang ingin Anda hadiri?',
    options: [
      { key: 'formal', text: 'Pesta Pernikahan Formal / Upacara Agung', value: 'royal' },
      { key: 'work', text: 'Pertemuan Bisnis / Kerja Eksekutif', value: 'professional' },
      { key: 'casual', text: 'Pertemuan Santai / Hangout Akhir Pekan', value: 'casual' }
    ]
  },
  {
    id: 'personality',
    title: '2. Karakter atau wibawa apa yang paling mewakili diri Anda?',
    options: [
      { key: 'royal', text: 'Anggun, Berkarakter & Penuh Wibawa Ningrat', value: 'royal' },
      { key: 'modern', text: 'Sederhana, Modern & Profesional Minimalis', value: 'professional' },
      { key: 'expressive', text: 'Ekspresif, Ceria & Kreatif Unik', value: 'creative' }
    ]
  },
  {
    id: 'color',
    title: '3. Nuansa warna utama apa yang paling Anda sukai?',
    options: [
      { key: 'dark', text: 'Emas Ningrat & Hitam Obsidian Mewah', value: 'royal' },
      { key: 'indigo', text: 'Biru Indigo & Putih Gading Tenang', value: 'professional' },
      { key: 'warm', text: 'Cokelat Klasik & Terakota Tanah Air', value: 'creative' }
    ]
  }
]

const startQuiz = () => {
  quizStep.value = 2
  quizAnswers.value = { occasion: '', personality: '', color: '' }
}

const selectQuizOption = (key, val) => {
  quizAnswers.value[key] = val
  if (quizStep.value < 4) {
    quizStep.value++
  } else {
    calculateQuizResult()
  }
}

const quizRecommendedProduct = ref(null)

const calculateQuizResult = () => {
  // Simple heuristic recommendation
  const ans = quizAnswers.value
  
  if (ans.occasion === 'royal' || ans.personality === 'royal' || ans.color === 'royal') {
    // Recommend Prameswari (id 2) or Ksatria Solo (id 1)
    quizRecommendedProduct.value = products.value.find(p => p.id === 2)
  } else if (ans.occasion === 'professional' || ans.personality === 'professional' || ans.color === 'professional') {
    // Recommend Ksatria Solo Blazer (id 1) or Sekar Jagad Modern Shirt (id 4)
    quizRecommendedProduct.value = products.value.find(p => p.id === 1)
  } else {
    // Recommend Mega Mendung Indigo Kimono (id 5) or Wirasat Noble (id 6)
    quizRecommendedProduct.value = products.value.find(p => p.id === 5)
  }
  
  quizStep.value = 5
  addToast('Rekomendasi motif Anda berhasil dihitung! 🧬')
}

const addQuizRecommendedToCart = () => {
  addToCart(quizRecommendedProduct.value)
  currentPage.value = 'shop'
  addToast('Produk rekomendasi berhasil dimasukkan ke keranjang!')
}

// ==========================================
// DETAILS MODAL LOGIC
// ==========================================

const selectedProduct = ref(null)
const tempSelectedSize = ref('')

const openDetailModal = (product) => {
  selectedProduct.value = product
  tempSelectedSize.value = product.sizes[0]
}

const closeDetailModal = () => {
  selectedProduct.value = null
}

const selectTempSize = (size) => {
  tempSelectedSize.value = size
}

const addModalProductToCart = () => {
  addToCart(selectedProduct.value, tempSelectedSize.value)
  closeDetailModal()
}

// ==========================================
// CHECKOUT & RECEIPT LOGIC
// ==========================================

const checkoutForm = ref({
  name: '',
  email: '',
  phone: '',
  address: '',
  paymentMethod: 'qris' // 'qris' | 'transfer' | 'cod'
})

const qrisCountdown = ref(180) // 3 minutes in seconds
let qrisInterval = null

const startQRISCountdown = () => {
  qrisCountdown.value = 180
  if (qrisInterval) clearInterval(qrisInterval)
  qrisInterval = setInterval(() => {
    if (qrisCountdown.value > 0) {
      qrisCountdown.value--
    } else {
      clearInterval(qrisInterval)
      addToast('Masa berlaku QRIS habis, silakan coba lagi!')
    }
  }, 1000)
}

const formatTimer = (seconds) => {
  const mins = Math.floor(seconds / 60)
  const secs = seconds % 60
  return `${mins}:${secs.toString().padStart(2, '0')}`
}

const changePaymentMethod = (method) => {
  checkoutForm.value.paymentMethod = method
  if (method === 'qris') {
    startQRISCountdown()
  } else {
    if (qrisInterval) clearInterval(qrisInterval)
  }
}

const goToCheckout = () => {
  if (cart.value.length === 0) {
    addToast('Keranjang Anda kosong! Silakan berbelanja terlebih dahulu.')
    return
  }
  currentPage.value = 'checkout'
  showCartDrawer.value = false
  if (checkoutForm.value.paymentMethod === 'qris') {
    startQRISCountdown()
  }
}

const activeInvoice = ref(null)

const processCheckout = () => {
  const form = checkoutForm.value
  if (!form.name || !form.email || !form.phone || !form.address) {
    addToast('Silakan lengkapi seluruh data pengiriman Anda!')
    return
  }

  // Create simulated transaction invoice
  activeInvoice.value = {
    invoiceNo: `NB-${Date.now().toString().slice(-6)}`,
    date: new Date().toLocaleDateString('id-ID', {
      day: 'numeric',
      month: 'long',
      year: 'numeric',
      hour: '2-digit',
      minute: '2-digit'
    }),
    customer: { ...form },
    items: [...cart.value],
    subtotal: cartSubtotal.value,
    discount: cartDiscountValue.value,
    shipping: shippingFee.value,
    total: cartTotal.value,
    voucher: appliedVoucher.value || '-'
  }

  // Deduct stock simulation
  cart.value.forEach(item => {
    const prod = products.value.find(p => p.id === item.product.id)
    if (prod) {
      prod.stock = Math.max(prod.stock - item.quantity, 0)
    }
  })

  // Reset cart
  cart.value = []
  activeDiscount.value = 0
  appliedVoucher.value = ''
  
  if (qrisInterval) clearInterval(qrisInterval)

  currentPage.value = 'receipt'
  addToast('Pembayaran Berhasil! Terimakasih telah melestarikan budaya Nusantara. 🎉')
}

// Print invoice handler
const printInvoice = () => {
  window.print()
}

// Helper to format currency
const formatCurrency = (value) => {
  return new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR',
    minimumFractionDigits: 0,
    maximumFractionDigits: 0
  }).format(value)
}

// Back to shop handler
const backToShop = () => {
  currentPage.value = 'shop'
  activeInvoice.value = null
}
</script>

<template>
  <div :class="[activeTheme, 'theme-transition']" id="app">
    <!-- Heritage Border -->
    <div class="heritage-divider"></div>

    <!-- Toast Notifications -->
    <div class="toast-container">
      <div v-for="toast in toasts" :key="toast.id" class="toast">
        <Sparkles class="logo-icon" size="18" />
        <span>{{ toast.message }}</span>
      </div>
    </div>

    <!-- Navigation Header -->
    <nav class="navbar" id="main-navbar">
      <div class="container nav-container">
        <a href="#" class="logo" @click.prevent="backToShop" id="brand-logo">
          <span class="logo-icon">⚜️</span>
          <span class="logo-text">NINGRAT<span>BATIK</span></span>
        </a>

        <ul class="nav-links">
          <li><a href="#" :class="['nav-link', { active: currentPage === 'shop' }]" @click.prevent="backToShop">Koleksi</a></li>
          <li><a href="#" :class="['nav-link', { active: currentPage === 'quiz' }]" @click.prevent="currentPage = 'quiz'">Heritage Quiz</a></li>
          <li><a href="#" class="nav-link" @click.prevent="showWishlistDrawer = true">Favorit</a></li>
          <li><a href="#footer" class="nav-link">Hubungi Kami</a></li>
        </ul>

        <div class="nav-actions">
          <!-- Theme Toggle -->
          <button class="icon-btn theme-toggle-btn" @click="toggleTheme" title="Ganti Tema" id="theme-toggle">
            <Sun v-if="activeTheme === 'theme-luxury'" size="18" />
            <Moon v-else size="18" />
          </button>

          <!-- Wishlist Toggle -->
          <button class="icon-btn" @click="showWishlistDrawer = true" title="Favorit Saya" id="wishlist-btn">
            <Heart size="18" />
            <span v-if="wishlist.length > 0" class="badge">{{ wishlist.length }}</span>
          </button>

          <!-- Cart Toggle -->
          <button class="icon-btn" @click="showCartDrawer = true" title="Keranjang Belanja" id="cart-btn">
            <ShoppingBag size="18" />
            <span v-if="totalItemsInCart > 0" class="badge">{{ totalItemsInCart }}</span>
          </button>
        </div>
      </div>
    </nav>

    <!-- Main Page Contents -->
    <main style="flex-grow: 1;">
      <!-- ==========================================
           PAGE 1: PRODUCT CATALOG & SHOP
           ========================================== -->
      <div v-if="currentPage === 'shop'">
        <!-- Premium Hero Section -->
        <header class="hero">
          <div class="container hero-grid">
            <div class="hero-content">
              <div class="hero-subtitle">
                <span>Warisan Luhur Nusantara</span>
              </div>
              <h1 class="hero-title">Keanggunan Tradisi,<br>Sentuhan <span>Modernitas</span></h1>
              <p class="hero-desc">
                Ningrat Batik mempersembahkan mahakarya batik tulis canting tradisional buatan para maestro pembatik Jawa. Kami mengawinkan kekayaan ornamen filosofis nusantara dengan siluet mode modern kelas dunia.
              </p>
              <div class="hero-actions">
                <a href="#koleksi-utama" class="btn btn-primary">
                  <span>Jelajahi Koleksi</span>
                  <ArrowRight size="16" />
                </a>
                <button class="btn btn-secondary" @click="currentPage = 'quiz'">
                  <Sparkles size="16" style="color: var(--accent-gold);" />
                  <span>Panduan Heritage Quiz</span>
                </button>
              </div>

              <!-- Hero Stats Floating -->
              <div class="hero-stats">
                <div class="stat-item">
                  <h3>100%</h3>
                  <p>Handmade Tulis & Cap</p>
                </div>
                <div class="stat-item">
                  <h3>Sutra</h3>
                  <p>ATBM Premium Pilihan</p>
                </div>
                <div class="stat-item">
                  <h3>Filosofi</h3>
                  <p>Makna Luhur Setiap Motif</p>
                </div>
              </div>
            </div>

            <!-- Showcase interactive item with rotation -->
            <div class="hero-showcase">
              <div class="heritage-decor-left"></div>
              <div class="showcase-frame">
                <img :src="currentShowcaseProduct.image" :alt="currentShowcaseProduct.title" class="showcase-img" />
                <div class="showcase-card">
                  <span class="recommend-badge">{{ currentShowcaseProduct.technique }}</span>
                  <h4>{{ currentShowcaseProduct.title }}</h4>
                  <p>{{ formatCurrency(currentShowcaseProduct.price) }}</p>
                  <button class="btn btn-primary" style="padding: 8px 16px; font-size: 12px; margin-top: 12px; border-radius: var(--border-radius-sm);" @click="openDetailModal(currentShowcaseProduct)">
                    <span>Lihat Detail</span>
                  </button>
                </div>
              </div>
              
              <div class="showcase-controls">
                <button class="icon-btn" @click="prevShowcase" style="background-color: var(--bg-card);"><ArrowLeft size="16" /></button>
                <button class="icon-btn" @click="nextShowcase" style="background-color: var(--bg-card);"><ArrowRight size="16" /></button>
              </div>
            </div>
          </div>
        </header>

        <!-- Shop Controls & Filter System -->
        <section class="shop-controls" id="koleksi-utama">
          <div class="container shop-controls-grid">
            <!-- Search bar -->
            <div class="search-bar">
              <Search class="search-icon" size="18" />
              <input 
                type="text" 
                v-model="searchQuery" 
                placeholder="Cari motif luhur (sutra, tulis, solo...)" 
                class="search-input"
                id="search-products"
              />
            </div>

            <!-- Categories Horizontal scrolling list -->
            <div class="categories-container">
              <button 
                :class="['category-btn', { active: selectedCategory === 'all' }]"
                @click="selectedCategory = 'all'"
              >
                Semua Koleksi
              </button>
              <button 
                :class="['category-btn', { active: selectedCategory === 'pria' }]"
                @click="selectedCategory = 'pria'"
              >
                Busana Pria
              </button>
              <button 
                :class="['category-btn', { active: selectedCategory === 'wanita' }]"
                @click="selectedCategory = 'wanita'"
              >
                Busana Wanita
              </button>
              <button 
                :class="['category-btn', { active: selectedCategory === 'kain' }]"
                @click="selectedCategory = 'kain'"
              >
                Selendang & Sutra
              </button>
              <button 
                :class="['category-btn', { active: selectedCategory === 'aksesoris' }]"
                @click="selectedCategory = 'aksesoris'"
              >
                Aksesoris Luhur
              </button>
            </div>

            <!-- Action buttons: Sorting & Technique filters -->
            <div class="filter-actions">
              <select v-model="selectedTechnique" class="select-custom" id="technique-filter">
                <option value="all">Semua Metode</option>
                <option value="Batik Tulis">Batik Tulis Tangan</option>
                <option value="Batik Cap">Batik Cap Tradisional</option>
                <option value="Batik Kombinasi">Batik Kombinasi</option>
              </select>

              <select v-model="sortBy" class="select-custom" id="sort-filter">
                <option value="popular">Terpopuler</option>
                <option value="price-low">Harga: Rendah ke Tinggi</option>
                <option value="price-high">Harga: Tinggi ke Rendah</option>
                <option value="rating">Rating Tertinggi</option>
              </select>
            </div>
          </div>
        </section>

        <!-- Product Cards Grid -->
        <section class="products-section">
          <div class="container">
            <div v-if="filteredProducts.length === 0" class="empty-state">
              <Info class="empty-state-icon" />
              <h3>Koleksi Tidak Ditemukan</h3>
              <p>Maaf, kami tidak menemukan motif batik yang cocok dengan pencarian atau filter Anda.</p>
              <button class="btn btn-primary" @click="searchQuery = ''; selectedCategory = 'all'; selectedTechnique = 'all';">
                Reset Pencarian
              </button>
            </div>

            <div v-else class="products-grid">
              <article v-for="product in filteredProducts" :key="product.id" class="product-card">
                <div class="card-media">
                  <img :src="product.image" :alt="product.title" class="card-img" />
                  
                  <div class="card-badges">
                    <span v-if="product.badge" :class="['badge-tag', {
                      'tag-new': product.badge === 'New Season' || product.badge === 'Best Seller',
                      'tag-exclusive': product.badge === 'Exclusive',
                      'tag-limited': product.badge === 'Limited Edition'
                    }]">
                      {{ product.badge }}
                    </span>
                  </div>

                  <!-- Wishlist Icon Toggle -->
                  <div class="card-wishlist">
                    <button class="icon-btn" style="background-color: rgba(10,10,10,0.6); border: none;" @click="toggleWishlist(product)">
                      <Heart :size="18" :fill="isInWishlist(product.id) ? '#C5A880' : 'none'" :style="{ color: isInWishlist(product.id) ? '#C5A880' : '#FFFFFF' }" />
                    </button>
                  </div>
                </div>

                <div class="card-body">
                  <div class="card-meta">
                    <span class="card-technique">{{ product.technique }}</span>
                    <span :class="['card-stock', { 'low-stock': product.stock <= 3 }]">
                      {{ product.stock <= 3 ? `Stok Menipis (${product.stock})` : 'Stok Tersedia' }}
                    </span>
                  </div>
                  
                  <h3 class="card-title">{{ product.title }}</h3>
                  
                  <p class="card-desc" style="font-size: 13px; color: var(--text-secondary); margin-bottom: 20px; line-height: 1.5; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden;">
                    {{ product.description }}
                  </p>

                  <div class="card-footer">
                    <div class="card-price-container">
                      <span v-if="product.originalPrice > product.price" class="card-price-original">
                        {{ formatCurrency(product.originalPrice) }}
                      </span>
                      <span class="card-price">{{ formatCurrency(product.price) }}</span>
                    </div>

                    <button class="card-add-btn" @click="openDetailModal(product)" title="Lihat Pilihan Ukuran">
                      <Plus size="18" />
                    </button>
                  </div>
                </div>
              </article>
            </div>
          </div>
        </section>
      </div>

      <!-- ==========================================
           PAGE 2: HERITAGE QUIZ CONTAINER
           ========================================== -->
      <div v-else-if="currentPage === 'quiz'" class="quiz-section">
        <div class="container">
          <div class="quiz-container">
            <div class="heritage-decor-right"></div>
            
            <!-- Quiz Step 1: Intro -->
            <div v-if="quizStep === 1" class="quiz-header">
              <span class="recommend-badge">Heritage Consultant</span>
              <h2>Temukan Motif Batik Jiwa Anda</h2>
              <p style="margin-bottom: 32px; font-size: 15px; line-height: 1.6;">
                Setiap goresan canting batik tulis bernilai filosofis mendalam yang mencerminkan takdir, karakter, dan doa luhur pemakainya. Jawablah 3 pertanyaan interaktif ini untuk memformulasikan motif batik pusaka yang paling cocok untuk kepribadian dan kebutuhan acara Anda.
              </p>
              <button class="btn btn-primary" @click="startQuiz">
                <span>Mulai Konsultasi Karakter</span>
                <Sparkles size="16" />
              </button>
            </div>

            <!-- Quiz Steps 2-4: Questions -->
            <div v-else-if="quizStep >= 2 && quizStep <= 4" class="quiz-card">
              <div class="quiz-progress-bar">
                <div class="quiz-progress-fill" :style="{ width: ((quizStep - 1) / 3 * 100) + '%' }"></div>
              </div>

              <h3 class="quiz-question">{{ quizQuestions[quizStep - 2].title }}</h3>

              <div class="quiz-options-list">
                <button 
                  v-for="opt in quizQuestions[quizStep - 2].options" 
                  :key="opt.key"
                  class="quiz-option-btn"
                  @click="selectQuizOption(quizQuestions[quizStep - 2].id, opt.value)"
                >
                  <span>{{ opt.text }}</span>
                  <ChevronRight size="16" />
                </button>
              </div>
            </div>

            <!-- Quiz Step 5: Recommendation Results -->
            <div v-else-if="quizStep === 5" class="quiz-card quiz-result-recommendation">
              <span class="recommend-badge">Hasil Konsultasi Anda</span>
              <h3 class="quiz-result-title">Motif Jiwa Anda: <span>{{ quizRecommendedProduct.motif }}</span></h3>
              <p class="quiz-result-desc">
                Berdasarkan pilihan Anda, Anda memiliki pembawaan yang luhur dan menyukai seni dengan estetika agung. Kami merekomendasikan mahakarya <strong>{{ quizRecommendedProduct.title }}</strong> yang melambangkan kemuliaan, perlindungan, dan kesuksesan hidup.
              </p>

              <!-- Recommended Product Card Display -->
              <div class="product-card" style="max-width: 340px; margin: 0 auto 32px auto; text-align: left;">
                <div class="card-media">
                  <img :src="quizRecommendedProduct.image" :alt="quizRecommendedProduct.title" class="card-img" />
                </div>
                <div class="card-body">
                  <span class="card-technique">{{ quizRecommendedProduct.technique }}</span>
                  <h4 class="card-title">{{ quizRecommendedProduct.title }}</h4>
                  <div class="card-footer">
                    <span class="card-price">{{ formatCurrency(quizRecommendedProduct.price) }}</span>
                    <button class="btn btn-primary" style="padding: 8px 16px; font-size: 13px;" @click="addQuizRecommendedToCart">
                      <span>Pilih Busana Ini</span>
                    </button>
                  </div>
                </div>
              </div>

              <div style="display: flex; gap: 16px; justify-content: center;">
                <button class="btn btn-secondary" @click="startQuiz">
                  <span>Konsultasi Ulang</span>
                </button>
                <button class="btn btn-primary" @click="backToShop">
                  <span>Kembali ke Koleksi</span>
                </button>
              </div>
            </div>

          </div>
        </div>
      </div>

      <!-- ==========================================
           PAGE 3: CHECKOUT WIZARD
           ========================================== -->
      <div v-else-if="currentPage === 'checkout'" class="checkout-wizard">
        <div class="container">
          <div class="checkout-grid">
            
            <!-- Shipping Form Column -->
            <div class="checkout-step-card">
              <h2 class="checkout-title">Pengiriman Pusaka</h2>
              <form @submit.prevent="processCheckout">
                <div class="form-group">
                  <label class="form-label">Nama Lengkap Penerima</label>
                  <input type="text" v-model="checkoutForm.name" class="form-input" placeholder="Contoh: Raden Mas Haryo" required />
                </div>

                <div class="form-group-row">
                  <div class="form-group">
                    <label class="form-label">Alamat Surel (Email)</label>
                    <input type="email" v-model="checkoutForm.email" class="form-input" placeholder="email@domain.com" required />
                  </div>
                  <div class="form-group">
                    <label class="form-label">Nomor Telepon / WhatsApp</label>
                    <input type="tel" v-model="checkoutForm.phone" class="form-input" placeholder="0812XXXXXXXX" required />
                  </div>
                </div>

                <div class="form-group">
                  <label class="form-label">Alamat Lengkap Pengiriman</label>
                  <textarea v-model="checkoutForm.address" class="form-input" rows="4" placeholder="Jalan Raya Ningrat No. 88, Kraton, Yogyakarta..." required style="resize: none;"></textarea>
                </div>

                <h3 class="checkout-title" style="margin-top: 40px; font-size: 22px;">Metode Pembayaran Premium</h3>
                
                <!-- Payment Choices Grid -->
                <div class="payment-grid">
                  <button 
                    type="button"
                    :class="['payment-btn', { active: checkoutForm.paymentMethod === 'qris' }]"
                    @click="changePaymentMethod('qris')"
                  >
                    <QrCode class="payment-btn-icon" />
                    <span class="payment-btn-title">QRIS Instan</span>
                  </button>

                  <button 
                    type="button"
                    :class="['payment-btn', { active: checkoutForm.paymentMethod === 'transfer' }]"
                    @click="changePaymentMethod('transfer')"
                  >
                    <CreditCard class="payment-btn-icon" />
                    <span class="payment-btn-title">Bank Transfer</span>
                  </button>

                  <button 
                    type="button"
                    :class="['payment-btn', { active: checkoutForm.paymentMethod === 'cod' }]"
                    @click="changePaymentMethod('cod')"
                  >
                    <Wallet class="payment-btn-icon" />
                    <span class="payment-btn-title">COD Kraton</span>
                  </button>
                </div>

                <!-- Payment details sections -->
                <div v-if="checkoutForm.paymentMethod === 'qris'" class="qris-overlay" style="background-color: var(--bg-app); border: 1px solid var(--border-color); border-radius: var(--border-radius-md); padding: 24px; margin-bottom: 32px;">
                  <span class="recommend-badge">Pindai Kode QRIS Resmi</span>
                  <div class="qris-code">
                    <!-- Standard high quality QR mock image -->
                    <img src="https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=NingratBatikPremiumECommerce" alt="QRIS Code Mock" />
                  </div>
                  <p style="font-size: 13px; color: var(--text-secondary);">Masa berlaku pembayaran QRIS otomatis:</p>
                  <div class="timer-count">{{ formatTimer(qrisCountdown) }}</div>
                </div>

                <div v-if="checkoutForm.paymentMethod === 'transfer'" style="background-color: var(--bg-app); border: 1px solid var(--border-color); border-radius: var(--border-radius-md); padding: 24px; margin-bottom: 32px; font-size: 14px;">
                  <h4 style="font-family: var(--font-serif); font-size: 18px; margin-bottom: 12px; color: var(--accent-gold);">Instruksi Transfer Bank Resmi</h4>
                  <div style="display: flex; justify-content: space-between; margin-bottom: 8px;">
                    <span class="receipt-label">Nama Bank:</span>
                    <strong>Bank Mandiri (Premium)</strong>
                  </div>
                  <div style="display: flex; justify-content: space-between; margin-bottom: 8px;">
                    <span class="receipt-label">Nomor Rekening:</span>
                    <strong>137-00-112233-88</strong>
                  </div>
                  <div style="display: flex; justify-content: space-between; margin-bottom: 8px;">
                    <span class="receipt-label">Atas Nama:</span>
                    <strong>PT NINGRAT BATIK INDONESIA</strong>
                  </div>
                  <p style="font-size: 12px; color: var(--text-muted); margin-top: 12px; border-top: 1px dashed var(--border-color); padding-top: 12px;">*Pesanan Anda akan langsung diproses otomatis setelah sistem memverifikasi transfer dana Anda.</p>
                </div>

                <div v-if="checkoutForm.paymentMethod === 'cod'" style="background-color: var(--bg-app); border: 1px solid var(--border-color); border-radius: var(--border-radius-md); padding: 24px; margin-bottom: 32px; font-size: 13px; color: var(--text-secondary);">
                  <p>Layanan Cash on Delivery (COD) khusus untuk area dalam radius Keraton Kesultanan Yogyakarta & Surakarta Hadiningrat. Barang diantar kurir khusus kami menggunakan seragam adat busana tradisional Jawa lengkap.</p>
                </div>

                <div style="display: flex; gap: 16px;">
                  <button type="button" class="btn btn-secondary" @click="backToShop">
                    <ArrowLeft size="16" />
                    <span>Kembali</span>
                  </button>
                  <button type="submit" class="btn btn-primary" style="flex-grow: 1;">
                    <span>Konfirmasi Pembayaran</span>
                    <Check size="16" />
                  </button>
                </div>
              </form>
            </div>

            <!-- Order Subtotal Summary Column -->
            <div class="order-summary-card">
              <h3 class="drawer-title" style="margin-bottom: 24px;">Ringkasan Pesanan</h3>
              
              <div class="order-summary-items">
                <div v-for="item in cart" :key="item.product.id + item.selectedSize" class="summary-item-inline">
                  <img :src="item.product.image" :alt="item.product.title" />
                  <div class="summary-item-inline-info">
                    <h4 class="summary-item-inline-title">{{ item.product.title }}</h4>
                    <span style="font-size: 11px; color: var(--text-muted);">Ukuran: {{ item.selectedSize }} | Qty: {{ item.quantity }}</span>
                  </div>
                  <span class="summary-item-inline-price">{{ formatCurrency(item.product.price * item.quantity) }}</span>
                </div>
              </div>

              <!-- Promo Codes inside checkout -->
              <div class="promo-container" style="margin-bottom: 24px;">
                <input type="text" v-model="promoCode" class="promo-input" placeholder="Masukkan kode promo (NINGRAT10)" />
                <button class="btn btn-primary" style="padding: 10px 20px; border-radius: var(--border-radius-sm);" @click="applyPromo">
                  Pakai
                </button>
              </div>
              <div v-if="appliedVoucher" style="background-color: var(--bg-input); border-radius: var(--border-radius-sm); padding: 8px 12px; display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; font-size: 13px;">
                <span style="color: var(--accent-gold); font-weight: 700;">{{ appliedVoucher }} diterapkan</span>
                <button @click="removePromo" style="background: none; border: none; color: #AC685E; cursor: pointer;"><X size="14" /></button>
              </div>

              <div class="drawer-footer" style="padding: 0; background: none; border: none;">
                <div class="summary-row">
                  <span>Subtotal</span>
                  <span>{{ formatCurrency(cartSubtotal) }}</span>
                </div>
                <div class="summary-row" v-if="activeDiscount > 0">
                  <span>Voucher Potongan ({{ activeDiscount }}%)</span>
                  <span style="color: #AC685E;">-{{ formatCurrency(cartDiscountValue) }}</span>
                </div>
                <div class="summary-row">
                  <span>Ongkos Kirim Pusaka</span>
                  <span>{{ shippingFee === 0 ? 'Gratis Express' : formatCurrency(shippingFee) }}</span>
                </div>
                <div class="summary-row total">
                  <span>Grand Total</span>
                  <span style="color: var(--accent-gold);">{{ formatCurrency(cartTotal) }}</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </div>

      <!-- ==========================================
           PAGE 4: INVOICE / RECEIPT GENERATED
           ========================================== -->
      <div v-else-if="currentPage === 'receipt'" class="receipt-section">
        <div class="container receipt-container">
          <div class="receipt-card" id="printable-area">
            <div class="receipt-header">
              <h1 class="receipt-brand">NINGRAT<span>BATIK</span></h1>
              <p style="font-size: 12px; letter-spacing: 1.5px; color: #7E786B; text-transform: uppercase; margin-top: 4px;">Surat Tanda Pembelian Resmi Busana Pusaka</p>
              
              <div class="receipt-status-success">
                <Check size="16" />
                <span>Transaksi Lunas & Berhasil</span>
              </div>
            </div>

            <!-- Invoice Metadata Grid -->
            <div class="receipt-grid">
              <div>
                <span class="receipt-label">No. Invoice:</span>
                <p class="receipt-val" style="text-align: left;">{{ activeInvoice.invoiceNo }}</p>
              </div>
              <div>
                <span class="receipt-label">Tanggal Beli:</span>
                <p class="receipt-val">{{ activeInvoice.date }}</p>
              </div>
              <div style="grid-column: span 2; border-top: 1px dashed #ECE5D7; padding-top: 12px;">
                <span class="receipt-label">Nama Penerima & Alamat Pengiriman:</span>
                <p style="font-weight: 600; color: #2B261F; margin-top: 4px;">{{ activeInvoice.customer.name }} ({{ activeInvoice.customer.phone }})</p>
                <p style="font-size: 13px; color: #5C5346; margin-top: 2px;">{{ activeInvoice.customer.address }}</p>
              </div>
            </div>

            <!-- Items Purchased list -->
            <div class="receipt-items">
              <h4 style="font-family: var(--font-serif); font-size: 16px; margin-bottom: 16px; border-bottom: 1px solid #ECE5D7; padding-bottom: 8px;">Produk Warisan Budaya</h4>
              
              <div v-for="item in activeInvoice.items" :key="item.product.id" class="receipt-item-row">
                <div>
                  <span class="receipt-item-name">{{ item.product.title }}</span>
                  <span class="receipt-item-qty">x{{ item.quantity }} ({{ item.selectedSize }})</span>
                </div>
                <span class="receipt-item-price">{{ formatCurrency(item.product.price * item.quantity) }}</span>
              </div>
            </div>

            <!-- Totals invoice -->
            <div class="receipt-totals">
              <div class="receipt-total-row">
                <span class="receipt-label">Subtotal Koleksi:</span>
                <span class="receipt-item-price">{{ formatCurrency(activeInvoice.subtotal) }}</span>
              </div>
              
              <div v-if="activeInvoice.discount > 0" class="receipt-total-row">
                <span class="receipt-label">Diskon Voucher diterapkan:</span>
                <span style="color: #AC685E; font-weight: 600;">-{{ formatCurrency(activeInvoice.discount) }}</span>
              </div>

              <div class="receipt-total-row">
                <span class="receipt-label">Layanan Pengiriman:</span>
                <span class="receipt-item-price">{{ activeInvoice.shipping === 0 ? 'Gratis Ongkir Express' : formatCurrency(activeInvoice.shipping) }}</span>
              </div>

              <div class="receipt-total-row grand-total">
                <span>Total Pembayaran:</span>
                <span style="color: #A68453;">{{ formatCurrency(activeInvoice.total) }}</span>
              </div>
            </div>

            <div class="receipt-footer-notes">
              <p>Matur Nuwun. Terimakasih telah membeli mahakarya warisan luhur bangsa. Dengan memiliki busana ini, Anda turut membantu melestarikan tradisi kearifan lokal para pengrajin batik tulis nusantara.</p>
              <p style="font-weight: 700; color: #A68453; margin-top: 12px; font-size: 11px; letter-spacing: 1px;">PT NINGRAT BATIK INDONESIA - Kraton Yogyakarta</p>
            </div>
          </div>

          <!-- Invoice Buttons Action -->
          <div style="display: flex; gap: 16px; margin-top: 40px; justify-content: center;" class="no-print">
            <button class="btn btn-secondary" @click="backToShop">
              <span>Kembali Berbelanja</span>
            </button>
            <button class="btn btn-primary" @click="printInvoice">
              <Printer size="16" />
              <span>Cetak Bukti Transaksi</span>
            </button>
          </div>
        </div>
      </div>
    </main>

    <!-- ==========================================
         DRAWER PANEL: CART SLIDEOUT
         ========================================== -->
    <div :class="['drawer-backdrop', { active: showCartDrawer }]" @click.self="showCartDrawer = false">
      <section class="drawer-panel">
        <div class="drawer-header">
          <h3 class="drawer-title">Keranjang Belanja</h3>
          <button class="icon-btn" style="border: none;" @click="showCartDrawer = false"><X size="20" /></button>
        </div>

        <div class="drawer-body">
          <div v-if="cart.length === 0" style="text-align: center; margin: auto 0; padding: 40px 0;">
            <ShoppingBag size="48" style="color: var(--text-muted); margin-bottom: 16px;" />
            <h4 style="font-family: var(--font-serif); font-size: 20px; margin-bottom: 8px;">Keranjang Kosong</h4>
            <p style="font-size: 13px; color: var(--text-secondary); margin-bottom: 24px;">Silakan jelajahi koleksi kami untuk melengkapi busana adat eksklusif Anda.</p>
            <button class="btn btn-primary" @click="showCartDrawer = false">Jelajahi Koleksi</button>
          </div>

          <div v-else class="cart-items-list">
            <!-- Free Shipping Progress Meter -->
            <div class="free-shipping-meter">
              <p class="free-shipping-text" v-if="neededForFreeShipping > 0">
                Belanja <span>{{ formatCurrency(neededForFreeShipping) }}</span> lagi untuk mendapatkan <strong>Gratis Ongkir Express</strong>.
              </p>
              <p class="free-shipping-text" v-else style="color: var(--badge-new);">
                ✨ Selamat! Anda berhak mendapatkan <strong>Gratis Ongkir Express</strong>!
              </p>
              <div class="meter-track">
                <div class="meter-fill" :style="{ width: shippingProgress + '%' }"></div>
              </div>
            </div>

            <!-- Cart Items Grid list -->
            <article v-for="(item, index) in cart" :key="item.product.id + item.selectedSize" class="cart-item">
              <img :src="item.product.image" :alt="item.product.title" class="cart-item-img" />
              
              <div class="cart-item-info">
                <h4 class="cart-item-title">{{ item.product.title }}</h4>
                <div class="cart-item-meta">Ukuran: {{ item.selectedSize }} | Metode: {{ item.product.technique }}</div>
                
                <div class="cart-item-price-row">
                  <span class="cart-item-price">{{ formatCurrency(item.product.price) }}</span>
                  
                  <div class="quantity-controller">
                    <button class="qty-btn" @click="updateCartQty(index, -1)"><Minus size="12" /></button>
                    <span class="qty-val">{{ item.quantity }}</span>
                    <button class="qty-btn" @click="updateCartQty(index, 1)"><Plus size="12" /></button>
                  </div>
                </div>
              </div>

              <button class="cart-item-remove" @click="removeFromCart(index)" title="Hapus Item">
                <Trash2 size="16" />
              </button>
            </article>
          </div>
        </div>

        <!-- Cart drawer footer (subtotal, vouchers, checkout trigger) -->
        <div v-if="cart.length > 0" class="drawer-footer">
          <!-- Promo Codes input -->
          <div class="promo-container">
            <input type="text" v-model="promoCode" class="promo-input" placeholder="Masukkan kode promo (NINGRAT10)" />
            <button class="btn btn-primary" style="padding: 10px 20px; border-radius: var(--border-radius-sm);" @click="applyPromo">
              Pakai
            </button>
          </div>
          <div v-if="appliedVoucher" style="background-color: var(--bg-input); border-radius: var(--border-radius-sm); padding: 8px 12px; display: flex; justify-content: space-between; align-items: center; font-size: 13px;">
            <span style="color: var(--accent-gold); font-weight: 700;">{{ appliedVoucher }} diterapkan</span>
            <button @click="removePromo" style="background: none; border: none; color: #AC685E; cursor: pointer;"><X size="14" /></button>
          </div>

          <div class="summary-row">
            <span>Subtotal Koleksi</span>
            <span>{{ formatCurrency(cartSubtotal) }}</span>
          </div>
          <div class="summary-row" v-if="activeDiscount > 0">
            <span>Voucher Diskon ({{ activeDiscount }}%)</span>
            <span style="color: #AC685E;">-{{ formatCurrency(cartDiscountValue) }}</span>
          </div>
          <div class="summary-row">
            <span>Ongkos Kirim Pusaka</span>
            <span>{{ shippingFee === 0 ? 'Gratis Express' : formatCurrency(shippingFee) }}</span>
          </div>
          <div class="summary-row total">
            <span>Total Pembayaran</span>
            <span style="color: var(--accent-gold);">{{ formatCurrency(cartTotal) }}</span>
          </div>

          <button class="btn btn-primary" style="width: 100%; margin-top: 12px;" @click="goToCheckout" id="proceed-checkout-btn">
            <span>Lanjutkan Pengiriman</span>
            <ArrowRight size="16" />
          </button>
        </div>
      </section>
    </div>

    <!-- ==========================================
         DRAWER PANEL: WISHLIST (FAVORITES) SLIDEOUT
         ========================================== -->
    <div :class="['drawer-backdrop', { active: showWishlistDrawer }]" @click.self="showWishlistDrawer = false">
      <section class="drawer-panel">
        <div class="drawer-header">
          <h3 class="drawer-title">Favorit Saya</h3>
          <button class="icon-btn" style="border: none;" @click="showWishlistDrawer = false"><X size="20" /></button>
        </div>

        <div class="drawer-body">
          <div v-if="wishlist.length === 0" style="text-align: center; margin: auto 0; padding: 40px 0;">
            <Heart size="48" style="color: var(--text-muted); margin-bottom: 16px;" />
            <h4 style="font-family: var(--font-serif); font-size: 20px; margin-bottom: 8px;">Belum Ada Favorit</h4>
            <p style="font-size: 13px; color: var(--text-secondary);">Tandai koleksi luhur yang Anda idamkan dengan mengetuk ikon hati pada halaman produk.</p>
          </div>

          <div v-else class="cart-items-list">
            <article v-for="item in wishlist" :key="item.id" class="cart-item">
              <img :src="item.image" :alt="item.title" class="cart-item-img" />
              
              <div class="cart-item-info">
                <h4 class="cart-item-title">{{ item.title }}</h4>
                <div class="cart-item-meta">Metode: {{ item.technique }}</div>
                <div class="cart-item-price" style="margin-top: 8px;">{{ formatCurrency(item.price) }}</div>
                
                <button class="btn btn-primary" style="padding: 6px 12px; font-size: 11px; margin-top: 12px; width: fit-content; border-radius: var(--border-radius-sm);" @click="openDetailModal(item); showWishlistDrawer = false;">
                  <span>Lihat Detail</span>
                </button>
              </div>

              <button class="cart-item-remove" @click="removeWishlistItem(item.id)" title="Hapus dari Favorit">
                <X size="16" />
              </button>
            </article>
          </div>
        </div>
      </section>
    </div>

    <!-- ==========================================
         POPUP DETAIL MODAL OVERLAY
         ========================================== -->
    <div :class="['modal-backdrop', { active: selectedProduct }]" @click.self="closeDetailModal">
      <div v-if="selectedProduct" class="modal-content">
        <button class="modal-close" @click="closeDetailModal"><X size="18" /></button>

        <!-- Product visual gallery column -->
        <div class="modal-gallery">
          <img :src="selectedProduct.image" :alt="selectedProduct.title" class="modal-gallery-img" />
        </div>

        <!-- Product details content column -->
        <div class="modal-details">
          <span class="modal-technique">{{ selectedProduct.technique }}</span>
          <h2 class="modal-title">{{ selectedProduct.title }}</h2>
          
          <div class="modal-price-row">
            <span class="modal-price">{{ formatCurrency(selectedProduct.price) }}</span>
            <span v-if="selectedProduct.originalPrice > selectedProduct.price" class="card-price-original" style="font-size: 16px;">
              {{ formatCurrency(selectedProduct.originalPrice) }}
            </span>
          </div>

          <p class="modal-desc">{{ selectedProduct.description }}</p>

          <div style="background-color: var(--bg-card); border: 1px solid var(--border-color); border-radius: var(--border-radius-md); padding: 16px; margin-bottom: 24px; font-size: 13px;">
            <div style="display: flex; justify-content: space-between; margin-bottom: 6px;">
              <span class="receipt-label">Motif Filosofi:</span>
              <strong>{{ selectedProduct.motif }}</strong>
            </div>
            <div style="display: flex; justify-content: space-between;">
              <span class="receipt-label">Ketersediaan Stok:</span>
              <strong :style="{ color: selectedProduct.stock <= 3 ? '#AC685E' : 'inherit' }">
                {{ selectedProduct.stock }} Pcs
              </strong>
            </div>
          </div>

          <!-- Size options selection -->
          <div class="modal-options">
            <h4 class="option-title">Pilih Ukuran Busana</h4>
            <div class="sizes-grid">
              <button 
                v-for="size in selectedProduct.sizes" 
                :key="size"
                :class="['size-btn', { active: tempSelectedSize === size }]"
                @click="selectTempSize(size)"
              >
                {{ size }}
              </button>
            </div>
          </div>

          <!-- Actions -->
          <div class="modal-actions">
            <button class="btn btn-secondary" @click="toggleWishlist(selectedProduct)" title="Simpan ke Favorit">
              <Heart size="18" :fill="isInWishlist(selectedProduct.id) ? '#C5A880' : 'none'" :style="{ color: isInWishlist(selectedProduct.id) ? '#C5A880' : 'inherit' }" />
              <span>Simpan</span>
            </button>
            
            <button class="btn btn-primary" style="flex-grow: 1;" @click="addModalProductToCart">
              <ShoppingBag size="18" />
              <span>Masukkan Keranjang</span>
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- ==========================================
         FOOTER SECTION
         ========================================== -->
    <footer class="footer" id="footer">
      <div class="container footer-grid">
        <!-- Brand column -->
        <div class="footer-brand-column">
          <a href="#" class="logo" @click.prevent="backToShop" style="margin-bottom: 20px;">
            <span class="logo-icon">⚜️</span>
            <span class="logo-text">NINGRAT<span>BATIK</span></span>
          </a>
          <p>
            Ningrat Batik melestarikan keagungan seni kearifan lokal pengrajin batik canting tulis Nusantara melalui mode eksklusif bercita rasa modern premium.
          </p>
          <div class="social-links">
            <button class="icon-btn" @click="shareStore" title="Bagikan Toko"><Share2 size="16" /></button>
          </div>
        </div>

        <!-- Collections Links -->
        <div class="footer-column">
          <h3>Koleksi Pusaka</h3>
          <ul class="footer-links">
            <li><a href="#" @click.prevent="selectedCategory = 'pria'; backToShop()">Busana Pria</a></li>
            <li><a href="#" @click.prevent="selectedCategory = 'wanita'; backToShop()">Busana Wanita</a></li>
            <li><a href="#" @click.prevent="selectedCategory = 'kain'; backToShop()">Selendang Sutra</a></li>
            <li><a href="#" @click.prevent="selectedCategory = 'aksesoris'; backToShop()">Aksesoris Luhur</a></li>
          </ul>
        </div>

        <!-- Techniques info links -->
        <div class="footer-column">
          <h3>Seni Tradisi</h3>
          <ul class="footer-links">
            <li><a href="#" @click.prevent="selectedTechnique = 'Batik Tulis'; backToShop()">Batik Tulis Canting</a></li>
            <li><a href="#" @click.prevent="selectedTechnique = 'Batik Cap'; backToShop()">Batik Cap Tembaga</a></li>
            <li><a href="#" @click.prevent="selectedTechnique = 'Batik Kombinasi'; backToShop()">Batik Kombinasi Sutra</a></li>
            <li><a href="#" @click.prevent="currentPage = 'quiz'">Panduan Heritage Quiz</a></li>
          </ul>
        </div>

        <!-- Contact Column -->
        <div class="footer-column">
          <h3>Galeri Kraton</h3>
          <p style="font-size: 14px; color: var(--text-secondary); margin-bottom: 12px; line-height: 1.6;">
            Kraton Yogyakarta Regency,<br>
            Daerah Istimewa Yogyakarta,<br>
            Indonesia
          </p>
          <p style="font-size: 14px; color: var(--accent-gold); font-weight: 700;">
            layanan@ningratbatik.co.id
          </p>
        </div>
      </div>

      <!-- Bottom Trademark & Copyright -->
      <div class="container footer-bottom">
        <p>&copy; 2026 Ningrat Batik Indonesia. Seluruh Hak Cipta Dilindungi Undang-Undang.</p>
        <p>Est. 2026 | Yogyakarta Hadiningrat</p>
      </div>
    </footer>
  </div>
</template>

<style>
/* CSS Page Print media overrides */
@media print {
  body {
    background-color: #FFFFFF !important;
    color: #1A1A1A !important;
  }
  .navbar, .footer, .no-print, .toast-container, .drawer-backdrop, .modal-backdrop {
    display: none !important;
  }
  #printable-area {
    border: none !important;
    box-shadow: none !important;
    padding: 0 !important;
    margin: 0 !important;
    width: 100% !important;
  }
}
</style>
