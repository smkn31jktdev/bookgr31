# Student Manual Book Viewer

Website untuk menampilkan Student Manual Book Grade 31 dalam format PDF dengan fitur viewer yang responsif.

## Fitur

- 📄 PDF Viewer dengan navigasi halaman
- 🔍 Zoom in/out dan Fit to Width
- 📥 Download PDF
- 📱 Responsive design (Desktop, Tablet, Mobile)
- ⌨️ Keyboard navigation (Arrow keys)

## Tech Stack

- Astro
- PDF.js
- Lucide Icons
- CSS Custom Properties

## Development

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Deploy ke Vercel

### Cara 1: Via Vercel CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

### Cara 2: Via Vercel Dashboard

1. Push code ke GitHub repository
2. Buka [vercel.com](https://vercel.com)
3. Import repository
4. Vercel akan otomatis detect Astro project
5. Click Deploy

### Cara 3: Deploy Button

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=YOUR_REPO_URL)

## Environment Variables

Tidak ada environment variables yang diperlukan untuk project ini.

## License

MIT
