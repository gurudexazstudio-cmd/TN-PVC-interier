# Mobile App & Backend Integration Guide

This guide explains how to connect the TN-PVC Interiors mobile app to the backend API.

## Architecture Overview

```
┌─────────────────────┐
│   Mobile App        │
│  (React Native)     │
└──────────┬──────────┘
           │ HTTP/REST API
           │ JWT Authentication
           ▼
┌─────────────────────┐
│   Backend API       │
│  (Express/Node.js)  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   PostgreSQL        │
│   Database          │
└─────────────────────┘
```

## Setup Steps

### 1. Start Backend Server

```bash
cd backend
npm install
cp env.example .env
# Edit .env with your database URL
npm run db:generate
npm run db:migrate
npm run db:seed
npm run dev
```

Backend will run on `http://localhost:3000`

### 2. Update Mobile App API Configuration

Edit `tn-pvc-interiors/src/api/client.ts`:

```typescript
import axios from 'axios';
import Constants from 'expo-constants';
import * as SecureStore from 'expo-secure-store';

// Development
const baseURL = 'http://localhost:3000/api';

// For physical device, use your computer's IP:
// const baseURL = 'http://192.168.1.100:3000/api';

// Production
// const baseURL = 'https://your-api-domain.com/api';

export const api = axios.create({
  baseURL,
});

api.interceptors.request.use(async (config) => {
  const token = await SecureStore.getItemAsync('dexaz-token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

### 3. Update Authentication Store

Update `tn-pvc-interiors/src/store/authStore.ts` to use the backend API:

```typescript
import { api } from '../api/client';

export const useAuthStore = create<AuthStore>((set, get) => ({
  // ... existing code ...
  
  login: async (email: string, password: string) => {
    const response = await api.post('/auth/login', { email, password });
    const { user, token } = response.data.data;
    
    await AsyncStorage.multiSet([
      [AUTH_STORAGE_KEY, JSON.stringify(user)],
      [TOKEN_STORAGE_KEY, token],
    ]);
    
    set({ user, isAuthenticated: true, token });
  },
  
  signup: async (email: string, password: string, name: string, phone?: string) => {
    const response = await api.post('/auth/register', {
      email,
      password,
      name,
      phone,
    });
    const { user, token } = response.data.data;
    
    await AsyncStorage.multiSet([
      [AUTH_STORAGE_KEY, JSON.stringify(user)],
      [TOKEN_STORAGE_KEY, token],
    ]);
    
    set({ user, isAuthenticated: true, token });
  },
  
  // ... rest of the code ...
}));
```

## API Endpoints Mapping

### Authentication
- **Register**: `POST /api/auth/register`
- **Login**: `POST /api/auth/login`
- **Get Current User**: `GET /api/auth/me`

### Products
- **List Products**: `GET /api/products?categoryId=xxx&search=query`
- **Get Product**: `GET /api/products/:id`
- **List Categories**: `GET /api/products/categories`

### Locations
- **List Locations**: `GET /api/locations?city=Chennai&isAvailable=true`
- **Get Location**: `GET /api/locations/:id`

### Orders
- **Create Order**: `POST /api/orders` (protected)
- **Get My Orders**: `GET /api/orders` (protected)
- **Get Order**: `GET /api/orders/:id` (protected)

### Notifications
- **Get Notifications**: `GET /api/notifications` (protected)
- **Unread Count**: `GET /api/notifications/unread-count` (protected)
- **Mark as Read**: `PATCH /api/notifications/:id/read` (protected)
- **Mark All Read**: `PATCH /api/notifications/read-all` (protected)

### Contact
- **Submit Contact**: `POST /api/contact`

### Search
- **Global Search**: `GET /api/search?q=query`

## Example Integration

### Fetching Products in Shopping Screen

```typescript
// In ShoppingScreen.tsx
import { useEffect, useState } from 'react';
import { api } from '../api/client';

export const ShoppingScreen: React.FC = () => {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchProducts = async () => {
      try {
        const response = await api.get('/products');
        setProducts(response.data.data);
      } catch (error) {
        console.error('Failed to fetch products:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchProducts();
  }, []);

  // ... rest of component
};
```

### Fetching Locations in Map Screen

```typescript
// In MapScreen.tsx
import { useEffect, useState } from 'react';
import { api } from '../api/client';

export const MapScreen: React.FC = () => {
  const [locations, setLocations] = useState([]);

  useEffect(() => {
    const fetchLocations = async () => {
      try {
        const response = await api.get('/locations');
        setLocations(response.data.data);
      } catch (error) {
        console.error('Failed to fetch locations:', error);
      }
    };

    fetchLocations();
  }, []);

  // ... rest of component
};
```

### Creating an Order

```typescript
import { api } from '../api/client';
import { useAuthStore } from '../store/authStore';

const createOrder = async (items: CartItem[], shippingAddress: Address) => {
  try {
    const response = await api.post('/orders', {
      items: items.map(item => ({
        productId: item.id,
        quantity: item.quantity,
      })),
      shippingAddress,
      paymentMethod: 'online',
    });
    
    return response.data.data;
  } catch (error) {
    console.error('Failed to create order:', error);
    throw error;
  }
};
```

## Testing on Physical Device

When testing on a physical device, you need to use your computer's IP address instead of `localhost`:

1. **Find your IP address:**
   - Windows: `ipconfig` (look for IPv4 Address)
   - Mac/Linux: `ifconfig` or `ip addr`

2. **Update API URL:**
   ```typescript
   const baseURL = 'http://192.168.1.100:3000/api'; // Replace with your IP
   ```

3. **Ensure both devices are on the same network**

4. **Allow firewall access** for port 3000

## Error Handling

Update error handling in the API client:

```typescript
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      // Token expired or invalid
      await SecureStore.deleteItemAsync('dexaz-token');
      await SecureStore.deleteItemAsync('dexaz-auth');
      // Redirect to login
    }
    return Promise.reject(error);
  }
);
```

## Environment Configuration

Create environment-specific config:

```typescript
// src/config/api.ts
const ENV = {
  development: 'http://localhost:3000/api',
  staging: 'https://staging-api.tnpvcinteriors.com/api',
  production: 'https://api.tnpvcinteriors.com/api',
};

export const API_URL = ENV[process.env.NODE_ENV || 'development'];
```

## Next Steps

1. ✅ Backend API is ready
2. ✅ Database schema is set up
3. ✅ Seed data is available
4. 🔄 Update mobile app API calls
5. 🔄 Test all endpoints
6. 🔄 Deploy backend to production
7. 🔄 Update mobile app with production URL

## Support

For issues or questions:
- Check backend logs: `npm run dev` output
- Check database: `npm run db:studio`
- Verify API: Use Postman or curl
- Check mobile app logs: Expo DevTools

