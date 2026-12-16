# PARMXIO — Firebase setup (10 minute ka kaam)

Code ready hai. Bas Firebase project banake 2 cheezein bharni hain: **config** aur **admin UID**.

## Files

| File | Kaam |
|---|---|
| `firebase-config.js` | **Yahan apni Firebase config paste karo** (teeno pages yahi use karte hain) |
| `firestore.rules` | Security rules. Sirf tumhara admin account likh sakega |
| `admin.html` | Admin panel (Firebase Auth + Firestore) |
| `index.html`, `index2.html` | Public pages. Firestore se content padhte hain |
| baaki (`og-image.jpg`, `sitemap.xml`, google verify file) | Same as before |

## Steps

**1. Project banao**
console.firebase.google.com → *Add project* (Google Analytics off rakh sakte ho).

**2. Firestore database**
*Build → Firestore Database → Create database* → location **asia-south1 (Mumbai)** (baad mein badal nahi sakte) → **Production mode**.

**3. Admin login banao**
*Build → Authentication → Get started → Sign-in method → Email/Password → Enable*.
Phir **Users** tab → *Add user* → apna email + strong password.
Us user ke saamne wala **User UID** copy karo.

**4. Rules publish karo**
*Firestore Database → Rules* mein `firestore.rules` ka poora content paste karo, `PASTE_ADMIN_UID_HERE` ki jagah apna UID daalo → **Publish**.

**5. Config paste karo**
*Project settings (⚙️) → General → Your apps → Web (`</>`)* → app register karo → `firebaseConfig` ki values `firebase-config.js` mein paste karo.

**6. Upload karo**
Saari files hosting pe replace kar do (`firebase-config.js` bhi zaroor).

**7. Admin kholo**
`/admin.html` → email + password → section edit karo → **Save Changes**.

## Purane admin ka data (localStorage) migrate karna

Purana data sirf us browser mein hai jahan tumne edit kiya tha. Us **same browser** mein apni site kholo, DevTools → Console mein ye chalao:

```js
copy(JSON.stringify(Object.fromEntries(Object.entries(localStorage).filter(([k]) => k.startsWith('tsedio_') && k !== 'tsedio_admin_pass'))))
```

Clipboard mein JSON aa jayega → `old.json` naam se save karo → naye admin mein **Import JSON**. (Purane format ki backups bhi import ho jaati hain; banner image automatically chhoti ho jaati hai.)

## Kaise kaam karta hai (jaanne layak baatein)

- **Jis section ko Save nahi kiya, wo site ke built-in HTML se chalta rahega.** Admin login karne se kuch auto-write nahi hota. Isse SEO/Google ko bhi static HTML milta rahta hai.
- **"Delete All Saved Content"** = Firebase se sab hata deta hai, site wapas built-in HTML pe.
- Kaun sa section kis page pe:
  - `index.html`: Hero · Company, Roadmap, Mission & Vision, Core Values, Banner
  - `index2.html`: Hero · Portfolio, Links & Projects, About, Patterns, Experience, Contact
  - Dono: Settings (site name). Footer text khali chhodoge toh har page ka apna footer rahega.
- **Banner image** Firestore ke 1 MB doc limit ki wajah se automatically ~800 KB tak compress hoti hai (max 1600px, JPEG). Chhoti image jaisi hai waisi rehti hai.
- **Login tab band karte hi khatam** ho jata hai (pehle wale `sessionStorage` jaisa).
- **Free plan limits (Spark):** 50,000 reads/din aur 20,000 writes/din. Ek page view ≈ 7-8 reads, toh roughly 6,000 page views/din tak free.

## Security

- Purana hardcoded password code se hata diya gaya hai. Ab login Firebase Authentication se hota hai.
- Firebase `apiKey` public hoti hai, ye normal hai. Asli security `firestore.rules` se aati hai. **UID wali line replace karna mat bhoolna**, warna koi bhi likh nahi payega (safe default).
- Optional hardening: Authentication → Settings mein user sign-up band kar do (agar option dikhe), taaki koi naya account na bana sake.

## Agar kuch na chale

| Error / dikkat | Kya karo |
|---|---|
| Login screen pe "Firebase is not configured" | `firebase-config.js` mein `PASTE_...` values replace karo |
| "Permission denied" save karte waqt | Rules publish hue? UID sahi hai? (Authentication → Users se dobara copy karo) |
| "Firestore is not ready / not found" | Firestore database create nahi hua |
| `auth/operation-not-allowed` | Email/Password sign-in enable karo |
| `auth/unauthorized-domain` | Authentication → Settings → Authorized domains mein apna domain add karo |
| Admin khulta hai par data load nahi hota | Red banner mein error dikhega + **Retry** button. Load fail hone par saving band rehti hai, taaki purana data overwrite na ho |
| Site pe purana content dikh raha | Browser cache hard refresh (Ctrl+Shift+R) |

`admin.html` ko seedha double-click (`file://`) se kholne ki jagah hosting ya `python3 -m http.server` se kholna better hai (Firebase Auth ko proper http(s) origin chahiye).
