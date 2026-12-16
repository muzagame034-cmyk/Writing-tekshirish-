# BandCheck (Netlify)

1. Loyihani GitHub'ga yuklang (yoki pastdagi CLI usulidan foydalaning).
2. Netlify: Add new project -> Import an existing project -> GitHub repo. Sozlamalar netlify.toml'dan olinadi.
3. Environment variables: GEMINI_API_KEY = kalitingiz. Keyin qayta deploy qiling.

CLI usuli: `npm install`, `npx netlify-cli deploy --build --prod`
Kompyuterda sinash: `.env` faylga `GEMINI_API_KEY=...` yozib, `npx netlify-cli dev`

Diqqat: netlify.com'ga papkani sudrab tashlash (drag and drop) usulida server funksiyasi ishlamaydi.
