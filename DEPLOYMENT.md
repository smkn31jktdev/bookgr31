# Panduan Deploy ke Vercel

## Persiapan

Project ini sudah dikonfigurasi untuk deploy ke Vercel dengan:

- ✅ Astro Vercel adapter terinstall
- ✅ Build configuration sudah diatur
- ✅ Static output mode
- ✅ vercel.json sudah dibuat

## Cara Deploy

### Opsi 1: Deploy via Vercel Dashboard (Paling Mudah)

1. **Push code ke GitHub**

   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin YOUR_GITHUB_REPO_URL
   git push -u origin main
   ```

2. **Import ke Vercel**
   - Buka [vercel.com](https://vercel.com)
   - Login dengan GitHub account
   - Click "Add New Project"
   - Import repository Anda
   - Vercel akan otomatis detect Astro project
   - Click "Deploy"

3. **Done!**
   - Website akan live dalam beberapa menit
   - Anda akan mendapat URL seperti: `https://your-project.vercel.app`

### Opsi 2: Deploy via Vercel CLI

1. **Install Vercel CLI**

   ```bash
   npm i -g vercel
   ```

2. **Login ke Vercel**

   ```bash
   vercel login
   ```

3. **Deploy**

   ```bash
   # Deploy ke preview
   vercel

   # Deploy ke production
   vercel --prod
   ```

### Opsi 3: Deploy via Git Integration (Auto Deploy)

Setelah setup awal via Dashboard:

- Setiap push ke branch `main` akan otomatis deploy ke production
- Setiap push ke branch lain akan otomatis deploy ke preview URL
- Pull request akan mendapat preview URL otomatis

## Konfigurasi Build

Vercel akan menggunakan settings berikut (sudah dikonfigurasi):

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "installCommand": "npm install",
  "devCommand": "npm run dev"
}
```

## Environment Variables

Project ini tidak memerlukan environment variables.

## Custom Domain (Opsional)

1. Buka project di Vercel Dashboard
2. Go to Settings → Domains
3. Add your custom domain
4. Follow DNS configuration instructions

## Troubleshooting

### Build Error

```bash
# Test build locally
npm run build

# Check output
npm run preview
```

### PDF Tidak Muncul

- Pastikan file PDF ada di `src/assets/Student_Manual_BookGR31.pdf`
- Check browser console untuk error
- Pastikan PDF.js CDN ter-load dengan benar

### Node Version Error

Project ini memerlukan Node.js >= 22.12.0. Update di Vercel:

1. Go to Settings → General
2. Set Node.js Version to 22.x

## Monitoring

Setelah deploy, Anda bisa monitor:

- **Analytics**: Vercel Dashboard → Analytics
- **Logs**: Vercel Dashboard → Deployments → View Function Logs
- **Performance**: Vercel Dashboard → Speed Insights

## Update Website

```bash
# Make changes
git add .
git commit -m "Update description"
git push

# Vercel akan otomatis deploy perubahan
```

## Rollback

Jika ada masalah:

1. Buka Vercel Dashboard
2. Go to Deployments
3. Find previous working deployment
4. Click "..." → Promote to Production

## Support

- [Astro Docs](https://docs.astro.build)
- [Vercel Docs](https://vercel.com/docs)
- [Vercel Support](https://vercel.com/support)
