# স্বাদের আমেজ — ফ্রি অনলাইন শপ

## ইতিমধ্যে যুক্ত করা হয়েছে
- আপনার দেওয়া লোগো: `assets/logo.png`
- WhatsApp: `01865863312` (লিংক তৈরিতে আন্তর্জাতিক ফরম্যাট `8801865863312`)
- যোগাযোগ ইমেইল: `shaderamej@gmail.com`

## Google Sheets অর্ডার সংযোগ
1. Google Drive-এ একটি নতুন Google Sheet তৈরি করুন।
2. Extensions → Apps Script খুলে `Code.gs`-এর কোড পেস্ট করুন।
3. `setup()` একবার Run করে অনুমতি দিন।
4. Deploy → New deployment → Web app নির্বাচন করুন।
5. Execute as: Me; Who has access: Anyone নির্বাচন করে Deploy করুন।
6. পাওয়া Web App URL-টি `index.html`-এর `CONFIG.apiUrl`-এ বসান।
7. শিটটি Public করবেন না। অর্ডার দেখার জন্য Google Sheet কেবল আপনার নিয়ন্ত্রিত অ্যাকাউন্টে সীমাবদ্ধ রাখুন।

## ফ্রি প্রকাশ
GitHub-এ Public repository তৈরি করে `index.html` এবং `assets` আপলোড করুন। Settings → Pages → Deploy from a branch → main/root নির্বাচন করুন। GitHub Pages URL-টি আপনার সাইট হবে।

## গুরুত্বপূর্ণ সীমাবদ্ধতা ও নিরাপত্তা
এই starter সংস্করণে কাস্টমার checkout ও অর্ডার জমা দেওয়ার UI আছে। Google Sheets-এ অর্ডার পাঠাতে Apps Script URL বসানো ও deployment সম্পন্ন করা আবশ্যক। আলাদা ওয়েব অ্যাডমিন ড্যাশবোর্ড এই সংস্করণে নেই; ব্যক্তিগত Google Sheet-ই অর্ডার দেখার ও status সম্পাদনার অ্যাডমিন জায়গা। গ্রাহকের তথ্য প্রকাশ্যে শেয়ার করবেন না। এই প্রাথমিক backend-এ server-side product price verification বা spam protection নেই; লাইভ ব্যবহারের আগে এগুলো যোগ করা উচিত।

পণ্যের ডেমো মূল্য `index.html`-এর `PRODUCTS` তালিকায় বদলে নিন। ডেলিভারি চার্জ, রিটার্ন নীতি ও প্রকৃত ক্রেতার অনুমতিপ্রাপ্ত রিভিউ প্রকাশের আগে যোগ করুন।
