# استوديو التنبؤ بالسلاسل الزمنية | Time Series Forecasting Studio

**المبرمج مرتضى / Programmer Mortada** 🔴

## المعاينة الحية | Live Preview
https://murtaza-omr.github.io/time-series-forecasting-studio/

## الفكرة
أدوات التنبؤ بالسلاسل الزمنية مثل Prophet وNixtla منتشرة في أمريكا وأوروبا ونادرة بالعربية. هذا المشروع يجلبها للمتصفح مباشرة: ٨ نماذج تنبؤ حقيقية تتنافس على بيانات المستخدم باختبار خلفي صادق، والفائز يتنبأ بالمستقبل مع فترات ثقة — كل الحسابات محلية على بيانات حقيقية، بلا بيانات وهمية وبلا خادم.

Time-series forecasting tools like Prophet and Nixtla are everywhere in the US and Europe and rare in Arabic. This project brings them to the browser: 8 real forecasting models compete on the user's data in an honest backtest, and the winner forecasts the future with confidence intervals — all computed locally on real data, no fake numbers, no server.

## النماذج | Models
- الساذج والساذج الموسمي (Naive / Seasonal Naive)
- المتوسط المتحرك (Moving Average)
- التنعيم الأسي SES مع بحث شبكي عن α
- هولت للاتجاه، وهولت-وينترز للموسمية
- انحدار اتجاه + موسمية (توافقيات فورييه، OLS حقيقي)
- الانحدار الذاتي AR مع اختيار الرتبة بمعيار AIC

## الميزات | Features
- لوحة تحكم حية: النموذج الفائز، خطأ sMAPE على نقاط لم يرها، التنبؤ القادم، الاتجاه، قوة الموسمية، الشواذ
- اختبار خلفي (Backtest) بمقاييس MAE / RMSE / MAPE / sMAPE / MASE
- فترات ثقة ٨٠٪ و٩٥٪ من بقايا النموذج الفعلية تتسع مع الأفق
- تفكيك كلاسيكي: اتجاه + موسمية + بقايا، وقوة موسمية محسوبة
- ارتباط ذاتي ACF مع حد دلالة، وكشف نقاط شاذة (MAD)
- إدخال باللصق أو رفع CSV (يدعم الأرقام العربية)، تصدير CSV/JSON، نسخ النتائج
- ثنائي اللغة عربي RTL / إنجليزي LTR، تصميم زجاجي متحرك يعمل على الهاتف
- مساعد «صابونة AI» 🔴 يجيب عن المشروع والبيانات الحالية، بلا أي مفتاح API
- البيانات تبقى على جهاز المستخدم ولا تُرسل لأي خادم (المثال التوضيحي موسوم صراحة)

## طريقة الاستخدام | How to Use
1. الصق سلسلتك الزمنية (تاريخ وقيمة في كل سطر) أو ارفع ملف CSV — أو جرّب المثال التوضيحي أولاً.
2. اختر طول الموسم المناسب (شهري = ١٢، يومي بأسبوع = ٧) وأفق التنبؤ ونسبة الاختبار الخلفي.
3. شاهد لوحة التحكم: النماذج الثمانية تتنافس والفائز يرسم التنبؤ مع فترات الثقة.
4. راجع التفكيك والارتباط الذاتي والشواذ لتفهم بنية بياناتك قبل تصديق أي رقم.
5. صدّر جدول التنبؤ CSV أو JSON، واسأل صابونة AI عن أي مؤشر.

1. Paste your time series (date and value per line) or upload a CSV — or try the illustrative example first.
2. Pick the season length (monthly = 12, daily/weekly = 7), forecast horizon and backtest holdout.
3. Watch the dashboard: eight models compete and the winner draws the forecast with intervals.
4. Check decomposition, ACF and anomalies to understand your data before trusting any number.
5. Export the forecast as CSV or JSON, and ask Sabouna AI about any indicator.

## الاعتماد | Credit
**المبرمج مرتضى / Programmer Mortada**
