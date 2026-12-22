BETWIN99 — WEBSITE + SEPARATE ADMIN PANEL

ফাইলসমূহ একই GitHub Pages ফোল্ডারে আপলোড করুন:
- index.html
- super-baji-profile-buttons.html
- admin.html
- dkash_gateway.html
- nagad_gateway.html
- auth-brand.webp

অ্যাডমিন প্যানেল: আপনার সাইটের ডোমেইন/admin.html

Firebase config সব HTML ফাইলে একই প্রজেক্টে মিলিয়ে দেওয়া হয়েছে। Realtime Database path: appdata/users, appdata/deposits, appdata/withdraws, appdata/notifications, appdata/payNums।

গুরুত্বপূর্ণ: Firebase Console-এ এই প্রজেক্টের Realtime Database চালু থাকতে হবে এবং Database Rules-এ যথাযথ authenticated/admin permission দিতে হবে। পাবলিক read/write rules ব্যবহার করবেন না। Rules অনুমতি না দিলে Firebase permission_denied দেখাবে এবং সেভ হবে না।

পেমেন্ট নম্বর: admin.html > পেমেন্ট নম্বর। একাধিক নম্বর কমা দিয়ে লিখে সেভ করুন। ডিপোজিট গেটওয়ে appdata/payNums/bkash ও appdata/payNums/nagad থেকে নম্বর পড়ে।

নিরাপত্তা: এই আলাদা admin.html বর্তমানে কোনো admin login/role verification ছাড়া। তাই এটি প্রকাশ্যে লাইভ সাইটে ব্যবহার করবেন না। Production-এ Firebase Authentication ও server-side/Realtime Database admin rules দিয়ে অ্যাডমিন সীমাবদ্ধ করতে হবে।

পাসওয়ার্ড রিসেট ফিচার এখানে নেই; শুধু UID দিয়ে ইউজারের পাসওয়ার্ড নিরাপদে রিসেট করতে Firebase Auth/server-side privileged function প্রয়োজন।

নতুন Firebase প্রজেক্টে config বসানো মানে পুরোনো প্রজেক্টের user data স্বয়ংক্রিয়ভাবে কপি হওয়া নয়। প্রয়োজন হলে Firebase Console থেকে পুরোনো ডেটা export/import করতে হবে।


ডিপোজিট TrxID সাবমিশন আপডেট:
- dkash_gateway.html এবং nagad_gateway.html এখন Firebase appdata/deposits-এ pending রিকোয়েস্ট লেখে।
- একই TrxID পুনরায় জমা আটকাতে appdata/trxIndex ব্যবহার করে।
- admin.html ডিপোজিট তালিকায় UID ও TrxID দেখায়; অ্যাডমিন অনুমোদন না করা পর্যন্ত ব্যালেন্স যোগ হয় না।
- গেটওয়ে URL-এ বৈধ uid query parameter থাকা আবশ্যক (যেমন ?uid=USER_UID&amount=500)।
- Firebase Realtime Database Rules-এ appdata/deposits এবং appdata/trxIndex-এ authenticated/অনুমোদিত write access থাকতে হবে; client-side rules public write করলে অপব্যবহারের ঝুঁকি থাকে।
