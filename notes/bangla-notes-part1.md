# Data Mining and Warehousing — বাংলা নোট (Part 1)

Dec 17, 2026 · @Abduz Zami · CSE 6310, RUET

## কীভাবে পড়বে

নোটটি স্লাইড ১ থেকে ১১৭ পর্যন্ত ক্রমানুসারে সাজানো; প্রতিটি অধ্যায়ের শিরোনামে স্লাইড নম্বর আছে। Technical শব্দগুলো ইংরেজিতেই রাখা হয়েছে, কারণ পরীক্ষায় এভাবেই লিখতে হবে। প্রতিটি অধ্যায়ের শেষে "মনে রাখো" অংশটি দ্রুত রিভিশনের জন্য।

## অধ্যায় ১: ডেটা মাইনিং পরিচিতি (স্লাইড ১–১৬)

Data Mining মানে বিশাল ডেটা থেকে এমন প্যাটার্ন বের করা যা আগে কেউ জানত না এবং যা কাজে লাগানো যায়। শুধু ডেটা খুঁজে বের করা (retrieval) Data Mining নয়।

### ১.১ কোর্সের উপকরণ (স্লাইড ১–২)

কোর্স: CSE 6310, শিক্ষক Julia Rahman। মূল বই: *Data Mining: Concepts and Techniques* — Jiawei Han, Micheline Kamber, Jian Pei। সাথে স্লাইড ও ইন্টারনেট রিসোর্স।

### ১.২ ডেটা সর্বত্র এবং কোথা থেকে আসে (স্লাইড ৪–৫)

আজকাল প্রায় সব কাজেই ডেটা তৈরি হয়: কম্পিউটার সিমুলেশন, Twitter-এর মতো সোশ্যাল নেটওয়ার্ক, সেন্সর নেটওয়ার্ক, রাস্তার ট্রাফিক, সাইবার সিকিউরিটি লগ, ই-কমার্স।

| উৎসের ধরন | উদাহরণ | বাস্তব উদাহরণ |
| --- | --- | --- |
| Organizational (প্রতিষ্ঠানিক) | কেনাকাটার লেনদেন, ব্যাংক ও fraud লগ, ওয়েবসাইট/অ্যাপ ব্যবহার, কাস্টমার সার্ভিস | স্বপ্ন সুপারশপের প্রতিটি বিল; bKash-এর লেনদেন লগ |
| Scientific (বৈজ্ঞানিক) | পরিবেশ সেন্সর, জিনোম পরিমাপ, ছবি ও remote sensing, সিমুলেশন আউটপুট | আবহাওয়া অফিসের সেন্সর; স্যাটেলাইট ছবি; MRI স্ক্যান |

প্রতিটি উৎস নিয়ে তিনটি প্রশ্ন সবসময় করতে হবে:

- **Quality (মান):** ডেটা কতটা নির্ভুল ও সম্পূর্ণ? যেমন সেন্সর নষ্ট হলে ভুল তাপমাত্রা আসে।
- **Provenance (উৎস-ইতিহাস):** ডেটা কে, কখন, কীভাবে সংগ্রহ করেছে? না জানলে ফলাফলে বিশ্বাস করা যায় না।
- **Representativeness (প্রতিনিধিত্ব):** নমুনা কি পুরো জনগোষ্ঠীর মতো? শুধু ঢাকার অনলাইন ক্রেতার ডেটা দিয়ে সারা দেশের ক্রেতার আচরণ বলা যায় না।

### ১.৩ ডেটা দিয়ে কী করা যায়? (স্লাইড ৬–৮)

স্লাইড তিনটি পরিস্থিতি দিয়েছে। প্রতিটিতে একই প্রশ্ন: এত ডেটা থেকে কী জ্ঞান বের করব?

1. **সুপারমার্কেটের মালিক, কোটি কোটি market basket (একেকটি বিলে একসাথে কেনা পণ্যের তালিকা):**
   - *Product placement:* যে পণ্য একসাথে বিক্রি হয় সেগুলো কাছাকাছি রাখা (পাউরুটি আর মাখন)।
   - *Catalog creation:* কোন পণ্যগুলো একসাথে বিজ্ঞাপনে দেবে তা ঠিক করা।
   - *Recommendation:* অনলাইন স্টোর হলে "যারা এটা কিনেছে তারা ওটাও কিনেছে" দেখানো (Daraz/Amazon)।
2. **সার্চ ইঞ্জিন, toolbar log (কোন পেজ দেখেছে, কী সার্চ করেছে, কোথায় ক্লিক করেছে, কোন বিজ্ঞাপনে ক্লিক করেছে, সাথে user id ও সময়):**
   - *Ad click prediction:* কোন ইউজার কোন বিজ্ঞাপনে ক্লিক করবে তা আগাম বলা, যাতে সঠিক বিজ্ঞাপন দেখানো যায়।
   - *Query reformulation:* মানুষ কীভাবে সার্চ বদলায় তা শেখা। যেমন কেউ “cheap flight” লিখে ফল না পেয়ে “Dhaka to Cox’s Bazar flight price” লেখে; ইঞ্জিন শিখে নেয় প্রথম প্রশ্নের আসল মানে।
3. **জীববিজ্ঞানী, microarray ডেটা (হাজার হাজার জিনের expression মান, হাজার রকম টিস্যুতে):** ডেটাটি একটি বিশাল টেবিল, সারি = জিন, কলাম = টিস্যু। লক্ষ্য হলো **জিন ও টিস্যুর গ্রুপ** খোঁজা, অর্থাৎ কোন জিনগুলো কোন টিস্যুতে একসাথে বেশি সক্রিয়। এটি clustering-এর কাজ।

### ১.৪ ডেটার ধরন (Data Representations, স্লাইড ৯)

| ধরন | উদাহরণ | যে বিষয়ে সতর্ক থাকতে হয় | সহজ ব্যাখ্যা |
| --- | --- | --- | --- |
| Numeric | তাপমাত্রা, আয় | Scaling ও outliers | আয় ১০ হাজার–১০ লাখ, বয়স ১৮–৬০; স্কেল না মেলালে বড় সংখ্যাটি একাই প্রাধান্য পায়। Outlier = অস্বাভাবিক মান (একজনের আয় ১০ কোটি)। |
| Categorical | বিভাগ, পণ্যের ধরন | Encoding ও rare categories | কম্পিউটার শব্দ বোঝে না, তাই “CSE/EEE”-কে সংখ্যায় রূপান্তর (one-hot encoding) করতে হয়। খুব বিরল ক্যাটাগরি থেকে শেখা কঠিন। |
| Set / transaction | {Bread, Milk} | Item co-occurrence | কোন জিনিস একসাথে আসে সেটাই মূল প্রশ্ন। |
| Sequence / time series | প্রতি ঘণ্টার সেন্সর রিডিং | ক্রম ও সময়ের নির্ভরতা | আজকের মান গতকালের ওপর নির্ভর করে, তাই ক্রম এলোমেলো করা যাবে না। |
| Graph | সোশ্যাল নেটওয়ার্কের সংযোগ | গঠন ও connectivity | কে কার সাথে যুক্ত, কোন নোড কেন্দ্রীয়। |

### ১.৫ Retrieval বনাম Discovery (স্লাইড ১০)

| Database retrieval (খুঁজে আনা) | Data mining (আবিষ্কার) |
| --- | --- |
| Customer 472-এর কেনাকাটা বের করো | আচরণ অনুযায়ী কাস্টমারদের গ্রুপ করো |
| অক্টোবরে কয়টি অর্ডার হয়েছে গোনো | অস্বাভাবিক লেনদেনের প্যাটার্ন ধরো |
| যাদের login ব্যর্থ হয়েছে তাদের তালিকা দাও | বৈশিষ্ট্য দেখে ভবিষ্যৎ কেনাকাটা অনুমান করো |

মূল পার্থক্য: retrieval-এ তুমি আগে থেকেই জানো কী খুঁজছ, উত্তরও ডেটাবেসে সরাসরি আছে। Mining-এ তুমি জানো না কী পাবে; প্যাটার্নটি ডেটায় লুকানো। লাইব্রেরিতে নির্দিষ্ট বই খোঁজা হলো retrieval; পাঠকদের পড়ার অভ্যাসে কোনো প্যাটার্ন বের করা হলো mining। প্রতিটি SQL query mining নয়, তবে বিশ্লেষণে দুটোই দরকার।

### ১.৬ উৎপত্তি ও প্রয়োজনীয়তা (স্লাইড ১১–১২)

পুরনো statistical পদ্ধতি এখনকার ডেটায় প্রায়ই কাজ করে না, কারণ ডেটা:

- **Large-scale:** কোটি কোটি রেকর্ড, সাধারণ মেমরিতে ধরে না।
- **High dimensional:** প্রতি রেকর্ডে হাজার হাজার attribute (যেমন জিন ডেটা)।
- **Heterogeneous:** নানা ধরনের ডেটা একসাথে (সংখ্যা, লেখা, ছবি)।
- **Complex:** গ্রাফ, সিকোয়েন্স, ভিডিওর মতো জটিল গঠন।
- **Distributed:** নানা সার্ভার বা শহরে ছড়ানো।

তাই Data Mining এসেছে Statistics, Machine Learning ও Database এই তিন ক্ষেত্রের মিলনে, এবং এটি এখন Data Science-এর একটি মূল অংশ।

**কেন দরকার:** কাঁচা ডেটা নিজে কিছু বলে না; বিশ্লেষণ করে জ্ঞান বের করতে হয়, আর কম্পিউটার এ কাজ মানুষের চেয়ে অনেক দ্রুত পারে। অনেক সময় **বেশি ডেটা জটিল অ্যালগরিদমের চেয়ে বেশি কাজে দেয়**। Google অনেক Natural Language Processing সমস্যা (যেমন অনুবাদ) সমাধান করেছে মূলত বিপুল পরিমাণ লেখা দেখে। AlphaFold হাজার হাজার জানা প্রোটিন গঠনের ডেটা থেকে শিখে নতুন প্রোটিনের 3D গঠন অনুমান করে।

### ১.৭ সংজ্ঞা (স্লাইড ১৩–১৪)

**Data Mining** হলো বিপুল ডেটা থেকে প্যাটার্ন, ট্রেন্ড ও কাজের অন্তর্দৃষ্টি আবিষ্কারের প্রক্রিয়া, যেখানে statistics, machine learning ও database system-এর কৌশল একসাথে ব্যবহার হয়। মূল কথা: নতুন, অপ্রকাশ্য, কাজে লাগার মতো এবং আগে অজানা জ্ঞান খোঁজা।

আরেকটি সংজ্ঞা: বড় ডেটাবেসকে **semi-automatically** (মানুষ দিক নির্দেশ দেয়, কম্পিউটার খাটুনি করে) বিশ্লেষণ করে এমন প্যাটার্ন খোঁজা যা:

| গুণ | অর্থ | উদাহরণ: "বৃহস্পতিবার রাতে যারা চিপস কেনে তারা কোমল পানীয়ও কেনে" |
| --- | --- | --- |
| Valid | নতুন ডেটাতেও কিছুটা নিশ্চয়তার সাথে খাটে | পরের মাসের বিলেও নিয়মটি সত্য হয় |
| Novel | স্পষ্ট নয়, আগে জানা ছিল না | "মানুষ চাল কেনে" নতুন কিছু নয়; বৃহস্পতিবারের সম্পর্কটি নতুন |
| Useful | এর ভিত্তিতে কাজ করা যায় | বৃহস্পতিবার দুটোতে কম্বো অফার দেওয়া যায় |
| Understandable | মানুষ ব্যাখ্যা করতে পারে | নিয়মটি এক লাইনে বোঝা যায় |

### ১.৮ Business Intelligence-এ Data Mining (স্লাইড ১৫)

![Data Mining বসে কাঁচা ডেটা ও সিদ্ধান্তের মাঝখানে](images/01-bi-pyramid.png)

*Data Mining বসে কাঁচা ডেটা ও সিদ্ধান্তের মাঝখানে (Business Intelligence-এর স্তর · নিচে ডেটা, উপরে সিদ্ধান্ত)*

নিচের স্তরে কাঁচা ডেটা (কাগজ, ফাইল, ওয়েব, ডেটাবেস)। DBA সেগুলো পরিষ্কার করে warehouse-এ রাখে। Data Analyst প্রথমে সারাংশ ও রিপোর্ট দেখে, তারপর mining করে লুকানো প্যাটার্ন বের করে। Business Analyst তা চার্টে উপস্থাপন করে, আর End User (ম্যানেজার) সিদ্ধান্ত নেয়। যত উপরে, তত কম ডেটা কিন্তু তত বেশি সিদ্ধান্তে সহায়ক জ্ঞান।

### ১.৯ Data Mining-এর বহুমাত্রিক দৃষ্টিভঙ্গি (স্লাইড ১৬)

যেকোনো Data Mining কাজকে চারটি প্রশ্ন দিয়ে বর্ণনা করা যায়:

| মাত্রা | প্রশ্ন | উদাহরণ |
| --- | --- | --- |
| Data to be mined | কোন ডেটা? | Relational DB, data warehouse, transaction, time-series, text ও web, multimedia, graph/social network |
| Knowledge to be mined | কী ধরনের জ্ঞান? | Characterization, discrimination, association, classification, clustering, outlier analysis |
| Techniques utilized | কোন কৌশল? | Machine learning, statistics, pattern recognition, visualization, high-performance computing |
| Applications adapted | কোথায় ব্যবহার? | Retail, টেলিকম, ব্যাংকিং, fraud analysis, bio-data, শেয়ারবাজার, text ও web mining |

নতুন দুটি শব্দ:

- **Characterization:** একটি শ্রেণীর সাধারণ বৈশিষ্ট্যের সারাংশ। যেমন "যারা বছরে ১ লাখ টাকার বেশি কেনে তারা সাধারণত ৩০–৪৫ বছর বয়সী, শহুরে"।
- **Discrimination:** দুটি শ্রেণীর তুলনা। যেমন নিয়মিত ক্রেতা বনাম একবার কিনে চলে যাওয়া ক্রেতার পার্থক্য।
- **Descriptive vs Predictive:** Descriptive বর্তমান ডেটার বৈশিষ্ট্য বর্ণনা করে; Predictive ভবিষ্যৎ বা অজানা মান অনুমান করে (অধ্যায় ৩)।

**মনে রাখো:** Data Mining = অজানা, valid, novel, useful, understandable প্যাটার্ন আবিষ্কার; retrieval নয়।

## অধ্যায় ২: KDD প্রক্রিয়া (স্লাইড ১৭–২০)

KDD (Knowledge Discovery in Databases) হলো প্রশ্ন থেকে প্রমাণ পর্যন্ত পুরো যাত্রা; Data Mining তার কেন্দ্রীয় একটি ধাপ মাত্র।

### ২.১ Data Mining বনাম KDD (স্লাইড ১৭)

- **KDD** = শুরু থেকে শেষ পর্যন্ত পুরো প্রক্রিয়া: ডেটা বাছাই, পরিষ্কার, রূপান্তর, mining, মূল্যায়ন ও ব্যাখ্যা।
- **Data Mining** = এর মাঝের ধাপ, যেখানে অ্যালগরিদম চালিয়ে প্যাটার্ন বের হয়।
- Selection, cleaning, transformation, evaluation, interpretation সমান গুরুত্বপূর্ণ। ময়লা ডেটা দিলে সেরা অ্যালগরিদমও ভুল ফল দেয় (Garbage in, garbage out)।
- প্রক্রিয়াটি **iterative**: কোনো ফল দেখে আবার আগের ধাপে গিয়ে ডেটা নতুন করে তৈরি বা মডেল বদলাতে হতে পারে।

**উপমা:** সোনার খনি। কোন জমিতে খুঁড়বে ঠিক করা, মাটি তোলা, ধোয়া, গলানো, খাঁটি কি না যাচাই করা, সবটা মিলে KDD। মাটি থেকে সোনার কণা আলাদা করার মুহূর্তটুকু Data Mining।

### ২.২ KDD-এর ধাপসমূহ (স্লাইড ১৮–১৯)

![KDD: কাঁচা ডেটা থেকে জ্ঞান, প্রয়োজনে আগের ধাপে ফেরা যায়](images/02-kdd-process.png)

*KDD: কাঁচা ডেটা থেকে জ্ঞান, প্রয়োজনে আগের ধাপে ফেরা যায় (KDD প্রক্রিয়া · ৫টি ধাপ, পুনরাবৃত্তিমূলক)*

ছবিতে Fayyad-এর পাঁচ ধাপের মডেল। প্রতিটি তীর একটি কাজ, প্রতিটি বাক্স সেই কাজের ফলাফল। ড্যাশ দেওয়া তীর বোঝায় যে যেকোনো পর্যায় থেকে আগের ধাপে ফেরা যায়।

| ধাপ | কী করা হয় | উদাহরণ (ছাত্রদের ডেটা) |
| --- | --- | --- |
| 1. Selection | প্রশ্নের সাথে প্রাসঙ্গিক ডেটা বাছাই | শুধু ২০২৪ সালে ভর্তি ছাত্রদের রেকর্ড নেওয়া |
| 2. Preprocessing | ভুল, ফাঁকা ঘর, duplicate ঠিক করা | একই ছাত্রের দুইবার এন্ট্রি মুছে ফেলা; ফাঁকা নম্বর পূরণ |
| 3. Transformation | অ্যালগরিদমের উপযোগী রূপে আনা | উপস্থিতির দিন সংখ্যাকে শতাংশে রূপান্তর; normalization |
| 4. Data Mining | অ্যালগরিদম চালিয়ে প্যাটার্ন খোঁজা | Classification দিয়ে "কে ফেল করতে পারে" অনুমান |
| 5. Interpretation / Evaluation | প্যাটার্ন সত্যিই কাজের কি না যাচাই ও উপস্থাপন | নতুন সেমিস্টারের ডেটায় মডেল পরীক্ষা, রিপোর্ট তৈরি |

Han–Kamber বইয়ে একই প্রক্রিয়া সাত ধাপে লেখা হয় (পরীক্ষায় এটিও আসে):

1. **Data cleaning:** noise ও অসঙ্গত ডেটা সরানো।
2. **Data integration:** একাধিক উৎসের ডেটা একত্র করা।
3. **Data selection:** বিশ্লেষণের জন্য প্রাসঙ্গিক ডেটা বাছাই।
4. **Data transformation:** summary বা aggregation করে mining-এর উপযোগী করা।
5. **Data mining:** বুদ্ধিমান পদ্ধতি দিয়ে প্যাটার্ন বের করা।
6. **Pattern evaluation:** interestingness measure দিয়ে সত্যিকারের আকর্ষণীয় প্যাটার্ন চিহ্নিত করা।
7. **Knowledge presentation:** visualization দিয়ে ব্যবহারকারীকে দেখানো।

প্রথম চারটি ধাপকে একসাথে **data preprocessing** বলা হয়।

### ২.৩ উদাহরণ: প্রশ্ন থেকে প্রমাণ (স্লাইড ২০)

**পরিস্থিতি:** একটি বিশ্ববিদ্যালয় জানতে চায়, কোন student support কার্যক্রম (টিউটোরিয়াল, মেন্টরিং, লাইব্রেরি ব্যবহার) কোর্স সম্পন্ন করার সাথে সম্পর্কিত।

1. **প্রশ্ন ও cohort ঠিক করা:** স্পষ্ট প্রশ্ন লেখা, এবং কাদের নিয়ে বিশ্লেষণ (cohort) তা ঠিক করা। যেমন: "২০২৪ সালের প্রথম বর্ষের ছাত্র, যারা অন্তত একটি কোর্সে ভর্তি হয়েছে।"
2. **রেকর্ড বাছাই ও যাচাই:**
   - *Missingness:* কোন ঘরগুলো ফাঁকা? যাদের উপস্থিতির তথ্য নেই তাদের কী করব?
   - *Duplicates:* একই ছাত্র দুবার আছে কি না।
   - *Consent:* ছাত্রদের ডেটা বিশ্লেষণে অনুমতি আছে কি না (গোপনীয়তা ও নৈতিকতা)।
3. **রূপান্তর ও বিশ্লেষণ:** ইনপুট রূপান্তর করা (যেমন "টিউটোরিয়ালে ক'বার গেছে" গণনা), তারপর descriptive (কোন কার্যক্রম একসাথে দেখা যায়) বা predictive (কে কোর্স শেষ করবে) বিশ্লেষণ চালানো।
4. **সিদ্ধান্ত:** উপযুক্ত ডেটায় (যেমন অন্য সেমিস্টারের ডেটায়) প্যাটার্ন যাচাই করা এবং সীমাবদ্ধতা জানানো।

সীমাবদ্ধতার উদাহরণ: "যারা টিউটোরিয়ালে যায় তারা বেশি পাস করে" মানে এই নয় যে টিউটোরিয়ালই পাসের কারণ। হয়তো পরিশ্রমী ছাত্ররাই টিউটোরিয়ালে যায়। **Association মানে causation নয়।**

**মনে রাখো:** KDD = Selection → Preprocessing → Transformation → Data Mining → Interpretation/Evaluation, এবং এটি একবারে শেষ হয় না, বারবার ঘোরে।

## অধ্যায় ৩: Predictive বনাম Descriptive, Regression (স্লাইড ২১–২৫)

Data Mining-এর কাজ দুই ভাগে: Predictive (অজানা মান অনুমান করা) ও Descriptive (ডেটার ভেতরের গঠন বর্ণনা করা)।

### ৩.১ দুটি বড় লক্ষ্য (স্লাইড ২১, ২৩)

![দুই লক্ষ্য, ছয়টি মূল কাজ](images/03-mining-tasks.png)

*দুই লক্ষ্য, ছয়টি মূল কাজ (Data Mining-এর কাজ · Predictive ও Descriptive)*

| কাজ | কী করে | সহজ উদাহরণ |
| --- | --- | --- |
| Classification | একটি category অনুমান | ইমেইল spam নাকি না |
| Regression | একটি সংখ্যা অনুমান | বাড়ির দাম কত লাখ টাকা |
| Forecasting | ভবিষ্যতের পর্যবেক্ষণ অনুমান | আগামীকালের তাপমাত্রা |
| Clustering | লেবেল ছাড়াই গ্রুপ খোঁজা | কেনাকাটার ধরন অনুযায়ী কাস্টমার গ্রুপ |
| Association rules | কোন জিনিস একসাথে ঘটে | {Milk} → {Bread} |
| Anomaly detection | অস্বাভাবিক ক্ষেত্র চিহ্নিত করা | হঠাৎ মাঝরাতে ১ লাখ টাকার কার্ড লেনদেন |

কিছু পদ্ধতি দুই কাজেই লাগে (যেমন clustering করে পরে সেই গ্রুপ দিয়ে অনুমান)। নিয়ম: প্রশ্ন দেখে কাজ বেছে নাও, অ্যালগরিদম দেখে নয়।

একই ডেটা টেবিল থেকে চার রকম প্রশ্নের উত্তর বের করা যায়: Predictive Modeling (নতুন রেকর্ডের মান অনুমান), Clustering (অনুরূপ রেকর্ডের গ্রুপ), Association Rules (যেমন Milk কিনলে আর কী কেনে), আর Anomaly Detection (বাকিদের থেকে আলাদা অস্বাভাবিক রেকর্ড)।

### ৩.২ অনুশীলনের উত্তর: কোন কাজ? (স্লাইড ২২)

বিশ্ববিদ্যালয়ের কাছে গ্রেড, কোর্স এনরোলমেন্ট, উপস্থিতি ও কোর্স ফিডব্যাক আছে।

1. **ছাত্র পাস করবে কি না** → **Classification** (উত্তর দুটি category: Pass/Fail, আর আগের ছাত্রদের লেবেল জানা)।
2. **এনরোলমেন্ট প্যাটার্ন অনুযায়ী কোর্স গ্রুপ করা** → **Clustering** (আগে থেকে কোনো গ্রুপের নাম দেওয়া নেই)।
3. **অস্বাভাবিক এনরোলমেন্ট কার্যকলাপ খোঁজা** → **Anomaly detection** (যেমন এক ছাত্র এক সেমিস্টারে ১৮টি কোর্সে ভর্তি)।

### ৩.৩ Regression ও Forecasting (স্লাইড ২৪)

**Regression** কিছু ব্যাখ্যাকারী চলক (explanatory variables, X) দিয়ে একটি ক্রমাগত (continuous) ফলাফল (Y) অনুমান করে। সবচেয়ে সহজ রূপ হলো একটি সরলরেখা:

![y = w_0 + w_1 x](images/formula-01.png)

যেমন x = বিজ্ঞাপনে খরচ (লাখ টাকা), y = বিক্রি। যদি মডেল শেখে w0 = 20, w1 = 5, তবে ২ লাখ টাকা বিজ্ঞাপনে অনুমিত বিক্রি = 20 + 5 × 2 = 30 লাখ টাকা।

Forecasting-এ তিনটি জিনিস আগে ঠিক করতে হয়:

- **Prediction horizon:** কতদূর ভবিষ্যতের অনুমান (আগামীকাল, না আগামী মাস)।
- **Sampling rate:** কত পরপর ডেটা আসে (প্রতি ঘণ্টা, প্রতিদিন)।
- **Feature availability:** অনুমানের মুহূর্তে কোন তথ্য সত্যিই হাতে আছে। আগামীকালের আর্দ্রতা আজ জানা নেই, তাই সেটি feature হতে পারে না।

স্লাইডের উদাহরণ: বিজ্ঞাপন খরচ থেকে নতুন পণ্যের বিক্রি; তাপমাত্রা, আর্দ্রতা, বায়ুচাপ থেকে বাতাসের গতি; শেয়ারবাজার সূচকের সময়-ধারাবাহিক (time series) অনুমান। Regression বহুদিন ধরে statistics ও neural network-এ গবেষিত।

### ৩.৪ সঠিক পরীক্ষা ডিজাইন (স্লাইড ২৫)

**পরিস্থিতি:** একটি মডেল গতকালের সেন্সর রিডিং দিয়ে আগামীকালের মান অনুমান করে।

1. **Random row splitting কি ঠিক?** না। এলোমেলো ভাগ করলে ভবিষ্যতের দিন training-এ আর অতীতের দিন test-এ চলে যায়। মডেল ভবিষ্যৎ "দেখে ফেলে" (future leakage), তাই ফল কৃত্রিমভাবে ভালো দেখায়। পাশাপাশি দুই দিনের মান প্রায় এক হওয়ায় পরীক্ষা সহজ হয়ে যায়। সমাধান: **chronological split**, যেমন জানুয়ারি–অক্টোবর train, নভেম্বর–ডিসেম্বর test।
2. **Normalization-এর প্যারামিটার কোথায় হিসাব হবে?** শুধু training ডেটা থেকে (mean, std বা min, max)। পুরো ডেটা থেকে নিলে test-এর তথ্য training-এ ঢুকে যায়।
3. **কোন baseline?** **Naive persistence forecast**: "আগামীকালের মান = আজকের মান"। যদি baseline-এর গড় ভুল (MAE) ২.০°C আর মডেলের ১.৮°C হয়, তবে মডেল মাত্র ১০% ভালো। Baseline ছাড়া "ভুল ১.৮" শুনে বোঝা যায় না এটা ভালো না খারাপ।

**মনে রাখো:** সময়ভিত্তিক ডেটায় সময়ের ক্রম বজায় রাখো, শুধু training ডেটা দিয়ে normalize করো, আর সবসময় একটি baseline-এর সাথে তুলনা করো।

## অধ্যায় ৪: Classification (স্লাইড ২৬–২৯)

Classification হলো আগে থেকে ঠিক করা ক্লাসগুলোর (যেমন Yes/No) মধ্যে নতুন রেকর্ড কোনটিতে পড়বে তা শেখার প্রক্রিয়া।

### ৪.১ সংজ্ঞা ও ধাপ (স্লাইড ২৬)

- আমাদের কাছে এক সেট রেকর্ড আছে, একে বলে **training set**।
- প্রতিটি রেকর্ডে কিছু attribute আছে; তার মধ্যে একটি হলো **class** (যা অনুমান করতে চাই)।
- লক্ষ্য: বাকি attribute-এর মানের function হিসেবে class-এর একটি **model** খুঁজে বের করা।
- উদ্দেশ্য: আগে কখনও দেখা হয়নি এমন (unseen) রেকর্ডকেও যতটা সম্ভব সঠিক class দেওয়া।
- মডেল কতটা ভালো তা মাপতে **test set** লাগে। সাধারণত ডেটাকে দুভাগ করা হয় (যেমন ৮০% training, ২০% test)।

![Training set দিয়ে শেখো, Test set দিয়ে যাচাই করো](images/04-classification.png)

*Training set দিয়ে শেখো, Test set দিয়ে যাচাই করো (Classification-এর ধাপ · শেখা ও যাচাই)*

প্রথম ধাপ **Induction**: training set থেকে অ্যালগরিদম মডেল বানায়। দ্বিতীয় ধাপ **Deduction**: সেই মডেল test set-এ প্রয়োগ করে accuracy মাপা হয়, তারপর নতুন রেকর্ডে ব্যবহার করা হয়। দুটি সেট আলাদা রাখা জরুরি, নাহলে মডেল মুখস্থ করে ফেলে (overfitting) আর আমরা ভুল করে ভাবি সে ভালো।

### ৪.২ উদাহরণ: কে ট্যাক্স ফাঁকি দেবে? (স্লাইড ২৭–২৮)

স্লাইডে একটি টেবিল আছে যার কলামগুলোর উপরে লেখা: categorical, categorical, quantitative, class। অর্থাৎ Refund ও Marital Status হলো category, Taxable Income সংখ্যা, আর Cheat হলো class।

**Training Set:**

| Tid | Refund | Marital Status | Taxable Income | Cheat (class) |
| --- | --- | --- | --- | --- |
| 1 | Yes | Single | 125K | No |
| 2 | No | Married | 100K | No |
| 3 | No | Single | 70K | No |
| 4 | Yes | Married | 120K | No |
| 5 | No | Divorced | 95K | Yes |
| 6 | No | Married | 60K | No |
| 7 | Yes | Divorced | 220K | No |
| 8 | No | Single | 85K | Yes |
| 9 | No | Married | 75K | No |
| 10 | No | Single | 90K | Yes |

এই ডেটা থেকে অ্যালগরিদম এমন একটি মডেল (decision tree) শিখতে পারে:

1. Refund = Yes হলে → Cheat = No।
2. না হলে, Married হলে → Cheat = No।
3. না হলে (Single/Divorced), Income > 80K হলে → Cheat = Yes, নাহলে No।

যাচাই: রেকর্ড ৫ (No, Divorced, 95K) → নিয়ম ৩ অনুযায়ী Yes, টেবিলেও Yes। রেকর্ড ৩ (No, Single, 70K) → No, টেবিলেও No। এখন test set-এর নতুন রেকর্ড (No, Single, 75K, ?) এলে মডেল বলবে Cheat = No।

স্লাইড ২৭-এর “credit worthiness” উদাহরণও একই রকম: আয়, বয়স, পুরনো ঋণের ইতিহাস দেখে ব্যাংক ঠিক করে গ্রাহক ঋণ পাওয়ার যোগ্য (Good) নাকি অযোগ্য (Bad)। এখানে Good/Bad হলো class।

### ৪.৩ Classification বনাম Regression (স্লাইড ২৯)

| বিষয় | Classification | Regression |
| --- | --- | --- |
| Output | discrete label (আলাদা আলাদা মান) | continuous সংখ্যা |
| উদাহরণ | লেনদেনটি fraud / not fraud | লেনদেনের পরিমাণ কত টাকা |
| Metrics | precision, recall, F1 | MAE, RMSE |

Regression-এর দুটি metric:

![\text{MAE} = \frac{1}{n}\sum_{i=1}^{n} |y_i - \hat{y}_i| \qquad \text{RMSE} = \sqrt{\frac{1}{n}\sum_{i=1}^{n} (y_i - \hat{y}_i)^2}](images/formula-02.png)

উদাহরণ: আসল মান 100 ও 200, অনুমান 110 ও 180। ভুল যথাক্রমে 10 ও 20। MAE = (10 + 20) / 2 = 15। RMSE = √((100 + 400) / 2) = √250 ≈ 15.8। RMSE বড় ভুলকে বেশি শাস্তি দেয়, কারণ ভুলকে বর্গ করা হয়। Precision, recall, F1 অধ্যায় ৭-এ উদাহরণসহ আছে।

দুটোতেই দরকার বিশ্বাসযোগ্য validation design (সঠিক train/test ভাগ) ও একটি baseline।

**মনে রাখো:** Classification = লেবেল জানা ডেটা থেকে শিখে নতুন রেকর্ডের category বলা; training ও test set আলাদা।

## অধ্যায় ৫: Collaborative Filtering ও Clustering (স্লাইড ৩০–৩৪)

Collaborative filtering অন্যদের পছন্দ দিয়ে তোমার পছন্দ অনুমান করে (predictive); clustering লেবেল ছাড়াই অনুরূপ রেকর্ডের গ্রুপ খোঁজে (descriptive)।

### ৫.১ Collaborative Filtering (স্লাইড ৩০–৩১)

ব্যবহারকারীদের পছন্দের একটি ডেটাবেস থেকে নতুন ব্যবহারকারীর পছন্দ অনুমান করা। নতুন মুভি তোমার ভালো লাগবে কি না, তা বলা হয় তিনটি জিনিস দেখে:

- তোমার আগের পছন্দ,
- যাদের আগের পছন্দ তোমার মতো,
- নতুন মুভিতে তাদের রেটিং।

Netflix বা YouTube-এর recommendation, অনলাইন বইয়ের দোকানের "আপনার জন্য প্রস্তাবিত" বা ছাড় দিয়ে ক্রেতা টানা, সবই এর উদাহরণ।

**উদাহরণ (rating 1–5):** Rahim Movie D কেমন পছন্দ করবে?

| User | Movie A | Movie B | Movie C | Movie D |
| --- | --- | --- | --- | --- |
| Rahim | 5 | 4 | 1 | ? |
| Karim | 5 | 5 | 1 | 2 |
| Joy | 4 | 4 | 2 | 1 |
| Sumi | 1 | 2 | 5 | 5 |

স্লাইডে দুটি পদ্ধতি:

1. **Average vote along columns:** Movie D-এর কলামের গড় = (2 + 1 + 5) / 3 ≈ 2.67। সমস্যা: সবাইকে একই অনুমান দেয়, ব্যক্তিগত রুচি বোঝে না।
2. **Similarity অনুযায়ী weighted vote (GroupLens):** A, B, C-তে Rahim-এর রেটিং Karim ও Joy-এর কাছাকাছি, Sumi-এর উল্টো। ধরা যাক similarity weight Karim 0.9, Joy 0.8, Sumi 0.1। তাহলে অনুমান = (0.9×2 + 0.8×1 + 0.1×5) / (0.9 + 0.8 + 0.1) = 3.1 / 1.8 ≈ 1.7। Rahim-কে Movie D সুপারিশ করা হবে না।

### ৫.২ Cluster Analysis (স্লাইড ৩২–৩৩)

Clustering একটি স্বয়ংক্রিয় প্রক্রিয়া, যা attribute-এর মান কাছাকাছি এমন রেকর্ডগুলোকে এক গ্রুপে রাখে। গ্রুপগুলো সাধারণত disjoint (একটি রেকর্ড একটিই গ্রুপে)। শর্ত দুটি:

- একই cluster-এর বিন্দুগুলো পরস্পরের বেশি অনুরূপ (**intra-cluster distance minimize**)।
- ভিন্ন cluster-এর বিন্দুগুলো কম অনুরূপ (**inter-cluster distance maximize**)।

![ভালো cluster: ভেতরে ঘন, একটি থেকে আরেকটি দূরে](images/05-clustering.png)

*ভালো cluster: ভেতরে ঘন, একটি থেকে আরেকটি দূরে (Cluster analysis · intra-cluster ছোট, inter-cluster বড়)*

কতটা "অনুরূপ" তা মাপতে similarity measure লাগে। Attribute সংখ্যা (continuous) হলে সাধারণত Euclidean distance:

![d(p, q) = \sqrt{(p_1 - q_1)^2 + (p_2 - q_2)^2 + \dots + (p_n - q_n)^2}](images/formula-03.png)

উদাহরণ: p = (2, 3), q = (5, 7) হলে d = √(3² + 4²) = √25 = 5। দূরত্ব কম মানে বেশি অনুরূপ। সমস্যা অনুযায়ী অন্য মাপও ব্যবহার হয় (যেমন লেখার জন্য cosine similarity)।

বাস্তব উদাহরণ: একটি মোবাইল অপারেটর গ্রাহকদের মাসিক কথা বলার মিনিট ও ডেটা ব্যবহার দিয়ে cluster করলো, পেল তিনটি গ্রুপ: "বেশি কথা, কম ডেটা", "কম কথা, বেশি ডেটা" ও "দুটোই কম"। প্রতিটি গ্রুপের জন্য আলাদা প্যাকেজ বানানো যায়।

### ৫.৩ Clustering বনাম Classification (স্লাইড ৩৪)

| বিষয় | Classification | Clustering |
| --- | --- | --- |
| লেবেল | Training-এ জানা লেবেল লাগে (supervised) | কোনো লেবেল লাগে না (unsupervised) |
| লক্ষ্য | নতুন রেকর্ডে সঠিক লেবেল দেওয়া (generalize) | ডেটার অর্থবহ গঠন খোঁজা |
| যাচাই | Train/test performance | Robustness (বারবার চালালে একই ফল) ও interpretability (মানুষ অর্থ বুঝতে পারে কি না) |

সাবধান: clustering যে গ্রুপ দেয় তা সবসময় "প্রকৃত" category নয়। অ্যালগরিদমকে ৩টি গ্রুপ চাইলে সে ৩টিই দেবে, ডেটায় আসলে ৩টি গ্রুপ থাকুক বা না থাকুক।

**মনে রাখো:** Classification = supervised (লেবেল আছে), Clustering = unsupervised (লেবেল নেই); ভালো cluster = intra ছোট, inter বড়।

## অধ্যায় ৬: Frequent Itemsets ও Association Rules (স্লাইড ৩৫–৩৭)

Association rule mining খুঁজে বের করে কোন জিনিসগুলো প্রায়ই একসাথে ঘটে, এবং তা থেকে “X থাকলে Y-ও থাকবে” ধরনের নিয়ম বানায়।

### ৬.১ মূল ধারণা (স্লাইড ৩৫)

প্রতিটি রেকর্ড (transaction) কিছু item-এর সেট। কাজ দুটি:

1. যে item-সেটগুলো প্রায়ই একসাথে আসে সেগুলো খোঁজা (**frequent itemsets**)।
2. সেখান থেকে **dependency rule** বানানো, যা কিছু item-এর উপস্থিতি দেখে অন্য item-এর উপস্থিতি অনুমান করে।

**Market basket উদাহরণ:**

| TID | কেনা জিনিস |
| --- | --- |
| 1 | Bread, Milk |
| 2 | Bread, Diaper, Beer, Eggs |
| 3 | Milk, Diaper, Beer, Coke |
| 4 | Bread, Milk, Diaper, Beer |
| 5 | Bread, Milk, Diaper, Coke |

স্লাইডে পাওয়া itemset: {Milk, Coke}, {Diaper, Milk}। পাওয়া rule: {Milk} → {Coke}, {Diaper, Milk} → {Beer}।

### ৬.২ সংজ্ঞাগুলো (স্লাইড ৩৬–৩৭)

- **Itemset:** এক বা একাধিক item-এর সেট, যেমন {Milk, Bread, Diaper}। k টি item থাকলে বলে **k-itemset**।
- **Support count (σ):** কতগুলো transaction-এ itemset-টি আছে। σ({Milk, Bread, Diaper}) = 2 (TID 4 ও 5)।
- **Support (s):** মোট transaction-এর কত ভাগে itemset আছে। s({Milk, Bread, Diaper}) = 2/5 = 0.4।
- **Frequent itemset:** যার support একটি সীমা (**minsup**) এর সমান বা বেশি।
- **Association rule:** X → Y আকারের নিয়ম, যেখানে X ও Y itemset এবং তাদের মধ্যে কোনো common item নেই।

Rule-এর মান মাপার দুটি মূল সূত্র:

![s(X \rightarrow Y) = \frac{\sigma(X \cup Y)}{N} \qquad c(X \rightarrow Y) = \frac{\sigma(X \cup Y)}{\sigma(X)}](images/formula-04.png)

- **Support** বলে নিয়মটি কত ঘনঘন ঘটে (N = মোট transaction)।
- **Confidence** বলে X কেনা হলে কতবার Y-ও কেনা হয়েছে, অর্থাৎ নিয়মটি কতটা নির্ভরযোগ্য।

**হিসাব করে দেখি: {Milk, Diaper} → {Beer}**

1. σ(Milk, Diaper, Beer) = 2 (TID 3, 4)।
2. Support = 2/5 = **0.4** (৪০% বিলে তিনটিই আছে)।
3. σ(Milk, Diaper) = 3 (TID 3, 4, 5)।
4. Confidence = 2/3 ≈ **0.67** (যারা Milk ও Diaper কিনেছে তাদের ৬৭% Beer-ও কিনেছে)।

**আরেকটি: {Milk} → {Coke}:** σ(Milk, Coke) = 2, তাই support = 0.4; σ(Milk) = 4, তাই confidence = 2/4 = 0.5।

**Lift** (অধ্যায় ৭ ও ১২-এ লাগবে): Y এমনিতে যত ঘনঘন কেনা হয়, X থাকলে তার চেয়ে কতগুণ বেশি।

![\text{lift}(X \rightarrow Y) = \frac{c(X \rightarrow Y)}{s(Y)}](images/formula-05.png)

{Milk, Diaper} → {Beer}: s(Beer) = 3/5 = 0.6, lift = 0.67 / 0.6 ≈ 1.11। Lift > 1 মানে X ও Y একে অপরকে বাড়ায়, = 1 মানে সম্পর্ক নেই, < 1 মানে একটি থাকলে অন্যটি কম আসে।

### ৬.৩ Rule বের করার দুই ধাপ

1. **Frequent itemset generation:** support ≥ minsup এমন সব itemset খোঁজা (যেমন Apriori বা FP-Growth অ্যালগরিদম দিয়ে)।
2. **Rule generation:** প্রতিটি frequent itemset ভেঙে rule বানানো এবং confidence ≥ minconf রাখা।

মনে রাখার বিষয়: rule মানে কারণ নয়। Diaper কেনা Beer কেনার কারণ নয়; হয়তো দুটোই সন্ধ্যায় বাবারা কেনেন।

**মনে রাখো:** Support = σ(X∪Y)/N, Confidence = σ(X∪Y)/σ(X), Lift = Confidence/s(Y)।

## অধ্যায় ৭: Evaluation, Confusion Matrix ও Challenges (স্লাইড ৩৮–৪১)

কোন মাপকাঠিতে ফলাফল বিচার হবে তা কাজের ধরনের ওপর নির্ভর করে; একটি সংখ্যা (যেমন accuracy) দিয়ে সব বোঝা যায় না।

### ৭.১ কাজ অনুযায়ী মূল্যায়ন (স্লাইড ৩৮)

| কাজ | কীভাবে মাপা হয় |
| --- | --- |
| Classification | Confusion matrix, precision, recall, F1, calibration (মডেল যদি বলে ৮০% সম্ভাবনা, বাস্তবেও যেন প্রায় ৮০% ক্ষেত্রে সত্য হয়) |
| Regression | MAE / RMSE, এবং out-of-sample performance (training-এর বাইরের ডেটায় ফল) |
| Clustering | Internal validity (যেমন cluster কতটা ঘন ও আলাদা) + মানুষের কাছে অর্থবহ কি না |
| Association rules | Support, confidence, lift এবং বাস্তবে কাজে লাগে কি না |

সময়ভিত্তিক ডেটায় সময়ের ক্রম বজায় রাখতে হবে, যাতে ভবিষ্যতের তথ্য মডেলে ঢুকে না যায় (future leakage)।

### ৭.২ Confusion Matrix (স্লাইড ৩৯)

Confusion matrix হলো একটি ছক যা দেখায় মডেল কতবার ঠিক ও কতবার ভুল করেছে, এবং কোন দিকে ভুল করেছে। উদাহরণে ১০০টি লেনদেন, তার মধ্যে ২০টি আসল fraud (Positive)।

| Actual \\ Predicted | Positive (fraud বলেছে) | Negative (ঠিক আছে বলেছে) |
| --- | --- | --- |
| **Positive (আসলে fraud)** | 18 — TP | 2 — FN |
| **Negative (আসলে ঠিক)** | 8 — FP | 72 — TN |

- **TP (True Positive):** fraud, এবং মডেলও fraud বলেছে। সঠিক।
- **FN (False Negative):** fraud, কিন্তু মডেল ধরতে পারেনি। ফসকে যাওয়া fraud।
- **FP (False Positive):** ঠিক লেনদেন, কিন্তু মডেল fraud বলেছে। মিথ্যা alarm।
- **TN (True Negative):** ঠিক লেনদেন, মডেলও ঠিক বলেছে।

![\text{Precision} = \frac{TP}{TP + FP} \qquad \text{Recall} = \frac{TP}{TP + FN} \qquad \text{Accuracy} = \frac{TP + TN}{N} \qquad F_1 = \frac{2 \times P \times R}{P + R}](images/formula-06.png)

- **Precision** = মডেল যাদের fraud বলেছে তাদের কতজন সত্যিই fraud = 18/26 ≈ **0.69**।
- **Recall** = আসল fraud-এর কতগুলো ধরা পড়েছে = 18/20 = **0.90**।
- **Accuracy** = মোট কতগুলো ঠিক = (18 + 72)/100 = **0.90**।
- **F1** = precision ও recall-এর harmonic mean = 2 × 0.69 × 0.90 / (0.69 + 0.90) ≈ **0.78**।

### ৭.৩ কোন ভুল বেশি গুরুত্বপূর্ণ? (স্লাইড ৪০)

**পরিস্থিতি:** একটি fraud classifier ২০টি fraud-এর ১৮টি ধরেছে, কিন্তু ৮টি সঠিক লেনদেনকেও fraud বলেছে।

1. **Precision ও recall:** উপরের হিসাব অনুযায়ী precision ≈ 0.69, recall = 0.90।
2. **শুধু accuracy কি যথেষ্ট?** না। ডেটায় fraud মাত্র ২০%। একটি অলস মডেল যদি সবসময় "ঠিক আছে" বলে, তার accuracy হবে 80/100 = 0.80, অথচ সে একটিও fraud ধরে না। এমন imbalanced ডেটায় accuracy বিভ্রান্তিকর।
3. **ভুলের খরচ কীভাবে threshold বদলায়?** মডেল সাধারণত একটি score দেয়, আর threshold-এর ওপরে হলে fraud বলে।
   - ফসকে যাওয়া fraud-এর খরচ বেশি হলে (যেমন গ্রাহকের ৫০,০০০ টাকা ক্ষতি) threshold কমাতে হবে। তাতে recall বাড়ে, কিন্তু false alarm-ও বাড়ে।
   - মিথ্যা alarm-এর খরচ বেশি হলে (গ্রাহক বিরক্ত, কার্ড ব্লক) threshold বাড়াতে হবে। তাতে precision বাড়ে, recall কমে।

### ৭.৪ Data Mining-এর প্রধান চ্যালেঞ্জ (স্লাইড ৪১)

| চ্যালেঞ্জ | সহজ ব্যাখ্যা ও উদাহরণ |
| --- | --- |
| Efficiency ও scalability | কোটি রেকর্ডেও অ্যালগরিদম যুক্তিসঙ্গত সময়ে শেষ হতে হবে |
| Parallel, distributed, stream, incremental mining | ডেটা ভাগ করে অনেক মেশিনে চালানো; অবিরাম আসা ডেটা (stream) সামলানো; নতুন ডেটা এলে পুরোটা আবার না চালিয়ে শুধু হালনাগাদ করা |
| High dimensionality | হাজার হাজার attribute থাকলে দূরত্বের হিসাব অর্থহীন হয়ে পড়ে (curse of dimensionality) |
| Noise, uncertainty, incompleteness | ভুল এন্ট্রি, অনিশ্চিত মান, ফাঁকা ঘর |
| Constraints ও background knowledge যোগ করা | বিশেষজ্ঞের জ্ঞান কাজে লাগিয়ে অপ্রয়োজনীয় প্যাটার্ন বাদ দেওয়া |
| Pattern evaluation ও knowledge integration | হাজার প্যাটার্নের মধ্যে কোনগুলো সত্যিই আকর্ষণীয়, এবং সেগুলো আগের জ্ঞানের সাথে মেলানো |
| বিচিত্র ধরনের ডেটা | Bioinformatics, web, software, information network |
| Application ও domain-specific mining | হাসপাতাল ও ব্যাংকের প্রয়োজন আলাদা |
| Security, integrity ও privacy | রোগী বা গ্রাহকের ব্যক্তিগত তথ্য ফাঁস না করে mining করা |

**মনে রাখো:** Precision = TP/(TP+FP), Recall = TP/(TP+FN); imbalanced ডেটায় শুধু accuracy দেখো না।

## অধ্যায় ৮: Data Warehouse ও এর চার বৈশিষ্ট্য (স্লাইড ৪২–৫০)

Data Warehouse হলো নানা উৎসের ডেটা একত্র করে, পরিষ্কার ও সাজিয়ে, বহু বছরের ইতিহাসসহ রাখার একটি কেন্দ্রীয় ভাণ্ডার, যা বিশ্লেষণ ও সিদ্ধান্তের জন্য বানানো। স্লাইড ৪২ থেকে কোর্সের দ্বিতীয় ভাগ শুরু: Data Mining-এর জন্য Data Warehousing ও OLAP প্রযুক্তি।

### ৮.১ Data Warehouse কী? (স্লাইড ৪৩–৪৫)

- এটি একটি বড় গুদামঘরের মতো, যেখানে বিভিন্ন জায়গার ডেটা এনে সাজিয়ে রাখা হয়।
- বিক্রি, কাস্টমার, ইনভেন্টরি ইত্যাদি আলাদা উৎসের ডেটা এক কেন্দ্রে আসে।
- এখান থেকে ট্রেন্ড বোঝা বা ভবিষ্যৎ অনুমানের মতো গুরুত্বপূর্ণ সিদ্ধান্ত নেওয়া যায়।

আনুষ্ঠানিক সংজ্ঞা (স্লাইড ৪৪): বিভিন্ন উৎস থেকে পাওয়া ডেটার একটি **একক (single), সম্পূর্ণ (complete) ও সামঞ্জস্যপূর্ণ (consistent)** ভাণ্ডার, যা ব্যবহারকারী ব্যবসার প্রেক্ষাপটে বুঝতে ও ব্যবহার করতে পারে।

**উপমা (স্লাইড ৪৫):** একটি লাইব্রেরি, যেখানে নানা প্রকাশনীর (উৎস) বই (ডেটা) এক জায়গায় নিয়ম মেনে সাজানো।

| কোথায় | কী একত্র হয় | কী জানা যায় |
| --- | --- | --- |
| Retail store | বিক্রি, কাস্টমার ফিডব্যাক, ইনভেন্টরি | কোন পণ্য সবচেয়ে বেশি বিক্রি হয় |
| University | উপস্থিতি, গ্রেড, কোর্স | বছরে বছরে ফলাফলের ট্রেন্ড |

### ৮.২ Data Warehousing: একটি প্রক্রিয়া (স্লাইড ৪৬)

- এটি একটি relational বা multidimensional DBMS, যা ম্যানেজমেন্টের সিদ্ধান্ত গ্রহণে সহায়তা করতে ডিজাইন করা।
- এটি transaction ডেটার একটি কপি, যা query ও reporting-এর জন্য বিশেষভাবে সাজানো।
- Data warehousing হলো নানা উৎসের ডেটা জোড়া ও সামলানোর কৌশল, যাতে ব্যবসার প্রশ্নের উত্তর দেওয়া যায় এবং আগে অসম্ভব ছিল এমন সিদ্ধান্ত নেওয়া যায়।

**W. H. Inmon-এর সংজ্ঞা (মুখস্থ করো):** “A data warehouse is a subject-oriented, integrated, time-variant, and non-volatile collection of data in support of management’s decision-making process.”

![Inmon-এর সংজ্ঞা: চারটি বৈশিষ্ট্য মিলে Data Warehouse](images/06-dw-four-properties.png)

*Inmon-এর সংজ্ঞা: চারটি বৈশিষ্ট্য মিলে Data Warehouse (Data Warehouse-এর চার স্তম্ভ · Inmon)*

### ৮.৩ Subject-Oriented (স্লাইড ৪৭)

- ডেটা সাজানো হয় বড় বিষয় (subject) অনুযায়ী: customer, product, sales।
- ফোকাস সিদ্ধান্তগ্রহীদের জন্য modeling ও analysis, দৈনন্দিন কাজ বা transaction processing নয়।
- সিদ্ধান্তে কাজে লাগে না এমন ডেটা বাদ দিয়ে সহজ ও সংক্ষিপ্ত ছবি দেয়।

উদাহরণ: ব্যাংকের সফটওয়্যার আলাদা আলাদা অ্যাপ্লিকেশন হিসেবে সাজানো (ঋণ, সঞ্চয়, কার্ড)। Warehouse সাজায় বিষয় হিসেবে: “Customer” বিষয়ের অধীনে এক গ্রাহকের সব সম্পর্ক একসাথে।

### ৮.৪ Integrated (স্লাইড ৪৮)

একাধিক ভিন্ন ধরনের (heterogeneous) উৎস থেকে ডেটা আসে: relational database, flat file (CSV), online transaction record। Data cleaning ও integration করে সবকিছু এক ফরম্যাটে আনা হয়: নামকরণ, encoding, একক (unit) সব একই রকম।

| বিষয় | উৎস ক | উৎস খ | Warehouse-এ |
| --- | --- | --- | --- |
| লিঙ্গ কোড | M / F | 1 / 0 | Male / Female |
| হোটেলের দাম | USD, ট্যাক্সসহ, নাস্তাসহ | BDT, ট্যাক্স ছাড়া, নাস্তা ছাড়া | BDT, ট্যাক্সসহ, নাস্তাসহ কি না আলাদা কলামে |
| তারিখ | 17/12/26 | 2026-12-17 | 2026-12-17 |

Warehouse-এ ঢোকানোর সময়ই ডেটা এইভাবে রূপান্তর (convert) করা হয়।

### ৮.৫ Time-Variant (স্লাইড ৪৯)

- Operational database রাখে **বর্তমান** মান (আজকের balance)।
- Warehouse রাখে **ঐতিহাসিক** ডেটা, সাধারণত গত ৫–১০ বছরের।
- Warehouse-এর প্রতিটি key structure-এ স্পষ্টভাবে বা পরোক্ষভাবে সময়ের উপাদান থাকে; operational ডেটার key-তে থাকতেও পারে, নাও পারে।

উদাহরণ: ব্যাংকের operational DB-তে Rahim-এর একটিই সারি: (Rahim, balance 50,000)। Warehouse-এ মাসভিত্তিক সারি: (Rahim, Jan-2026, 40,000), (Rahim, Feb-2026, 45,000) … ফলে মাসিক বা বার্ষিক প্রবৃদ্ধি দেখা যায়।

### ৮.৬ Non-Volatile (স্লাইড ৫০)

- Operational পরিবেশ থেকে রূপান্তর করে আনা ডেটার একটি **শারীরিকভাবে আলাদা** ভাণ্ডার।
- একবার রাখা হলে ডেটা স্থির থাকে, বদলায় না; দৈনন্দিন update এখানে হয় না।
- তাই transaction processing, recovery ও concurrency control (একসাথে অনেকে লিখলে গোলমাল ঠেকানো) লাগে না।
- মাত্র দুটি কাজ হয়: **initial loading** ও **access** (পড়া)।

উদাহরণ: গত মাসের বিক্রির হিসাব একবার warehouse-এ গেলে কেউ সেটি বদলায় না; নতুন মাসের ডেটা নতুন সারি হিসেবে যোগ হয়।

**মনে রাখো (SITN):** Subject-oriented, Integrated, Time-variant, Non-volatile।

## অধ্যায় ৯: Architecture, Warehouse Models, ETL ও Metadata (স্লাইড ৫১–৫৭)

একটি data warehouse তিন স্তরে কাজ করে: নিচে ডেটা জমা রাখা, মাঝে OLAP দিয়ে দ্রুত বিশ্লেষণ, উপরে ব্যবহারকারীর tool। ডেটা উৎস থেকে warehouse-এ আসে ETL দিয়ে।

### ৯.১ Multi-Tiered Architecture (স্লাইড ৫১)

![উৎস → Warehouse → OLAP → ব্যবহারকারী: তিন স্তরের গঠন](images/07-dw-architecture.png)

*উৎস → Warehouse → OLAP → ব্যবহারকারী: তিন স্তরের গঠন (Data Warehouse-এর multi-tiered architecture · তিন স্তর)*

1. **Data Sources:** দোকানের POS, ব্যাংকের সফটওয়্যারের মতো operational database, আর বাইরের ফাইল বা ওয়েব ডেটা।
2. **Extract, Transform, Load, Refresh (ETL):** উৎস থেকে ডেটা তোলা, পরিষ্কার ও রূপান্তর করা, warehouse-এ ভরা, এবং নিয়মিত হালনাগাদ করা।
3. **Data Storage (Bottom tier):** মূল Data Warehouse, বিভাগভিত্তিক Data Mart, Metadata (ডেটার বিবরণ), এবং Monitor & Integrator (উৎসে পরিবর্তন নজরে রাখে ও নতুন ডেটা মেলায়)।
4. **OLAP Server (Middle tier):** OLAP Engine warehouse-এর ডেটাকে multidimensional রূপে (কিউব) পরিবেশন করে।
5. **Front-End Tools (Top tier):** analysis, query, report ও data mining tool, যা ব্যবহারকারী সরাসরি ব্যবহার করে।

### ৯.২ তিনটি Warehouse Model (স্লাইড ৫২–৫৫)

| Model | অর্থ | উপমা | কখন ব্যবহার |
| --- | --- | --- | --- |
| Enterprise warehouse | পুরো প্রতিষ্ঠানের সব বিষয়ের (sales, operations, finance, HR) কেন্দ্রীয়, ইন্টিগ্রেটেড ভাণ্ডার | জাতীয় গ্রন্থাগার, সব বিষয়ের বই আছে | দীর্ঘমেয়াদী কৌশলগত সিদ্ধান্ত, কোম্পানি-ব্যাপী রিপোর্ট |
| Data mart | একটি বিভাগের (marketing, sales) জন্য ছোট, ফোকাসড অংশ | বিশ্ববিদ্যালয়ের ইঞ্জিনিয়ারিং লাইব্রেরি, শুধু টেকনিক্যাল বই | মার্কেটিং টিমের ক্যাম্পেইন ড্যাশবোর্ড |
| Virtual / federated warehouse | সব ডেটা এক জায়গায় কপি না করে, দরকারের সময় নানা উৎস থেকে real time-এ দেখানো | Google Search দিয়ে নানা লাইব্রেরির বই খোঁজা, নিজের কাছে রাখা নয় | Real-time ড্যাশবোর্ড, কপি ছাড়া দ্রুত integration |

Data Mart দুই ধরনের:

- **Dependent data mart:** মূল warehouse থেকে ডেটা নেয়। তাই সংখ্যাগুলো warehouse-এর সাথে মিলে যায়।
- **Independent data mart:** আলাদাভাবে বানানো, বিভাগের নিজস্ব বা বাইরের উৎস থেকে। দ্রুত তৈরি করা যায়, কিন্তু অন্য বিভাগের সংখ্যার সাথে অমিল হতে পারে।

### ৯.৩ ETL: Extraction, Transformation, Loading (স্লাইড ৫৬)

| ধাপ | কাজ | উদাহরণ (একটি সুপারশপ চেইন) |
| --- | --- | --- |
| Extraction | একাধিক, ভিন্ন ও বাইরের উৎস থেকে ডেটা তোলা | প্রতিটি শাখার POS ডেটাবেস ও সাপ্লায়ারের Excel ফাইল |
| Cleaning | ভুল খুঁজে সম্ভব হলে ঠিক করা | দাম −৫০ টাকা বা ফাঁকা পণ্যের নাম ঠিক করা |
| Transformation | পুরনো (legacy) ফরম্যাট থেকে warehouse ফরম্যাটে রূপান্তর | সব তারিখ YYYY-MM-DD, সব দাম BDT-তে |
| Load | Sort, summarize, consolidate, view গণনা, integrity check, index ও partition তৈরি | দৈনিক বিক্রি থেকে মাসিক সারাংশ, বছর অনুযায়ী partition |
| Refresh | উৎসের পরিবর্তন warehouse-এ পৌঁছানো | প্রতি রাতে আজকের নতুন বিক্রি যোগ করা |

### ৯.৪ Metadata (স্লাইড ৫৭)

Metadata হলো **ডেটা সম্পর্কে ডেটা**, যা warehouse-এর বস্তুগুলোকে সংজ্ঞায়িত করে। লাইব্রেরির ক্যাটালগ কার্ডের মতো: বই নয়, বইয়ের বিবরণ।

| ধরন | কী রাখে | উদাহরণ |
| --- | --- | --- |
| Structural | Table সংজ্ঞা, key, field, dimension, measure | Sales table-এ “amount” কলাম BDT-তে, Time একটি dimension |
| Operational | Refresh-এর সময়, ব্যর্থ job, ডেটার মান, মালিকানা | "শেষ refresh গতকাল রাত ২টায়, ৩টি row reject" |
| Lineage | উৎস থেকে গন্তব্য পর্যন্ত রূপান্তর ও গণনা | “Net sales = gross − return − discount, POS থেকে আসা” |

Provenance (ডেটা কোথা থেকে এসেছে ও কীভাবে বদলেছে) জানা না থাকলে analyst একই রিপোর্ট আবার বানিয়ে একই ফল পাবে কি না, নিশ্চিত হতে পারে না।

**মনে রাখো:** তিন স্তর = Warehouse server (bottom), OLAP server (middle), Front-end (top); তিন model = Enterprise, Data mart, Virtual; ETL = Extract → Clean → Transform → Load → Refresh।

## অধ্যায় ১০: OLTP বনাম OLAP (স্লাইড ৫৮–৬৬)

OLTP দৈনন্দিন লেনদেন লিখে রাখে (একটি বিক্রি, একটি টাকা তোলা); OLAP জমা হওয়া ইতিহাস বিশ্লেষণ করে সিদ্ধান্তে সাহায্য করে। একটি হলো দোকানের ক্যাশ কাউন্টার, অন্যটি মালিকের বছরশেষের হিসাবের খাতা।

### ১০.১ OLTP: Online Transaction Processing (স্লাইড ৫৮–৬০)

OLTP এমন এক ধরনের database system যা real time-এ লেনদেন সামলানোর জন্য optimize করা। এটি বিশ্লেষণের জন্য নয়, দৈনন্দিন কাজের জন্য।

| বৈশিষ্ট্য | ব্যাখ্যা | উদাহরণ |
| --- | --- | --- |
| Purpose | Transaction প্রক্রিয়া: অর্ডার, পেমেন্ট, ইনভেন্টরি আপডেট | দোকানের POS মেশিন প্রতিটি কেনাকাটা লিখে রাখে |
| Current data | বর্তমান, live ডেটা | এখন গুদামে কয়টি সাবান আছে |
| High volume | অসংখ্য ছোট, ঘন ঘন লেনদেন | ঈদের আগে bKash-এ প্রতি সেকেন্ডে হাজার লেনদেন |
| Detailed data | রেকর্ড-স্তরের বিস্তারিত | প্রতিটি আলাদা বিক্রি |
| Normalised schema | Redundancy কমাতে ডেটা অনেকগুলো সম্পর্কিত table-এ ভাগ | Customers, Orders, Products আলাদা table |
| Workload | বেশি read-write, সহজ ও নির্দিষ্ট query | একটি অর্ডারের status আপডেট |
| Users | দৈনন্দিন কাজের মানুষ ও অ্যাপ্লিকেশন | ব্যাংক টেলার, দোকানের ক্যাশিয়ার |

স্লাইড ৫৮-এর উদাহরণটি খেয়াল করো: "ডিসেম্বর মাসে ঢাকায় সকাল ৯টা–বিকাল ৫টার মধ্যে ফোন কলে গড় খরচ কত?" এটি একটি লেনদেন নয়, বরং লক্ষ লক্ষ কল-এর উপর সময়, স্থান ও মাস ধরে গড়। এমন **multidimensional query**-এর জন্য আলাদা ডেটা সাজানো, access method ও implementation লাগে, যা OLTP দিতে পারে না। এখানেই warehouse ও OLAP-এর দরকার।

### ১০.২ OLTP বনাম Data Warehouse (স্লাইড ৬১, ৭৮)

Operational database (OLTP) আর Data Warehouse (OLAP)-এর পূর্ণ তুলনা:

| বিষয় | OLTP (operational DB) | Data Warehouse / OLAP |
| --- | --- | --- |
| Users | Clerk, IT professional | Knowledge worker (manager, analyst) |
| Function | দৈনন্দিন কাজ | Decision support |
| DB design | Application-oriented (ER model) | Subject-oriented (star schema) |
| Data | বর্তমান, বিস্তারিত, flat relational, বিচ্ছিন্ন | ঐতিহাসিক, summarized, multidimensional, integrated |
| Usage | পুনরাবৃত্তিমূলক (repetitive) | Ad-hoc (প্রয়োজনমতো নতুন প্রশ্ন) |
| Access | Read/write, primary key-তে index | বেশিরভাগ read, অনেক scan |
| Unit of work | ছোট, সহজ transaction | জটিল query |
| Records accessed | কয়েক ডজন | লক্ষ লক্ষ |
| Number of users | হাজার হাজার | কয়েকশো |
| DB size | MB–GB | GB–TB বা তার বেশি |
| Metric | Transaction throughput | Query throughput, response time |

### ১০.৩ OLAP: Online Analytical Processing (স্লাইড ৬২–৬৪)

OLAP বিপুল ডেটা বিশ্লেষণ করে সিদ্ধান্তে সাহায্য করার প্রযুক্তি; এটি জটিল query ও multidimensional analysis সম্ভব করে। পাঁচটি বৈশিষ্ট্য:

1. **Multidimensional analysis:** ডেটা অনেক দিক (dimension) থেকে দেখা যায়: time, product, region, customer। যেমন sales manager দেখেন "২০২৬ সালে, বাংলাদেশে, ইলেকট্রনিক্স ক্যাটাগরিতে আয় কত"।
2. **Data aggregation:** ভিন্ন স্তরে সারাংশ: সাপ্তাহিক বিক্রি → মাসিক → বার্ষিক।
3. **Fast query performance:** আগে থেকে হিসাব করে রাখা aggregation (pre-computed) ও optimised indexing। মোট বিক্রি আগেই যোগ করা থাকলে প্রশ্নের উত্তর সাথে সাথে আসে।
4. **User-friendly interface:** Pivot table, dashboard।
5. **Data mining-এর সাথে integration:** OLAP ডেটার ওপর clustering, association, classification চালিয়ে লুকানো প্যাটার্ন বের করা হয়।

### ১০.৪ OLTP বনাম OLAP: সংক্ষিপ্ত (স্লাইড ৬৫)

| দিক | OLTP | OLAP |
| --- | --- | --- |
| মূল লক্ষ্য | Transaction লিখে রাখা | ডেটা বিশ্লেষণ |
| সাধারণ query | ছোট insert / update / read | Aggregation ও join |
| ডেটা | বর্তমান operations | বর্তমান + ঐতিহাসিক |
| ব্যবহারকারী | Application / staff | Analyst / manager |
| Performance মাপ | Latency / throughput (প্রতি সেকেন্ডে কত লেনদেন) | Query latency / throughput (জটিল query কত দ্রুত) |

### ১০.৫ অনুশীলনের উত্তর: OLTP না OLAP? (স্লাইড ৬৬)

একটি দোকান কেনাকাটা সামলায় এবং পাঁচ বছরের মাসিক বিক্রির dashboard বানায়।

1. **নতুন একটি কেনাকাটা লেখা** → **OLTP** (ছোট, একটি সারি insert)।
2. **অঞ্চল অনুযায়ী বার্ষিক বিক্রি** → **OLAP** (অনেক সারির aggregation, ঐতিহাসিক ডেটা)।
3. **বিশ্লেষণের query কেন আলাদা data store-এ?**
   - *Workload contention:* ভারী বিশ্লেষণ query একই ডেটাবেসে চললে ক্যাশ কাউন্টারের বিল ধীর হয়ে যাবে, ক্রেতা লাইনে দাঁড়িয়ে থাকবে।
   - *Data integration:* পাঁচ বছরের ইতিহাস ও অন্য উৎসের ডেটা (অনলাইন স্টোর, গুদাম) OLTP-তে নেই; warehouse সেগুলো এক জায়গায় আনে।

**মনে রাখো:** OLTP = লেখা (ছোট, বর্তমান, normalised); OLAP = পড়া ও বিশ্লেষণ (বড়, ঐতিহাসিক, multidimensional)।

## অধ্যায় ১১: Data Cube, OLAP Operations ও Measures (স্লাইড ৬৭–৮০)

Data cube হলো ডেটাকে অনেক dimension-এ সাজিয়ে রাখার উপায়, আর OLAP operation হলো সেই কিউবকে ঘুরিয়ে, কেটে, জুম করে দেখার উপায়।

### ১১.১ Data Cube কী? (স্লাইড ৬৭)

- এটি OLAP-এ ব্যবহৃত multidimensional রূপ, যাতে দ্রুত query, বিশ্লেষণ ও visualization করা যায়।
- একে একটি n-dimensional array ভাবো; প্রতিটি dimension একটি attribute (product, location, time)।
- ভেতরের মানগুলো হলো **measure** (aggregated সংখ্যা): মোট বিক্রি, profit margin, inventory।
- উদাহরণ: 3D cube-এ dimension = Product, Time, Region; measure = Sales। প্রতিটি cell = একটি product, একটি সময়, একটি অঞ্চলের বিক্রি।

![ডেটা কিউব: প্রতিটি cell = তিন dimension-এর একটি সমন্বয়ের Sales](images/08-data-cube.png)

*ডেটা কিউব: প্রতিটি cell = তিন dimension-এর একটি সমন্বয়ের Sales (৩D ডেটা কিউব · Product × Time × Region, measure = Sales (সংখ্যাগুলো উদাহরণ))*

সামনের মুখ (front face) হলো Dhaka-র ডেটা; পেছনের দিকে স্তরগুলো Chattogram ও Khulna। তাই একটি সংখ্যা পড়তে তিনটি প্রশ্নের উত্তর লাগে: কোন পণ্য, কোন সময়, কোন অঞ্চল।

### ১১.২ Data Cube Aggregation ও Cuboid (স্লাইড ৬৮–৬৯)

একই কিউবকে ভিন্ন স্তরে যোগ (aggregate) করলে ছোট ছোট কিউব বা **cuboid** পাওয়া যায়। nটি dimension থাকলে মোট cuboid = 2ⁿ। তিন dimension-এ 2³ = 8টি:

| স্তর | Cuboid | অর্থ |
| --- | --- | --- |
| 0-D (apex) | (all) | সব অঞ্চল, সব পণ্য, সব সময়ের মোট বিক্রি: একটিই সংখ্যা |
| 1-D | (product), (time), (region) | প্রতি পণ্যের মোট, প্রতি quarter-এর মোট, প্রতি অঞ্চলের মোট |
| 2-D | (product, time), (product, region), (time, region) | দুটি dimension ধরে টেবিল |
| 3-D (base) | (product, time, region) | সবচেয়ে বিস্তারিত, উপরের ছবির কিউব |

![৩টি dimension থেকে ৮টি cuboid: উপরে যত, তত বেশি যোগ](images/09-cuboid-lattice.png)

*৩টি dimension থেকে ৮টি cuboid: উপরে যত, তত বেশি যোগ (aggregate) (Cuboid lattice · ৩ dimension, ৮টি cuboid)*

প্রতিটি রেখা একটি roll-up: নিচের cuboid থেকে একটি dimension বাদ দিয়ে যোগ করলে উপরের cuboid পাওয়া যায়। যেমন (product, time, region) থেকে region বাদ দিলে (product, time), আর সব বাদ দিলে শুধু একটি মোট সংখ্যা, all।

উদাহরণ: ছবির Dhaka স্তরে Phone-এর চার quarter যোগ করলে 300 + 280 + 350 + 410 = 1340, এটি (product, region) cuboid-এর একটি cell।

### ১১.৩ OLAP Operations (স্লাইড ৭০, ৭২)

| Operation | অর্থ | উপরের কিউবে উদাহরণ |
| --- | --- | --- |
| Roll-up (drill-up) | Concept hierarchy-তে উপরে উঠে বা একটি dimension বাদ দিয়ে যোগ করা | Quarter → Year: Phone, Dhaka-র বার্ষিক বিক্রি = 1340 |
| Drill-down | Roll-up-এর উল্টো, আরও বিস্তারিত দেখা | Year → Quarter → Month |
| Slice | একটি dimension-এর একটি মান বেঁধে দিয়ে এক টুকরো কাটা | Region = Dhaka → শুধু সামনের মুখ (Product × Quarter টেবিল) |
| Dice | দুই বা ততোধিক dimension-এ শর্ত দিয়ে ছোট sub-cube | Product ∈ {TV, Phone}, Quarter ∈ {Q1, Q2}, Region ∈ {Dhaka, Khulna} |
| Pivot (rotate) | অক্ষ অদলবদল, ডেটা একই থাকে | সারিতে Product, কলামে Region → সারিতে Region, কলামে Product |

স্লাইড ৭০-এ slice-কে "একটি dimension select" বলা হয়েছে; সঠিক অর্থ হলো একটি dimension-এর একটি মান নির্দিষ্ট করা (যেমন Year = 2026)। ফলে একটি dimension কমে যায়। Dice-এ কোনো dimension কমে না, শুধু প্রতিটিতে মানের পরিসর ছোট হয়।

**Pivot উদাহরণ** (Q1, সংখ্যাগুলো কাল্পনিক):

| Pivot-এর আগে | Dhaka | Khulna |
| --- | --- | --- |
| TV | 120 | 60 |
| Phone | 300 | 150 |

| Pivot-এর পরে | TV | Phone |
| --- | --- | --- |
| Dhaka | 120 | 300 |
| Khulna | 60 | 150 |

### ১১.৪ Roll-up: দৈনিক থেকে মাসিক (স্লাইড ৭১)

একটি দোকান তিন দিনে 100, 120 ও 80 ইউনিট বিক্রি করেছে।

1. Roll-up দৈনিক মান যোগ করে: 100 + 120 + 80 = **300** ইউনিট।
2. Drill-down আবার দৈনিক স্তরে ফেরত যায়, তবে তখনই যখন দৈনিক detail সংরক্ষিত আছে। শুধু মাসিক 300 রাখলে কোন দিন কত তা আর জানা যাবে না।
3. Measure অনুযায়ী যোগের নিয়ম আলাদা। গড়ের জন্য গ্রুপের গড় নয়, SUM ও COUNT রাখতে হয় (১১.৬ দেখো)।

### ১১.৫ অনুশীলনের উত্তর: কিউবের সঠিক ব্যবহার (স্লাইড ৭৩)

কিউব: Product, Region, Month; measure Revenue।

1. **মোট বার্ষিক আয়** → **Roll-up** (Month → Year, প্রয়োজনে Product ও Region-এর উপরেও যোগ)।
2. **জানুয়ারি–মার্চে ঢাকায় বিক্রি হওয়া ফোন** → **Dice** (Product = Phone, Region = Dhaka, Month ∈ {Jan, Feb, Mar})।
3. **Product সারি আর Region কলাম অদলবদল** → **Pivot**।

### ১১.৬ Measure-এর তিন শ্রেণি (স্লাইড ৭৪–৭৬)

প্রশ্ন একটাই: ডেটা টুকরো করে প্রতিটি টুকরোর ফল বের করলে, সেগুলো মিলিয়ে কি পুরো ডেটার ফল পাওয়া যায়?

| শ্রেণি | মূল ধারণা | উদাহরণ |
| --- | --- | --- |
| Distributive | টুকরোর ফল সরাসরি মিলিয়ে ফল পাওয়া যায় (breakable & summable) | SUM, COUNT, MIN, MAX |
| Algebraic | কয়েকটি distributive measure দিয়ে একটি সূত্রে ফল | AVERAGE = SUM / COUNT, VARIANCE |
| Holistic | পুরো ডেটা না দেখলে ফল পাওয়া যায় না | MEDIAN, MODE, PERCENTILE |

**Distributive উদাহরণ:** ঢাকা শাখার বিক্রি 500, খুলনা 300 → মোট SUM = 800। MAX-ও একইভাবে: দুই শাখার MAX-এর মধ্যে বড়টি।

**Algebraic উদাহরণ (স্লাইড ৭৫):** কোম্পানির গড় বেতন চাই। প্রতি বিভাগে SUM(বেতন) ও COUNT(কর্মী) রাখো, পরে সব বিভাগের SUM যোগ করে সব COUNT-এর যোগফল দিয়ে ভাগ করো। Variance-এর জন্য তিনটি distributive measure লাগে (SUM, SUM of squares, COUNT):

![\text{Variance} = \frac{\sum x^2 - \frac{(\sum x)^2}{N}}{N}](images/formula-07.png)

**Holistic উদাহরণ:** টুকরো A = {1, 2, 9}, median 2; টুকরো B = {3, 4, 5}, median 4। পুরো ডেটা {1, 2, 3, 4, 5, 9}-এর median = (3 + 4)/2 = 3.5। শুধু 2 ও 4 জানলে 3.5 বের করা অসম্ভব; সব মান সাজিয়ে দেখতেই হবে। তাই holistic measure কিউবে আগে থেকে হিসাব করে রাখা কঠিন, সাধারণত approximation ব্যবহার হয়।

### ১১.৭ গড়ের গড় কেন ভুল (স্লাইড ৭৭)

Class A: ১০ জন, গড় 80। Class B: ৩০ জন, গড় 60।

1. ভুল পদ্ধতি (unweighted): (80 + 60) / 2 = 70।
2. সঠিক পদ্ধতি (weighted): (10×80 + 30×60) / 40 = (800 + 1800) / 40 = **65**।
3. কারণ: Class B-তে ছাত্র তিনগুণ, তাই তাদের গড়ের ওজন বেশি। তাই কিউবে গ্রুপের SUM ও COUNT রাখো, শুধু গড় নয়।

### ১১.৮ Data Warehouse-এর অসুবিধা (স্লাইড ৭৯)

- **Unstructured data-র জন্য উপযুক্ত নয়:** ছবি, ভিডিও, মুক্ত লেখা টেবিলে সহজে বসে না।
- **Latency:** ETL-এ সময় লাগে, তাই warehouse-এর ডেটা কিছুটা পুরনো (যেমন গতকাল রাতের পর্যন্ত)।
- **খরচ:** পুরো জীবনকালে খরচ বেশি, রক্ষণাবেক্ষণের খরচও বেশি।
- **দ্রুত পুরনো হয়ে যাওয়া:** ব্যবসা বদলালে গঠন পুরনো হয়ে যায়, ফলে দুর্বল তথ্য দেওয়ার খরচও আছে।
- **Operational system-এর সাথে সীমারেখা অস্পষ্ট:** একই কাজ দুজায়গায় বানানো হতে পারে, বা যে কাজ operational system-এ হওয়া উচিত ছিল সেটি warehouse-এ বানানো হতে পারে (আর উল্টোটাও)।

### ১১.৯ Assignment-এর সমাধানের দিকনির্দেশনা (স্লাইড ৮০)

**কাজ:** ছাত্রদের গোপনীয়তা রক্ষা করে বিভাগ অনুযায়ী বার্ষিক গড় GPA তুলনা।

1. **Dimension ও measure:** Dimension = Department, Year (চাইলে Semester); Measure = GPA। কিউবে রাখবে SUM(GPA) ও COUNT(ছাত্র)।
2. **সঠিক গড়:** সম্মিলিত গড় = Σ SUM / Σ COUNT। যেমন CSE: SUM 360, COUNT 100; EEE: SUM 170, COUNT 50 → সম্মিলিত গড় = 530/150 ≈ 3.53 (গড়ের গড় (3.60 + 3.40)/2 = 3.50 নয়)।
3. **গোপনীয়তার নিয়ম:** কোনো cell-এ ছাত্র সংখ্যা নির্দিষ্ট সীমার (যেমন ৫ বা ১০) কম হলে ফল দেখাবে না, লিখবে “<5” (suppression)। নাহলে একজন ছাত্র থাকলে তার GPA সরাসরি জানা যাবে। দরকারে ছোট গ্রুপ একত্র করো (roll-up)।

**মনে রাখো:** Slice = একটি মান বেঁধে দাও; Dice = কয়েকটি dimension-এ শর্ত; Distributive (SUM) → Algebraic (AVG) → Holistic (MEDIAN); গড়ের গড় নয়, SUM ও COUNT।

## অধ্যায় ১২: Data Mining Primitives (স্লাইড ৮১–১০০)

Data mining primitive হলো একটি mining কাজকে স্পষ্টভাবে বর্ণনা করার মৌলিক উপাদান: কোন ডেটা, কী জ্ঞান, কোন পটভূমি জ্ঞান, কোন মাপকাঠি ও কীভাবে দেখাবে। এগুলো মিলেই একটি data mining query তৈরি হয়।

### ১২.১ পাঁচটি primitive (স্লাইড ৮২–৮৩)

Primitive ইনপুট, সীমাবদ্ধতা (constraint) ও প্রত্যাশিত আউটপুট ঠিক করে, যাতে ব্যবহারকারী mining নিজের প্রয়োজনমতো নিয়ন্ত্রণ করতে পারে।

| # | Primitive | যে প্রশ্নের উত্তর দেয় | উদাহরণ |
| --- | --- | --- | --- |
| 1 | Task-relevant data | কোন ডেটা? | Sales database-এর ক্রেতার কেনাকাটা |
| 2 | Kind of knowledge | কী খুঁজব? | Association rule |
| 3 | Background knowledge | কী আগে থেকে জানি? | City → Country hierarchy |
| 4 | Interestingness measure | কোনটা রাখব? | Support ≥ 50% |
| 5 | Presentation / visualization | কীভাবে দেখাব? | Scatter plot, decision tree |

### ১২.২ Task-Relevant Data (স্লাইড ৮৪–৮৮)

কোন ডেটা mining হবে তা বলে দেওয়া: database, warehouse, কোন অংশ, কোন attribute। পাঁচটি দিক:

1. **Data selection (কোন ডেটা):** ক্রেতার কেনাকাটা বিশ্লেষণ করতে Sales Transactions table নেবে, Employee Records নয়।
2. **Relevant attributes (কোন feature):** Customer churn (গ্রাহক চলে যাওয়া) অনুমানে কেনাকাটার হার, শেষ কেনার তারিখ, অভিযোগের সংখ্যা কাজের। Customer ID বা বাড়ির ঠিকানা অপ্রাসঙ্গিক, বাদ দাও।
3. **Data constraints (filter):** ব্যাংক শুধু loan > $50,000 নিয়ে দেখতে পারে; সুপারমার্কেট ছুটির বিক্রির জন্য শুধু ডিসেম্বর।
4. **Data granularity:** Raw data = প্রতিটি আলাদা কেনাকাটা; Aggregated data = অঞ্চল অনুযায়ী মোট বিক্রি। মাসিক ট্রেন্ড দেখতে মাস অনুযায়ী aggregate করো।
5. **Data format:** Structured (টেবিল, Excel) বনাম Unstructured (ছবি, লেখা, অডিও, রিভিউ, সোশ্যাল মিডিয়া পোস্ট)।

**কেন জরুরি (স্লাইড ৮৮):** কম ডেটা = দ্রুত প্রক্রিয়াকরণ; অপ্রাসঙ্গিক attribute বাদ = noise ও bias কম; ভালো feature = ভালো accuracy।

### ১২.৩ Kind of Knowledge to be Mined (স্লাইড ৮৯)

কী জ্ঞান চাই তা বললেই কোন mining function চলবে তা ঠিক হয়।

- Association rule: "যারা পাউরুটি কেনে তারা মাখনও কেনে"।
- Classification ও prediction: ইমেইল spam কি না।
- Clustering: কেনাকাটার আচরণ অনুযায়ী ক্রেতা গ্রুপ।

ব্যবহারকারী চাইলে প্যাটার্নের একটি ছাঁচ (template) দিতে পারে, একে বলে **metapattern** (metarule বা metaquery)। উদাহরণ: “P(X, Y) ∧ Q(X, W) ⇒ buys(X, laptop)” দিলে সিস্টেম খুঁজবে এমন দুটি শর্ত যার পরে laptop কেনা হয়, যেমন age(X, 20..29) ∧ income(X, 40K..49K) ⇒ buys(X, laptop)।

### ১২.৪ Background Knowledge ও Concept Hierarchy (স্লাইড ৯০–৯১)

Background knowledge হলো বিষয়-সংক্রান্ত জ্ঞান, যা প্যাটার্ন খোঁজাকে দিক দেখায়, অনাকর্ষণীয় ফল বাদ দেয় ও ফল বোঝা সহজ করে। যেমন আর্থিক লেনদেন mining-এ fraud detection-এর জানা নিয়ম। সবচেয়ে শক্তিশালী রূপ হলো **concept hierarchy**: ডেটাকে একাধিক abstraction স্তরে সাজানো, যাতে সাধারণীকরণ (roll-up) ও drill-down করা যায়।

![শহর → রাজ্য/প্রদেশ → দেশ → all: উপরে উঠলে সাধারণীকরণ](images/10-concept-hierarchy.png)

*শহর → রাজ্য/প্রদেশ → দেশ → all: উপরে উঠলে সাধারণীকরণ (Location concept hierarchy · Level 0 থেকে Level 3)*

দোকান ক্রেতার শহর (Level 3) লিখে রাখে, কিন্তু বিশ্লেষণে সেটিকে রাজ্য (Level 2) বা দেশ (Level 1) পর্যন্ত সাধারণ করা যায়। বাংলাদেশের উদাহরণ: উপজেলা → জেলা → বিভাগ → দেশ।

### ১২.৫ Concept Hierarchy-এর চার ধরন (স্লাইড ৯২–৯৬)

| ধরন | কীভাবে তৈরি | উদাহরণ |
| --- | --- | --- |
| Schema hierarchy | Database schema-তে attribute-এর মধ্যে থাকা সম্পর্ক থেকে; metadata হিসেবে কাজ করে | City → State → Country; Day → Month → Year |
| Set-grouping hierarchy | Schema-তে নেই, বিষয়ভিত্তিক নিয়মে মানগুলোকে সেটে ভাগ; ছোট সেটের জন্য | Laptop → Electronics → Technology; বয়স: {20…29} ⊂ young, {40…59} ⊂ middle\_aged, {60…89} ⊂ senior |
| Operation-derived hierarchy | কোনো অপারেশন চালিয়ে: encoded string ভাঙা, জটিল বস্তু থেকে তথ্য বের করা, clustering | xyz@cs.iitm.in → login (xyz) < dept (cs) < univ (iitm) < country (in) |
| Rule-based hierarchy | নিয়ম বা clustering দিয়ে dynamicভাবে | লোয়ালটি প্রোগ্রাম: খরচ < ১০,০০০ → Low-Spender; ১০–৫০ হাজার → Regular; > ৫০,০০০ → Premium |

Set-grouping-এ “total বা partial order” মানে গ্রুপগুলোর মধ্যে ক্রম থাকতে পারে (young < middle\_aged < senior)। এটি schema hierarchy-কে আরও সমৃদ্ধ করতে ব্যবহার হয়। Rule-based-এর উদাহরণের টাকার সীমা বোঝানোর জন্য বানানো।

### ১২.৬ Interestingness Measure (স্লাইড ৯৭–৯৮)

Mining হাজার হাজার প্যাটার্ন দেয়; interestingness measure অপ্রয়োজনীয়গুলো ছাঁকে ফেলে। ব্যবহারকারী একটি threshold ঠিক করে; তার নিচের প্যাটার্ন দেখানো হয় না। উদাহরণ: "যারা milk কেনে তারা cereal-ও কেনে" নিয়মটির support অন্তত ৫০% হলেই দেখাবে।

| Objective (ডেটা ও পরিসংখ্যান থেকে) | Subjective (ব্যবহারকারী ও বিষয় থেকে) |
| --- | --- |
| Support ও confidence | Domain relevance (এই ক্ষেত্রে অর্থবহ কি না) |
| Lift বা statistical significance | ব্যবসায়িক বা বৈজ্ঞানিক উপযোগিতা |
| Simplicity, novelty, stability | Actionability (কাজ করা যায় কি না) ও খরচ |
|  | Fairness, ঝুঁকি ও interpretability |

ঘন ঘন ঘটা (statistically frequent) মানেই মূল্যবান নয়। যেমন "যারা চাল কেনে তারা লবণও কেনে" নিয়মের support অনেক বেশি, কিন্তু এটি সবাই জানে, নতুন কিছু শেখায় না।

### ১২.৭ Presentation ও Visualization (স্লাইড ৯৯)

পাওয়া প্যাটার্ন কীভাবে দেখাবে: টেবিল, গ্রাফ, decision tree, বা সাধারণ ভাষায় নিয়ম। ব্যবহারকারী নিজে বলে দিতে পারবে কোন রূপে চায়। উদাহরণ: cluster করা ক্রেতাদের scatter plot-এ রঙ দিয়ে দেখানো (অধ্যায় ৫-এর ছবির মতো)।

### ১২.৮ উদাহরণ: Fraud Exploration-এ পাঁচ primitive (স্লাইড ১০০)

**পরিস্থিতি:** ব্যাংক analyst-এর পর্যালোচনার জন্য অস্বাভাবিক কার্ড লেনদেন খুঁজছে।

1. **Relevant data:** ঐতিহাসিক লেনদেনের সেই featureগুলোই নিতে হবে যা লেনদেনের মুহূর্তে জানা থাকে (পরের অভিযোগ নয়)।
2. **Knowledge ও background:** অস্বাভাবিক প্যাটার্ন ও risk score; background = merchant (দোকানের ধরন) ও সময়ের প্রসঙ্গ (রাত ৩টায় বিদেশি সাইটে কেনাকাটা)।
3. **Evaluation:** false-alarm বোঝা (analyst কত ভুল alert দেখবে), recall, গোপনীয়তা, এবং alert-এর ব্যাখ্যা।
4. **ফলাফল:** analyst-এর জন্য অগ্রাধিকার অনুযায়ী সাজানো তালিকা (queue), কারণের স্বয়ংক্রিয় ব্যাখ্যা নয়।

**মনে রাখো:** পাঁচ primitive = Task-relevant data, Kind of knowledge, Background knowledge, Interestingness, Presentation। Concept hierarchy-এর চার ধরন = Schema, Set-grouping, Operation-derived, Rule-based।

## অধ্যায় ১৩: Data Mining Query Language — DMQL (স্লাইড ১০১–১০৮)

DMQL হলো SQL-এর মতো একটি ভাষা, যা দিয়ে উপরের পাঁচটি primitive লিখে একটি mining কাজ চালানো যায়। SQL ডেটা ফেরত দেয়, DMQL প্যাটার্ন ফেরত দেয়।

### ১৩.১ কেন আলাদা query language? (স্লাইড ১০১–১০৩)

- Data mining-এর জন্য একটি ভাষা থাকলে নমনীয় ও কার্যকর knowledge discovery সহজ হয়, এবং mining platform তৈরিতে একটি মান (standard) আসে, যেমন SQL এনেছিল database-এ।
- কিন্তু ডিজাইন করা কঠিন, কারণ mining-এর কাজ অনেক রকম (classification, clustering, association …) আর প্রতিটির চাহিদা আলাদা। তাই প্রতিটি কাজের সীমাবদ্ধতা ও ভেতরের কৌশল গভীরভাবে জানা দরকার।
- DMQL relational database ও data warehouse থেকে নানা ধরনের জ্ঞান, নানা abstraction স্তরে বের করতে পারে (concept hierarchy ব্যবহার করে)।

গুরুত্ব তিনটি কারণে: mining কাজগুলোকে একই নিয়মে লেখা যায়; task-relevant ডেটা (attribute ও শর্ত) নির্দিষ্ট করা যায়; অনাকর্ষণীয় ফল ছাঁকা যায়।

### ১৩.২ DMQL-এর উপাদান (স্লাইড ১০৪)

DMQL-এর প্রতিটি অংশ একটি primitive-কে প্রকাশ করে (Han–Kamber অনুযায়ী):

| Primitive | DMQL clause | অর্থ |
| --- | --- | --- |
| Task-relevant data | `use database`, `in relevance to`, `from`, `where`, `group by`, `having` | কোন ডেটাবেস, কোন attribute, কোন শর্তে |
| Kind of knowledge | `mine characteristics` / `mine comparison` / `mine associations` / `mine classification` | কী ধরনের প্যাটার্ন |
| Background knowledge | `use hierarchy … for …` | কোন concept hierarchy |
| Interestingness | `with … threshold = …` | Support, confidence ইত্যাদির সীমা |
| Presentation | `display as` (rules, table, crosstab, chart, tree) | কী রূপে দেখাবে |

### ১৩.৩ DMQL-এর Syntax: উদাহরণ (স্লাইড ১০৫–১০৬)

নিচে স্লাইডের চারটি কাজের DMQL query। প্রতিটি লাইন কোন primitive প্রকাশ করছে, সেটি বোঝাই আসল কথা।

**১. Association: “Bread কেনে যারা, Butter-ও কেনে”**

```sql
use database Supermarket_db
mine associations as bread_butter_rules
in relevance to item_name
from transactions
where purchase_date >= '2026-01-01'
with support threshold = 5%
with confidence threshold = 60%
```

লাইন ধরে: কোন ডেটাবেস → কী খুঁজব (association) → কোন attribute → কোন table → কোন শর্ত → কোন threshold।

**২. Classification: ক্রেতা Loyal না Non-Loyal**

```sql
use database Supermarket_db
mine classification as loyalty_model
analyze customer_type
in relevance to total_spend, visit_count, age_group
from customer
display as tree
```

`analyze customer_type` মানে class attribute হলো customer\_type (Loyal / Non-Loyal)।

**৩. Clustering: কেনাকাটার আচরণ অনুযায়ী ক্রেতা গ্রুপ**

```sql
mine clusters as customer_segments
in relevance to monthly_spend, visit_count
from customer
with number_of_clusters = 3
display as scatter_plot
```

**৪. Outlier detection: সম্ভাব্য fraud লেনদেন**

```sql
mine outliers as suspicious_transactions
in relevance to amount, transaction_time, location
from card_transactions
where amount > 50000
```

### ১৩.৪ DMQL-এর সুবিধা (স্লাইড ১০৭)

- **User-friendly:** গভীর প্রোগ্রামিং জ্ঞান ছাড়াই mining করা যায়।
- **Efficient:** একই query আবার চালিয়ে একই কাজ করা যায় (repeatable)।
- **Customizable:** support/confidence threshold-এর মতো constraint নিজে ঠিক করা যায়।
- **Database integration:** SQL ডেটাবেসের সাথে সরাসরি কাজ করে।

### ১৩.৫ DMQL বনাম SQL (স্লাইড ১০৮)

| বিষয় | SQL | DMQL |
| --- | --- | --- |
| উদ্দেশ্য | ডেটা খোঁজা ও বদলানো (retrieval) | প্যাটার্ন খোঁজা (discovery) |
| আউটপুট | টেবিলের সারি (rows) | Rule, model, cluster, outlier |
| মূল keyword | SELECT, INSERT, UPDATE | mine … as, in relevance to, with threshold |
| নির্দিষ্টতা | উত্তর সবসময় নির্দিষ্ট | ফল threshold ও অ্যালগরিদমের ওপর নির্ভর করে |
| Background knowledge | সমর্থন নেই | `use hierarchy` দিয়ে concept hierarchy |
| উদাহরণ | "অক্টোবরে কয়টি অর্ডার?" | "কোন পণ্য একসাথে কেনা হয়?" |

**মনে রাখো:** DMQL-এর ক্লজগুলো পাঁচ primitive-এর সাথে মিলিয়ে মুখস্থ করো: data (use/from/where), knowledge (mine …), background (use hierarchy), interest (with threshold), presentation (display as)।

## অধ্যায় ১৪: Data Mining System Architecture (স্লাইড ১০৯–১১৭)

একটি data mining system কয়েকটি উপাদান নিয়ে গঠিত, যারা মিলে ডেটা আনে, পরিষ্কার করে, mining করে, ফল বাছাই করে ও দেখায়। ডিজাইনের মূল প্রশ্ন: mining system কে database বা warehouse-এর সাথে কতটা জুড়ে দেওয়া হবে (coupling)?

### ১৪.১ চার ধরনের Coupling (স্লাইড ১০৯–১১০)

| Coupling | অর্থ | সুবিধা / অসুবিধা |
| --- | --- | --- |
| No coupling | Mining system DB ব্যবহারই করে না; ফাইল থেকে ডেটা পড়ে, ফাইলে ফল লেখে | সহজ, কিন্তু DB-এর indexing, query সুবিধা পায় না; খারাপ ডিজাইন |
| Loose coupling | DB বা warehouse থেকে query করে ডেটা export, mining engine আলাদা চলে | নমনীয়, কিন্তু বারবার ডেটা সরাতে হয়; বড় ডেটায় ধীর |
| Semi-tight coupling | কিছু মৌলিক কাজ (sort, aggregate, কিছু পরিসংখ্যান) DB-এর ভেতরেই চলে | দ্রুততর, মাঝামাঝি জটিল |
| Tight coupling | Mining system DB বা warehouse-এর অংশ হয়ে যায়; index, execution ও governance ভাগ করে | ডেটা সরানো কম, সবচেয়ে কার্যকর, কিন্তু সবচেয়ে জটিল |

উপমা: loose coupling = বাজার থেকে জিনিস কিনে বাড়িতে এনে রান্না; tight coupling = বাজারের ভেতরেই রান্নাঘর। কোনটি বেছে নেবে তা নির্ভর করে workload, ডেটা কোথায় আছে (data locality), ডেটার আকার (scale) ও নিয়ন্ত্রণ (governance)-এর ওপর।

### ১৪.২ প্রধান উপাদান (স্লাইড ১১১–১১৫)

![ডেটা নিচ থেকে উপরে ওঠে; Knowledge Base পাশ থেকে দিক দেখায়](images/11-dm-system-architecture.png)

*ডেটা নিচ থেকে উপরে ওঠে; Knowledge Base পাশ থেকে দিক দেখায় (Data Mining System-এর architecture · ছয় উপাদান + Knowledge Base)*

| উপাদান | কাজ | উদাহরণ |
| --- | --- | --- |
| Data Sources (input layer) | কাঁচা ডেটা | MySQL/Oracle DB, OLAP warehouse, CSV/Excel, web log, IoT সেন্সর, সোশ্যাল মিডিয়া |
| Data Preprocessing | ফাঁকা মান, noise, অসঙ্গতি ঠিক করা | Cleaning, integration, transformation, reduction |
| Database / Warehouse Server | প্রক্রিয়াকৃত ডেটা দক্ষভাবে রাখা ও দেওয়া | ব্যবহারকারীর request অনুযায়ী প্রাসঙ্গিক ডেটা আনা |
| Data Mining Engine (core) | অ্যালগরিদম চালিয়ে প্যাটার্ন খোঁজা | Classification: SVM, Naïve Bayes; Clustering: K-Means, DBSCAN, Hierarchical; Association: Apriori, FP-Growth; Anomaly: Isolation Forest, LOF |
| Pattern Evaluation | Interestingness measure দিয়ে প্যাটার্ন ছাঁকা ও র‍্যাঙ্ক করা | Association-এ support ও confidence; classification-এ information gain; clustering-এ silhouette score |
| GUI | ব্যবহারকারীর সাথে যোগাযোগ, ফল দেখানো | Bar/line/pie/scatter চার্ট, decision tree ও cluster ছবি, custom query builder |

ছবির ডানের **Knowledge Base** হলো background knowledge-এর ভাণ্ডার: concept hierarchy, ব্যবহারকারীর ধারণা, interestingness threshold। এটি engine, evaluation ও server-কে দিক দেখায়।

কীভাবে একটি query চলে: ব্যবহারকারী GUI-তে "কোন পণ্য একসাথে বিক্রি হয়?" জিজ্ঞেস করে → server পরিষ্কার করা transaction ডেটা দেয় → engine Apriori চালায় → evaluation support/confidence দিয়ে দুর্বল rule বাদ দেয় → GUI বাকি rule টেবিলে দেখায়।

### ১৪.৩ Data Mining System-এর ধরন (স্লাইড ১১৬)

| ধরন | কীভাবে কাজ করে | কোথায় ভালো |
| --- | --- | --- |
| Centralized | সব উপাদান (processing, engine, evaluation, GUI) একটি সিস্টেমে | ছোট অ্যাপ্লিকেশন, structured ডেটা |
| Distributed | ডেটা অনেক জায়গায় (cloud, server); engine parallel-এ কাজ করে | Big Data, IoT, real-time analytics |
| Web-based ও Cloud | উপাদানগুলো cloud-এ চলে, ব্যবহারকারী web interface দিয়ে ব্যবহার করে | বড় মাপের business intelligence ও AI |

স্লাইডে cloud-এর প্রথম লাইনে centralized-এর বাক্যটি ("সব উপাদান এক সিস্টেমে") আবার এসেছে, সম্ভবত copy-paste ভুল। উপরের টেবিলে সাধারণ অর্থটি লেখা হয়েছে; প্রয়োজনে স্যারকে জিজ্ঞেস করে নিও।

### ১৪.৪ অনুশীলনের উত্তর: Centralized, Distributed না Cloud? (স্লাইড ১১৭)

**পরিস্থিতি:** একটি প্রতিষ্ঠানের অনেক জায়গায় সেন্সর আছে, কিন্তু ইন্টারনেট সংযোগ ভরসাযোগ্য নয়।

1. **প্রাথমিক validation কোথায়?** সেন্সরের কাছেই, অর্থাৎ **edge**-এ (স্থানীয় ছোট কম্পিউটার)। সেখানে ভুল রিডিং (যেমন ৩০০°C তাপমাত্রা) ছাঁকা হয়, ফলে নষ্ট ডেটা নেটওয়ার্কে পাঠাতে হয় না।
2. **কোন উপাদান distributed processing-এ লাভবান?** প্রতিটি site-এর preprocessing ও aggregation, এবং সব site-এর বিশাল ঐতিহাসিক ডেটায় model training (cloud-এ parallel)।
3. **নেটওয়ার্ক বন্ধ থাকলেও কী চালু থাকতে হবে?** স্থানীয় alert (যেমন মেশিন অতিরিক্ত গরম), সর্বশেষ model দিয়ে স্থানীয় anomaly detection, এবং **local buffering** (ডেটা জমিয়ে রাখা, সংযোগ ফিরলে cloud-এ পাঠানো)।

সমাধান: একটি hybrid ডিজাইন, edge-এ filtering ও buffering + cloud-এ বড় বিশ্লেষণ।

**মনে রাখো:** চার coupling = No, Loose, Semi-tight, Tight; ছয় উপাদান = Sources, Preprocessing, DB/DW Server, Mining Engine, Pattern Evaluation, GUI (+ Knowledge Base)।

## দ্রুত রিভিশন ও সম্ভাব্য প্রশ্ন

পরীক্ষার আগের রাতে এই অংশটুকু পড়লেই পুরো স্লাইডের কঙ্কাল মনে পড়বে।

### গুরুত্বপূর্ণ সূত্র

| বিষয় | সূত্র |
| --- | --- |
| Support | σ(X∪Y) / N |
| Confidence | σ(X∪Y) / σ(X) |
| Lift | Confidence / s(Y) |
| Precision | TP / (TP + FP) |
| Recall | TP / (TP + FN) |
| Accuracy | (TP + TN) / N |
| F1 | 2PR / (P + R) |
| MAE | পরম ভুলের (absolute error) গড় |
| RMSE | √(গড় ভুল²) |
| Euclidean distance | √Σ(pᵢ − qᵢ)² |
| Cuboid সংখ্যা (n dimension) | 2ⁿ |
| Weighted average | Σ SUM / Σ COUNT |

### এক লাইনে মনে রাখার তালিকা

- KDD: Selection → Preprocessing → Transformation → Data Mining → Interpretation/Evaluation।
- Pattern-এর চার গুণ: Valid, Novel, Useful, Understandable।
- Predictive: Classification, Regression, Forecasting, Collaborative filtering। Descriptive: Clustering, Association, Anomaly detection।
- Data warehouse (Inmon): Subject-oriented, Integrated, Time-variant, Non-volatile।
- তিন model: Enterprise warehouse, Data mart (dependent/independent), Virtual warehouse।
- ETL: Extract → Clean → Transform → Load → Refresh।
- Metadata: Structural, Operational, Lineage।
- OLAP operations: Roll-up, Drill-down, Slice, Dice, Pivot।
- Measure: Distributive (SUM), Algebraic (AVG), Holistic (MEDIAN)।
- পাঁচ primitive: Task-relevant data, Kind of knowledge, Background knowledge, Interestingness, Presentation।
- Concept hierarchy: Schema, Set-grouping, Operation-derived, Rule-based।
- Coupling: No, Loose, Semi-tight, Tight।

### সম্ভাব্য পরীক্ষার প্রশ্ন (উত্তর কোন অধ্যায়ে)

1. Data mining ও KDD-এর পার্থক্য লেখো; KDD-এর ধাপগুলো চিত্রসহ ব্যাখ্যা করো। (অধ্যায় ২)
2. Database retrieval ও data mining-এর পার্থক্য উদাহরণসহ লেখো। (অধ্যায় ১)
3. Classification ও clustering-এর পার্থক্য; classification-এর ধাপগুলো আঁকো। (অধ্যায় ৪, ৫)
4. একটি transaction টেবিল দিয়ে একটি rule-এর support, confidence, lift বের করো। (অধ্যায় ৬)
5. Confusion matrix থেকে precision, recall, F1 হিসাব করো; imbalanced ডেটায় accuracy কেন বিভ্রান্তিকর? (অধ্যায় ৭)
6. Inmon-এর সংজ্ঞা লিখে চারটি বৈশিষ্ট্য উদাহরণসহ ব্যাখ্যা করো। (অধ্যায় ৮)
7. Three-tier data warehouse architecture চিত্রসহ ব্যাখ্যা করো; ETL-এর ধাপ লেখো। (অধ্যায় ৯)
8. OLTP ও OLAP-এর পার্থক্য টেবিল আকারে লেখো। (অধ্যায় ১০)
9. একটি data cube এঁকে roll-up, drill-down, slice, dice, pivot দেখাও। (অধ্যায় ১১)
10. Distributive, algebraic ও holistic measure-এর পার্থক্য; গড়ের গড় কেন ভুল? (অধ্যায় ১১)
11. Data mining primitive কী? Concept hierarchy-এর চার ধরন উদাহরণসহ লেখো। (অধ্যায় ১২)
12. একটি association task-এর জন্য DMQL query লেখো; DMQL ও SQL-এর পার্থক্য। (অধ্যায় ১৩)
13. Data mining system-এর architecture আঁকো; চার ধরনের coupling ব্যাখ্যা করো। (অধ্যায় ১৪)
