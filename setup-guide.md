# 🔥 Firebase + Netlify Setup Guide - UPDATED & FIXED

## ✅ WHAT'S BEEN FIXED

1. **✅ Orders now persist on refresh** - Firebase real-time listeners properly configured
2. **✅ Changed to Philippine Peso (₱)** - All dollar signs replaced with peso symbol
3. **✅ Added Menu Management** - New button in admin panel to add/remove dishes
4. **✅ Fixed table number bug** - Now correctly shows Table 2, 3, 4, etc. (not just Table 1)

---

## 🚀 Quick Setup (15 minutes)

### Step 1: Create Firebase Project (Free)

1. Go to **https://console.firebase.google.com/**
2. Click "Add project"
3. Enter project name: `restaurant-ordering` (or any name)
4. Disable Google Analytics (not needed)
5. Click "Create project"

### Step 2: Setup Realtime Database

1. In your Firebase project, click **"Realtime Database"** in left menu
2. Click **"Create Database"**
3. Select location: **United States** (or nearest)
4. Choose **"Start in test mode"** (we'll secure it later)
5. Click **"Enable"**

### Step 3: Get Firebase Configuration

1. Click the **gear icon** (⚙️) next to "Project Overview"
2. Click **"Project settings"**
3. Scroll down to **"Your apps"**
4. Click the **Web icon** (`</>`)
5. Register app name: `restaurant-app`
6. **DO NOT check** "Also set up Firebase Hosting"
7. Click **"Register app"**
8. **Copy the firebaseConfig object** (looks like this):

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyC...",
  authDomain: "your-project.firebaseapp.com",
  databaseURL: "https://your-project-default-rtdb.firebaseio.com",
  projectId: "your-project",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

### Step 4: Update config.js

1. Open the `config.js` file
2. **Replace ONLY these values** with your Firebase config:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY_HERE",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  databaseURL: "https://YOUR_PROJECT_ID-default-rtdb.firebaseio.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

3. Save the file

### Step 5: Deploy to Netlify

1. Go to **https://app.netlify.com**
2. Sign up / Log in (free account)
3. Click **"Add new site"** → **"Deploy manually"**
4. **Drag and drop** your entire folder with these files:
   - `index.html`
   - `menu.html`
   - `admin.html`
   - `config.js` ← **With your Firebase credentials**
   - `qr-generator.html`
5. Wait 10 seconds for deployment
6. You'll get a URL like: `https://random-name-12345.netlify.app`

### Step 6: Customize Your URL (Optional)

1. In Netlify, go to **Site settings**
2. Click **"Change site name"**
3. Enter: `your-restaurant-orders` (or any available name)
4. Your new URL: `https://your-restaurant-orders.netlify.app`

---

## ✅ Testing The Fixes

### Test 1: Table Numbers Work Correctly
1. Open: `https://your-site.netlify.app/menu.html?table=2`
2. Add items and place an order
3. Open admin panel: `https://your-site.netlify.app/admin.html`
4. **✅ Should show "Table 2"** (not Table 1!)

### Test 2: Orders Persist on Refresh
1. Place an order from any table
2. In admin panel, **refresh the page** (F5)
3. **✅ Orders should still be there!**

### Test 3: Philippine Peso Currency
1. Check menu prices
2. Check cart total
3. Check admin panel
4. **✅ Everything should show ₱ instead of $**

### Test 4: Menu Management
1. Go to admin panel: `https://your-site.netlify.app/admin.html`
2. Click **"📋 Manage Menu"** button
3. Fill in the form:
   - Dish Name: "Adobo"
   - Description: "Filipino chicken and pork stew"
   - Price: 250
   - Category: Main Course
4. Click "Add Dish to Menu"
5. Go to menu page and **refresh**
6. **✅ Your new dish should appear!**

---

## 🎯 New Features

### 1. Menu Management System

**How to Add New Dishes:**
1. Open admin panel
2. Click "📋 Manage Menu" button
3. Fill in dish details:
   - Name (required)
   - Description (optional)
   - Price in pesos (required)
   - Category (required)
4. Click "Add Dish to Menu"
5. Dish appears in menu automatically

**How to Remove Dishes:**
1. Open menu manager
2. Scroll to "Current Menu Items"
3. Click "Remove" on any custom dish
4. Confirm removal

**Categories Available:**
- 🍖 Main Course
- 🍹 Drinks
- 🍰 Desserts
- 🥗 Appetizers

### 2. Persistent Orders

Orders now stay in Firebase even when you:
- Refresh the page
- Close the browser
- Open from different device
- Clear browser cache

### 3. Unlimited Table Numbers

Previously: Only tables 1-5 worked
Now: Any table number works (1, 2, 3, 10, 25, 100, etc.)

---

## 📋 File Checklist

Make sure you upload these files to Netlify:
- ✅ `index.html` - Main page with bulk QR generator
- ✅ `menu.html` - **FIXED** Customer ordering (peso, table numbers)
- ✅ `admin.html` - **FIXED** Admin panel (peso, menu manager, persistent)
- ✅ `config.js` - Your Firebase config
- ✅ `qr-generator.html` - Individual QR code generator

---

## 🔧 Troubleshooting

### ❌ Problem: Orders disappear on refresh

**Solution:**
1. Check Firebase Realtime Database is enabled
2. Verify `databaseURL` in config.js is correct
3. Check Firebase console - orders should appear under "orders" node
4. Open browser console (F12) - look for Firebase errors

### ❌ Problem: Still showing Table 1 for all orders

**Solution:**
1. Make sure you uploaded the **NEW** menu.html file
2. Clear browser cache
3. Test with URL: `https://your-site.netlify.app/menu.html?table=5`
4. Check admin panel - should show "Table 5"

### ❌ Problem: Menu Manager not working

**Solution:**
1. Check Firebase connection in browser console
2. Make sure you uploaded the **NEW** admin.html file
3. Try adding a test dish
4. Check Firebase console under "menuItems" node

### ❌ Problem: Currency still showing dollars

**Solution:**
1. Hard refresh the page: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
2. Clear browser cache completely
3. Make sure you uploaded the **NEW** files (admin.html and menu.html)

---

## 🎨 Customization Tips

### Change Restaurant Name & Info

Edit `admin.html` - find this section (around line 670):

```html
<h2>🍽️ YOUR RESTAURANT</h2>
<p>123 Main Street</p>
<p>Phone: (555) 123-4567</p>
```

Replace with your restaurant's details.

### Add More Categories

Edit `menu.html` - find the `categoryEmojis` object (around line 287):

```javascript
const categoryEmojis = {
    'Main Course': '🍖',
    'Drinks': '🍹',
    'Desserts': '🍰',
    'Appetizers': '🥗',
    'Soups': '🍲',  // ADD NEW CATEGORY
    'Sides': '🍟'   // ADD NEW CATEGORY
};
```

Then add the option in `admin.html` category dropdown (around line 108):

```html
<option value="Soups">🍲 Soups</option>
<option value="Sides">🍟 Sides</option>
```

### Adjust Tax Rate

Edit `admin.html` - find this section (around line 716):

```html
<div class="receipt-total-row">
    <span>Tax (10%):</span>
    <span>₱${(order.total * 0.10).toFixed(2)}</span>
</div>
```

Change `0.10` to your tax rate (e.g., `0.12` for 12%)

---

## 💡 Usage Tips

### For Restaurant Staff

1. **Keep admin panel open** on kitchen tablet/computer
2. **Orders appear automatically** - no need to refresh
3. **Click "Start Preparing"** when you begin cooking
4. **Click "Mark Complete & Print"** when food is ready
5. **Print receipt** appears automatically
6. **Use "Manage Menu"** to add daily specials

### For Customers

1. **Scan QR code** on table
2. **Browse menu** and add items
3. **Review cart** and adjust quantities
4. **Place order** - goes directly to kitchen
5. **Wait for food** - kitchen receives order instantly

### For Owners

1. **Generate QR codes** for all tables using index.html or qr-generator.html
2. **Print and laminate** QR codes
3. **Place on tables** with clear instructions
4. **Add menu items** as needed through admin panel
5. **Monitor orders** in real-time

---

## 📊 Firebase Database Structure

Your Firebase will have this structure:

```
restaurant-ordering
├── orders/
│   ├── -N1234abcd/
│   │   ├── table: 2
│   │   ├── items: [...]
│   │   ├── total: 450.00
│   │   ├── timestamp: "2024-..."
│   │   └── status: "pending"
│   └── -N1235efgh/
│       └── ...
└── menuItems/
    ├── -M9876wxyz/
    │   ├── name: "Adobo"
    │   ├── description: "..."
    │   ├── price: 250
    │   ├── category: "Main Course"
    │   └── timestamp: "2024-..."
    └── -M9877abcd/
        └── ...
```

---

## 🔒 Security Setup (After Testing)

1. Go to Firebase Console → **Realtime Database**
2. Click **"Rules"** tab
3. Replace with:

```json
{
  "rules": {
    "orders": {
      ".read": true,
      ".write": true,
      ".indexOn": ["timestamp", "status"]
    },
    "menuItems": {
      ".read": true,
      ".write": true,
      ".indexOn": ["category"]
    }
  }
}
```

4. Click **"Publish"**

**Note:** This allows anyone to read/write. For production with authentication, you'd want stricter rules.

---

## 💰 Costs (Free Tier Limits)

**Firebase Realtime Database:**
- 100,000 reads/day
- 20,000 writes/day
- 1GB storage
- 10GB/month data transfer
- **Enough for 200-300 orders/day**

**Netlify:**
- 100GB bandwidth/month
- 300 build minutes/month
- **Perfect for restaurant site**

Both are FREE for small to medium restaurants! 🎉

---

## 🎉 What's Working Now

1. ✅ Orders persist after refresh (saved to Firebase)
2. ✅ Philippine Peso (₱) throughout entire system
3. ✅ Menu management system in admin panel
4. ✅ Table numbers work correctly (2, 3, 4, etc.)
5. ✅ Real-time order syncing across devices
6. ✅ QR code generation for unlimited tables
7. ✅ Print receipts with correct currency
8. ✅ Custom dishes appear in menu automatically

---

## 📞 Common Questions

**Q: Can I use this for multiple restaurants?**
A: Yes! Just create separate Firebase projects for each restaurant.

**Q: Can I remove the default menu items?**
A: The default items are hardcoded in menu.html. You can edit them or comment them out if you only want custom items.

**Q: How do I backup my orders?**
A: In Firebase Console, go to Realtime Database → Export JSON. Save the file.

**Q: Can I add photos to menu items?**
A: Not yet, but you can add that feature by modifying the menu system to include image URLs.

**Q: What if Firebase goes down?**
A: There's a localStorage fallback that works offline (but won't sync across devices).

---

**You're all set! 🎉**

Your restaurant ordering system now has:
- ✅ Persistent orders
- ✅ Philippine Peso currency
- ✅ Menu management
- ✅ Working table numbers
- ✅ Real-time syncing

Enjoy your new ordering system! 🍽️
