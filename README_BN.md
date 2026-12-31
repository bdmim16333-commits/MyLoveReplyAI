# My Love Reply AI — Android starter project

## কী করে
- Accessibility Service দিয়ে Messenger, WhatsApp বা Google Messages-এর সামনে খোলা স্ক্রিনে দৃশ্যমান লেখা সংগ্রহের চেষ্টা করে।
- অ্যাপের ভেতরে সাম্প্রতিক দৃশ্যমান লেখা দেখায়।
- ব্যবহারকারী বোতাম চাপলে OpenAI API-তে পাঠিয়ে তিনটি বাংলা উত্তর তৈরি করে।
- উত্তর কপি করা যায়; অ্যাপ নিজে কোনো মেসেজ পাঠায় না।

## চালানোর নিয়ম
1. ZIP extract করে Android Studio-তে `MyLoveReplyAI` ফোল্ডার Open করো।
2. Gradle sync করে ফোনে Run করো।
3. অ্যাপের Accessibility সেটিংস বোতাম চাপো।
4. Android Settings → Accessibility → My Love Reply AI → Allow করো।
5. Messenger বা WhatsApp-এ গিয়ে একটি চ্যাট খোলা রাখো।
6. অ্যাপে ফিরে OpenAI API key দাও এবং ৩টি উত্তর তৈরি করো চাপো।

## সীমাবদ্ধতা ও নিরাপত্তা
- এটি প্রোটোটাইপ সোর্স কোড, প্রস্তুত APK নয়।
- এটি কেবল সামনে খোলা অ্যাপের দৃশ্যমান UI text পড়ার চেষ্টা করে। সব ইনবক্স, সব মেসেজ বা ব্যাকগ্রাউন্ড মেসেজ পড়তে পারে না; অ্যাপের UI বদলালে কাজ নাও করতে পারে।
- Accessibility permission খুব সংবেদনশীল। নিজের ডিভাইসে নিজের অনুমতিতে ব্যবহার করো। অন্যের চ্যাট গোপনে পড়ার জন্য ব্যবহার কোরো না।
- দৃশ্যমান চ্যাটের লেখা শুধু Generate বোতাম চাপলে OpenAI API-তে পাঠানো হয়।
- API key অ্যাপ বন্ধ হলে রাখা হয় না, তবে প্রোডাকশন অ্যাপে client-side key রাখা নিরাপদ নয়; নিজের backend proxy ব্যবহার করা উচিত।
- OpenAI API আলাদা বিলিং ব্যবহার করে; ChatGPT সাবস্ক্রিপশন API ব্যবহারের খরচ অন্তর্ভুক্ত করে না।
- Messenger/WhatsApp-এর অফিসিয়াল অ্যাপ নয়; কোনো affiliation নেই।
