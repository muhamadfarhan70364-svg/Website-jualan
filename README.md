```react
import React, { useState, useMemo, useEffect } from 'react';
import {
  ShoppingBag,
  Menu as MenuIcon,
  X,
  Star,
  MapPin,
  Phone,
  Clock,
  Plus,
  Minus,
  Trash2,
  Edit3,
  Check,
  ChevronRight,
  ExternalLink,
  Utensils,
  MessageCircle,
  Settings,
  LogOut,
  Lock,
  Image as ImageIcon,
  Flame,
  Info,
  ArrowLeft,
  Save,
  Search
} from 'lucide-react';

// ==========================================
// DATA AWAL (INITIAL SEED DATA)
// ==========================================
const INITIAL_SETTINGS = {
  brandName: 'Ayam Bakar Pantura Box & Bowl',
  tagline: 'Indonesian Food & Restaurant',
  heroHeadline: 'Rasa Nusantara, Nikmat di Setiap Sajian.',
  heroSubheadline: 'Nikmati kelezatan ayam bakar khas Pantura dengan pilihan sambal dan paket spesial untuk menemani setiap momen makan Anda.',
  heroImage: 'https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?auto=format&fit=crop&w=1200&q=80',
  whatsappNumber: '628229978881',
  phoneDisplay: '0822-9979-8881',
  address: 'Jl. Satpas SIM, Jl. Daan Mogot No. KM 11,5, RT.5/RW.4, Kedaung Kali Angke, Jakarta Barat, DKI Jakarta 11710.',
  openingHours: '07.00–21.00 WIB',
  googleMapsUrl: 'https://maps.app.goo.gl/fy1WhfNRwWBWvJxg8',
  rating: '4.8',
  reviewCount: '5',
  aboutText: 'Ayam Bakar Pantura Box & Bowl menyajikan hidangan khas Indonesia dengan fokus pada ayam bakar Kalasan, ayam goreng gurih, serta pilihan sambal hitam khas yang menggugah selera. Tersedia dalam kemasan praktis untuk dine-in, takeaway, maupun delivery untuk menemani waktu makan Anda dan keluarga.'
};

const INITIAL_CATEGORIES = ['Semua', 'Ayam Bakar', 'Ayam Goreng', 'Paket Keluarga', 'Minuman'];

const INITIAL_MENU = [
  // Kategori A: Ayam Bakar
  {
    id: 'ab-1',
    name: 'Ayam Bakar Single Kalasan',
    category: 'Ayam Bakar',
    price: 16000,
    description: 'Potongan ayam ungkep bumbu Kalasan manis gurih yang dibakar harum.',
    image: 'https://images.unsplash.com/photo-1598515214211-89d3c73ae83b?auto=format&fit=crop&w=600&q=80',
    hasFlavor: true,
    featured: true
  },
  {
    id: 'ab-2',
    name: 'Single Big Ayam Bakar Kalasan + Nasi',
    category: 'Ayam Bakar',
    price: 28500,
    description: 'Porsi besar ayam bakar Kalasan dilengkapi nasi putih hangat, lalapan, dan sambal.',
    image: 'https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?auto=format&fit=crop&w=600&q=80',
    hasFlavor: true,
    featured: true
  },
  {
    id: 'ab-3',
    name: 'Nasi Ayam Bakar Kalasan',
    category: 'Ayam Bakar',
    price: 25000,
    description: 'Nasi putih hangat dengan ayam bakar Kalasan bumbu meresap dan sambal khas.',
    image: 'https://images.unsplash.com/photo-1604908176997-125f25cc6f3d?auto=format&fit=crop&w=600&q=80',
    hasFlavor: true,
    featured: false
  },
  {
    id: 'ab-4',
    name: 'Ayam Bakar Sambal Hitam',
    category: 'Ayam Bakar',
    price: 27000,
    description: 'Ayam bakar gurih dipadukan dengan sambal hitam khas yang pedas dan kaya rempah.',
    image: 'https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=600&q=80',
    hasFlavor: true,
    featured: true
  },
  // Kategori B: Ayam Goreng
  {
    id: 'ag-1',
    name: 'Ayam Goreng Sambal Hitam',
    category: 'Ayam Goreng',
    price: 28000,
    description: 'Ayam goreng renyah bagian luar, lembut di dalam, disajikan bersama sambal hitam.',
    image: 'https://images.unsplash.com/photo-1626645738196-c2a7c87a8f58?auto=format&fit=crop&w=600&q=80',
    hasFlavor: true,
    featured: true
  },
  {
    id: 'ag-2',
    name: 'Nasi Ayam Kampung',
    category: 'Ayam Goreng',
    price: 28000,
    description: 'Nasi hangat dengan ayam kampung pilihan yang gurih dan sambal tradisional.',
    image: 'https://images.unsplash.com/photo-1606491956689-2ea866880c84?auto=format&fit=crop&w=600&q=80',
    hasFlavor: true,
    featured: false
  },
  // Kategori C: Paket Keluarga
  {
    id: 'pk-1',
    name: 'Kalasan Paket Hemat Keluarga (4 porsi + 1 nasi)',
    category: 'Paket Keluarga',
    price: 90000,
    description: 'Paket spesial berisi 4 porsi ayam bakar Kalasan dan 1 porsi nasi untuk kebersamaan.',
    image: 'https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=600&q=80',
    hasFlavor: true,
    featured: true
  },
  {
    id: 'pk-2',
    name: 'Paket Hemat Keluarga 4 pcs Ayam Bakar',
    category: 'Paket Keluarga',
    price: 86000,
    description: '4 potong ayam bakar pilihan lengkap dengan sambal dan lalapan segar.',
    image: 'https://images.unsplash.com/photo-1529193591184-b1d58069ecdd?auto=format&fit=crop&w=600&q=80',
    hasFlavor: true,
    featured: false
  },
  // Kategori D: Minuman
  {
    id: 'mn-1',
    name: 'Aqua 500 ml',
    category: 'Minuman',
    price: 5000,
    description: 'Air mineral kemasan botol 500 ml yang menyegarkan.',
    image: 'https://images.unsplash.com/photo-1560023907-5f339617ea30?auto=format&fit=crop&w=600&q=80',
    hasFlavor: false,
    featured: false
  },
  {
    id: 'mn-2',
    name: 'Pulpy Orange',
    category: 'Minuman',
    price: 8000,
    description: 'Minuman jeruk segar dengan bulir jeruk asli.',
    image: 'https://images.unsplash.com/photo-1613478223719-2ab802602423?auto=format&fit=crop&w=600&q=80',
    hasFlavor: false,
    featured: false
  },
  {
    id: 'mn-3',
    name: 'Fresh Tea',
    category: 'Minuman',
    price: 10000,
    description: 'Minuman teh segar dingin pelepas dahaga.',
    image: 'https://images.unsplash.com/photo-1556679344-c7306c1976bc?auto=format&fit=crop&w=600&q=80',
    hasFlavor: false,
    featured: false
  },
  {
    id: 'mn-4',
    name: 'Kunyit Asam Jawa 350 ml',
    category: 'Minuman',
    price: 15000,
    description: 'Minuman tradisional kunyit asam Jawa segar kemasan botol 350 ml.',
    image: 'https://images.unsplash.com/photo-1546173159-315724a31696?auto=format&fit=crop&w=600&q=80',
    hasFlavor: false,
    featured: true
  }
];

const FLAVORS = ['Original', 'Pedas', 'Pedas Manis'];

// Helper format Rupiah
const formatRp = (num) => {
  return 'Rp' + Number(num || 0).toLocaleString('id-ID');
};

export default function App() {
  // Navigation & UI State
  const [activePage, setActivePage] = useState('home'); // 'home' | 'menu' | 'about' | 'contact' | 'admin'
  const [mobileMenuOpen, setMobileMenuOpen] = useState(false);
  const [cartOpen, setCartOpen] = useState(false);
  const [toastMessage, setToastMessage] = useState('');

  // Store Data State (Can be updated by Admin)
  const [settings, setSettings] = useState(INITIAL_SETTINGS);
  const [menuItems, setMenuItems] = useState(INITIAL_MENU);
  const [activeCategory, setActiveCategory] = useState('Semua');
  const [searchQuery, setSearchQuery] = useState('');

  // Cart & Order State
  const [cart, setCart] = useState([]);
  const [selectedFlavorModal, setSelectedFlavorModal] = useState(null); // item being selected
  const [tempFlavor, setTempFlavor] = useState('Original');
  const [customerName, setCustomerName] = useState('');
  const [orderNote, setOrderNote] = useState('');

  // Admin State
  const [isAdminLoggedIn, setIsAdminLoggedIn] = useState(false);
  const [adminPin, setAdminPin] = useState('');
  const [adminError, setAdminError] = useState('');
  const [adminTab, setAdminTab] = useState('menu'); // 'menu' | 'settings'
  const [editingItem, setEditingItem] = useState(null); // null or item object
  const [isNewItemModal, setIsNewItemModal] = useState(false);
  const [itemForm, setItemForm] = useState({
    name: '',
    category: 'Ayam Bakar',
    price: '',
    description: '',
    image: '',
    hasFlavor: true,
    featured: false
  });
  const [deleteConfirmId, setDeleteConfirmId] = useState(null);

  // Show Toast Notification
  const showToast = (msg) => {
    setToastMessage(msg);
    setTimeout(() => setToastMessage(''), 3000);
  };

  // Filtered Menu
  const filteredMenu = useMemo(() => {
    return menuItems.filter((item) => {
      const matchCategory = activeCategory === 'Semua' || item.category === activeCategory;
      const matchSearch = item.name.toLowerCase().includes(searchQuery.toLowerCase()) ||
                          item.description.toLowerCase().includes(searchQuery.toLowerCase());
      return matchCategory && matchSearch;
    });
  }, [menuItems, activeCategory, searchQuery]);

  // Featured Menu
  const featuredMenu = useMemo(() => menuItems.filter((item) => item.featured).slice(0, 4), [menuItems]);

  // Cart Operations
  const handleAddToCartClick = (item) => {
    if (item.hasFlavor) {
      setTempFlavor('Original');
      setSelectedFlavorModal(item);
    } else {
      addToCart(item, null);
    }
  };

  const addToCart = (item, flavor) => {
    setCart((prev) => {
      const cartKey = flavor ? `${item.id}-${flavor}` : item.id;
      const existing = prev.find((c) => c.cartKey === cartKey);
      if (existing) {
        return prev.map((c) => (c.cartKey === cartKey ? { ...c, qty: c.qty + 1 } : c));
      }
      return [...prev, { ...item, cartKey, flavor, qty: 1 }];
    });
    setSelectedFlavorModal(null);
    showToast(`${item.name}${flavor ? ` (${flavor})` : ''} ditambahkan ke pesanan`);
  };

  const updateCartQty = (cartKey, delta) => {
    setCart((prev) =>
      prev
        .map((c) => (c.cartKey === cartKey ? { ...c, qty: c.qty + delta } : c))
        .filter((c) => c.qty > 0)
    );
  };

  const removeFromCart = (cartKey) => {
    setCart((prev) => prev.filter((c) => c.cartKey !== cartKey));
  };

  const totalCartItems = useMemo(() => cart.reduce((acc, item) => acc + item.qty, 0), [cart]);
  const totalCartPrice = useMemo(() => cart.reduce((acc, item) => acc + item.price * item.qty, 0), [cart]);

  // WhatsApp Checkout Handler
  const handleWhatsAppCheckout = () => {
    if (cart.length === 0) {
      showToast('Keranjang pesanan masih kosong.');
      return;
    }
    if (!customerName.trim()) {
      showToast('Mohon masukkan nama Anda terlebih dahulu.');
      return;
    }

    const orderListText = cart
      .map((item) => `- ${item.name}${item.flavor ? ` (${item.flavor})` : ''} x${item.qty} (${formatRp(item.price * item.qty)})`)
      .join('\n');

    const totalText = formatRp(totalCartPrice);
    const cleanWa = settings.whatsappNumber.replace(/[^0-9]/g, '');
    const formattedWa = cleanWa.startsWith('0') ? '62' + cleanWa.slice(1) : cleanWa;

    const message = `Halo Ayam Bakar Pantura Box & Bowl.

Saya ingin memesan:

Nama: ${customerName.trim()}
Daftar pesanan:
${orderListText}
Jumlah: ${totalCartItems} item
Total Harga: ${totalText}
Catatan: ${orderNote.trim() || '-'}

Mohon konfirmasi pesanan saya. Terima kasih.`;

    const encodedMessage = encodeURIComponent(message);
    window.open(`https://wa.me/${formattedWa}?text=${encodedMessage}`, '_blank');
  };

  // Admin Functions
  const handleAdminLogin = (e) => {
    e.preventDefault();
    if (adminPin === '1234' || adminPin === 'admin') {
      setIsAdminLoggedIn(true);
      setAdminError('');
      setAdminPin('');
    } else {
      setAdminError('PIN salah. Gunakan "1234" untuk akses demo.');
    }
  };

  const openAddItemModal = () => {
    setEditingItem(null);
    setItemForm({
      name: '',
      category: 'Ayam Bakar',
      price: '',
      description: '',
      image: 'https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?auto=format&fit=crop&w=600&q=80',
      hasFlavor: true,
      featured: false
    });
    setIsNewItemModal(true);
  };

  const openEditItemModal = (item) => {
    setEditingItem(item);
    setItemForm({
      name: item.name,
      category: item.category,
      price: String(item.price),
      description: item.description,
      image: item.image,
      hasFlavor: item.hasFlavor,
      featured: item.featured
    });
    setIsNewItemModal(true);
  };

  const handleSaveMenuItem = (e) => {
    e.preventDefault();
    if (!itemForm.name.trim() || !itemForm.price) {
      showToast('Nama dan harga produk wajib diisi.');
      return;
    }

    const numericPrice = Number(itemForm.price);
    if (editingItem) {
      setMenuItems((prev) =>
        prev.map((m) =>
          m.id === editingItem.id
            ? { ...m, ...itemForm, price: numericPrice }
            : m
        )
      );
      showToast('Menu berhasil diperbarui.');
    } else {
      const newItem = {
        ...itemForm,
        id: 'item-' + Date.now(),
        price: numericPrice
      };
      setMenuItems((prev) => [newItem, ...prev]);
      showToast('Menu baru berhasil ditambahkan.');
    }
    setIsNewItemModal(false);
    setEditingItem(null);
  };

  const handleDeleteMenuItem = (id) => {
    setMenuItems((prev) => prev.filter((m) => m.id !== id));
    setDeleteConfirmId(null);
    showToast('Menu berhasil dihapus.');
  };

  const handleSaveSettings = (e) => {
    e.preventDefault();
    showToast('Pengaturan restoran berhasil disimpan.');
  };

  // Navigate Helper
  const navigateTo = (page) => {
    setActivePage(page);
    setMobileMenuOpen(false);
    window.scrollTo({ top: 0, behavior: 'smooth' });
  };

  // ==========================================
  // RENDER COMPONENTS
  // ==========================================
  return (
    <div className="min-h-screen flex flex-col bg-[#FFF9F0] text-[#242424] font-sans selection:bg-[#C65D27] selection:text-white">
      {/* Custom Toast */}
      {toastMessage && (
        <div className="fixed bottom-6 left-1/2 -translate-x-1/2 z-[100] bg-[#242424] text-white px-5 py-3 rounded-full shadow-xl flex items-center gap-2 text-sm font-medium animate-fade-in">
          <Check className="w-4 h-4 text-[#C65D27]" />
          <span>{toastMessage}</span>
        </div>
      )}

      {/* Navbar */}
      <header className="sticky top-0 z-40 bg-[#FFF9F0]/95 backdrop-blur-md border-b border-[#EDE2D3]">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="flex items-center justify-between h-20">
            {/* Logo */}
            <button
              onClick={() => navigateTo('home')}
              className="flex items-center gap-3 text-left focus:outline-none group"
            >
              <div className="w-11 h-11 rounded-2xl bg-[#C65D27] text-white flex items-center justify-center shadow-md group-hover:bg-[#a84d1e] transition-colors">
                <Flame className="w-6 h-6" />
              </div>
              <div>
                <span className="block font-bold text-lg leading-tight text-[#242424] tracking-tight">
                  Pantura <span className="text-[#C65D27]">Box & Bowl</span>
                </span>
                <span className="block text-[11px] font-medium text-[#242424]/60 uppercase tracking-wider">
                  Ayam Bakar & Sambal Hitam
                </span>
              </div>
            </button>

            {/* Desktop Navigation */}
            <nav className="hidden md:flex items-center gap-1">
              {[
                { id: 'home', label: 'Beranda' },
                { id: 'menu', label: 'Menu' },
                { id: 'about', label: 'Tentang Kami' },
                { id: 'contact', label: 'Lokasi & Kontak' }
              ].map((link) => (
                <button
                  key={link.id}
                  onClick={() => navigateTo(link.id)}
                  className={`px-4 py-2 rounded-full text-sm font-medium transition-colors ${
                    activePage === link.id
                      ? 'bg-[#C65D27]/10 text-[#C65D27]'
                      : 'text-[#242424]/80 hover:text-[#C65D27] hover:bg-[#EDE2D3]/50'
                  }`}
                >
                  {link.label}
                </button>
              ))}
            </nav>

            {/* Actions */}
            <div className="flex items-center gap-2 sm:gap-3">
              <button
                onClick={() => navigateTo('admin')}
                className={`hidden sm:flex items-center gap-1.5 px-3 py-2 rounded-full text-xs font-medium border transition-colors ${
                  activePage === 'admin'
                    ? 'border-[#C65D27] text-[#C65D27] bg-[#C65D27]/5'
                    : 'border-[#EDE2D3] text-[#242424]/70 hover:border-[#C65D27] hover:text-[#C65D27]'
                }`}
                title="Admin Dashboard"
              >
                <Settings className="w-3.5 h-3.5" />
                <span>Admin</span>
              </button>

              <button
                onClick={() => setCartOpen(true)}
                className="relative flex items-center gap-2 bg-[#C65D27] hover:bg-[#a84d1e] text-white px-4 py-2.5 rounded-full text-sm font-semibold shadow-sm transition-all active:scale-95"
              >
                <ShoppingBag className="w-4 h-4" />
                <span className="hidden sm:inline">Pesanan</span>
                {totalCartItems > 0 && (
                  <span className="bg-white text-[#C65D27] text-xs font-bold w-5 h-5 rounded-full flex items-center justify-center">
                    {totalCartItems}
                  </span>
                )}
              </button>

              {/* Mobile Hamburger */}
              <button
                onClick={() => setMobileMenuOpen(!mobileMenuOpen)}
                className="md:hidden p-2 rounded-xl text-[#242424] hover:bg-[#EDE2D3]/60"
                aria-label="Toggle Menu"
              >
                {mobileMenuOpen ? <X className="w-6 h-6" /> : <MenuIcon className="w-6 h-6" />}
              </button>
            </div>
          </div>
        </div>

        {/* Mobile Dropdown Menu */}
        {mobileMenuOpen && (
          <div className="md:hidden bg-[#FFFFFF] border-t border-[#EDE2D3] px-4 py-4 space-y-1 shadow-lg">
            {[
              { id: 'home', label: 'Beranda' },
              { id: 'menu', label: 'Menu Restoran' },
              { id: 'about', label: 'Tentang Kami' },
              { id: 'contact', label: 'Lokasi & Kontak' },
              { id: 'admin', label: 'Dashboard Admin' }
            ].map((link) => (
              <button
                key={link.id}
                onClick={() => navigateTo(link.id)}
                className={`w-full text-left px-4 py-3 rounded-xl text-sm font-medium transition-colors ${
                  activePage === link.id
                    ? 'bg-[#C65D27]/10 text-[#C65D27]'
                    : 'text-[#242424] hover:bg-[#FFF9F0]'
                }`}
              >
                {link.label}
              </button>
            ))}
          </div>
        )}
      </header>

      {/* Main Content */}
      <main className="flex-1">
        {/* ================= HOMEPAGE ================= */}
        {activePage === 'home' && (
          <div>
            {/* Hero Section */}
            <section className="relative overflow-hidden bg-[#FFF9F0] pt-8 pb-16 lg:pt-14 lg:pb-24">
              <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div className="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
                  {/* Text Content */}
                  <div className="lg:col-span-6 space-y-6">
                    <div className="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-[#EDE2D3]/70 text-[#242424] text-xs font-semibold">
                      <Star className="w-3.5 h-3.5 fill-[#C65D27] text-[#C65D27]" />
                      <span>Rating {settings.rating}/5.0 di Google Maps ({settings.reviewCount} ulasan)</span>
                    </div>

                    <h1 className="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-[#242424] leading-[1.12] tracking-tight">
                      {settings.heroHeadline}
                    </h1>

                    <p className="text-base sm:text-lg text-[#242424]/75 leading-relaxed max-w-xl">
                      {settings.heroSubheadline}
                    </p>

                    <div className="flex flex-wrap items-center gap-3 pt-2">
                      <button
                        onClick={() => navigateTo('menu')}
                        className="px-7 py-3.5 rounded-full bg-[#C65D27] hover:bg-[#a84d1e] text-white font-semibold text-sm shadow-md transition-all active:scale-95 flex items-center gap-2"
                      >
                        <span>Lihat Menu</span>
                        <ChevronRight className="w-4 h-4" />
                      </button>
                      <button
                        onClick={() => setCartOpen(true)}
                        className="px-7 py-3.5 rounded-full bg-white hover:bg-[#EDE2D3]/40 text-[#242424] border border-[#EDE2D3] font-semibold text-sm transition-all active:scale-95"
                      >
                        Pesan Sekarang
                      </button>
                    </div>

                    <div className="pt-4 flex flex-wrap items-center gap-x-6 gap-y-2 text-sm text-[#242424]/70">
                      <div className="flex items-center gap-1.5">
                        <MapPin className="w-4 h-4 text-[#C65D27]" />
                        <span>Daan Mogot, Jakarta Barat</span>
                      </div>
                      <div className="flex items-center gap-1.5">
                        <Clock className="w-4 h-4 text-[#C65D27]" />
                        <span>Buka: {settings.openingHours}</span>
                      </div>
                    </div>
                  </div>

                  {/* Hero Image */}
                  <div className="lg:col-span-6">
                    <div className="relative rounded-3xl overflow-hidden shadow-2xl border-4 border-white aspect-[4/3] bg-[#EDE2D3]">
                      <img
                        src={settings.heroImage}
                        alt="Ayam Bakar Kalasan Pantura"
                        className="w-full h-full object-cover"
                      />
                      <div className="absolute inset-0 bg-gradient-to-t from-black/40 via-transparent to-transparent" />
                      <div className="absolute bottom-5 left-5 right-5 bg-white/95 backdrop-blur-sm p-4 rounded-2xl shadow-lg flex items-center justify-between">
                        <div>
                          <p className="text-xs font-semibold text-[#C65D27] uppercase tracking-wider">Menu Favorit</p>
                          <p className="font-bold text-[#242424] text-sm sm:text-base">Ayam Bakar Kalasan & Sambal Hitam</p>
                        </div>
                        <button
                          onClick={() => navigateTo('menu')}
                          className="shrink-0 bg-[#242424] text-white px-4 py-2 rounded-full text-xs font-semibold hover:bg-[#C65D27] transition-colors"
                        >
                          Pesan
                        </button>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </section>

            {/* Menu Favorit Section */}
            <section className="py-16 bg-white border-y border-[#EDE2D3]">
              <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div className="flex flex-col sm:flex-row sm:items-end justify-between mb-10 gap-4">
                  <div>
                    <span className="text-xs font-bold uppercase tracking-widest text-[#C65D27]">Pilihan Terbaik</span>
                    <h2 className="text-3xl font-extrabold text-[#242424] mt-1">Menu Favorit Pelanggan</h2>
                  </div>
                  <button
                    onClick={() => navigateTo('menu')}
                    className="inline-flex items-center gap-1.5 text-sm font-semibold text-[#C65D27] hover:underline"
                  >
                    <span>Lihat Semua Menu</span>
                    <ChevronRight className="w-4 h-4" />
                  </button>
                </div>

                <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                  {featuredMenu.map((item) => (
                    <div
                      key={item.id}
                      className="group bg-[#FFF9F0] rounded-2xl overflow-hidden border border-[#EDE2D3] hover:shadow-lg transition-all duration-300 flex flex-col"
                    >
                      <div className="aspect-[4/3] overflow-hidden bg-[#EDE2D3] relative">
                        <img
                          src={item.image}
                          alt={item.name}
                          className="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                        />
                        <span className="absolute top-3 left-3 bg-white/90 backdrop-blur-sm text-[#242424] text-[11px] font-bold px-2.5 py-1 rounded-full">
                          {item.category}
                        </span>
                      </div>
                      <div className="p-5 flex-1 flex flex-col">
                        <h3 className="font-bold text-[#242424] text-base leading-snug">{item.name}</h3>
                        <p className="text-xs text-[#242424]/70 mt-1.5 line-clamp-2 flex-1">{item.description}</p>
                        <div className="mt-4 pt-3 border-t border-[#EDE2D3] flex items-center justify-between">
                          <span className="font-extrabold text-[#C65D27] text-base">{formatRp(item.price)}</span>
                          <button
                            onClick={() => handleAddToCartClick(item)}
                            className="bg-[#242424] hover:bg-[#C65D27] text-white text-xs font-semibold px-3.5 py-2 rounded-full transition-colors flex items-center gap-1"
                          >
                            <Plus className="w-3.5 h-3.5" />
                            <span>Pesan</span>
                          </button>
                        </div>
                      </div>
                    </div>
                  ))}
                </div>
              </div>
            </section>

            {/* Rating & Ulasan Google Maps */}
            <section className="py-16 bg-[#FFF9F0]">
              <div className="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
                <div className="bg-white rounded-3xl p-8 sm:p-12 border border-[#EDE2D3] shadow-sm">
                  <span className="text-xs font-bold uppercase tracking-widest text-[#C65D27]">Ulasan Resmi</span>
                  <h2 className="text-2xl sm:text-3xl font-extrabold text-[#242424] mt-2">
                    Rating Pelanggan di Google Maps
                  </h2>

                  <div className="flex items-center justify-center gap-1.5 mt-6">
                    {[1, 2, 3, 4, 5].map((star) => (
                      <Star
                        key={star}
                        className="w-8 h-8 fill-[#C65D27] text-[#C65D27]"
                      />
                    ))}
                  </div>

                  <div className="mt-4">
                    <span className="text-5xl font-black text-[#242424]">{settings.rating}</span>
                    <span className="text-xl font-bold text-[#242424]/40"> / 5.0</span>
                  </div>
                  <p className="text-sm text-[#242424]/70 mt-2">
                    Berdasarkan <strong>{settings.reviewCount} ulasan</strong> terverifikasi di Google Maps
                  </p>

                  <div className="mt-8">
                    <a
                      href={settings.googleMapsUrl}
                      target="_blank"
                      rel="noopener noreferrer"
                      className="inline-flex items-center gap-2 px-7 py-3.5 rounded-full bg-[#242424] hover:bg-[#C65D27] text-white font-semibold text-sm transition-colors shadow-md"
                    >
                      <span>Lihat Ulasan Google Maps</span>
                      <ExternalLink className="w-4 h-4" />
                    </a>
                  </div>
                </div>
              </div>
            </section>
          </div>
        )}

        {/* ================= MENU PAGE ================= */}
        {activePage === 'menu' && (
          <section className="py-10 sm:py-14">
            <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
              <div className="text-center max-w-2xl mx-auto mb-10">
                <span className="text-xs font-bold uppercase tracking-widest text-[#C65D27]">Katalog Menu</span>
                <h1 className="text-3xl sm:text-4xl font-extrabold text-[#242424] mt-1">
                  Pilihan Menu Pantura
                </h1>
                <p className="text-sm text-[#242424]/70 mt-2">
                  Tersedia pilihan rasa ayam: <strong>Original</strong>, <strong>Pedas</strong>, dan <strong>Pedas Manis</strong>. Harga dapat diperbarui sewaktu-waktu oleh restoran.
                </p>
              </div>

              {/* Filter & Search Bar */}
              <div className="flex flex-col md:flex-row items-center justify-between gap-4 mb-8">
                {/* Category Tabs */}
                <div className="flex items-center gap-2 overflow-x-auto w-full md:w-auto pb-2 md:pb-0">
                  {INITIAL_CATEGORIES.map((cat) => (
                    <button
                      key={cat}
                      onClick={() => setActiveCategory(cat)}
                      className={`shrink-0 px-4 py-2 rounded-full text-sm font-semibold transition-all ${
                        activeCategory === cat
                          ? 'bg-[#C65D27] text-white shadow-sm'
                          : 'bg-white text-[#242424]/80 border border-[#EDE2D3] hover:border-[#C65D27]'
                      }`}
                    >
                      {cat}
                    </button>
                  ))}
                </div>

                {/* Search Input */}
                <div className="relative w-full md:w-72">
                  <Search className="w-4 h-4 text-[#242424]/40 absolute left-3.5 top-1/2 -translate-y-1/2" />
                  <input
                    type="text"
                    value={searchQuery}
                    onChange={(e) => setSearchQuery(e.target.value)}
                    placeholder="Cari menu favorit..."
                    className="w-full pl-10 pr-4 py-2.5 rounded-full bg-white border border-[#EDE2D3] text-sm focus:outline-none focus:ring-2 focus:ring-[#C65D27]/30 focus:border-[#C65D27]"
                  />
                </div>
              </div>

              {/* Menu Grid */}
              {filteredMenu.length === 0 ? (
                <div className="text-center py-20 bg-white rounded-3xl border border-[#EDE2D3]">
                  <Utensils className="w-10 h-10 text-[#EDE2D3] mx-auto mb-3" />
                  <p className="font-semibold text-[#242424]">Menu tidak ditemukan</p>
                  <p className="text-sm text-[#242424]/60 mt-1">Coba kata kunci atau kategori lainnya.</p>
                </div>
              ) : (
                <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
                  {filteredMenu.map((item) => (
                    <div
                      key={item.id}
                      className="bg-white rounded-2xl overflow-hidden border border-[#EDE2D3] hover:shadow-lg transition-all duration-300 flex flex-col"
                    >
                      <div className="aspect-[4/3] overflow-hidden bg-[#EDE2D3] relative">
                        <img
                          src={item.image}
                          alt={item.name}
                          className="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                        />
                        <span className="absolute top-3 left-3 bg-white/95 text-[#242424] text-[11px] font-bold px-2.5 py-1 rounded-full shadow-sm">
                          {item.category}
                        </span>
                      </div>

                      <div className="p-5 flex-1 flex flex-col">
                        <h3 className="font-bold text-[#242424] text-base leading-snug">{item.name}</h3>
                        <p className="text-xs text-[#242424]/70 mt-1.5 flex-1">{item.description}</p>

                        {item.hasFlavor && (
                          <div className="mt-3 flex flex-wrap gap-1">
                            {FLAVORS.map((f) => (
                              <span
                                key={f}
                                className="text-[10px] font-medium bg-[#FFF9F0] border border-[#EDE2D3] text-[#242424]/70 px-2 py-0.5 rounded-full"
                              >
                                {f}
                              </span>
                            ))}
                          </div>
                        )}

                        <div className="mt-4 pt-3 border-t border-[#EDE2D3] flex items-center justify-between">
                          <span className="font-extrabold text-[#C65D27] text-lg">{formatRp(item.price)}</span>
                          <button
                            onClick={() => handleAddToCartClick(item)}
                            className="bg-[#C65D27] hover:bg-[#a84d1e] text-white text-xs font-semibold px-4 py-2 rounded-full transition-colors flex items-center gap-1 shadow-sm"
                          >
                            <Plus className="w-3.5 h-3.5" />
                            <span>Pesan</span>
                          </button>
                        </div>
                      </div>
                    </div>
                  ))}
                </div>
              )}
            </div>
          </section>
        )}

        {/* ================= ABOUT PAGE ================= */}
        {activePage === 'about' && (
          <section className="py-12 sm:py-16">
            <div className="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
              <div className="grid grid-cols-1 md:grid-cols-2 gap-10 items-center">
                <div className="rounded-3xl overflow-hidden shadow-lg border-4 border-white aspect-[4/3] bg-[#EDE2D3]">
                  <img
                    src="https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=900&q=80"
                    alt="Sajian Ayam Bakar Pantura"
                    className="w-full h-full object-cover"
                  />
                </div>
                <div className="space-y-5">
                  <span className="text-xs font-bold uppercase tracking-widest text-[#C65D27]">Tentang Kami</span>
                  <h1 className="text-3xl sm:text-4xl font-extrabold text-[#242424] leading-tight">
                    {settings.brandName}
                  </h1>
                  <p className="text-sm sm:text-base text-[#242424]/75 leading-relaxed">
                    {settings.aboutText}
                  </p>

                  <div className="grid grid-cols-2 gap-4 pt-3">
                    <div className="bg-white p-4 rounded-2xl border border-[#EDE2D3]">
                      <Utensils className="w-5 h-5 text-[#C65D27] mb-2" />
                      <h3 className="font-bold text-sm text-[#242424]">Menu Khas</h3>
                      <p className="text-xs text-[#242424]/70 mt-1">Fokus pada ayam bakar Kalasan & sambal hitam.</p>
                    </div>
                    <div className="bg-white p-4 rounded-2xl border border-[#EDE2D3]">
                      <ShoppingBag className="w-5 h-5 text-[#C65D27] mb-2" />
                      <h3 className="font-bold text-sm text-[#242424]">Layanan Praktis</h3>
                      <p className="text-xs text-[#242424]/70 mt-1">Dine-in, takeaway, dan pemesanan delivery.</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </section>
        )}

        {/* ================= CONTACT & LOCATION PAGE ================= */}
        {activePage === 'contact' && (
          <section className="py-12 sm:py-16">
            <div className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
              <div className="text-center max-w-2xl mx-auto mb-12">
                <span className="text-xs font-bold uppercase tracking-widest text-[#C65D27]">Lokasi & Kontak</span>
                <h1 className="text-3xl sm:text-4xl font-extrabold text-[#242424] mt-1">
                  Kunjungi Restoran Kami
                </h1>
              </div>

              <div className="grid grid-cols-1 lg:grid-cols-12 gap-8">
                {/* Info Cards */}
                <div className="lg:col-span-5 space-y-5">
                  <div className="bg-white p-6 rounded-3xl border border-[#EDE2D3] shadow-sm space-y-5">
                    <div className="flex items-start gap-4">
                      <div className="w-10 h-10 rounded-xl bg-[#C65D27]/10 text-[#C65D27] flex items-center justify-center shrink-0">
                        <MapPin className="w-5 h-5" />
                      </div>
                      <div>
                        <h3 className="font-bold text-sm text-[#242424]">Alamat</h3>
                        <p className="text-sm text-[#242424]/70 mt-1 leading-relaxed">{settings.address}</p>
                      </div>
                    </div>

                    <div className="flex items-start gap-4">
                      <div className="w-10 h-10 rounded-xl bg-[#C65D27]/10 text-[#C65D27] flex items-center justify-center shrink-0">
                        <Phone className="w-5 h-5" />
                      </div>
                      <div>
                        <h3 className="font-bold text-sm text-[#242424]">Telepon / WhatsApp</h3>
                        <p className="text-sm text-[#242424]/70 mt-1">{settings.phoneDisplay}</p>
                      </div>
                    </div>

                    <div className="flex items-start gap-4">
                      <div className="w-10 h-10 rounded-xl bg-[#C65D27]/10 text-[#C65D27] flex items-center justify-center shrink-0">
                        <Clock className="w-5 h-5" />
                      </div>
                      <div>
                        <h3 className="font-bold text-sm text-[#242424]">Jam Operasional</h3>
                        <p className="text-sm text-[#242424]/70 mt-1">Setiap Hari: {settings.openingHours}</p>
                      </div>
                    </div>

                    <div className="pt-4 flex flex-col sm:flex-row gap-3">
                      <a
                        href={settings.googleMapsUrl}
                        target="_blank"
                        rel="noopener noreferrer"
                        className="flex-1 flex items-center justify-center gap-2 bg-[#242424] hover:bg-[#C65D27] text-white py-3 px-4 rounded-full text-sm font-semibold transition-colors"
                      >
                        <MapPin className="w-4 h-4" />
                        <span>Petunjuk Arah</span>
                      </a>
                      <a
                        href={`https://wa.me/${settings.whatsappNumber}`}
                        target="_blank"
                        rel="noopener noreferrer"
                        className="flex-1 flex items-center justify-center gap-2 bg-[#C65D27] hover:bg-[#a84d1e] text-white py-3 px-4 rounded-full text-sm font-semibold transition-colors"
                      >
                        <MessageCircle className="w-4 h-4" />
                        <span>Chat WhatsApp</span>
                      </a>
                    </div>
                  </div>
                </div>

                {/* Map Embed */}
                <div className="lg:col-span-7">
                  <div className="bg-white rounded-3xl overflow-hidden border border-[#EDE2D3] shadow-sm h-full min-h-[380px]">
                    <iframe
                      title="Lokasi Ayam Bakar Pantura Box & Bowl"
                      src="https://www.google.com/maps?q=Jl.+Satpas+SIM+Daan+Mogot+KM+11.5+Jakarta+Barat&output=embed"
                      className="w-full h-full min-h-[380px] border-0"
                      loading="lazy"
                      referrerPolicy="no-referrer-when-downgrade"
                    ></iframe>
                  </div>
                </div>
              </div>
            </div>
          </section>
        )}

        {/* ================= ADMIN DASHBOARD ================= */}
        {activePage === 'admin' && (
          <section className="py-10 sm:py-14">
            <div className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
              {!isAdminLoggedIn ? (
                <div className="max-w-md mx-auto bg-white p-8 rounded-3xl border border-[#EDE2D3] shadow-sm text-center">
                  <div className="w-12 h-12 rounded-2xl bg-[#C65D27]/10 text-[#C65D27] flex items-center justify-center mx-auto mb-4">
                    <Lock className="w-6 h-6" />
                  </div>
                  <h2 className="text-2xl font-extrabold text-[#242424]">Login Dashboard Admin</h2>
                  <p className="text-xs text-[#242424]/60 mt-1 mb-6">
                    Masukkan PIN Admin untuk mengelola menu, harga, dan informasi restoran. (Demo PIN: <strong>1234</strong>)
                  </p>

                  <form onSubmit={handleAdminLogin} className="space-y-4">
                    <input
                      type="password"
                      value={adminPin}
                      onChange={(e) => setAdminPin(e.target.value)}
                      placeholder="Masukkan PIN Admin"
                      className="w-full px-4 py-3 rounded-xl border border-[#EDE2D3] text-center text-lg tracking-widest focus:outline-none focus:ring-2 focus:ring-[#C65D27]/30 focus:border-[#C65D27]"
                    />
                    {adminError && <p className="text-xs text-red-600 font-medium">{adminError}</p>}
                    <button
                      type="submit"
                      className="w-full py-3 rounded-xl bg-[#C65D27] hover:bg-[#a84d1e] text-white font-semibold text-sm transition-colors"
                    >
                      Masuk ke Dashboard
                    </button>
                  </form>
                </div>
              ) : (
                <div className="space-y-6">
                  {/* Admin Header */}
                  <div className="bg-white p-6 rounded-3xl border border-[#EDE2D3] flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                      <h1 className="text-2xl font-extrabold text-[#242424]">Dashboard Admin</h1>
                      <p className="text-xs text-[#242424]/60 mt-0.5">Kelola katalog menu, harga, banner, dan informasi restoran.</p>
                    </div>
                    <div className="flex items-center gap-2">
                      <button
                        onClick={() => setAdminTab('menu')}
                        className={`px-4 py-2 rounded-full text-xs font-semibold transition-colors ${
                          adminTab === 'menu' ? 'bg-[#C65D27] text-white' : 'bg-[#FFF9F0] text-[#242424]'
                        }`}
                      >
                        Kelola Menu
                      </button>
                      <button
                        onClick={() => setAdminTab('settings')}
                        className={`px-4 py-2 rounded-full text-xs font-semibold transition-colors ${
                          adminTab === 'settings' ? 'bg-[#C65D27] text-white' : 'bg-[#FFF9F0] text-[#242424]'
                        }`}
                      >
                        Info Restoran
                      </button>
                      <button
                        onClick={() => setIsAdminLoggedIn(false)}
                        className="p-2 rounded-full bg-[#EDE2D3]/60 text-[#242424] hover:bg-red-100 hover:text-red-600 transition-colors"
                        title="Logout"
                      >
                        <LogOut className="w-4 h-4" />
                      </button>
                    </div>
                  </div>

                  {/* Admin Tab: Menu Management */}
                  {adminTab === 'menu' && (
                    <div className="bg-white p-6 rounded-3xl border border-[#EDE2D3]">
                      <div className="flex items-center justify-between mb-6">
                        <h2 className="text-lg font-bold text-[#242424]">Daftar Menu ({menuItems.length})</h2>
                        <button
                          onClick={openAddItemModal}
                          className="bg-[#C65D27] hover:bg-[#a84d1e] text-white text-xs font-semibold px-4 py-2.5 rounded-full flex items-center gap-1.5"
                        >
                          <Plus className="w-4 h-4" />
                          <span>Tambah Menu</span>
                        </button>
                      </div>

                      <div className="overflow-x-auto">
                        <table className="w-full text-left border-collapse text-sm">
                          <thead>
                            <tr className="border-b border-[#EDE2D3] text-[#242424]/60 text-xs uppercase">
                              <th className="py-3 px-2">Produk</th>
                              <th className="py-3 px-2">Kategori</th>
                              <th className="py-3 px-2">Harga</th>
                              <th className="py-3 px-2 text-right">Aksi</th>
                            </tr>
                          </thead>
                          <tbody className="divide-y divide-[#EDE2D3]/60">
                            {menuItems.map((item) => (
                              <tr key={item.id} className="hover:bg-[#FFF9F0]/60">
                                <td className="py-3 px-2">
                                  <div className="flex items-center gap-3">
                                    <img
                                      src={item.image}
                                      alt={item.name}
                                      className="w-12 h-12 rounded-xl object-cover bg-[#EDE2D3] shrink-0"
                                    />
                                    <div>
                                      <p className="font-bold text-[#242424]">{item.name}</p>
                                      {item.featured && (
                                        <span className="text-[10px] font-semibold bg-[#C65D27]/10 text-[#C65D27] px-2 py-0.5 rounded-full">
                                          Favorit
                                        </span>
                                      )}
                                    </div>
                                  </div>
                                </td>
                                <td className="py-3 px-2 text-[#242424]/80">{item.category}</td>
                                <td className="py-3 px-2 font-bold text-[#C65D27]">{formatRp(item.price)}</td>
                                <td className="py-3 px-2 text-right">
                                  <div className="inline-flex items-center gap-2">
                                    <button
                                      onClick={() => openEditItemModal(item)}
                                      className="p-2 rounded-lg bg-[#FFF9F0] text-[#242424] hover:bg-[#EDE2D3]"
                                      title="Edit"
                                    >
                                      <Edit3 className="w-4 h-4" />
                                    </button>
                                    <button
                                      onClick={() => setDeleteConfirmId(item.id)}
                                      className="p-2 rounded-lg bg-red-50 text-red-600 hover:bg-red-100"
                                      title="Hapus"
                                    >
                                      <Trash2 className="w-4 h-4" />
                                    </button>
                                  </div>
                                </td>
                              </tr>
                            ))}
                          </tbody>
                        </table>
                      </div>
                    </div>
                  )}

                  {/* Admin Tab: Restaurant Settings */}
                  {adminTab === 'settings' && (
                    <form onSubmit={handleSaveSettings} className="bg-white p-6 rounded-3xl border border-[#EDE2D3] space-y-5">
                      <h2 className="text-lg font-bold text-[#242424]">Pengaturan Informasi Restoran</h2>
                      <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <div>
                          <label className="block text-xs font-semibold text-[#242424]/70 mb-1">Nama Restoran</label>
                          <input
                            type="text"
                            value={settings.brandName}
                            onChange={(e) => setSettings({ ...settings, brandName: e.target.value })}
                            className="w-full px-3.5 py-2.5 rounded-xl border border-[#EDE2D3] text-sm"
                          />
                        </div>
                        <div>
                          <label className="block text-xs font-semibold text-[#242424]/70 mb-1">Jam Operasional</label>
                          <input
                            type="text"
                            value={settings.openingHours}
                            onChange={(e) => setSettings({ ...settings, openingHours: e.target.value })}
                            className="w-full px-3.5 py-2.5 rounded-xl border border-[#EDE2D3] text-sm"
                          />
                        </div>
                        <div>
                          <label className="block text-xs font-semibold text-[#242424]/70 mb-1">Nomor WhatsApp (format 62...)</label>
                          <input
                            type="text"
                            value={settings.whatsappNumber}
                            onChange={(e) => setSettings({ ...settings, whatsappNumber: e.target.value })}
                            className="w-full px-3.5 py-2.5 rounded-xl border border-[#EDE2D3] text-sm"
                          />
                        </div>
                        <div>
                          <label className="block text-xs font-semibold text-[#242424]/70 mb-1">Nomor Telepon Tampilan</label>
                          <input
                            type="text"
                            value={settings.phoneDisplay}
                            onChange={(e) => setSettings({ ...settings, phoneDisplay: e.target.value })}
                            className="w-full px-3.5 py-2.5 rounded-xl border border-[#EDE2D3] text-sm"
                          />
                        </div>
                        <div className="md:col-span-2">
                          <label className="block text-xs font-semibold text-[#242424]/70 mb-1">Alamat Lengkap</label>
                          <textarea
                            rows={2}
                            value={settings.address}
                            onChange={(e) => setSettings({ ...settings, address: e.target.value })}
                            className="w-full px-3.5 py-2.5 rounded-xl border border-[#EDE2D3] text-sm"
                          />
                        </div>
                        <div className="md:col-span-2">
                          <label className="block text-xs font-semibold text-[#242424]/70 mb-1">URL Gambar Banner Hero</label>
                          <input
                            type="url"
                            value={settings.heroImage}
                            onChange={(e) => setSettings({ ...settings, heroImage: e.target.value })}
                            className="w-full px-3.5 py-2.5 rounded-xl border border-[#EDE2D3] text-sm"
                          />
                        </div>
                      </div>
                      <button
                        type="submit"
                        className="inline-flex items-center gap-2 bg-[#C65D27] hover:bg-[#a84d1e] text-white font-semibold text-sm px-6 py-3 rounded-full"
                      >
                        <Save className="w-4 h-4" />
                        <span>Simpan Perubahan</span>
                      </button>
                    </form>
                  )}
                </div>
              )}
            </div>
          </section>
        )}
      </main>

      {/* Footer */}
      <footer className="bg-[#242424] text-white/80 pt-14 pb-8">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="grid grid-cols-1 md:grid-cols-12 gap-10 pb-10 border-b border-white/10">
            <div className="md:col-span-5 space-y-4">
              <div className="flex items-center gap-3">
                <div className="w-10 h-10 rounded-xl bg-[#C65D27] text-white flex items-center justify-center">
                  <Flame className="w-5 h-5" />
                </div>
                <span className="font-bold text-lg text-white">{settings.brandName}</span>
              </div>
              <p className="text-sm text-white/60 leading-relaxed max-w-sm">
                {settings.address}
              </p>
              <p className="text-sm text-white/80 font-medium">
                WhatsApp: {settings.phoneDisplay}
              </p>
            </div>

            <div className="md:col-span-3 space-y-3">
              <h4 className="font-bold text-white text-sm uppercase tracking-wider">Navigasi</h4>
              <ul className="space-y-2 text-sm">
                <li><button onClick={() => navigateTo('home')} className="hover:text-[#C65D27]">Beranda</button></li>
                <li><button onClick={() => navigateTo('menu')} className="hover:text-[#C65D27]">Menu Restoran</button></li>
                <li><button onClick={() => navigateTo('about')} className="hover:text-[#C65D27]">Tentang Kami</button></li>
                <li><button onClick={() => navigateTo('contact')} className="hover:text-[#C65D27]">Lokasi & Kontak</button></li>
              </ul>
            </div>

            <div className="md:col-span-4 space-y-3">
              <h4 className="font-bold text-white text-sm uppercase tracking-wider">Google Maps</h4>
              <p className="text-sm text-white/60">
                Rating {settings.rating}/5.0 ({settings.reviewCount} ulasan pelanggan).
              </p>
              <a
                href={settings.googleMapsUrl}
                target="_blank"
                rel="noopener noreferrer"
                className="inline-flex items-center gap-2 text-sm font-semibold text-[#C65D27] hover:underline"
              >
                <span>Buka di Google Maps</span>
                <ExternalLink className="w-4 h-4" />
              </a>
            </div>
          </div>

          <div className="pt-6 text-center text-xs text-white/50">
            © {new Date().getFullYear()} {settings.brandName}. Hak cipta dilindungi.
          </div>
        </div>
      </footer>

      {/* ================= MODAL: PILIH RASA ================= */}
      {selectedFlavorModal && (
        <div className="fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
          <div className="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl space-y-5">
            <div className="flex items-start justify-between">
              <div>
                <h3 className="font-bold text-lg text-[#242424]">{selectedFlavorModal.name}</h3>
                <p className="text-sm font-bold text-[#C65D27] mt-0.5">{formatRp(selectedFlavorModal.price)}</p>
              </div>
              <button
                onClick={() => setSelectedFlavorModal(null)}
                className="p-1.5 rounded-full hover:bg-[#EDE2D3]/60"
              >
                <X className="w-5 h-5" />
              </button>
            </div>

            <div>
              <p className="text-xs font-semibold text-[#242424]/70 uppercase tracking-wider mb-2.5">Pilih Rasa Ayam:</p>
              <div className="space-y-2">
                {FLAVORS.map((flavor) => (
                  <button
                    key={flavor}
                    onClick={() => setTempFlavor(flavor)}
                    className={`w-full text-left px-4 py-3 rounded-xl border text-sm font-semibold flex items-center justify-between transition-colors ${
                      tempFlavor === flavor
                        ? 'border-[#C65D27] bg-[#C65D27]/10 text-[#C65D27]'
                        : 'border-[#EDE2D3] text-[#242424] hover:border-[#C65D27]/50'
                    }`}
                  >
                    <span>{flavor}</span>
                    {tempFlavor === flavor && <Check className="w-4 h-4" />}
                  </button>
                ))}
              </div>
            </div>

            <button
              onClick={() => addToCart(selectedFlavorModal, tempFlavor)}
              className="w-full py-3.5 rounded-full bg-[#C65D27] hover:bg-[#a84d1e] text-white font-semibold text-sm shadow-md"
            >
              Tambahkan ke Pesanan
            </button>
          </div>
        </div>
      )}

      {/* ================= SLIDE-OVER: CART & WHATSAPP CHECKOUT ================= */}
      {cartOpen && (
        <div className="fixed inset-0 z-50 flex justify-end bg-black/50 backdrop-blur-xs">
          <div className="w-full max-w-md bg-[#FFF9F0] h-full flex flex-col shadow-2xl">
            <div className="p-5 bg-white border-b border-[#EDE2D3] flex items-center justify-between">
              <div className="flex items-center gap-2">
                <ShoppingBag className="w-5 h-5 text-[#C65D27]" />
                <h2 className="font-bold text-lg text-[#242424]">Ringkasan Pesanan</h2>
              </div>
              <button
                onClick={() => setCartOpen(false)}
                className="p-2 rounded-full hover:bg-[#EDE2D3]/60"
              >
                <X className="w-5 h-5" />
              </button>
            </div>

            <div className="flex-1 overflow-y-auto p-5 space-y-4">
              {cart.length === 0 ? (
                <div className="text-center py-16">
                  <ShoppingBag className="w-12 h-12 text-[#EDE2D3] mx-auto mb-3" />
                  <p className="font-semibold text-[#242424]">Keranjang masih kosong</p>
                  <p className="text-xs text-[#242424]/60 mt-1">Pilih menu lezat kami terlebih dahulu.</p>
                </div>
              ) : (
                <>
                  {cart.map((item) => (
                    <div key={item.cartKey} className="bg-white p-3.5 rounded-2xl border border-[#EDE2D3] flex gap-3">
                      <img
                        src={item.image}
                        alt={item.name}
                        className="w-16 h-16 rounded-xl object-cover shrink-0 bg-[#EDE2D3]"
                      />
                      <div className="flex-1 min-w-0">
                        <h4 className="font-bold text-sm text-[#242424] truncate">{item.name}</h4>
                        {item.flavor && (
                          <p className="text-[11px] text-[#C65D27] font-medium">Rasa: {item.flavor}</p>
                        )}
                        <p className="text-xs font-bold text-[#242424]/80 mt-1">{formatRp(item.price * item.qty)}</p>

                        <div className="flex items-center justify-between mt-2">
                          <div className="flex items-center gap-2 bg-[#FFF9F0] rounded-full border border-[#EDE2D3] px-1 py-0.5">
                            <button
                              onClick={() => updateCartQty(item.cartKey, -1)}
                              className="w-6 h-6 rounded-full flex items-center justify-center hover:bg-[#EDE2D3]"
                            >
                              <Minus className="w-3 h-3" />
                            </button>
                            <span className="text-xs font-bold w-4 text-center">{item.qty}</span>
                            <button
                              onClick={() => updateCartQty(item.cartKey, 1)}
                              className="w-6 h-6 rounded-full flex items-center justify-center hover:bg-[#EDE2D3]"
                            >
                              <Plus className="w-3 h-3" />
                            </button>
                          </div>
                          <button
                            onClick={() => removeFromCart(item.cartKey)}
                            className="text-red-500 hover:text-red-700 p-1"
                          >
                            <Trash2 className="w-4 h-4" />
                          </button>
                        </div>
                      </div>
                    </div>
                  ))}

                  {/* Form Data Pemesan */}
                  <div className="bg-white p-4 rounded-2xl border border-[#EDE2D3] space-y-3 mt-4">
                    <h3 className="font-bold text-sm text-[#242424]">Data Pemesan</h3>
                    <div>
                      <label className="block text-xs font-medium text-[#242424]/70 mb-1">Nama Lengkap *</label>
                      <input
                        type="text"
                        value={customerName}
                        onChange={(e) => setCustomerName(e.target.value)}
                        placeholder="Contoh: Budi Santoso"
                        className="w-full px-3.5 py-2.5 rounded-xl border border-[#EDE2D3] text-sm focus:outline-none focus:ring-2 focus:ring-[#C65D27]/30"
                      />
                    </div>
                    <div>
                      <label className="block text-xs font-medium text-[#242424]/70 mb-1">Catatan (opsional)</label>
                      <textarea
                        rows={2}
                        value={orderNote}
                        onChange={(e) => setOrderNote(e.target.value)}
                        placeholder="Contoh: Sambal dipisah, minta sendok"
                        className="w-full px-3.5 py-2.5 rounded-xl border border-[#EDE2D3] text-sm focus:outline-none focus:ring-2 focus:ring-[#C65D27]/30"
                      />
                    </div>
                  </div>
                </>
              )}
            </div>

            {cart.length > 0 && (
              <div className="p-5 bg-white border-t border-[#EDE2D3] space-y-3">
                <div className="flex items-center justify-between text-sm">
                  <span className="text-[#242424]/70">Total ({totalCartItems} item)</span>
                  <span className="text-xl font-extrabold text-[#C65D27]">{formatRp(totalCartPrice)}</span>
                </div>
                <button
                  onClick={handleWhatsAppCheckout}
                  className="w-full py-3.5 rounded-full bg-[#C65D27] hover:bg-[#a84d1e] text-white font-semibold text-sm flex items-center justify-center gap-2 shadow-md transition-colors"
                >
                  <MessageCircle className="w-5 h-5" />
                  <span>Checkout via WhatsApp</span>
                </button>
              </div>
            )}
          </div>
        </div>
      )}

      {/* ================= ADMIN MODAL: TAMBAH / EDIT MENU ================= */}
      {isNewItemModal && (
        <div className="fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
          <div className="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl max-h-[90vh] overflow-y-auto">
            <div className="flex items-center justify-between mb-4">
              <h3 className="font-bold text-lg text-[#242424]">
                {editingItem ? 'Edit Menu' : 'Tambah Menu Baru'}
              </h3>
              <button onClick={() => setIsNewItemModal(false)} className="p-1.5 rounded-full hover:bg-[#EDE2D3]/60">
                <X className="w-5 h-5" />
              </button>
            </div>
            <form onSubmit={handleSaveMenuItem} className="space-y-4">
              <div>
                <label className="block text-xs font-semibold text-[#242424]/70 mb-1">Nama Produk *</label>
                <input
                  type="text"
                  required
                  value={itemForm.name}
                  onChange={(e) => setItemForm({ ...itemForm, name: e.target.value })}
                  className="w-full px-3.5 py-2.5 rounded-xl border border-[#EDE2D3] text-sm"
                />
              </div>
              <div className="grid grid-cols-2 gap-3">
                <div>
                  <label className="block text-xs font-semibold text-[#242424]/70 mb-1">Kategori</label>
                  <select
                    value={itemForm.category}
                    onChange={(e) => setItemForm({ ...itemForm, category: e.target.value })}
                    className="w-full px-3.5 py-2.5 rounded-xl border border-[#EDE2D3] text-sm bg-white"
                  >
                    {INITIAL_CATEGORIES.filter((c) => c !== 'Semua').map((c) => (
                      <option key={c} value={c}>{c}</option>
                    ))}
                  </select>
                </div>
                <div>
                  <label className="block text-xs font-semibold text-[#242424]/70 mb-1">Harga (Rp) *</label>
                  <input
                    type="number"
                    required
                    value={itemForm.price}
                    onChange={(e) => setItemForm({ ...itemForm, price: e.target.value })}
                    className="w-full px-3.5 py-2.5 rounded-xl border border-[#EDE2D3] text-sm"
                  />
                </div>
              </div>
              <div>
                <label className="block text-xs font-semibold text-[#242424]/70 mb-1">Deskripsi Singkat</label>
                <textarea
                  rows={2}
                  value={itemForm.description}
                  onChange={(e) => setItemForm({ ...itemForm, description: e.target.value })}
                  className="w-full px-3.5 py-2.5 rounded-xl border border-[#EDE2D3] text-sm"
                />
              </div>
              <div>
                <label className="block text-xs font-semibold text-[#242424]/70 mb-1">URL Foto Produk</label>
                <input
                  type="url"
                  value={itemForm.image}
                  onChange={(e) => setItemForm({ ...itemForm, image: e.target.value })}
                  className="w-full px-3.5 py-2.5 rounded-xl border border-[#EDE2D3] text-sm"
                />
              </div>
              <div className="flex items-center gap-6 pt-1">
                <label className="flex items-center gap-2 text-xs font-medium cursor-pointer">
                  <input
                    type="checkbox"
                    checked={itemForm.hasFlavor}
                    onChange={(e) => setItemForm({ ...itemForm, hasFlavor: e.target.checked })}
                    className="rounded text-[#C65D27]"
                  />
                  <span>Ada Pilihan Rasa</span>
                </label>
                <label className="flex items-center gap-2 text-xs font-medium cursor-pointer">
                  <input
                    type="checkbox"
                    checked={itemForm.featured}
                    onChange={(e) => setItemForm({ ...itemForm, featured: e.target.checked })}
                    className="rounded text-[#C65D27]"
                  />
                  <span>Tampilkan di Favorit</span>
                </label>
              </div>
              <div className="flex justify-end gap-2 pt-3">
                <button
                  type="button"
                  onClick={() => setIsNewItemModal(false)}
                  className="px-5 py-2.5 rounded-full border border-[#EDE2D3] text-sm font-semibold"
                >
                  Batal
                </button>
                <button
                  type="submit"
                  className="px-6 py-2.5 rounded-full bg-[#C65D27] hover:bg-[#a84d1e] text-white text-sm font-semibold"
                >
                  Simpan Menu
                </button>
              </div>
            </form>
          </div>
        </div>
      )}

      {/* ================= ADMIN MODAL: KONFIRMASI HAPUS ================= */}
      {deleteConfirmId && (
        <div className="fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
          <div className="bg-white rounded-3xl max-w-xs w-full p-6 text-center shadow-2xl space-y-4">
            <h3 className="font-bold text-lg text-[#242424]">Hapus Menu?</h3>
            <p className="text-xs text-[#242424]/70">Menu yang dihapus tidak dapat dikembalikan.</p>
            <div className="flex gap-2">
              <button
                onClick={() => setDeleteConfirmId(null)}
                className="flex-1 py-2.5 rounded-full border border-[#EDE2D3] text-sm font-semibold"
              >
                Batal
              </button>
              <button
                onClick={() => handleDeleteMenuItem(deleteConfirmId)}
                className="flex-1 py-2.5 rounded-full bg-red-600 text-white text-sm font-semibold hover:bg-red-700"
              >
                Hapus
              </button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

```
