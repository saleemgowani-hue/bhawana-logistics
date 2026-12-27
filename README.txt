BHAWANA LOGISTICS - LR / INVOICE SOFTWARE
SSG Softech Solution

LAPTOP PAR (Windows)
1. Python 3.10 ya naya install karein (python.org), "Add Python to PATH" tick karein.
2. ZIP extract karein, run.bat par double-click karein. Pehli baar internet chahiye (2-5 minute).
3. Notepad khulega: GEMINI_API_KEY daalkar save karein (sirf voice ke liye chahiye).
4. Browser mein http://localhost:8501 khulega. Pehli baar apna password banayein.

NAYA LR
- Mic mein bolein, voice file daalein ya haath se bharein. Number apne aap: BL/2026-27/028 se aage.
- Party chunte hi address, GSTIN aur Previous Balance apne aap. Truck chunte hi driver bhi.
- Payment Status: Pending = party ke hisab mein judega. Paid / To Pay = nahi judega.

PARTY HISAB
- Balance = Opening + Pending LR ka bhada - advance - payment. Payment aaye to Party Hisab mein jodein.
- Shende Industries ka opening 7,64,860 rakha hai (bill 027 tak). Badalna ho to Parties page par badlein.

INVOICE
- Ek ya kai LR ka ek invoice, GST (RCM 5%) ya Non GST.

BACKUP
- Backup page se hafte mein ek baar .json file download karke rakhein. Laptop par data lr.db file mein hai.

ONLINE (Streamlit Cloud)
- Is folder ki files PRIVATE GitHub repo mein daalein (bank details aur signature hain). secrets.toml aur lr.db kabhi nahi.
- SUPABASE_SETUP.txt karein, warna online data restart par mit jaayega.
- App chalne ke baad Company Details mein "App ka online link" bharein, tab LR ka QR scan par khulega.
- keep_awake.py mein APP_URLS mein apna link daalein.
