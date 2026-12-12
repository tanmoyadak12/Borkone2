শুভ বিবাহের নিমন্ত্রণ — ফাইল ব্যবহারের নিয়ম

শুধু এই ফাইলগুলোই আলাদা রাখা হয়েছে। CSS ও JavaScript index.html-এর মধ্যেই আছে।

ফাইল তালিকা:
- index.html — সম্পূর্ণ ওয়েবসাইটের HTML, CSS ও JavaScript
- bor.png — বরের ছবি (নিজের ছবি দিয়ে বদলান; ফাইলের নাম একই রাখুন)
- kone.png — কনের ছবি (নিজের ছবি দিয়ে বদলান; ফাইলের নাম একই রাখুন)
- groom.json — বরের নাম ও ঠিকানা
- bride.json — কনের নাম ও ঠিকানা
- wedding-venue.json — বিয়ের তারিখ, সময়, স্থান, ঠিকানা ও Maps link
- reception-venue.json — রিসেপশনের তারিখ, সময়, স্থান, ঠিকানা ও Maps link

JSON ফাইলের key/নাম পরিবর্তন করবেন না; শুধু value পরিবর্তন করুন। তারিখ YYYY-MM-DD এবং সময় 24-hour HH:MM ফরম্যাটে লিখুন। Maps link-এ সম্পূর্ণ https:// URL দিন।

GitHub Pages: সব ফাইল একই repository root-এ রাখুন। index.html-এ CSS/JS আলাদা করা হয়নি। JSON fetch হওয়ার কারণে সরাসরি ডাবল-ক্লিক না করে GitHub Pages বা লোকাল HTTP server দিয়ে চালান।

নোট: groom.json-ই বরের তথ্যের ফাইল।
