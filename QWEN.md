# Rouhy Wears - Project Context

## Project Overview

**Rouhy Wears** is a Progressive Web App (PWA) e-commerce storefront for a women's fashion boutique based in Coimbatore, India. The application showcases and sells elegant women's clothing including Kurtis, Co-ord Sets, Party Wear, Sharara, Western wear, Hijabs, and Kids wear.

### Key Features
- **Product Catalog**: 13 products across 7 categories with dynamic filtering
- **Shopping Cart**: Add/remove items, quantity management, localStorage persistence
- **PWA Support**: Service worker for offline caching, installable app experience
- **Responsive Design**: Mobile-first with breakpoints for tablet and desktop
- **Category Navigation**: Scrollable category selector with icons
- **Toast Notifications**: User feedback for cart actions

### Tech Stack
- **Frontend**: Vanilla HTML5, CSS3, JavaScript (ES6+)
- **Styling**: CSS Custom Properties (variables), CSS Grid, Flexbox
- **PWA**: Service Worker, Web App Manifest
- **Storage**: localStorage for cart persistence

## Project Structure

```
ecomv0.0.1/
├── index.html          # Main HTML structure
├── style.css           # Complete styling with CSS variables
├── app.js              # Application logic, cart, product rendering
├── sw.js               # Service Worker for offline support
├── manifest.json       # PWA manifest for installability
├── README.md           # Project readme
├── QWEN.md             # This context file
├── *.jpg               # Product images (13 women's clothing + banners)
└── assets/             # (Referenced but may need creation)
    ├── favicon.png
    ├── icon-192x192.png
    └── icon-512x512.png
```

## Building and Running

### Local Development
No build step required. Serve the files using any static file server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (npx)
npx serve .

# Using PHP
php -S localhost:8000
```

Then open `http://localhost:8000` in a browser.

### Deployment
The app is designed to work on:
- **GitHub Pages**: Image paths use relative `./` prefix for compatibility
- **Any static host**: Netlify, Vercel, Apache, Nginx

### PWA Installation
When served over HTTPS (or localhost), the app will prompt users to install it as a native-like application.

## Development Conventions

### Code Style
- **CSS**: BEM-inspired naming, CSS variables for theming, organized sections with comment headers
- **JavaScript**: ES6+ features (arrow functions, template literals, destructuring), modular function organization
- **HTML**: Semantic structure with ARIA-friendly elements

### Color Palette (CSS Variables)
| Variable | Value | Usage |
|----------|-------|-------|
| `--primary-pink` | #d4a5a5 | Primary buttons, accents |
| `--soft-pink` | #f5e6e8 | Backgrounds |
| `--cream` | #faf8f5 | Page background |
| `--gold` | #c9a962 | Accent highlights |
| `--text-dark` | #2d2d2d | Primary text |

### Product Catalog Structure
Products are defined in `app.js` as an array of objects:
```javascript
{
    id: 1,
    imageUrl: './women-clothing-img/women-clothing-1.jpg',
    title: 'Product Name',
    description: 'Description',
    sizes: ['S', 'M', 'L'],
    price: 699,  // In INR (₹)
    category: 'kurtis'  // kurtis, co-ord, party, sharara, western, hijabs, kids
}
```

### Known Issues / TODOs
1. **Missing `assets/` folder**: Referenced in HTML/manifest but not present in repo
   - Need: `favicon.png`, `icon-192x192.png`, `icon-512x512.png`, `placeholder.jpg`
2. **Image path mismatch**: `app.js` references `Women's-clothing-img/` subfolder, but images are in root
3. **Banner image path**: References `./Banner-img/Banner01.jpg` but file is in root
4. **Checkout functionality**: Button exists but no implementation

## Business Information

**Store Name**: Rouhy Wears  
**Location**: Karumbukadai, Saramedu Mainroad, Coimbatore  
**Contact**: 8056857703, 9498109706  
**Instagram**: @Rouhywears  

**Promotional Offers**:
- Free shipping on orders above ₹999
- Use code: `ROUHY10` for 10% off
