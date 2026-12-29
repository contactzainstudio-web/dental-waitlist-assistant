# Dental Cancellation & Waitlist Assistant

Karachi ke dental clinics ke liye aik system jo cancelled appointment ka khali slot
waitlist patient se bhar deta hai — taake clinic ka time aur paisa zaya na ho.

**Problem:** Clinic mein mahine ke 60–100 slots khali reh jate hain (cancellations aur
no-shows ki wajah se), jis se takreeban PKR 2–5 lakh ka nuqsan hota hai.
**Solution:** Jab appointment cancel ho, system waitlist se best matched patient ko
WhatsApp par alert bhejta hai. Patient YES kahe to front desk approve karke slot bhar deta hai.

> **Honest note — demo vs asal product:** Is repo mein jo `index.html` hai woh **MVP demo** hai.
> Data nakli (simulated) hai, WhatsApp message screen par dikhta hai, asal mein jata nahi.
> Asal working product banane ka pura tareeqa `docs/SETUP_GUIDE.md` mein hai
> (Next.js + Supabase + WhatsApp Business Cloud API + Vercel).

---

## Demo flow (index.html)

1. **SmileCare Dental front-desk board** — aaj ke 10 appointments, 9 waitlist patients
   (urgency, preferred time, consent ke saath).
2. Koi appointment **cancel** karo → slot OPEN ho jata hai.
3. System **ranked matches** dikhata hai — match score aur wajah ke saath
   (treatment match, preferred time, urgency, waiting days). Sirf consent walay patients.
4. **Simulated WhatsApp alert** ka preview — saaf likha hai ke demo mein asal message nahi jata.
5. Patient ka **confirm / decline simulate** karo.
6. Front desk **approve** kare → slot REFILLED, patient waitlist se hat jata hai.
7. **Stats** update hote hain: slots recovered, PKR revenue recovered, alerts, confirmations —
   aur har recovery **log** mein record hoti hai.
8. Naya appointment aur waitlist patient add karne ke forms, aur demo reset button bhi hai.

## Demo chalana (locally)

Koi install nahi chahiye. Bas file browser mein kholo:

```bash
# Option 1: seedha file kholo
open index.html        # macOS
start index.html       # Windows

# Option 2: chhota local server (optional)
npx serve .
# ya
python3 -m http.server 8000
# phir browser mein http://localhost:8000 kholo
```

## Deploy karna

### Vercel (recommended)
1. Is repo ko GitHub par push karo.
2. [vercel.com](https://vercel.com) par jao → **Add New → Project** → ye repo import karo.
3. Framework preset: **Other** (static site hai, build command khali chhoro).
4. **Deploy** dabao — kuch seconds mein live link mil jayega.

### GitHub Pages
1. Repo ki **Settings → Pages** mein jao.
2. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Save karo — link `https://<username>.github.io/<repo>/` par live ho jayega.

---

## Videos

Demo ki working videos (voiceover ke saath) alag se hain — binary files hain,
is liye repo mein text push se nahi jati, GitHub website se manually upload karni hongi
ya alag share karni hongi:

| File | Kya hai |
|---|---|
| `Dental_Waitlist_Demo_Working_Video_Voice.mp4` | 16:9, Urdu/Hindi voiceover (presentation ke liye) |
| `Dental_Waitlist_Demo_Working_Video_English_Voice.mp4` | 16:9, English voiceover |
| `Dental_Waitlist_Demo_Working_Video_Vertical_Voice.mp4` | Vertical 1080×1920, Urdu/Hindi voiceover (mobile/Reel) |
| `Dental_Waitlist_Demo_Working_Video_Vertical_English_Voice.mp4` | Vertical 1080×1920, English voiceover |
| `Dental_Waitlist_Demo_Working_Video.mp4` | 16:9, bina voiceover (sirf music + captions) |
| `Dental_Waitlist_Demo_Working_Video_Vertical.mp4` | Vertical, bina voiceover |

> Note: videos live demo ki screen recording nahi hain — demo ke flow ki animated
> walkthrough hain, usi look mein.

## Pricing (business model)

| Cheez | Rate |
|---|---|
| Monthly fee per clinic | **PKR 8,000 / month** |
| One-time setup fee | **PKR 12,000** |
| Break-even | **10 clinics** |

## Asal product banana hai?

Puri step-by-step guide parho: **[docs/SETUP_GUIDE.md](docs/SETUP_GUIDE.md)**
(PDF version: `docs/Dental_Waitlist_Complete_Setup_Guide.pdf` — binary file hai,
GitHub par manually upload karna hoga.)

Us mein hai: architecture, Meta WhatsApp Business account setup, message templates,
Supabase database schema (SQL ke saath), patient ke YES/NO reply ka webhook flow,
matching logic, consent/opt-out rules, environment variables, Vercel deploy,
costs, clinic onboarding checklist, pilot plan, aur phase roadmap.

## Tech (demo)

- Single-file `index.html` — vanilla HTML/CSS/JavaScript, koi external dependency nahi
- Responsive design, deep teal / orange / white theme
- Data browser memory mein hai — page refresh karne se demo reset ho jata hai

## Author

**Muhammad Zain Azad** (CSC-23F-173) — Final Year CS, SMIU, Karachi.
Entrepreneurship course project se shuru hua, asal product ki taraf barh raha hai.
