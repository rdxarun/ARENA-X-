ARENA X – REAL BACKEND PROJECT

इस ZIP में Supabase URL और Publishable Key सेट हैं। यह Secret/Service Role key का उपयोग नहीं करता।

महत्वपूर्ण:
- यह Next.js project है, static HTML नहीं। इसे Netlify Drop पर ZIP की तरह सीधे अपलोड नहीं करना है।
- GitHub repository से Netlify में import करें या Vercel पर deploy करें। Build command: npm run build; publish directory को खाली/default रखें (Next.js adapter संभालेगा)।
- Netlify/Vercel Environment Variables में ये दो variables सेट करें:
  NEXT_PUBLIC_SUPABASE_URL
  NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY
- .env.local केवल local development के लिए है। Public publishable key front-end में इस्तेमाल होना सामान्य है; Secret key कभी न डालें।

मोबाइल से आसान तरीका: GitHub पर project upload करके Netlify में Add new site > Import an existing project चुनें। Netlify पर Next.js build plugin/adapter enabled होना चाहिए।

Supabase में SQL schema पहले execute किया गया था। यदि database खाली हो या policies missing हों, तो project के database setup SQL को फिर से जांचे बिना न चलाएँ; duplicate policies errors दे सकती हैं।

Owner role:
- तुमने पहले जिस auth user ID को admin role दिया था, उसी account से login करो।
- profiles.role = 'admin' होना चाहिए। Owner Panel तभी दिखेगा।
- Auth signup confirmation enabled हो तो user को email confirm करना होगा।

Features currently implemented:
- Supabase email/password sign up and login
- Tournament list from Supabase
- Free tournament registration (database RLS + capacity trigger expected)
- Owner can create free tournaments
- Player account status and admin-only Owner Panel

सीमाएँ:
- यह पहला connected release है। इसमें payment/deposit/coin wallet/cash-entry/cash-prize feature नहीं है।
- Admin tournament edit/delete, room credentials release, results entry, announcements और leaderboard UI अभी शामिल नहीं हैं। इन्हें अगले build में जोड़ा जा सकता है।
- Deployment, domain, email confirmation और production security settings तुम्हारे Supabase/hosting account में पूरा करना होगा।
