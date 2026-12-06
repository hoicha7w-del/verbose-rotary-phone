# WhatsApp Voice Assistant — Android Studio ZIP
এই প্রজেক্টে একই APK থেকে WhatsApp Messenger (com.whatsapp) এবং WhatsApp Business (com.whatsapp.w4b) খোলা যায়।
যুক্ত ফিচার
বাংলা speech recognition (ফোনের speech recognizer-এর মাধ্যমে)
Messenger ও Business আলাদা করে চালু
Accessibility Settings shortcut
ব্যবহারকারী আলাদা করে Scan চাপলে দৃশ্যমান UI-তে Link a device লেখা খোঁজা
ব্যবহারকারী আলাদা করে অনুমতি দিলে নির্দিষ্ট Link a device control-এ ক্লিকের চেষ্টা
জরুরি Stop command/button
বাংলা Text-to-Speech প্রতিক্রিয়া
ইচ্ছাকৃত নিরাপত্তা সীমা
pairing code স্ক্রিন থেকে পড়া, OCR করে সংগ্রহ, সংরক্ষণ বা সার্ভারে পাঠানো হয় না।
pairing code স্বয়ংক্রিয়ভাবে টাইপ করা হয় না।
Link/Confirm/Pairing-এর চূড়ান্ত ধাপ স্বয়ংক্রিয় করা হয় না।
ব্যবহারকারীকে WhatsApp-এর অফিসিয়াল UI-তে কোড যাচাই ও চূড়ান্ত লিংক নিজে করতে হবে।
WhatsApp-এর UI ভাষা/সংস্করণভেদে Link a device লেখা আলাদা হতে পারে; তখন শনাক্তকরণ ব্যর্থ হতে পারে।
Android Studio-তে Build
ZIP Extract করুন।
Android Studio > Open > WhatsAppVoiceAssistant ফোল্ডার।
Gradle Sync করুন।
Android SDK 35 এবং JDK 17 ইনস্টল রাখুন।
Run অথবা Build > Build APK(s) নির্বাচন করুন।
প্রথমবার চালু
অ্যাপ খুলুন।
Accessibility Settings বোতাম চাপুন।
Installed/Downloaded apps-এ WhatsApp Voice Assistant চালু করুন।
Microphone অনুমতি দিন।
WhatsApp/Business খুলুন।
Link a device স্ক্রিনে গিয়ে অ্যাপে ফিরে Scan চাপুন।
ফলাফল ঠিক হলে আলাদা ক্লিক অনুমতি বোতাম চাপুন।
নোট: Accessibility চালু থাকা মানেই ফোনের Auto Launch/ব্যাটারি ম্যানেজমেন্ট নীতি অতিক্রম করা নয়।
