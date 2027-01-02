# 🧩 Rubik's Cube Patterns

3x3 রুবিক্স কিউবের প্যাটার্ন, 3D মডেলসহ।
*3x3 Rubik's Cube patterns with an interactive 3D guide (in Bengali).*

## ✨ ফিচার / Features
- এক ক্লিকে Light/Dark থিম
- ৭টা প্যাটার্ন: Diagonal Split, Twisted Chicken Feet, Checkerboard, Six Spots, Cube in Cube, Anaconda, Superflip
- গতি নিয়ন্ত্রণ 0.5x – 1x (Speed control)
- ঘুরিয়ে দেখার মতো 3D কিউব (Rotatable 3D model)
- চাল ধাপে ধাপে বা একটানা (Step-by-step and auto play)
- ৬টা পাশের সমতল ছবি (Flat view of all faces)
- ইন্টারনেট ছাড়াই চলে (Works offline)

## 📥 ডাউনলোড / Download
| ডিভাইস | ফাইল | কীভাবে |
|---|---|---|
| Android 7.0+ | [`cube-design.apk`](cube-design.apk) | Download raw file → install |
| Windows, iPhone, অন্যান্য | [`index.html`](index.html) | Download raw file → ব্রাউজারে খোলো |

## 🔄 Diagonal Split / Algorithm
মেলানো কিউব থেকে শুরু: **সাদা উপরে, সবুজ সামনে**।

```
F B R' L'
F B D U
L' R' D U
```

| অক্ষর | পাশ |
|---|---|
| F / B | সামনে / পেছনে |
| R / L | ডান / বাম |
| U / D | উপর / নিচ |

শুধু অক্ষর = ওই পাশের দিকে তাকিয়ে ঘড়ির কাঁটার দিকে ৯০°। `'` থাকলে উল্টো দিকে।
