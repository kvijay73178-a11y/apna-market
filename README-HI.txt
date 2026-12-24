APNA MARKET V2 - SETUP NOTES

यह एक शुरुआती web app package है। इसमें Firebase Phone OTP login, customer profile, product listing, order creation, contact buttons, admin/delivery role dashboards का प्रारंभिक ढाँचा और delivery GPS update शामिल हैं।

महत्वपूर्ण: यह अभी production-ready/live deployment नहीं है। इसे चालू करने से पहले Firebase Console में Authentication > Sign-in method में Phone enable करें और Authorized domains में आपकी website domain जोड़ें। Firestore Database में firestore.rules लागू करें।

पहला Admin और Delivery Person:
1. Admin और Delivery Person को पहले website पर अपने-अपने मोबाइल OTP से sign in करना होगा।
2. Firebase Authentication में उनका UID देखें।
3. Firestore users collection में उसी UID नाम का document बनाएँ। Admin के लिए role = "admin" और Delivery Person के लिए role = "delivery" रखें। Customer का role customer ही रहेगा।
4. Admin role केवल भरोसेमंद UID को दें। किसी customer को admin role न दें।

Firebase Phone OTP के लिए SMS quota, billing/plan limits, reCAPTCHA और domain authorization लागू हो सकते हैं।

Navigation: Delivery dashboard Google Maps Directions खोलता है। Turn-by-turn निर्देश Google Maps app/browser देता है। Browser GPS sharing के लिए HTTPS, location permission और Delivery Person का dashboard खुला रहना जरूरी है; reliable background tracking के लिए आगे native Android app या dedicated background-location service चाहिए।

अभी जो चीजें आगे जोड़नी बाकी हैं:
- Secure Cloud Functions / server-side role assignment.
- Delivery confirmation OTP generate/send/verify (SMS provider + callable Cloud Function).
- Customer tracking screen with real-time delivery marker and distance/ETA calculation.
- Admin UI for product CRUD and staff creation.
- Production security review, stock decrement and payment gateway.

Contact:
WhatsApp 9334401190
Email kvijay73178@gmail.com

Existing Firebase project config was carried forward from the user's previous Apna Market index.html.
