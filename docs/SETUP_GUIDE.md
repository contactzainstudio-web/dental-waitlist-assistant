# Dental Cancellation & Waitlist Assistant — Complete Setup Guide

**Demo se hat kar asal working product kese banayein, step by step.**

Ye guide Roman Urdu mein hai taake asani se follow ho, technical terms English mein rakhe hain.
Har step ke saath ye bhi likha hai ke woh cheez kyun chahiye aur kahan phas sakte ho.

> **Pehle ye samajh lo:** Jo demo abhi hai (`index.html`) us mein data nakli hai aur
> WhatsApp message asal mein nahi jata. Asal product mein teen bari cheezein judengi:
> **(1)** asal database jahan har clinic ka data save rahe, **(2)** asal WhatsApp messages
> jo patient ke phone par jayein, **(3)** login system taake har clinic sirf apna data dekhe.

---

## 1. Architecture — pura system kese chalega

```
┌─────────────┐     ┌──────────────────┐     ┌────────────────────┐
│ Front Desk  │────▶│  Next.js App     │────▶│  Supabase          │
│ (Browser)   │     │  (Vercel par)    │     │  Database + Auth   │
└─────────────┘     └────────┬─────────┘     └────────────────────┘
                             │
                             ▼
                    ┌──────────────────┐     ┌────────────────────┐
                    │ WhatsApp Business│────▶│ Patient ka Phone   │
                    │ Cloud API (Meta) │◀────│ YES / NO reply     │
                    └──────────────────┘     └────────────────────┘
                             │
                             ▼ webhook
                    ┌──────────────────┐
                    │ Next.js API Route│  patient ka reply yahan aata hai,
                    │ /api/webhook     │  system khud samajh kar update karta hai
                    └──────────────────┘
```

| Hissa | Tool | Kyun |
|---|---|---|
| Website / app | **Next.js** (React) | Zain ko React aata hai, Vercel par free deploy |
| Hosting | **Vercel** | Free tier se shuru, GitHub se auto-deploy |
| Database + Login | **Supabase** | Free tier, PostgreSQL, auth ready-made |
| WhatsApp messages | **WhatsApp Business Cloud API** (Meta) | Official tareeqa, number band hone ka risk nahi |
| Domain | Namecheap / PKNIC (.pk) | Saal ka takreeban PKR 3,000–5,000 (estimate) |

**Flow asal product mein:**
1. Front desk appointment cancel karta hai (app mein button).
2. App database se waitlist ke best matched patients nikalta hai (sirf consent walay).
3. App WhatsApp Cloud API se pehle patient ko alert bhejta hai.
4. Patient **YES** ya **NO** reply karta hai → Meta hamaray webhook par message bhejta hai.
5. YES aaye to front desk ko app mein notification: "Approve karo?" → approve → slot bhar gaya.
6. NO aaye ya 15 minute jawab na aaye to aglay matched patient ko alert jata hai.
7. Stats aur recovery log database mein save hote rehte hain.

---

## 2. Meta WhatsApp Business Account setup

Ye sab se lamba step hai, is liye sab se pehle shuru karo. Verification mein
1–3 din lag sakte hain.

### 2.1 Zaroori cheezein pehle tayyar rakho
- Aik **alag mobile number** jo clinic/product ke naam par ho — ye number aam WhatsApp
  app par registered **na** ho (agar hai to pehle WhatsApp app se delete karna hoga).
  Shuru mein apna dusra SIM istemal kar sakte ho, pilot clinic ke liye clinic ka number behtar hai.
- Facebook account (Meta Business ke liye).
- Business ka naam aur basic details (Zain Studio / product ka naam jo rakho).

### 2.2 Steps
1. [developers.facebook.com](https://developers.facebook.com) par jao → **My Apps → Create App**
   → type **Business** select karo.
2. App mein **WhatsApp** product add karo → **WhatsApp Business Platform** setup khulega.
3. **Meta Business Manager** mein business account banao (business.facebook.com).
   Business verification ke liye documents mang sakta hai (CNIC / business proof) —
   jo mange, de do, ye normal hai.
4. WhatsApp setup mein apna number add karo → SMS/call se **OTP verification** karo.
5. **Display name** rakho (masalan clinic ka naam ya product ka naam) — ye patient ko
   message ke upar dikhega. Meta isay approve karta hai, naam saaf aur asal rakho.
6. Wahan se ye teen cheezein note karo (baad mein env variables mein dalengi):
   - **Phone Number ID**
   - **WhatsApp Business Account ID (WABA ID)**
   - **Access Token** — test token 24 ghantay chalta hai; asal kaam ke liye
     **permanent token** banao: Business Settings → System Users → naya system user →
     WhatsApp app ka access do → token generate karo. **Token kabhi GitHub par mat dalna.**
7. **Webhook** set karo: app ki settings mein callback URL
   `https://tumhara-domain.vercel.app/api/webhook` aur aik verify token (khud banao,
   koi bhi secret word) — ye Phase 1 code banne ke baad hoga, abhi sirf samajh lo.

### 2.3 Message templates approve karwana
WhatsApp par pehla message (jo patient ne khud shuru na kiya ho) sirf **approved template**
se ja sakta hai. Is liye ye template bana kar approval ke liye bhejo
(WhatsApp Manager → Message Templates → Create):

**Template naam:** `slot_available_alert`
**Category:** Utility
**Body:**
```
Assalam-o-Alaikum {{1}}! {{2}} se aik slot khali hua hai: aaj {{3}} par {{4}} ({{5}}).
Agar aap aa sakte hain to YES likh kar reply karein, warna NO likh dein. Shukriya!
```
- `{{1}}` = patient ka naam, `{{2}}` = clinic ka naam, `{{3}}` = time,
  `{{4}}` = treatment, `{{5}}` = doctor.
- Approval aam tor par kuch ghanton se 1 din mein mil jata hai.
- Template mein marketing wali zaban (discount, offer) mat likho, warna
  Marketing category mein chala jayega aur mehenga parega. Ye Utility hai — sahi hai.

**24-hour rule samajh lo:** Patient ke reply ke baad 24 ghantay tak aam (free-form)
message bhej sakte ho. Us ke baad sirf template. Hamara flow is rule ke andar hai:
template alert → patient ka YES/NO → confirmation message (24h window ke andar, free).

---

## 3. Supabase setup — database aur login

1. [supabase.com](https://supabase.com) par account banao → **New Project**
   (region: Singapore ya Mumbai — Pakistan ke qareeb wala).
2. Project banne ke baad **SQL Editor** kholo aur neeche wali schema chala do.
3. **Settings → API** se ye note karo: Project URL, `anon` key, `service_role` key.
   `service_role` key sab se secret hai — sirf server par, kabhi browser/GitHub mein nahi.

### 3.1 Database schema (SQL)

```sql
-- Clinics: har clinic aik row
create table clinics (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  whatsapp_number text,              -- clinic ka display number
  city text default 'Karachi',
  plan_status text default 'trial',  -- trial / active / paused
  created_at timestamptz default now()
);

-- Users: front desk / admin logins (Supabase Auth se juray)
create table users (
  id uuid primary key,               -- Supabase Auth user id
  clinic_id uuid references clinics(id),
  name text,
  role text default 'front_desk',    -- admin / front_desk
  created_at timestamptz default now()
);

-- Appointments: roz ke bookings
create table appointments (
  id uuid primary key default gen_random_uuid(),
  clinic_id uuid references clinics(id) not null,
  patient_name text not null,
  patient_phone text,
  treatment text not null,
  doctor text,
  slot_date date not null,
  slot_time time not null,
  fee_pkr integer default 0,
  status text default 'booked',      -- booked / cancelled / open / refilled / completed
  created_at timestamptz default now()
);

-- Waitlist: intezar karne walay patients
create table waitlist (
  id uuid primary key default gen_random_uuid(),
  clinic_id uuid references clinics(id) not null,
  patient_name text not null,
  patient_phone text not null,       -- WhatsApp number, +92 format mein
  treatment text not null,
  urgency text default 'Medium',     -- High / Medium / Low
  preferred_time text default 'Any', -- Morning / Afternoon / Evening / Any
  consent boolean default false,     -- ijazat di hai ya nahi — LAZMI
  consent_at timestamptz,            -- ijazat kab di
  status text default 'waiting',     -- waiting / booked / removed / opted_out
  created_at timestamptz default now()
);

-- Alerts: bheje gaye WhatsApp messages ka record
create table alerts (
  id uuid primary key default gen_random_uuid(),
  clinic_id uuid references clinics(id) not null,
  appointment_id uuid references appointments(id),
  waitlist_id uuid references waitlist(id),
  whatsapp_message_id text,          -- Meta ki taraf se mila id
  status text default 'sent',        -- sent / delivered / read / replied_yes / replied_no / expired
  sent_at timestamptz default now(),
  replied_at timestamptz
);

-- Confirmations / recovery log: bharay gaye slots
create table confirmations (
  id uuid primary key default gen_random_uuid(),
  clinic_id uuid references clinics(id) not null,
  appointment_id uuid references appointments(id),
  waitlist_id uuid references waitlist(id),
  approved_by uuid references users(id),
  revenue_recovered_pkr integer default 0,
  confirmed_at timestamptz default now()
);
```

### 3.2 Row Level Security (RLS) — har clinic sirf apna data dekhe
Har table par RLS on karo aur policy banao ke user sirf apni `clinic_id` ka data
dekh/badalsake. Ye step skip mat karna — warna aik clinic doosray ka data dekh sakega.

```sql
alter table appointments enable row level security;
alter table waitlist enable row level security;
alter table alerts enable row level security;
alter table confirmations enable row level security;

-- Misal (appointments ke liye); baaki tables par bhi isi tarah
create policy "clinic apna data dekhe" on appointments
  for all using (
    clinic_id in (select clinic_id from users where id = auth.uid())
  );
```

### 3.3 Auth / roles
- Supabase Auth mein **Email + Password** login on karo.
- Har clinic ke front desk ko aik login do; Zain (admin) ka alag login.
- Naya clinic add karna: `clinics` mein row → us clinic ka user banao → `users` mein
  us user ko clinic se jor do.

---

## 4. Webhook flow — patient ka YES/NO kese samjhega system

1. Patient WhatsApp par **YES** likhta hai.
2. Meta hamaray server par POST request bhejta hai: `POST /api/webhook`
   (is mein patient ka number aur message hota hai).
3. Server pehle check karta hai ke ye request asal Meta se aayi hai
   (webhook verify token + signature check).
4. Number se `alerts` table mein woh alert dhoondta hai jo abhi pending hai.
5. Message ko samajhta hai: `YES / haan / ji / ok` → confirm; `NO / nahi` → decline.
   (Chhoti si list rakho, patient Roman Urdu mein bhi likh sakta hai.)
6. **YES:** alert status `replied_yes`, front desk ko app mein notification,
   patient ko confirmation message: "Shukriya! Aap ka slot book ho gaya, aaj 10:30 par aa jayein."
7. **NO ya 15 minute khamoshi:** alert `replied_no`/`expired`, aglay matched patient ko alert.
8. Front desk **Approve** dabaye → appointment `refilled`, waitlist patient `booked`,
   `confirmations` mein revenue record.

**Zaroori:** Webhook ko hamesha jaldi `200 OK` jawab dena hai, warna Meta dobara bhejta hai
aur duplicate kaam ho sakta hai. Har alert ki halat pehle check karo, phir update karo.

---

## 5. Matching logic — best patient kese chuna jata hai

Demo wala hi formula asal product mein chalega (score 0–98):

| Wajah | Points |
|---|---|
| Consent diya hua hai (bina consent, patient list mein aata hi nahi) | 40 (base) |
| Treatment bilkul match | +30 |
| Preferred time slot se match (ya "Any") | +15 |
| High urgency | +10 (Medium: +5) |
| 5+ din se wait kar raha hai | +5 |

- Top 3 matches front desk ko dikhao; alert **aik aik karke** bhejo (pehle best ko,
  jawab na aaye to aglay ko) — sab ko aik saath bhejne se do patient aik hi slot par aa sakte hain.
- Aik patient ko din mein zyada se zyada 2 alerts — zyada bhejoge to log tang aa kar
  block/report karenge aur number band ho sakta hai.

---

## 6. Consent aur opt-out rules — ye lazmi hain

- **Sirf wohi patient waitlist mein alert payega jis ne ijazat di ho.** Front desk
  patient se pooch kar consent tick kare, `consent_at` mein tareekh save ho.
- Patient **STOP** likhe to foran `opted_out` kar do, dobara kabhi alert nahi.
- Alert sirf slot ki maloomat ke liye hai — offers, discounts, marketing is number se
  **kabhi nahi**, warna WhatsApp number ban ho sakta hai.
- Patient ka number aur maloomat kisi teesri party ko nahi deni. Clinic ka data clinic ka hai.

---

## 7. Environment variables (sirf naam — values kabhi GitHub par nahi)

Vercel project ki **Settings → Environment Variables** mein ye dalo.
Local kaam ke liye `.env.local` file banao (ye `.gitignore` mein pehle se hai).

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
WHATSAPP_PHONE_NUMBER_ID=
WHATSAPP_BUSINESS_ACCOUNT_ID=
WHATSAPP_ACCESS_TOKEN=
WHATSAPP_WEBHOOK_VERIFY_TOKEN=
WHATSAPP_TEMPLATE_NAME=slot_available_alert
```

**Rule:** `SUPABASE_SERVICE_ROLE_KEY` aur `WHATSAPP_ACCESS_TOKEN` sirf server-side code
(API routes) mein istemal hon, browser wale code mein kabhi nahi.

---

## 8. Vercel par deploy

1. Code GitHub repo mein push karo.
2. [vercel.com](https://vercel.com) → **Add New → Project** → repo import karo.
   Next.js khud pehchan lega.
3. Upar walay saaray **Environment Variables** dalo.
4. **Deploy** — live link mil jayega (`tumhara-project.vercel.app`).
5. Meta app ki webhook settings mein callback URL dalo:
   `https://tumhara-project.vercel.app/api/webhook` + verify token.
   Meta verification request bhejega; code sahi ho to green tick aa jayega.
6. Apne number par test alert bhejo, YES reply karke pura flow check karo.
7. **Domain** (jab ready ho): domain khareedo → Vercel project → Settings → Domains →
   domain add karo → DNS records jo Vercel de, woh domain wali site par dalo.
   HTTPS Vercel khud laga deta hai.

Har dafa GitHub par push karne se Vercel khud naya version live kar dega.

---

## 9. Costs — kitna kharcha aayega (estimates)

> Ye sab **estimates** hain, asal rates waqt aur usage ke hisab se badalte hain.
> Shuru karne se pehle Meta aur Supabase ki pricing pages par fresh rates check kar lena.

| Cheez | Estimate | Note |
|---|---|---|
| WhatsApp template message (Utility) | Takreeban PKR 3–8 per conversation (estimate) | Pakistan rates Meta ki list par check karo; patient ke reply ke baad 24h window free |
| Aik clinic, mahine ke ~60 alerts | Takreeban PKR 200–500/month (estimate) | Clinic ki PKR 8,000 fee ke muqablay mein bohat kam |
| Vercel hosting | Free tier shuru mein kafi; Pro takreeban $20/month (estimate) | Jab clinics barh jayein |
| Supabase | Free tier shuru mein kafi; Pro takreeban $25/month (estimate) | Free tier mein project pause ho sakta hai agar use na ho |
| Domain | PKR 3,000–5,000 / saal (estimate) | .pk ya .com |
| **Total shuru mein** | **Takreeban PKR 0–1,000/month** (domain alag) | Pehli clinic ki fee se hi cover |

**Pricing dobara:** PKR 8,000/month per clinic + PKR 12,000 setup fee.
Break-even **10 clinics** par hai (presentation ke hisab se).
Aik clinic se mahine ka kharcha fee ka bohat chhota hissa hai, is liye margin acha hai —
asli kaam clinics ko manana aur unhein istemal sikhana hai.

---

## 10. Clinic onboarding checklist

Nayi clinic jorne par ye sab karo:

- [ ] Clinic ka naam, address, doctors ke naam aur treatments ki list lo
- [ ] Har treatment ki fee pooch kar system mein dalo (revenue stats ke liye)
- [ ] Clinic ka WhatsApp number tay karo (clinic ka apna number behtar hai)
- [ ] Front desk ka login banao aur 15 minute ki training do:
      appointment add karna, cancel karna, approve karna
- [ ] Waitlist banana sikhayo: har woh patient jisay slot na mile, consent pooch kar waitlist mein dalo
- [ ] Pehle haftay roz shaam ko check karo: kitne alerts gaye, kitne slot bharay
- [ ] Setup fee (PKR 12,000) aur pehle mahine ki fee (PKR 8,000) bank transfer/JazzCash se lo
- [ ] Clinic ko aik page ki simple guide do: "Cancel ho to button dabao, YES aaye to approve karo"

**Schedule kahan se aayega?** Shuru mein front desk appointments hamaray system mein
khud dalega. Ye sab se asan hai. Clinic ke puranay software ya Google Calendar se jorna
Phase 3 ka kaam hai.

---

## 11. Pilot plan — pehli clinic

1. **Aik clinic chuno** jahan pehchan ho ya jo maan jaye. Pehli clinic ko pehla mahina
   free ya aadhi fee par do — badlay mein feedback aur testimonial lo.
2. **Hafta 1:** Setup + training + waitlist banana shuru. Roz check karo.
3. **Hafta 2–3:** Asal cancellations par system chalao. Har recovered slot note karo.
4. **Hafta 4:** Clinic ko report dikhao: "Is mahine X slots bharay, PKR Y revenue bacha."
   Yehi report doosri clinics ko manane ka sab se bara hathyar hai.
5. Pilot kamyab ho to usi clinic ko paid par lao aur 2–3 aur clinics se baat karo.

**Kamyabi ka number:** Agar mahine mein sirf 3–4 slots bhi bhar jayein
(aik slot takreeban PKR 5,000), to clinic ki PKR 8,000 fee wasool ho jati hai.
Yehi baat clinic ko samjhani hai.

---

## 12. Security aur privacy

- Saaray secrets sirf env variables mein — code ya GitHub mein kabhi nahi.
- RLS on rakho taake har clinic sirf apna data dekhe (Section 3.2).
- Webhook par signature verify karo — har aanay wali request par bharosa mat karo.
- Patient ka data (naam, number) sirf clinic aur system tak rahe; kisi ko bechna/share karna nahi.
- Front desk login ka password mazboot rakho; staff badle to password badal do.
- Supabase ke automatic backups on rakho (Pro plan mein behtar backups milte hain).

---

## 13. Phase roadmap

### Phase 1 — Aik clinic, asal working (pehla target)
- Next.js app: login, appointments board, waitlist, cancel → match → alert → approve
- Supabase database + RLS
- WhatsApp Cloud API: template alert + YES/NO webhook
- Vercel deploy + apne number par pura test
- **Done tab hai jab:** asal clinic mein asal patient ko alert jaye aur slot bharay.

### Phase 2 — Multi-clinic
- Har clinic ka alag data, admin panel (Zain ke liye): clinics add karna, fees, reports
- Har clinic ki monthly report: slots recovered, revenue recovered
- Alert expiry (15 minute) aur aglay patient ko auto-alert
- STOP/opt-out handling aur consent record

### Phase 3 — Baray features
- Google Calendar / clinic software integration
- Payment gateway (clinic fees online)
- Patient ke liye khud booking page
- Mobile app (agar zaroorat pari to — pehle web hi kafi hai)

---

## 14. Troubleshooting — aam maslay

| Masla | Wajah / Hal |
|---|---|
| Template approve nahi ho raha | Marketing wali zaban hatao, category Utility rakho, variables ki misal values do |
| Message nahi ja raha | Access token expire ho gaya hoga (test token 24h chalta hai) — permanent system-user token banao |
| Webhook verify nahi ho raha | Verify token env variable aur Meta settings mein bilkul aik jaisa ho; URL `https://` se shuru ho |
| Patient ka reply nahi aa raha | Webhook mein `messages` field subscribe kiya hai ya nahi, check karo |
| Number par warning aa gayi | Zyada alerts ya bina consent messages — foran roko, sirf consent walon ko bhejo |
| Supabase project pause ho gaya | Free tier mein hota hai agar kuch din use na ho — dashboard se restore karo |
| Do patient aik slot par aa gaye | Alert aik aik karke bhejo, pehle ka jawab/expiry ke baad agla (Section 5) |
| Front desk system use nahi kar raha | Training dobara do, pehle haftay roz saath check karo — ye tech ka nahi, adat ka masla hai |

---

## Aakhri baat

Demo ban gaya hai, ab asal kaam **aik pilot clinic** hai. Code Phase 1 ka ban sakta hai,
lekin product tab banega jab asal clinic mein asal slot bharay ga.
Pehla qadam: Meta WhatsApp account ki verification shuru karo (us mein waqt lagta hai),
saath mein aik clinic se baat karo.

*Guide tayyar ki gayi: Muhammad Zain Azad (CSC-23F-173), SMIU — Dental Cancellation & Waitlist Assistant.*
