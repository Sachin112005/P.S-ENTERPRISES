P.S. ENTERPRISES — GitHub Pages deployment package

Is package ko GitHub repository ke main branch ke root me upload karein. Isme latest app index.html, PWA manifest, service worker, icons aur GitHub Actions Pages workflow shamil hain.

PHONE STEPS:
1. GitHub par Sachin112005/P.S-ENTERPRISES repository kholen.
2. Add file > Upload files par jaakar is ZIP ko pehle phone me extract karein.
3. Extracted folder ke andar ki files/folders ko repository root me upload karein; .github folder bhi upload hona chahiye.
4. Commit changes to main.
5. Repository Settings > Pages me Build and deployment source ko GitHub Actions select karein.
6. Actions tab me Deploy P.S. ENTERPRISES PWA workflow ka green success status dekhein.
7. Deployment URL ko Chrome me kholkar Install app / Add to Home screen karein.

IMPORTANT:
- Is package ko upload karna hosting/deployment ko trigger karega; abhi website live nahi hui hai.
- Repository me pehle se maujood index.html purana V6 app tha; yeh package latest dark luxury app ko root index.html se replace karne ke liye hai.
- GitHub Pages URL deploy hone ke baad hi TWA/APK package ka domain aur signing details final kiye ja sakte hain.
- Supabase URL/key embedded frontend values hain; service_role key kabhi add na karein.
- Production se pehle login, RLS, purchase/sales/returns, backup/restore ka end-to-end test karein.
