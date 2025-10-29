<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GreenLeaf - Houseplants Store</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://unpkg.com/redux@4.2.1/dist/redux.min.js"></script>
    <style>
        :root {
            --primary-color: #2e7d32;
            --secondary-color: #4caf50;
            --accent-color: #8bc34a;
            --light-color: #e8f5e9;
            --dark-color: #1b5e20;
            --text-color: #333;
            --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f9f9f9;
            color: var(--text-color);
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background-color: white;
            box-shadow: var(--shadow);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 0;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: var(--primary-color);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo i {
            color: var(--secondary-color);
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            color: var(--text-color);
            text-decoration: none;
            font-weight: 500;
            padding: 0.5rem 0;
            position: relative;
            transition: color 0.3s ease;
        }

        nav a:hover {
            color: var(--primary-color);
        }

        nav a.active {
            color: var(--primary-color);
            font-weight: 600;
        }

        nav a.active::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 2px;
            background-color: var(--primary-color);
        }

        .cart-icon {
            position: relative;
            cursor: pointer;
        }

        .cart-count {
            position: absolute;
            top: -8px;
            right: -8px;
            background-color: var(--accent-color);
            color: white;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 0.8rem;
            font-weight: bold;
        }

        /* Landing Page */
        .landing {
            height: 80vh;
            background: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), 
                        url('https://images.unsplash.com/photo-1416879595882-3373a0480b5b?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
        }

        .landing-content {
            max-width: 800px;
            padding: 2rem;
        }

        .landing h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .landing p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            opacity: 0.9;
        }

        .btn {
            display: inline-block;
            background-color: var(--secondary-color);
            color: white;
            padding: 0.8rem 1.5rem;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: 600;
            text-decoration: none;
            transition: background-color 0.3s ease;
        }

        .btn:hover {
            background-color: var(--primary-color);
        }

        /* Product Listing Page */
        .products-page {
            padding: 3rem 0;
        }

        .page-title {
            text-align: center;
            margin-bottom: 2rem;
            color: var(--primary-color);
        }

        .categories {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-bottom: 2rem;
            flex-wrap: wrap;
        }

        .category-btn {
            background-color: white;
            border: 1px solid var(--primary-color);
            color: var(--primary-color);
            padding: 0.5rem 1rem;
            border-radius: 20px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .category-btn.active, .category-btn:hover {
            background-color: var(--primary-color);
            color: white;
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 2rem;
        }

        .product-card {
            background-color: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: transform 0.3s ease;
        }

        .product-card:hover {
            transform: translateY(-5px);
        }

        .product-image {
            height: 200px;
            width: 100%;
            object-fit: cover;
        }

        .product-content {
            padding: 1.5rem;
        }

        .product-name {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
            color: var(--primary-color);
        }

        .product-price {
            font-weight: bold;
            font-size: 1.1rem;
            margin-bottom: 1rem;
            color: var(--dark-color);
        }

        .add-to-cart {
            width: 100%;
            background-color: var(--secondary-color);
            color: white;
            border: none;
            padding: 0.7rem;
            border-radius: 4px;
            cursor: pointer;
            font-weight: 600;
            transition: background-color 0.3s ease;
        }

        .add-to-cart:hover:not(:disabled) {
            background-color: var(--primary-color);
        }

        .add-to-cart:disabled {
            background-color: #cccccc;
            cursor: not-allowed;
        }

        /* Shopping Cart Page */
        .cart-page {
            padding: 3rem 0;
        }

        .cart-summary {
            background-color: white;
            padding: 1.5rem;
            border-radius: 8px;
            box-shadow: var(--shadow);
            margin-bottom: 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .cart-totals {
            font-size: 1.2rem;
        }

        .cart-totals span {
            font-weight: bold;
            color: var(--primary-color);
        }

        .cart-actions {
            display: flex;
            gap: 1rem;
        }

        .cart-items {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }

        .cart-item {
            background-color: white;
            padding: 1.5rem;
            border-radius: 8px;
            box-shadow: var(--shadow);
            display: flex;
            align-items: center;
            gap: 1.5rem;
        }

        .cart-item-image {
            width: 100px;
            height: 100px;
            object-fit: cover;
            border-radius: 8px;
        }

        .cart-item-details {
            flex: 1;
        }

        .cart-item-name {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
            color: var(--primary-color);
        }

        .cart-item-price {
            font-weight: bold;
            color: var(--dark-color);
        }

        .cart-item-controls {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .quantity-controls {
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .quantity-btn {
            background-color: var(--light-color);
            border: none;
            width: 30px;
            height: 30px;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            cursor: pointer;
            transition: background-color 0.3s ease;
        }

        .quantity-btn:hover {
            background-color: var(--accent-color);
            color: white;
        }

        .quantity {
            font-weight: bold;
            min-width: 30px;
            text-align: center;
        }

        .delete-btn {
            background-color: #f44336;
            color: white;
            border: none;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            cursor: pointer;
            transition: background-color 0.3s ease;
        }

        .delete-btn:hover {
            background-color: #d32f2f;
        }

        .checkout-btn {
            background-color: var(--primary-color);
        }

        .continue-shopping {
            background-color: transparent;
            color: var(--primary-color);
            border: 1px solid var(--primary-color);
        }

        .continue-shopping:hover {
            background-color: var(--light-color);
        }

        /* Footer */
        footer {
            background-color: var(--dark-color);
            color: white;
            text-align: center;
            padding: 2rem 0;
            margin-top: 3rem;
        }

        /* GitHub Link */
        .github-link {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background-color: #333;
            color: white;
            padding: 0.7rem 1rem;
            border-radius: 30px;
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 0.5rem;
            box-shadow: var(--shadow);
            z-index: 100;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                gap: 1rem;
            }
            
            nav ul {
                gap: 1rem;
            }
            
            .landing h1 {
                font-size: 2rem;
            }
            
            .cart-item {
                flex-direction: column;
                text-align: center;
            }
            
            .cart-summary {
                flex-direction: column;
                gap: 1rem;
                text-align: center;
            }
            
            .cart-actions {
                justify-content: center;
            }
        }
    </style>
</head>
<body>
    <!-- Header with navigation and cart icon -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <i class="fas fa-leaf"></i>
                    <span>GreenLeaf</span>
                </div>
                <nav>
                    <ul>
                        <li><a href="#" class="nav-link active" data-page="landing">Home</a></li>
                        <li><a href="#" class="nav-link" data-page="products">Products</a></li>
                        <li><a href="#" class="nav-link" data-page="cart">Cart</a></li>
                    </ul>
                </nav>
                <div class="cart-icon" id="cart-icon">
                    <i class="fas fa-shopping-cart"></i>
                    <span class="cart-count" id="cart-count">0</span>
                </div>
            </div>
        </div>
    </header>

    <!-- Landing Page -->
    <section id="landing" class="page-section">
        <div class="landing">
            <div class="landing-content">
                <h1>GreenLeaf Houseplants</h1>
                <p>Bring nature indoors with our beautiful selection of houseplants. From low-maintenance succulents to statement fiddle-leaf figs, we have the perfect plant for every space and skill level.</p>
                <a href="#" class="btn" id="get-started">Get Started</a>
            </div>
        </div>
    </section>

    <!-- Product Listing Page -->
    <section id="products" class="page-section" style="display: none;">
        <div class="products-page">
            <div class="container">
                <h2 class="page-title">Our Plants</h2>
                <div class="categories">
                    <button class="category-btn active" data-category="all">All Plants</button>
                    <button class="category-btn" data-category="succulents">Succulents</button>
                    <button class="category-btn" data-category="tropical">Tropical</button>
                    <button class="category-btn" data-category="flowering">Flowering</button>
                </div>
                <div class="products-grid" id="products-grid">
                    <!-- Products will be dynamically added here -->
                </div>
            </div>
        </div>
    </section>

    <!-- Shopping Cart Page -->
    <section id="cart" class="page-section" style="display: none;">
        <div class="cart-page">
            <div class="container">
                <h2 class="page-title">Your Shopping Cart</h2>
                <div class="cart-summary">
                    <div class="cart-totals">
                        Total Items: <span id="total-items">0</span> | 
                        Total Cost: $<span id="total-cost">0.00</span>
                    </div>
                    <div class="cart-actions">
                        <button class="btn checkout-btn" id="checkout-btn">Checkout</button>
                        <button class="btn continue-shopping" id="continue-shopping">Continue Shopping</button>
                    </div>
                </div>
                <div class="cart-items" id="cart-items">
                    <!-- Cart items will be dynamically added here -->
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>&copy; 2025 GreenLeaf Houseplants. All rights reserved.</p>
        </div>
    </footer>

    <!-- GitHub Link -->
    <a href="https://github.com/ayushsingh/houseplants-store" class="github-link" target="_blank">
        <i class="fab fa-github"></i> GitHub
    </a>

    <script>
        // Redux Store Setup
        const initialState = {
            cart: [],
            products: [
                {
                    id: 1,
                    name: "Snake Plant",
                    price: 24.99,
                    category: "succulents",
                    image: "https://images.unsplash.com/photo-1593482892290-6c43ace0561b?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80",
                    inCart: false
                },
                {
                    id: 2,
                    name: "Fiddle Leaf Fig",
                    price: 49.99,
                    category: "tropical",
                    image: "https://images.unsplash.com/photo-1594736797933-d0c1385d7e7e?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2074&q=80",
                    inCart: false
                },
                {
                    id: 3,
                    name: "Peace Lily",
                    price: 29.99,
                    category: "flowering",
                    image: "https://images.unsplash.com/photo-1596627117032-54d9e92e6f4a?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80",
                    inCart: false
                },
                {
                    id: 4,
                    name: "ZZ Plant",
                    price: 34.99,
                    category: "succulents",
                    image: "https://images.unsplash.com/photo-1596541223130-54df323d3e5c?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2071&q=80",
                    inCart: false
                },
                {
                    id: 5,
                    name: "Monstera Deliciosa",
                    price: 39.99,
                    category: "tropical",
                    image: "https://images.unsplash.com/photo-1614594975525-e45190c55d0b?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80",
                    inCart: false
                },
                {
                    id: 6,
                    name: "African Violet",
                    price: 19.99,
                    category: "flowering",
                    image: "https://images.unsplash.com/photo-1593483316242-3c2f5d2937a3?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80",
                    inCart: false
                }
            ]
        };

        // Action Types
        const ADD_TO_CART = 'ADD_TO_CART';
        const REMOVE_FROM_CART = 'REMOVE_FROM_CART';
        const INCREASE_QUANTITY = 'INCREASE_QUANTITY';
        const DECREASE_QUANTITY = 'DECREASE_QUANTITY';
        const DELETE_ITEM = 'DELETE_ITEM';

        // Action Creators
        const addToCart = (product) => ({
            type: ADD_TO_CART,
            payload: product
        });

        const removeFromCart = (productId) => ({
            type: REMOVE_FROM_CART,
            payload: productId
        });

        const increaseQuantity = (productId) => ({
            type: INCREASE_QUANTITY,
            payload: productId
        });

        const decreaseQuantity = (productId) => ({
            type: DECREASE_QUANTITY,
            payload: productId
        });

        const deleteItem = (productId) => ({
            type: DELETE_ITEM,
            payload: productId
        });

        // Reducer
        const cartReducer = (state = initialState, action) => {
            switch (action.type) {
                case ADD_TO_CART:
                    const existingItem = state.cart.find(item => item.id === action.payload.id);
                    if (existingItem) {
                        return {
                            ...state,
                            cart: state.cart.map(item =>
                                item.id === action.payload.id
                                    ? { ...item, quantity: item.quantity + 1 }
                                    : item
                            ),
                            products: state.products.map(product =>
                                product.id === action.payload.id
                                    ? { ...product, inCart: true }
                                    : product
                            )
                        };
                    } else {
                        return {
                            ...state,
                            cart: [...state.cart, { ...action.payload, quantity: 1 }],
                            products: state.products.map(product =>
                                product.id === action.payload.id
                                    ? { ...product, inCart: true }
                                    : product
                            )
                        };
                    }
                
                case REMOVE_FROM_CART:
                    return {
                        ...state,
                        cart: state.cart.filter(item => item.id !== action.payload),
                        products: state.products.map(product =>
                            product.id === action.payload
                                ? { ...product, inCart: false }
                                : product
                        )
                    };
                
                case INCREASE_QUANTITY:
                    return {
                        ...state,
                        cart: state.cart.map(item =>
                            item.id === action.payload
                                ? { ...item, quantity: item.quantity + 1 }
                                : item
                        )
                    };
                
                case DECREASE_QUANTITY:
                    return {
                        ...state,
                        cart: state.cart.map(item =>
                            item.id === action.payload
                                ? { ...item, quantity: Math.max(1, item.quantity - 1) }
                                : item
                        )
                    };
                
                case DELETE_ITEM:
                    return {
                        ...state,
                        cart: state.cart.filter(item => item.id !== action.payload),
                        products: state.products.map(product =>
                            product.id === action.payload
                                ? { ...product, inCart: false }
                                : product
                        )
                    };
                
                default:
                    return state;
            }
        };

        // Create Store
        const store = Redux.createStore(cartReducer);

        // DOM Elements
        const cartCount = document.getElementById('cart-count');
        const totalItems = document.getElementById('total-items');
        const totalCost = document.getElementById('total-cost');
        const productsGrid = document.getElementById('products-grid');
        const cartItems = document.getElementById('cart-items');
        const navLinks = document.querySelectorAll('.nav-link');
        const pageSections = document.querySelectorAll('.page-section');
        const categoryBtns = document.querySelectorAll('.category-btn');
        const getStartedBtn = document.getElementById('get-started');
        const continueShoppingBtn = document.getElementById('continue-shopping');
        const checkoutBtn = document.getElementById('checkout-btn');
        const cartIcon = document.getElementById('cart-icon');

        // Render Products
        const renderProducts = (category = 'all') => {
            const state = store.getState();
            const filteredProducts = category === 'all' 
                ? state.products 
                : state.products.filter(product => product.category === category);
            
            productsGrid.innerHTML = '';
            
            filteredProducts.forEach(product => {
                const productCard = document.createElement('div');
                productCard.className = 'product-card';
                productCard.innerHTML = `
                    <img src="${product.image}" alt="${product.name}" class="product-image">
                    <div class="product-content">
                        <h3 class="product-name">${product.name}</h3>
                        <p class="product-price">$${product.price.toFixed(2)}</p>
                        <button class="add-to-cart" data-id="${product.id}" ${product.inCart ? 'disabled' : ''}>
                            ${product.inCart ? 'Added to Cart' : 'Add to Cart'}
                        </button>
                    </div>
                `;
                productsGrid.appendChild(productCard);
            });
            
            // Add event listeners to Add to Cart buttons
            document.querySelectorAll('.add-to-cart').forEach(button => {
                button.addEventListener('click', (e) => {
                    const productId = parseInt(e.target.getAttribute('data-id'));
                    const product = state.products.find(p => p.id === productId);
                    store.dispatch(addToCart(product));
                });
            });
        };

        // Render Cart
        const renderCart = () => {
            const state = store.getState();
            const cart = state.cart;
            
            // Update cart count
            const itemCount = cart.reduce((total, item) => total + item.quantity, 0);
            cartCount.textContent = itemCount;
            
            // Update cart totals
            const cost = cart.reduce((total, item) => total + (item.price * item.quantity), 0);
            totalItems.textContent = itemCount;
            totalCost.textContent = cost.toFixed(2);
            
            // Render cart items
            cartItems.innerHTML = '';
            
            if (cart.length === 0) {
                cartItems.innerHTML = '<p style="text-align: center; padding: 2rem;">Your cart is empty</p>';
                return;
            }
            
            cart.forEach(item => {
                const cartItem = document.createElement('div');
                cartItem.className = 'cart-item';
                cartItem.innerHTML = `
                    <img src="${item.image}" alt="${item.name}" class="cart-item-image">
                    <div class="cart-item-details">
                        <h3 class="cart-item-name">${item.name}</h3>
                        <p class="cart-item-price">$${item.price.toFixed(2)}</p>
                    </div>
                    <div class="cart-item-controls">
                        <div class="quantity-controls">
                            <button class="quantity-btn decrease-btn" data-id="${item.id}">-</button>
                            <span class="quantity">${item.quantity}</span>
                            <button class="quantity-btn increase-btn" data-id="${item.id}">+</button>
                        </div>
                        <button class="delete-btn" data-id="${item.id}">Delete</button>
                    </div>
                `;
                cartItems.appendChild(cartItem);
            });
            
            // Add event listeners to cart controls
            document.querySelectorAll('.increase-btn').forEach(button => {
                button.addEventListener('click', (e) => {
                    const productId = parseInt(e.target.getAttribute('data-id'));
                    store.dispatch(increaseQuantity(productId));
                });
            });
            
            document.querySelectorAll('.decrease-btn').forEach(button => {
                button.addEventListener('click', (e) => {
                    const productId = parseInt(e.target.getAttribute('data-id'));
                    store.dispatch(decreaseQuantity(productId));
                });
            });
            
            document.querySelectorAll('.delete-btn').forEach(button => {
                button.addEventListener('click', (e) => {
                    const productId = parseInt(e.target.getAttribute('data-id'));
                    store.dispatch(deleteItem(productId));
                });
            });
        };

        // Navigation
        const showPage = (pageId) => {
            pageSections.forEach(section => {
                section.style.display = section.id === pageId ? 'block' : 'none';
            });
            
            navLinks.forEach(link => {
                if (link.getAttribute('data-page') === pageId) {
                    link.classList.add('active');
                } else {
                    link.classList.remove('active');
                }
            });
            
            if (pageId === 'products') {
                renderProducts();
            } else if (pageId === 'cart') {
                renderCart();
            }
        };

        // Event Listeners
        navLinks.forEach(link => {
            link.addEventListener('click', (e) => {
                e.preventDefault();
                const page = e.target.getAttribute('data-page');
                showPage(page);
            });
        });

        categoryBtns.forEach(btn => {
            btn.addEventListener('click', (e) => {
                categoryBtns.forEach(b => b.classList.remove('active'));
                e.target.classList.add('active');
                const category = e.target.getAttribute('data-category');
                renderProducts(category);
            });
        });

        getStartedBtn.addEventListener('click', (e) => {
            e.preventDefault();
            showPage('products');
        });

        continueShoppingBtn.addEventListener('click', (e) => {
            e.preventDefault();
            showPage('products');
        });

        checkoutBtn.addEventListener('click', () => {
            alert('Coming Soon! Checkout functionality will be implemented in the next version.');
        });

        cartIcon.addEventListener('click', () => {
            showPage('cart');
        });

        // Subscribe to store changes
        store.subscribe(() => {
            renderCart();
            const state = store.getState();
            renderProducts(document.querySelector('.category-btn.active').getAttribute('data-category'));
        });

        // Initialize
        renderProducts();
        renderCart();
    </script>
</body>
</html>
