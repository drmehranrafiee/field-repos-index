# فهرست ریپوهای گیت‌هابِ حوزه تو — طبقه‌بندی‌شده

**تاریخ فهرست:** ۶ دسامبر ۲۰۲۶
**منبع:** همه لینک‌هایی که تا امروز فرستادی + همه بریف‌هایی که برایت ساختم (your_files، فایل‌های دایجست، و MEMORY). فقط ریپوهایی آمده که **ریپوی واقعی گیت‌هاب** دارند؛ ابزارهای بدون ریپوی عمومی (مثل Bango و Collie) جداگانه در انتهای هر بخش آمده‌اند.
**نکته ستاره‌ها:** عدد ستاره، همان عددی است که در روز بررسی هر بریف از GitHub API خوانده شد — امروز دوباره چک نشده، مگر PaperOrchestra که ۲۰ نوامبر چک شد. پس ستاره‌ها «تاریخ‌دار» اند، نه لحظه‌ای.
**وضعیت:** ✓ = مستقیم از GitHub API یا صفحه ریپو بررسی شده · ⚠ = نام/کارکرد از اسلاید پست نقل شده و ریپو تک‌تک باز نشده · ✗ = ریپوی عمومی ندارد

---

## ۱. بیوانفورماتیک و کشف دارو — هسته کارت

| ریپو | ستاره (تاریخ بررسی) | لایسنس | چیست و به چه کارت می‌آید |
|---|---|---|---|
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) ✓ | ۵۷٬۶۲۶ (۱۸ نوامبر) | MIT | **مهم‌ترین ریپوی این فهرست برای تو.** ۱۷۷ اسکیل علمی + دسترسی به ۱۰۰+ دیتابیس؛ README صراحتاً Antigravity را پشتیبانی می‌کند. نگاشت به پروژه‌هایت: بیوانفورماتیک و ژنومیکس ۳۲ اسکیل، شیمی‌انفورماتیک و کشف دارو ۱۱ اسکیل (rdkit، diffdock، datamol)، پژوهش بالینی و شواهد ۸ اسکیل (مرور HFpEF)، مولتی‌اومیکس ۵ اسکیل (شبکه MDD، نگاشت چاقی–افسردگی). مثال آماده README دقیقاً الگوی AdipoTarget Scout است (ChEMBL + RDKit + DiffDock روی ساختار AlphaFold). قید: هر ۱۷۷ اسکیل را یک‌جا نصب نکن؛ اول SKILL.md هر کدام را بخوان. ویندوز: WSL2 + Python 3.13. |
| [openscientist-io/openscientist](https://github.com/openscientist-io/openscientist) ✓ | ۹۸ (۱۸ نوامبر) | Apache-2.0 | همکار علمی ایجنتی متن‌باز (دانشگاه واشنگتن در سنت‌لوئیس، Broad، برکلی)، مقاله Nature Medicine ۱۶ نوامبر ۲۰۲۶. روی کتابخانه K-Dense سوار است؛ با Claude Code ساخته شده و در مقاله از Claude Sonnet 4.5 استفاده شده. قید: خودهاستی رایگان نیست (Docker + اعتبار ارائه‌دهنده مدل)؛ ارزیابی فقط ۵ مطالعه موردیِ خود تیم است، بدون اعتبارسنجی مستقل. |
| [ml4bio/RhoAgent](https://github.com/ml4bio/RhoAgent) ✓ | ۵ (۲۳ نوامبر) | Apache-2.0 | «دانشمند مجازی» طراحی RNA — مقاله Nature Biotechnology ۱۹ نوامبر ۲۰۲۶ (Huang و همکاران؛ Yu Li و James Collins). ایجنت Qwen3-235B کاندیدای RNA را طراحی می‌کند و با بازخورد آزمایشگاهی اصلاحش می‌کند: برش ریبوزایم تا ۶ برابر، فلورسانس آپتامر ۲۳۰٪ بهتر. ربط: الگوی حلقه طراحی–آزمایش برای AdipoTarget Scout و کارهای RNA؛ قید: همه‌چیز در مقیاس آزمایشگاهی و روی چند اسکافولد است، نه کاندیدای درمانی؛ نصب و اجرا هنوز تست نشده. |
| [ml4bio/RDiff](https://github.com/ml4bio/RDiff) ✓ | ۳ (۲۳ نوامبر) | MIT | موتور دیفیوژن مولد RhoAgent — تولید ساختار و توالی RNA با شرط تعامل‌های بازی و موتیف‌های عملکردی. همراه RhoAgent منتشر شده؛ به‌تنهایی هم قابل استفاده است. |
| [kevinlu4588/RumiFold](https://github.com/kevinlu4588/RumiFold) ✓ | ۴ (۲۵ نوامبر) | Apache-2.0 | مدل چت Qwen3-8B که پروتئین را در حالت‌های پنهان خودش تا می‌کند و بعد با همان نمایش تاشده به سؤال درباره کارکرد پروتئین جواب می‌دهد — مقاله arXiv:2611.29444 (Lu، Bau و Jin، ۲۲ نوامبر ۲۰۲۶؛ خبر ابزارهای دایجست ۲۵ نوامبر). روی FoldBench ‏TM-score ‏۰٫۸۴۰، هم‌سطح SimpleFold 3B و زیر ESMFold (۰٫۸۷۱)؛ در پیش‌بینی Gene Ontology و توصیف کارکرد آزاد در سطح روز. ربط: الگوی «تا کن، بعد بپرس» برای AdipoTarget Scout و حاشیه‌نویسی کارکرد پروتئین‌های تازه؛ کد، داده و وزن‌ها عمومی‌اند. قید: فقط ساختار بک‌بون می‌دهد؛ پیش‌چاپ داوری‌نشده؛ و روی کارت تو اجرا نمی‌شود — README تست را روی GPU ‏۴۸ گیگابایتی انجام داده و انکودر ESM-C 6B به‌تنهایی ~۲۴ گیگابایت دانلود می‌خواهد؛ پس فعلاً «بخوان و الگو بگیر»، نه نصب و اجرا. |
| [AllenInstitute/bloom-biorxiv](https://github.com/AllenInstitute/bloom-biorxiv) ✓ | ۱ (۲۸ نوامبر) | MIT (کد) / CC BY-NC 4.0 (وزن‌ها) | مدل بنیادی چندوجهی تک‌سلولی مغز — ترنسفورمر که RNA تک‌سلولی و ATAC را یکپارچه می‌کند و امبدینگ ۱۰۲۴بعدی سلول می‌دهد؛ با ~۳۰۰٬۰۰۰ سلول مغز موش و ۱۳۰ میلیون پارامتر، با مدل‌های چندصدمیلیون‌سلولی برابری کرد — مقاله bioRxiv ۱۳ نوامبر ۲۰۲۶ (Gala و همکاران؛ خبر دایجست ۲۸ نوامبر). ربط: مستقیم به پروژه تک‌سلولی و شبکه MDD — طبقه‌بندی نوع سلول، انتقال برچسب بین آزمایش‌ها و تکمیل مدالیته گمشده؛ روی CPU هم اجرا می‌شود (استراتژی top: ۰٫۴۵ ثانیه هر سلول با ۱۶ ترد، ~۲٫۷ گیگابایت رم؛ وزن‌ها فقط ۴۹۷ مگابایت) پس روی لپ‌تاپ تو می‌دود. قید: پیش‌چاپ داوری‌نشده؛ فقط مغز موش بالغ (mm10) است و ورودی انسانی فقط با نگاشت ارثولوگ؛ وزن‌ها غیرتجاری‌اند (CC BY-NC)؛ ریپو یک اسکیل ایجنت هم دارد (.agents/skills/embedding-parity). |
| [jackysiupuichung/forecast-or-know](https://github.com/jackysiupuichung/forecast-or-know) ✓ | ۰ (۲۹ نوامبر) | MIT | کد و داده مقاله «آیا مدل پیش‌بینی کرد یا از قبل می‌دانست؟» — ارزیابی LLMها در اولویت‌بندی هدف دارویی با گراف دانش زمانی THBKG (Siu و همکاران، Queen Mary / Recursion؛ arXiv:2611.34247، کارگاه NeurIPS 2026 AI4DD؛ خبر دایجست ۲۹ نوامبر). یافته اصلی: بدون بازیابی، مدل‌ها فقط به‌اندازه سابقه کارآزمایی خوب‌اند (AUROC ‏۰٫۷۲–۰٫۷۷) و گراف «تازه» جواب را لو می‌دهد — در ۹۵–۹۷٪ موارد مثبت، مسیرها خودِ کارآزماییِ بعد از تصمیم را در بر دارند. ربط: هشدار نشت زمانی مستقیم برای مرور HFpEF و اولویت‌بندی هدف در AdipoTarget Scout — هر ادعای «AI هدف تازه کشف کرد» را با همین معیار بسنج. قید: ریپو خیلی تازه است (۲ کامیت، ۰ ستاره)؛ جدول‌ها و شکل‌ها بدون اجرای مدل از روی خروجی‌های آماده قابل بازتولیدند، ولی اجرای کامل خط لوله به گراف کامل THBKG و یک A100 ‏۸۰ گیگابایتی با ~۱۶۳ ساعت GPU نیاز دارد — روی لپ‌تاپ تو اجرا نمی‌شود؛ پیش‌چاپ داوری‌نشده (کارگاه). |
| [RosettaCommons/foundry](https://github.com/RosettaCommons/foundry) ✓ | ۱٬۰۶۶ (۳۰ نوامبر) | BSD-3-Clause | چارچوب مرکزی RosettaCommons برای مدل‌های بنیادی بیومولکولی — خانه رسمی RFdiffusion3 (به‌علاوه RFdiffusion3NA، RosettaFold3 و ProteinMPNN/LigandMPNN): دیفیوژن تمام‌اتمی که پروتئین، RNA ساخت‌یافته و کمپلکس پروتئین–مولکول کوچک را حول جایگاه عملکردیِ مشخص‌شده در سطح اتم می‌سازد — مقاله Science ۲۶ نوامبر ۲۰۲۶ (Butcher و همکاران، آزمایشگاه بیکر؛ خبر اول دایجست ۳۰ نوامبر). نصب با `pip install "rc-foundry[all]"` یا فقط RFD3 با `rc-foundry[rfd3]`؛ ایمیج داکر رسمی و آموزش Colab هم دارد. ربط: مستقیم‌ترین ابزار طراحی آنزیم و بایندر برای AdipoTarget Scout — ساخت اسکافولد حول جایگاه فعال چندفلزی. قید: «فعال بودن» معیار پایینی است و در چکیده عدد بازده کاتالیتیک در برابر آنزیم طبیعی نیست؛ اجرای طراحی GPU/کلاستر می‌خواهد (روی کارت ۸ گیگابایتی تو تایید نشده)؛ متادیتای گیت‌هاب لایسنس را NOASSERTION نشان می‌دهد ولی LICENSE.md ریپو BSD-3-Clause است و کد و وزن‌های ارجاع‌شده را پوشش می‌دهد. |
| [baker-laboratory/Metallohydrolase_Enzyme_Design](https://github.com/baker-laboratory/Metallohydrolase_Enzyme_Design) ✓ | ۳۴ (۳۰ نوامبر) | MIT | کد، آموزش و داده تجربی همراه مقاله‌های آنزیم آزمایشگاه بیکر — آموزش RFdiffusion2 و RFdiffusion3 برای طراحی متالوهیدرولاز، درایور طراحی فسفوتری‌استرازِ مقاله Science (پاراکسون) و داده آزمایشگاهی متالوهیدرولاز Nature ۲۰۲۶. ربط: همان ۹۶ طرحِ خبر دایجست را از نزدیک می‌بینی — چطور از مختصات گروه‌های کاتالیتیک به اسکافولد فعال رسیدند. نکته لپ‌تاپی: تحلیل دوباره داده‌های تجربی با Python روی CPU انجام می‌شود (بدون GPU و بدون وزن مدل)؛ اجرای خودِ طراحی به محیط جداگانه و GPU نیاز دارد. قید: خروجی تولیدی فسفوتری‌استراز سپرده نشده (فقط درایور و ورودی) و درایور متالوپروتئاز هنوز جای خالی (placeholder) است. |
| [sekijima-lab/Goblet](https://github.com/sekijima-lab/Goblet) ✓ | ۰ (۲ دسامبر) | MIT | چارچوب متن‌باز بهینه‌سازی مولکولی با گراف — آفینیتی پیش‌بینی‌شده Boltz-2 را به‌عنوان پاداش جست‌وجوی درختی مونت‌کارلو به کار می‌برد؛ اصلاح فرگمنتی + تولید فرگمنت در سطح اتم — مقاله Molecules ۳۰ نوامبر ۲۰۲۶ (Suzuki و همکاران، آزمایشگاه Sekijima، Institute of Science Tokyo؛ خبر ابزارهای دایجست ۱ دسامبر). روی ۸ هدف DUD-E، از بنزن شروع کرد و در ۳۸٫۸–۹۷٫۲٪ مولکول‌ها pIC50 پیش‌بینی‌شده را بالا برد؛ بهترین ترکیب‌ها ۱٫۷–۴ واحد بهبود. ربط: Boltz-2 را از پیش‌بینی‌کننده به تابع هدف بهینه‌سازی تبدیل می‌کند — مستقیم به AdipoTarget Scout و بهینه‌سازی لیگاند می‌خورد؛ ریپو داده ۵۰٬۳۴۰ مولکول تولیدشده را هم دارد. قید: ریپو خیلی تازه است (۰ ستاره، ۳۸ کامیت، بدون ریلیز)؛ همه ارزیابی‌ها محاسباتی‌اند — هیچ مولکولی سنتز یا آزمایش نشده؛ بهینه‌سازی برای امتیاز یک مدل خطر reward hacking دارد؛ اجرای Boltz-2 به GPU نیاز دارد (روی کارت ۸ گیگابایتی تو تایید نشده). |
| [Zo-Labs/zo-1](https://github.com/Zo-Labs/zo-1) ✓ | ۰ (۵ دسامبر) | Apache-2.0 | مدل پیش‌بینی پاسخ تک‌سلولی به اختلال ژنتیکی و شیمیایی — بدون پیش‌آموزش: بازیابی از پاسخ‌های اندازه‌گیری‌شده مرتبط + عملگر ۰٫۵۲ میلیون پارامتری که در ۶ ثانیه روی CPU برازش می‌شود — مقاله arXiv:2612.04139 (Brilli و Georgila، ۲ دسامبر ۲۰۲۶؛ خبر دایجست ۵ دسامبر). در اختلالات تک‌ژنیِ دیده‌نشده در ۱۴ از ۱۶ ستون بنچمارک پیشتاز شد و در انتقال بین‌بافتی در ۸۶ از ۹۲ مقایسه مدل بنیادی منتشرشده را برد. ربط: مستقیم به پروژه تک‌سلولی و شبکه MDD — پیش‌بینی اثر ناک‌دان یا ترکیب روی سلولِ دیده‌نشده، بدون نیاز به مدل بنیادی بزرگ؛ روی CPU و لپ‌تاپ تو می‌دود. قید: پیش‌چاپ داوری‌نشده؛ ریپو خیلی تازه است (۰ ستاره، ۴ کامیت)؛ مقایسه فقط با روش‌هایی است که کد یا وزن منتشرشده دارند. |
| [volkamerlab/teachopencadd](https://github.com/volkamerlab/teachopencadd) ✓ | ۱٬۱۰۶ (۶ دسامبر) | CC BY 4.0 | پلتفرم آموزشی CADD با نوت‌بوک‌های تعاملی Jupyter (talktorials) — از RDKit و ChEMBL تا داکینگ (T015)، دینامیک مولکولی (T019/T020) و GNN (T035)؛ مقاله Sydow و همکاران، J Cheminformatics ۲۰۱۹؛ اجرا آنلاین در Colab یا لوکال با `pip install teachopencadd`. ربط: همان منبعی که کاروسل @mr.medicure برای تمرین RDKit معرفی می‌کند (قدم ۲ نقشه ۶ ماهه) — نقطه شروع عملی مسیر QSAR/داکینگ برای پورتفولیو. قید: محتوای آموزشی است، نه ابزار پژوهشی؛ دسترسی Colab از ایران تایید نشده. |
| [nrflynn2/ml-drug-discovery](https://github.com/nrflynn2/ml-drug-discovery) ✓ | — (همراه کتاب) | — | کد همراه کتاب *Machine Learning for Drug Discovery* — کتاب شماره ۱ فهرست ۵۰ کتاب ۲۰۲۵–۲۰۲۶ تو (امتیاز ۹۴). |
| Arc Institute — antiGen و Germinal Multi ✓ (ابزار) | — | — | دو ابزار ۱۷ نوامبر ۲۰۲۶: antiGen پیش‌بینی جهش‌های آینده ویروس از درخت فیلوژنتیک؛ Germinal Multi طراحی یک آنتی‌بادی علیه چند واریانت. هر دو رایگان روی GitHub با دو پیش‌چاپ bioRxiv. **مسیر دقیق ریپو در بریف ثبت نشده** — از صفحه رسمی شروع کن: arcinstitute.org/news/antigen-and-germinal-multi. قید: پیش‌چاپ‌اند، نه داوری‌شده. |
| [googlecreativelab/teachablemachine-community](https://github.com/googlecreativelab/teachablemachine-community) ✓ | ۱٬۷۵۱ (۲۰ نوامبر) | Apache-2.0 | کتابخانه‌های **Google Teachable Machine** — ابزار وب رایگان بدون‌کد برای طبقه‌بندی تصویر/صدا/ژست (transfer learning روی MobileNet و...). خروجی TF.js / TensorFlow / TFLite / Coral. ربط: پروتوتایپ سریع طبقه‌بندی تصویر پزشکی (مثلاً رادیوگرافی/تصویر سلولی) در چند دقیقه، بدون کد. قیدها: فقط طبقه‌بندی است — نه detection، نه segmentation، نه انتخاب معماری؛ برای کار پژوهشی جدی (اعتبارسنجی خارجی، k-fold) مناسب نیست؛ README خودش می‌گوید محصول رسمی گوگل نیست، یک آزمایش است؛ دسترسی/ذخیره در Drive از ایران تایید نشده. یک مقاله Q1 با آن هست (Pak و همکاران، J Imaging Inform Med ۲۰۲۶، Teachable Machine در برابر ResNet برای متاستاز استخوان — online ahead of print). |

**بدون ریپوی عمومی، ولی در همین حوزه:** دیتابیس‌های رایگان AlphaFold DB، ClinVar، gnomAD v4، TCGA (GDC)، CDC WONDER و PhysioNet سرویس وب‌اند، نه ریپو — بریفشان: `free-medical-research-databases-brief-fa.md`.
- **CellGemma** ✗ (ریپوی اختصاصی گیت‌هاب ندارد؛ خانه‌اش Hugging Face است: [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b)) — مدل بنیادی متن‌باز DeepMind برای پیش‌بینی پاسخ سلول به دارو، سیتوکین، ویرایش CRISPR یا درمان ثبت‌شده؛ Gemma 4 E4B، ۸ میلیارد پارامتر کل / ۴٫۵ میلیارد مؤثر، آموزش روی ۵۶۴+ میلیون حالت سلولی، Apache 2.0، خبر اول دایجست ۳ دسامبر. ربط: مستقیم به پروژه تک‌سلولی و شبکه MDD — غربال مجازی ترکیب دارو و هدف ژنی و پیش‌بینی انحراف درمان‌محور (مقاومت/مسیر جایگزین). قید: پیش‌چاپ داوری‌نشده؛ اثبات آزمایشگاهی فقط یک خط سلولی و یک آنتی‌ژن (GPNMB/CAR T) است، نه داده بالینی؛ DeepMind می‌گوید روی «یک GPU ورک‌استیشن» می‌دود ولی عدد VRAM نمی‌دهد — دانلود BF16 حدود ۱۶ گیگابایت است، پس روی کارت ۸ گیگابایتی تو تایید نشده؛ اول از Colab / AI Studio یا Perturbation Studio امتحان کن (دسترسی گوگل از ایران تایید نشده).

---

## ۲. پژوهش علمی، نوشتن مقاله، مرور سیستماتیک

| ریپو | ستاره (تاریخ بررسی) | لایسنس | چیست و به چه کارت می‌آید |
|---|---|---|---|
| [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) ✓ | ۵٬۱۱۱ / ۶۴۱ فورک (۲۰ نوامبر) | Apache-2.0 | فریم‌ورک ۵ ایجنت گوگل (Google Cloud AI Research) که ایده + لاگ آزمایش را به دست‌نوشته LaTeX تبدیل می‌کند؛ نکته جدیدش **رجیستری ارجاع تاییدشده با Semantic Scholar API** است — دقیقاً الگویی که در مرور HFpEF لازم داری. مقاله arXiv:2604.05018. قید: فقط ۸ کامیت، ۰ ریلیز، دیتاست در ریپو نیست، کلید API (Gemini/Vertex یا OpenAI) می‌خواهد، و «محصول رسمی گوگل» نیست. |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) ✓ | ۵۶٬۴۵۷ (۱۱ نوامبر) | ⚠ تعارض لایسنس — README می‌گوید CC BY-NC 4.0 ولی متادیتای گیت‌هاب NOASSERTION؛ پیش از استفاده فراتر از شخصی، LICENSE را چک کن | سوئیت پژوهش آکادمیک: Deep Research (۸ حالت، از جمله مرور سیستماتیک/PRISMA)، Academic Paper (۱۱ حالت، APA/IEEE/…/LaTeX)، Academic Paper Reviewer (۶ حالت)، Academic Pipeline (ارکستراتور ۱۰ مرحله‌ای) + **SR-Screener v1.0.0** — گزینه سوم غربال مرور سیستماتیک برای HFpEF، کنار Bango و Collie. قید: نصب Antigravity تایید نشده؛ هزینه توکن سنگین (یک ران کامل Pipeline می‌تواند بالای ۲۰۰K ورودی + ۱۰۰K خروجی توکن باشد). |
| [Aukexecutivedepartment5152/PaperOrchestra](https://github.com/Aukexecutivedepartment5152/PaperOrchestra) ⚠ | — | — | **اسکیل‌پک ثالث (مال گوگل نیست)** که پرامپت‌های PaperOrchestra را به اسکیل ایجنتی برای Claude Code / Cursor / Antigravity تبدیل می‌کند؛ بدون کلید API داخلی. تست نشده. |
| [AppFlowy-IO/AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) ✓ | ۷۹٬۵۳۵ (۲۵ نوامبر ۲۰۲۶) | AGPL-3.0 | AppFlowy — جایگزین لوکال‌فرست Notion: نوت، سند، ویکی، بورد پروژه + مدل‌های AI لوکال؛ داده‌هات دست خودت می‌ماند. از ریل «۸ ابزار متن‌باز» @navidamirnejat. فضای کاری پژوهش (MDD، HFpEF، AdipoTarget) به‌جای Notion. |

**بدون ریپوی عمومی، ولی در همین بخش:**
- **Bango** — غربال AI مرور سیستماتیک، لوکال‌فرست، رایگان، Apache 2.0، دسکتاپ ویندوز/macOS/لینوکس؛ سایت bango.boncode.net؛ MCP/API/CLI ندارد، ارزشش بالادست با خروجی فایل است.
- **Collie** — پلتفرم PICO→PRISMA 2020 با MCP agent kit (۱۳ اسکیل، ۸ ایجنت، ۴ هوک)؛ ابری، پلن رایگان بدون کارت؛ نصب Antigravity تایید نشده؛ رابط انگلیسی/پرتغالی/اسپانیایی، بدون فارسی.
- مقایسه سه‌طرفه آماده و ارسال‌نشده: `hfpef-screening-3way-comparison-fa.md` — هر وقت سراغ مرور HFpEF رفتی، همان را باز کن.
- **Deep Review** — اسکیل محلی خودت (نه ریپوی گیت‌هاب) که متد Google Deep Review را بازسازی می‌کند: `deep-review-skill/SKILL.md`.

**کتاب‌های همراه با ریپو:**
- [peremartra/rearchitecting-llms](https://github.com/peremartra/rearchitecting-llms) — کد کتاب *Build a Reasoning Model From Scratch* (کتاب شماره ۲ فهرستت، امتیاز ۹۲).
- [natolambert/rlhf-book](https://github.com/natolambert/rlhf-book) — کد کتاب RLHF.

---

## ۳. Antigravity، ایجنت‌های کدنویسی و ارکستراسیون

| ریپو | ستاره (تاریخ بررسی) | لایسنس | چیست |
|---|---|---|---|
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) ✓ | ~۱۵٬۲۰۰ (۹ نوامبر) | Apache-2.0 | پلاگین گوگل: «فیل» با کانتکست عمیق طرح می‌نویسد، «گولدفیش»‌های صفرکانتکست قبل از نوشتن کد بازبینی می‌کنند. نصب در Antigravity: `agy plugin install https://github.com/google/elephant-goldfish-model`. قید: v0.1، بدون شواهد کنترل‌شده از بهبود، و بدون ساب‌ایجنت تازه‌کانتکست، بازبینی متوقف می‌شود. |
| [open-gsd/gsd-core](https://github.com/open-gsd/gsd-core) ✓ | ~۸٬۸۰۰ | MIT | ادامه‌دهنده رسمی GSD (ریپوی اصلی GSD در ۲۶ ژوئن ۲۰۲۶ آرشیو شد)؛ نصب: `npx @opengsd/gsd-core@latest`. |
| [toonight/get-shit-done-for-antigravity](https://github.com/toonight/get-shit-done-for-antigravity) ✓ | — | — | پورت جامعه GSD برای Antigravity. |
| [RooCodeInc/Roo-Code](https://github.com/RooCodeInc/Roo-Code) ✓ | — | — | Roo Code — فقط در Antigravity IDE، نه در اپ دسکتاپ ۲٫۰. |
| [ghuntley/how-to-ralph-wiggum](https://github.com/ghuntley/how-to-ralph-wiggum) ✓ | — | — | مرجع اصلی Ralph Loop — یک الگو است، نه پلاگین. |
| [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot) ✓ | ۲۵٬۷۱۲ (۱۹ نوامبر) | Apache-2.0 (به‌جز پوشه `enterprise/`) | MausBot (نه MouseBot): اپ چت که هر بات یک ایجنت CLI واقعی است (Claude Code، Codex، Grok، Gemini از طریق Antigravity با ACP رسمی، Ollama لوکال). نخ‌های موازی: ۱ نخ به ازای هر ۲ گیگ رم، ۳ تا ۱۶ به‌صورت لوکال. اینستالر ویندوز هست ولی امضا نشده (هشدار SmartScreen). اپ رایگان، مصرف AI با خودت؛ Cloud اختیاری از ۱۵ دلار/ماه. |
| [upstash/context7](https://github.com/upstash/context7) ✓ | ۶۳٬۶۰۰ | MIT | داک به‌روز کتابخانه‌ها برای ایجنت — یکی از ۴ اینتگریشن Antigravity. |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) ✓ | ۵۴٬۰۰۰ | Apache-2.0 | کنترل و دیباگ Chrome زنده؛ داک رسمی صراحتاً Antigravity را پشتیبانی می‌کند. |
| [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) ✓ | ۳۸٬۶۰۰ | Apache-2.0 | اتوماسیون مرورگر با Playwright برای ایجنت. |
| [github/github-mcp-server](https://github.com/github/github-mcp-server) ✓ | ۳۳٬۹۰۰ | MIT | MCP سرور رسمی گیت‌هاب. |
| [google-antigravity/antigravity-sdk-python](https://github.com/google-antigravity/antigravity-sdk-python) ✓ | — | — | SDK رسمی پایتون Antigravity. |
| [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) ✓ | ۷۲٬۴۲۱ (۲۱ نوامبر) | AGPL-3.0 | Free Claude Code (FCC): پروکسی لوکال که هارنس‌های کدنویسی (Claude Code، Codex، Antigravity CLI با `fcc-agy`، VS Code و ۸ تای دیگر) را به ۶۱ پرووایدر وصل می‌کند؛ ادعای ۱٫۳ میلیارد توکن رایگان در ماه مجموع سقف‌های رایگان پرووایدرهاست، نه یک استخر واحد. اصلاح مهم: مدل واقعی Claude آنتروپیک رایگان نیست — بدون کلید API پولی آنتروپیک، نام‌های Opus/Sonnet/Haiku به مدل‌های دیگر (مثلاً NVIDIA NIM، Groq، Gemini) روت می‌شوند. نصب ویندوز با اسکریپت PowerShell؛ دسترسی پرووایدرها از ایران تایید نشده. |
| [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot) ✓ | ۱۳٬۲۵۹ (۲۳ نوامبر) | MIT | «نسخه متن‌باز Grok Bot»: همکارهای AI با کامپیوتر اختصاصی (مرورگر و لاگین و فایل جدا)، گیت‌وی fail-closed که هر اقدام را قبل از اجرا تصمیم می‌گیرد و بعد ثبت می‌کند، «take the wheel» برای تحویل کنترل به انسان، و هر ایجنت AG-UI (نه قفل‌شده به یک فریم‌ورک). قید: آلفا (v0.0.1)؛ «۱۰۰٪ رایگان» پست درست نیست — کد MIT است ولی اجرا به لایسنس CopilotKit Intelligence و کلید مدل (پولی) نیاز دارد؛ نصب ویندوز با Docker + Bun 1.3 تست نشده؛ ربط: لایه حاکمیت/ارکستراسیون برای ایجنت‌های Antigravity Studio، نه جایگزین Claude Code. |
| [botpress/botpress](https://github.com/botpress/botpress) ✓ | ۱۵٬۰۰۶ (۲۴ نوامبر ۲۰۲۶) | MIT | هاب متن‌باز ساخت و دیپلوی ایجنت‌های GPT/LLM — پلتفرم چت‌بات/ایجنت. از لیست «۹۹ پروژه» @sarveshthakur.ai. |
| [modelflare-ai/AnyModelBot](https://github.com/modelflare-ai/AnyModelBot) ✓ | ~۵٬۳۳۶ (۶ دسامبر ۲۰۲۶) | MIT | AnyModelBot — جایگزین لوکال‌فرست و متن‌باز Grok Bot و «OpenAI dots» و Claude Duet: بات‌های AI شخصی روی هر مدلی که بخواهی (GPT، Claude، Gemini، Grok، DeepSeek و ۷۰+ مدل)، تسک‌های زمان‌بندی‌شده، تحقیق، ساخت تصویر و computer-use. از کاروسل «۷ ریپوی رایگان» @sebastianhardy_. قید: «رایگان» یعنی نرم‌افزار رایگان است — هر فراخوانی مدل پولی است (Modelflare با pay-per-use یا کلید API خودت)؛ و «ساخت اپ با یک پیام» ضعیف‌ترین تطابق اسلاید است — این یک پلتفرم بات شخصا است، نه اپ‌ساز اختصاصی. |

---

## ۴. ویدیوی کد-محور و انیمیشن علمی — استک pure-code video

| ریپو | ستاره (تاریخ بررسی) | لایسنس | چیست |
|---|---|---|---|
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) ✓ | ~۶۰–۷۰ هزار (اکتبر) | Apache-2.0 | فریم‌ورک HeyGen: «HTML بنویس، ویدیو رندر بگیر» — رندر قطعی با headless Chrome + FFmpeg، ۲۱ اسکیل، Node 22+. ستون اصلی استک pure-code video تو. |
| [remotion-dev/remotion](https://github.com/remotion-dev/remotion) ✓ | — | — | Remotion — موتور رندر ویدیو با React؛ همراه HyperFrames. |
| [ManimCommunity/manim](https://github.com/ManimCommunity/manim) ✓ | — | — | Manim CE — انیمیشن برداری توضیحی به سبک 3Blue1Brown؛ اسکریپت تست EC50 تو با همین ساخته شد. |
| [adithya-s-k/manim_skill](https://github.com/adithya-s-k/manim_skill) ✓ | — | — | اسکیل ایجنتی Manim. |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) ✓ | ۱۴٬۷۵۶ (۱۱ نوامبر) | MIT | Opuscar — ۶۶ استایل (فرمول‌های استایل برای Opus 5.5 تنظیم شده‌اند). |
| [yihui-dev/awesome-opus5-5-videos](https://github.com/yihui-dev/awesome-opus5-5-videos) ✓ | ۱۴٬۸۵۰ (۱۱ نوامبر) | MIT | مجموعه ~۷۰۳ پرامپت ویدیوی Opus 5.5 (Prompt-Motion). |
| [mromidev/claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts) ✓ | ۴٬۲۹۹ (۲۰ نوامبر) | MIT | شورت داستانی ۵۵–۷۰ ثانیه‌ای؛ three.js داخل Remotion. خیلی تازه (۱ نوامبر)، حالا ۲ کامیت. ریل دوم @metaincome.ir در ۱۹ نوامبر همان ابزار را تبلیغ کرد. |
| [alexgreensh/anidoodle](https://github.com/alexgreensh/anidoodle) ✓ | ~۱٬۲۰۹ | Apache-2.0 | انیمیشن doodle/وایت‌برد. |
| [JohnHeibel/ClaudeAnimationBase](https://github.com/JohnHeibel/ClaudeAnimationBase) ✓ | ~۱٬۶۷۳ | MIT | بیس انیمیشن Claude. |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) ✓ | — | MIT | ابزار ویدیوی سینمایی با کد. |
| [nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft) ✓ | ~۱٫۶–۴٫۴ هزار | MIT | اسکرول‌انیمیشن. |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) ✓ | — | MIT | ۳۲ ایجنت تخصصی و ۳۱+ اسکیل برای Claude Code. |
| [mutonby/openshorts](https://github.com/mutonby/openshorts) ✓ | ۹٬۰۰۸ (۱۸ نوامبر) | MIT | کلیپ‌ساز AI از ویدیوی بلند: faster-whisper → PySceneDetect → Gemini 3.1 Flash-Lite → FFmpeg + MediaPipe/YOLOv8 ری‌فریم ۹:۱۶. MCP سرور داخلی با ۸ ابزار؛ Windows = Docker Desktop + WSL2. قید: کلید Gemini لازم دارد؛ امتیازدهی فارسی و رندر RTL تایید نشده. |
| [hkuds/videorag](https://github.com/hkuds/videorag) ✓ | ۳٬۵۲۰ (۱۰ نوامبر) | ⚠ NOASSERTION | VideoRAG (HKUDS، مقاله KDD 2026): از ویدیو سوال بپرس، جواب با ارجاع تایم‌استمپ بگیر؛ Vimo Desktop اپ دسکتاپی روی همین فریم‌ورک است. |
| [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) ✓ | — | — | فهرست ۱۸۰ ریپوی اسکیل ویدیویی Claude (در زمان پست؛ از آن موقع بزرگ‌تر شده). |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) ✓ | ۸۳٬۲۱۵ (۲۵ نوامبر ۲۰۲۶) | AGPL-3.0 | نخستین سیستم تولید ویدیوی ایجنتیک متن‌باز: ۱۲ پایپ‌لاین، ۱۰۰+ ابزار، ۷۰۰+ فایل اسکیل؛ بر پایه Remotion. از کاروسل «۵ ابزار رایگان» @wiseversity. **قید: AGPL-3.0 کپی‌لفت است** (ساخت سرویس روی آن تعهد افشای سورس دارد)؛ اجرای پایپ‌لاین‌ها اشتراک پولی ایجنت (Claude Code Pro/Max یا Antigravity Pro/Ultra) می‌خواهد. مستقیم‌ترین ابزار ویدیویی این فهرست برای استک pure-code video تو. |
| [jub0t/Concat](https://github.com/jub0t/Concat) ✓ | ۲۴٬۸۷۲ (۶ دسامبر ۲۰۲۶) | AGPL-3.0 | Concat — جایگزین متن‌باز CapCut: بدون واترمارک، بدون حساب، بدون اشتراک، بدون آپلود؛ کپشن خودکار، حذف پس‌زمینه (cutout)، ۱۰۰+ افکت؛ روی گوشی (اندروید) هم اجرا می‌شود. از کاروسل «۷ ریپوی رایگان» @sebastianhardy_. قید: بتا (v0.2.x، حدود ۳ ماهه)؛ اینستالرها امضا نشده‌اند (هشدار SmartScreen در اولین اجرا)؛ «همه ویژگی‌های پریمیوم» اغراق است — این اپ جداگانه‌ای است که همان کارها را می‌کند، نه ویژگی‌های CapCut. |
| [iterative-computer/powermove](https://github.com/iterative-computer/powermove) ✗ | ۶۰۱ (۶ دسامبر ۲۰۲۶) | AGPL-3.0 | Powermove — ادیتور موشن/ویدیو که با ایجنت خودش را بازنویسی می‌کند: ایجنت هر افکت، ابزار یا پنلی را که بخواهی می‌سازد؛ ۶ برابر رم کمتر از After Effects (۶۶۰ مگابایت در برابر ۴٫۱۰ گیگابایت)، استودیو ۳D، خروجی ProRes. از کاروسل «۷ ریپوی رایگان» @sebastianhardy_. **قید: فقط مک با Apple silicon — روی لپ‌تاپ ویندوزی تو اجرا نمی‌شود** (در README تایید شده)؛ ایجنت داخلی Aero پلن Aerolite با ۹٫۹۹ دلار/ماه می‌خواهد (یا اشتراک Claude Code/Codex خودت). |
| [storytold/effectcraft](https://github.com/storytold/effectcraft) ✓ | ۹٬۵۸۱ (۶ دسامبر ۲۰۲۶) | Apache-2.0 | EffectCraft — بازنویسی متن‌باز After Effects با Rust خالص: ۳۰۸ افکت، دوربین و نور سه‌بعدی، خروجی ProRes/H.264/HEVC/AV1، ایمپورت/اکسپورت Lottie، MCP سرور و CLI برای ایجنت‌ها. **جایگزین کراس‌پلتفرم Powermove** (ابزار اسلاید نبود — چون Powermove مک‌ـ‌اونی است، خودم پیدا کردم): اینستالر ویندوز (MSI و zip قابل‌حمل) دارد. قید: خیلی تازه (اکتبر ۲۰۲۶) و در حال توسعه سریع. |

**بدون ریپوی گیت‌هاب در این بخش:** manimvox (پکیج PyPI 0.5.0، MIT — یازده اسکیل ایجنتی، صدای پیش‌فرض Kokoro فارسی ندارد)؛ Skillry و Prompt-Motion (~۲۳۰ پرامپت) و Claude Animation Base در بریف‌های ویدیو آمده‌اند — Skillry و Prompt-Motion منبع پرامپت‌اند، نه ریپوی گیت‌هاب.

**قید مسیر:** Ghost Editor، Claude Shorts و MotionClone در بریف ویدیو-ادیتور فقط از اسلاید نقل شده‌اند و ریپوی دقیقشان تک‌تک باز نشده — پیش از نصب چکشان کن.

---

## ۵. صدا، موسیقی و روایت

| ریپو | ستاره (تاریخ بررسی) | لایسنس | چیست |
|---|---|---|---|
| [nota-daw/nota](https://github.com/nota-daw/nota) ✓ | ۴۵۱ (۱۴ نوامبر) | AGPL-3.0 | Nota — DAW رایگان، بدون حساب، ~۳۵ ساز/افکت داخلی، VST3، کنترل با موبایل از طریق QR، اینستالر ویندوز x64. سرور MCP داخلی (loopback، پیش‌فرض خاموش) برای کنترل با ایجنت. خیلی تازه (اوت ۲۰۲۶، نسخه 0.60.1). |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) ✓ | ~۱۲۳٬۴۸۳ (۶ دسامبر ۲۰۲۶) | — | VoiceStudio — ژنراتور صدای AI رایگان با کلون صدا (از ریل @saeedkhorsandi0)؛ جایگزین کاملاً لوکال ElevenLabs: کلون صدا، دوبله ویدیو، دیکته، ترنسکریپشن در ۶۴۶ زبان. قید: کیفیت فارسی تست نشده؛ اجرای لوکال GPU می‌خواهد. |
| [boson-ai/higgs-audio](https://github.com/boson-ai/higgs-audio) ✓ | — | — | Higgs Audio v3 — TTS مکالمه‌ای Boson AI؛ فارسی در بالاترین سطح کیفی (خطا زیر ۵٪)؛ Creator Use Grant برای استفاده درآمدزا با ذکر منبع. از دایجست ۱۴ نوامبر. |
| [cjpais/Handy](https://github.com/cjpais/Handy) ✓ | ۴۰٬۱۵۳ (۲۵ نوامبر ۲۰۲۶) | MIT | Handy — دیکته speech-to-text کاملاً آفلاین و متن‌باز (Tauri v2، کراس‌پلتفرم)؛ جایگزین Wispr Flow. از کاروسل «۵ ابزار رایگان» @wiseversity. قید: «۳ برابر سریع‌تر» بازاریابی است؛ پشتیبانی از فارسی تأیید نشده — قبل از اتکا تست کن. تنها ابزار این لیست که واقعاً رایگانِ قابل‌اجراست (بدون اشتراک، بدون اینترنت). |
| [Knuckles92/OpenWhisper](https://github.com/Knuckles92/OpenWhisper) ✓ | ۲۹۷ (۲۵ نوامبر ۲۰۲۶) | — | Open Whisper — اپ دسکتاپ دیکته لوکال‌فرست (ویندوز/مک/لینوکس): Parakeet، Whisper، Qwen3-ASR، با MCP و یادداشت جلسه. از ریل «۸ ابزار متن‌باز» @navidamirnejat. قید: ریپوی خیلی کوچک (۲۹۷ استار)؛ Handy انتخاب جاافتاده‌تر برای دیکته است. |
| [Zackriya-Solutions/meetily](https://github.com/Zackriya-Solutions/meetily) ✓ | ۳۳٬۲۹۸ (۶ دسامبر ۲۰۲۶) | MIT | Meetily — یادداشت جلسه با تمرکز بر حریم خصوصی: ترنسکریپشن روی دستگاه (Whisper/Parakeet) با diarization، بدون باتِ مهمان در جلسه، آفلاین. جایگزین Otter/Granola/Fireflies. از کاروسل «۷ ریپوی رایگان» @sebastianhardy_. قید: خلاصه‌ها به LLM نیاز دارند (Ollama لوکال توصیه می‌شود)؛ برچسب گوینده و بعضی خروجی‌ها در نسخه پولی PRO است. |

---

## ۶. اسکیل‌های عمومی Claude و دیزاین — ۱۰ اسکیل اکتبر + ۴ تازه

همه مستقیم از GitHub API بررسی شده‌اند (۱۰ و ۱۴ نوامبر ۲۰۲۶). **۶ تا در هر دو بریف تکراری‌اند** و اینجا یک‌بار آمده‌اند:

| ریپو | ستاره | لایسنس | چیست |
|---|---|---|---|
| [mattpocock/skills](https://github.com/mattpocock/skills) | ۳۲۰٬۷۹۵ | MIT | مجموعه اسکیل‌های کوچک Matt Pocock، از جمله handoff. |
| [obra/superpowers](https://github.com/obra/superpowers) | ۳۱۵٬۶۹۷ | MIT | متدولوژی توسعه: طوفان فکری، پلن، TDD، بازبینی. |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | ۱۹۰٬۵۷۱ | MIT | Claude Code کد خیلی کمتری می‌نویسد؛ نیاز به SessionStart hook. |
| [morluto/rea](https://github.com/morluto/rea) | ۴۵۸٬۵۹۶ | MIT | Reverse Engineer Anything — از رفتار اپ تا باینری نیتیو. کمترین ربط به کارت. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | ۱۵۲٬۳۹۴ (۲۳ نوامبر ۲۰۲۶) | Apache-2.0 | کدبیس را به گراف دانش قابل‌پرس‌وجو تبدیل می‌کند — برای کدبیس Go بازی منچ. نصب PyPI با `graphifyy` (دو y). **Antigravity رسماً پشتیبانی می‌شود: `graphify antigravity install` (روی ویندوز خودکار).** آخرین نسخه v0.9.118 (۲۳ نوامبر ۲۰۲۶). قید: ادعای صرفه‌جویی توکن در ریل‌ها اندازه‌گیری نشده؛ گراف جایگزین خواندن کد نیست، برای پرس‌وجوی اتصالات است. |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | ۱۱۵٬۲۹۲ | MIT | وب‌سایت‌هایی که شبیه ساخته AI نیستند. |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | ۱۰۹٬۸۷۳ | Apache-2.0 | واژگان دیزاین برای ایجنت؛ صراحتاً Antigravity را پشتیبانی می‌کند. انتخاب اول برای سایت پورتفولیو. |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | ۶۹٬۱۳۳ | MIT | ممیزی امنیتی شش‌مرحله‌ای. قید: issue باز #۱۱ می‌گوید Antigravity ساب‌ایجنت‌ها را می‌کشد. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | ۶۷٬۶۰۷ | MIT | تحقیق ۳۰ روز اخیر در Reddit/X/YouTube/HN/Polymarket + وب. |
| [blader/humanizer](https://github.com/blader/humanizer) | ۷۳٬۴۰۹ (۲۵ نوامبر ۲۰۲۶) | MIT | حذف نشانه‌های نوشتار AI از متن — فقط انگلیسی. |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | ۶۶٬۹۵۴ | MIT | دیاگرام ادیتوریال تمیز — **انتخاب اول برای فیگورهای مکانیسم دارو و شبکه MDD**. |
| [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | ۶۰٬۸۳۶ (۲۵ نوامبر ۲۰۲۶) | MIT | ۵۰ تم + کف کیفی سخت ضد AI-slop. |
| [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | ۲۶٬۴۸۳ | MIT | ایده را به ماشین ایزومتریک تعاملی تبدیل می‌کند؛ README صراحتاً Antigravity را پشتیبانی می‌کند. یک فیگور ~۲ ساعت زمان ایجنت می‌برد. |
| [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) | ۱۰۲٬۶۵۰ | BSD-3-Clause | اسکرپینگ وب. |

**اولویت‌بندی برای تو (از بریف‌ها):** Diagram Design اول برای فیگورهای علمی؛ از سه‌تای Impeccable/Hallmark/Taste فقط یکی را بردار؛ Graphify برای کدبیس منچ.

---

## ۷. اینستاگرام، محتوا و ابزارهای جانبی

| ریپو | ستاره (تاریخ بررسی) | لایسنس | چیست |
|---|---|---|---|
| [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) ✓ | ۳٬۰۸۱ (۲۶ اکتبر) | MIT | اسکیل ایجنتی اینستاگرام؛ بدون ثبت‌نام، بدون API key، بدون اتصال به حساب. |
| [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) ✓ | ۷٬۱۱۵ (۲۴ نوامبر ۲۰۲۶) | MIT | ۱۱ اسکیل Claude Code برای کانال یوتیوب (از ریل @ai.nxtlvl، ۵ اکتبر): اسکریپت از ۲۱ فرمول هوک با امتیازدهی (`/yt-script`)، تیتر+تامنیل (`/yt-package`)، فهرست ادیت از ترنسکریپت (`/yt-edit`)، پیش‌نویس پاسخ کامنت (`/yt-comment`)، پلن هفتگی، وایرال بر اساس چندبرابر میانه خود کانال، retention، Shorts، SEO، فصل‌بندی و آدیت — + ۶ ابزار پایتون بدون وابستگی. **قید: هیچ‌چیز منتشر نمی‌کند** — می‌نویسد، تو آپلود می‌کنی؛ ویدیو را ادیت و تامنیل را طراحی نمی‌کند؛ `hookscore.py` پیش‌بینی‌کننده نیست؛ نصب Antigravity تایید نشده؛ ریپو فقط یک کامیت دارد (۱۶ سپتامبر ۲۰۲۶). ربط: کانال یوتیوب نداری، ولی `/yt-script` و `/yt-viral` برای محتوای دارویی قابل اقتباس‌اند؛ اگر با پرامپت Codex نصب می‌کنی، فقط زیرمجموعه را بردار (سقف ۳۰ اسکیل). |
| [Mahanaicoach/google-maps-scraper-kit](https://github.com/Mahanaicoach/google-maps-scraper-kit) ✓ | ۲٬۳۰۴ | MIT | اسکرپر Google Maps؛ سقف ~۱۲۰ نتیجه برای هر جستجو (سقف گوگل). |
| [siddharthvaddem/openscreen](https://github.com/siddharthvaddem/openscreen) ✓ | ۴۰٬۰۳۱ (۲۵ نوامبر ۲۰۲۶) | MIT | Open Screen — ضبط صفحه با زوم خودکار و کپشن؛ جایگزین Screen Studio. از کاروسل «۵ ابزار رایگان» @wiseversity. **قید: ریپو آرشیو شده و دیگر نگهداری نمی‌شود** — برای نصب تازه توصیه نمی‌شود. نسخه فعالِ ادامه‌دار: [getopenscreen/openscreen](https://github.com/getopenscreen/openscreen) (۸٬۰۵۲ استار، پوش ۲۵ نوامبر ۲۰۲۶، ویندوز/مک/لینوکس، GPU-accelerated). |
| [every-app/open-seo](https://github.com/every-app/open-seo) ✓ | ۲۸٬۸۷۰ (۲۵ نوامبر ۲۰۲۶) | — | Open SEO — جایگزین متن‌باز Semrush/Ahrefs: تحقیق کلمه کلیدی، ردیابی رتبه، بک‌لینک، آدیت؛ MCP سرور + اسکیل‌های ایجنتی برای Claude Code/Codex. از ریل «۸ ابزار متن‌باز» @navidamirnejat. **قید: داده پولی است** — کلید DataForSEO با pay-as-you-go لازم دارد؛ نسخه هاست‌شده ۱۰ دلار/ماه. ریپو تازه (فوریه ۲۰۲۶). |
| [calcom/cal.diy](https://github.com/calcom/cal.diy) ✓ | ۵۰٬۳۸۳ (۲۵ نوامبر ۲۰۲۶) | — | Cal.diy — زیرساخت زمان‌بندی متن‌باز (همان cal.com با نام تازه): برنامه‌ریزی روز، ست کردن جلسه، سینک با گوگل کلندر و اوتلوک. از ریل «۸ ابزار متن‌باز» @navidamirnejat. فعلاً کم‌ربط — وقتی مشتری فریلنس داشتی. |
| [CapSoftware/Cap](https://github.com/CapSoftware/Cap) ✓ | ۲۵٬۵۷۸ (۲۵ نوامبر ۲۰۲۶) | ⚠ NOASSERTION | Cap — جایگزین متن‌باز Loom: ضبط صفحه زیبا و قابل‌اشتراک. از ریل «۸ ابزار متن‌باز» @navidamirnejat. قید: لایسنس ثبت‌نشده — پیش از استفاده تجاری چک کن. نسخه زنده و فعال در برابر Open Screen آرشیوشده. |
| [opf/openproject](https://github.com/opf/openproject) ✓ | ۱۷٬۷۲۵ (۲۵ نوامبر ۲۰۲۶) | — | OpenProject — مدیریت پروژه متن‌باز پیشرو (جایگزین Jira/Asana): پلن اجایل، گانت، رودمپ، تایم‌ترکینگ؛ سلف‌هست یا ابری؛ از ۲۰۱۲. از ریل «۸ ابزار متن‌باز» @navidamirnejat. برای مدیریت پروژه‌های فریلنس و پورتفولیو. |
| [jasonc00person/fewchat](https://github.com/jasonc00person/fewchat) ✓ | ۲۳۰ (۶ دسامبر ۲۰۲۶) | MIT | FewChat — جایگزین متن‌باز ManyChat: کسی کلمه کلیدی را زیر ریل کامنت می‌کند و حدود یک ثانیه بعد DM با لینک را می‌گیرد؛ بدون هزینه per-contact؛ لیدها در دیتابیس خودت می‌مانند؛ فلو-بیلدر بصری، اینباکس و متریک. از کاروسل «۷ ریپوی رایگان» @sebastianhardy_ (نامش در اسکرین‌شات داشبورد اسلاید ۳ دیده می‌شد). ربط مستقیم: دقیقاً همان کاری که بات «دارو»ی تو می‌کند. قید: خیلی تازه (۱۲ روزه، ۲۳۰ استار)؛ استفاده واقعی به Cloudflare Workers Paid با ۵ دلار/ماه نیاز دارد — تیر رایگان روی جاب‌های تأخیری بی‌صدا خطا می‌دهد. |

---

## ۸. موبایل، بازی و ساخت اپ

| ریپو | ستاره (تاریخ بررسی) | لایسنس | چیست |
|---|---|---|---|
| [android/nowinandroid](https://github.com/android/nowinandroid) ✓ | ۲۲٬۰۶۸ (۱۰ نوامبر) | Apache-2.0 | اپ مرجع رسمی تیم اندروید گوگل — الگوی معماری برای اپ منچ. |
| [skydoves/nowinandroid-kmp](https://github.com/skydoves/nowinandroid-kmp) ✓ | — | — | پورت Kotlin Multiplatform همان اپ (کار جامعه، نه گوگل): یک کدبیس، اندروید/iOS/دسکتاپ/وب. |
| [xtool-org/xtool](https://github.com/xtool-org/xtool) ✓ | ~۱۴٬۰۰۰ | MIT | ساخت اپ iOS با Swift بدون مک — Swift CLI که SwiftPM را به اپ امضاشده تبدیل می‌کند و با USB روی آیفون نصب می‌کند. قید: دانلود یک‌باره Xcode.xip برای SDK لازم است؛ ویندوز یعنی WSL + USBIPD، نه نیتیو؛ اپ با Apple ID رایگان بعد از ۷ روز منقضی می‌شود؛ بدون App Store. |
| [lichess-org/lila](https://github.com/lichess-org/lila) ✓ | ۱۹٬۰۱۴ (۲۴ نوامبر ۲۰۲۶) | AGPL-3.0 | سرور شطرنج lichess.org — مرجع معماری بازی چندنفره زنده (وب‌سوکت، حالت نوبت، تطبیق بازیکن) برای بک‌اند Go منچ. از لیست «۹۹ پروژه» @sarveshthakur.ai. |

---

## ۹. تولید ویدیوی AI با API — خلاف جهت کد-محور، فقط اگر تبلیغ لازم شد

| ریپو | ستاره (تاریخ بررسی) | لایسنس | چیست |
|---|---|---|---|
| [anil-matcha/Open-Generative-AI](https://github.com/anil-matcha/Open-Generative-AI) ✓ | ۳۶٬۲۲۲ (۲۵ نوامبر ۲۰۲۶) | MIT | استودیوی متن‌باز ۸۰۰+ مدل؛ تولید پولی است (MuAPI، pay-as-you-go)؛ «بدون فیلتر محتوا». عدد «~۳۲ هزار ستاره» در ریل‌ها مال همین ریپو است. از ریل «۸ ابزار متن‌باز» @navidamirnejat هم تأیید شد (جایگزین Higgsfield). |
| [Autom8AI/Open-Higgsfield-AI](https://github.com/Autom8AI/Open-Higgsfield-AI) ✓ | ۲٬۸۵۸ | ⚠ هیچ لایسنسی ثبت نشده (README ادعای MIT می‌کند) | فورک ریپوی بالایی؛ برای استفاده تجاری به anil-matcha تکیه کن، نه این. |
| [wide-trace/open-higgsfield](https://github.com/wide-trace/open-higgsfield) ✓ | ۵٬۷۲۷ | ⚠ لایسنس ندارد | به API پولی خود Higgsfield وصل می‌شود؛ آخرین کامیت ۱۷ سپتامبر ۲۰۲۶. |

---

## ۱۰. سخت‌افزار و AI لوکال

| ریپو | ستاره (تاریخ بررسی) | لایسنس | چیست |
|---|---|---|---|
| [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock) ✓ | ۲۰٬۵۴۰ (۲۰ نوامبر) | GPL-2.0 | قفل نصف‌سرعت تنسور کورهای GeForce را موقع بوت برمی‌دارد: FP16/BF16/TF32 با انباشت FP32 تا ۲ برابر؛ در کار واقعی پیش‌پردازش LLM ‏+۲۵–۵۵٪، فاین‌تیون ‏+۲۵–۵۰٪، ساخت عکس ‏+۳۰–۵۵٪. RTX 30 پایدار، RTX 20/40 تجربی، RTX 50 پشتیبانی نمی‌شود. **فقط لینوکس** — برای ویندوز (که تو داری) مستقیم به کار نمی‌آید؛ و برای مدل‌های کوانتایز Ollama فقط ۰ تا ۱۵٪ سود دارد. قید: دور زدن محدودیت vendor — ریسک EULA/گارانتی. |
| [MiniMax-AI/MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3) ✓ | — (۲۱ نوامبر) | MiniMax H3 Community License | مدل ویدیوساز MiniMax H3 (Hailuo 03) — وزن‌های باز از ۳ اوت ۲۰۲۶؛ ویدیو + صدای استریو هم‌زمان، کلیپ ۴–۱۵ ثانیه‌ای، ۲۴ فریم، ضلع کوتاه ۷۶۸ پیکسل (2K فقط ابری)؛ حالت Ref2VA با تا ۹ تصویر مرجع برای ثبات شخصیت بین شات‌ها — مناسب بازسازی ویدیوی Medtoon. ComfyUI از 0.30.0 داخلی؛ کوانت GGUF از ۱۱٫۴ گیگابایت؛ کارت ۸ گیگابایتی ≈ ۹–۱۰ دقیقه برای هر کلیپ ۵ ثانیه‌ای، کف عملی ۱۲ گیگابایت + ۳۲ گیگ رم. لایسنس: تجاری آزاد زیر ۲۰ میلیون دلار؛ آمریکا/اتحادیه اروپا/بریتانیا/کره مستثنی‌اند، ایران نیست. وزن‌ها در Hugging Face: MiniMaxAI/MiniMax-H3. دیالوگ فارسی در ۱۱ زبان پایدار نیست. |
| [MiniMax-AI/awesome-minimax-h3-integration](https://github.com/MiniMax-AI/awesome-minimax-h3-integration) ✓ | — (۲۱ نوامبر) | — | کاتالوگ رسمی کامیونیتی H3 (نگهداری MiniMax): دیستیل‌های چندمرحله‌ای (FastH3، Sol-H3)، کوانت‌ها، نودهای ComfyUI و مسیرهای اجرای لوکال روی ۸ تا ۲۴ گیگابایت VRAM. |
| [impacifist/Windows-GPU-UNLOCK](https://github.com/impacifist/Windows-GPU-UNLOCK) ⚠ | — | — | پورت ویندوزی ثالثِ gpu-unlock؛ تجربی، فقط ترکیب‌های خاص GPU و مادربرد. بررسی نشده — خود سازنده اصلی درباره اینستالرهای ویندوزی هشدار می‌دهد. |

## ۱۱. دایجست هفتگی Antigravity — فهرست جداگانه، اینجا تکرار نشده

دایجست‌های هفتگی (۷ و ۱۴ نوامبر) در مجموع **~۱۱۰ ابزار تاییدشده** دارند — وب‌دیزاین، مدل‌سازی سه‌بعدی، ویدیو/صدا، ورک‌فلو و اتوماسیون — که بیشترشان ابزار عمومی‌اند، نه حوزه تو. فایل‌هایشان اینجاست:

- `~/workspace/your_files/antigravity-digest/2026-11-07-*.md`
- `~/workspace/your_files/antigravity-digest/2026-11-14-*.md`

در کل فایل‌های کاری‌ات **۳۶۵ ریپوی یکتا** اسم برده شده (بیشترشان از همین دایجست‌ها)؛ آن‌هایی که به حوزه‌ات مربوط‌اند، در بخش‌های ۱ تا ۱۰ و ۱۲ بالا آمده‌اند. اگر خواستی، همان ۱۱۰ ابزار دایجست را هم می‌توانم با همین فرمت طبقه‌بندی کنم.

---

## ۱۲. مدل‌سازی سه‌بعدی و فوتوگرامتری

| ریپو | ستاره (تاریخ بررسی) | لایسنس | چیست |
|---|---|---|---|
| [cdcseacave/openMVS](https://github.com/cdcseacave/openMVS) ✓ | ۴٬۱۹۹ (۲۰ نوامبر) | AGPL-3.0 | کتابخانه متن‌باز Multi-View Stereo: از موقعیت دوربین + ابر نقطه پراکنده، ابر متراکم ← مش ← تصفیه ← بافت می‌سازد. بالغ (از ۲۰۱۵)، ویندوز پشتیبانی می‌شود (باینری CI). قید: به‌تنهایی از عکس خام مدل نمی‌سازد — مرحله SfM (OpenMVG/COLMAP) قبلش لازم است؛ AGPL-3.0 برای سرویس شبکه‌ای کپی‌لفت دارد. ربط: ساخت است از اشیا/محیط واقعی برای پروژه شبیه‌سازی Unreal. |
| [alicevision/meshroom](https://github.com/alicevision/meshroom) ✓ | — | MPL-2.0 | جایگزین راحت‌تر برای شروع: اپ دسکتاپ رایگان با رابط نودی که کل زنجیره فوتوگرامتری (SfM + MVS) را از عکس خام انجام می‌دهد؛ اینستالر ویندوز (نسخه 2025.1.0)، خروجی OBJ/PLY برای Blender و Unreal. قید: مرحله متراکم به GPU انویدیا با CUDA نیاز دارد. |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) ✓ | ۴٬۴۶۷ (۲۰ نوامبر) | MIT | ۹۴ اسکیل تخصصی بلندر برای ایجنت‌های کدنویسی (Cursor، Claude Code، Kiro، Codex) با اجرای مستقیم داخل بلندر از طریق MCP — از بلاک‌اوت تا خروجی موتور (Unreal/Unity/Godot). اسکیل blender-director درخواست را به زنجیره اسکیل‌ها می‌فرستد؛ «مطابقت با تصویر مرجع» هم دارد. قید: Antigravity در فهرست نیست (نصب تست‌نشده)؛ مارکت‌پلیس Anthropic در دست بررسی؛ بلندر + افزونه BlenderMCP + uv لازم است. ربط مستقیم: خط لوله بلندر ← Unreal برای پروژه شبیه‌سازی. |
| [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) ✓ | ۳۷٬۵۱۰ (۶ دسامبر) | GPL-3.0 | MCP سرور + افزونه بلندر؛ هر LLM بلندر را کنترل می‌کند: ساخت/تغییر آبجکت، متریال، رندر، اجرای پایتون بلندر، تأیید بصری کار خودش (چند زاویه، وایرفریم، رندر). **Antigravity صریحاً در فهرست کلاینت‌های پشتیبانی‌شده است.** ویندوز: نصب یک‌خطی PowerShell؛ بلندر ۳٫۰+، پایتون ۳٫۱۰+، uv. قید: قابلیت‌های مولد (Meshy، Tripo، Hunyuan3D، Rodin، Nano Banana، ویدیوی MiniMax H3) یا کلید API پولی خودت را می‌خواهد یا tier پولی Premium؛ بخش telemetry دارد. ربط مستقیم: خط لوله Antigravity + Blender برای پروژه شبیه‌سازی Unreal. |
| [shefq/blendrelay-mcp](https://github.com/shefq/blendrelay-mcp) ✓ | ۷۴ (۶ دسامبر) | MIT | MCP سرور لوکال‌فرست بلندر: مدل‌سازی با پرامپت، تغییر مش در Edit Mode، تصویر مرجع، اسکچ در ویوپورت و target box، چک‌پوینت خودکار صحنه. ویندوز: بله؛ بلندر ۴٫۵+، پایتون ۳٫۱۱+، و یک CLI ایجنت با اشتراک پولی (Codex، Claude Code، Antigravity CLI، OpenCode). قید: «لوکال‌فرست» یعنی داده لوکال می‌ماند، نه رایگان؛ خیلی جوان (سپتامبر ۲۰۲۶، ۷۴ ستاره)؛ فهرست مدل‌های روی اسلاید پست (GPT-5 و...) در README نیست. |
| [microsoft/TRELLIS.2](https://github.com/microsoft/TRELLIS.2) ✗ | ۱۳٬۴۵۸ (۶ دسامبر) | MIT | مدل ۴ میلیارد پارامتری عکس→سه‌بعدی با متریال کامل PBR (رنگ پایه، زبری، فلزی، شفافیت) و توپولوژی دلخواه. ✗ روی لپ‌تاپ تو اجرا نمی‌شود: README صریحاً «فقط لینوکس تست شده» و «حداقل ۲۴ گیگ VRAM» می‌گوید (تأییدشده روی A100/H100)؛ زمان‌های روی اسلاید (۳ ثانیه) روی H100 است. مسیر واقعی: دمو HF Space / کلاد. |
| [Tencent-Hunyuan/Hunyuan3D-2](https://github.com/Tencent-Hunyuan/Hunyuan3D-2) ⚠️ | ۱۵٬۶۸۵ (۶ دسامبر) | لایسنس اختصاصی تنسنت (نه متن‌باز OSI) | سیستم دو مرحله‌ای عکس→سه‌بعدی: مدل شکل + مدل بافت، افزونه بلندر، اپ Gradio. شکل به‌تنهایی ~۶ گیگ VRAM (روی کارت ۸ گیگی جا می‌شود)؛ شکل+بافت ۱۶ گیگ می‌خواهد. ویندوز: بله، حالت low_vram و مدل سبک 2mini دارد. قید: لایسنس Community تنسنت — تجاری رایگان تا ۱ میلیون کاربر فعال ماهانه، اتحادیه اروپا/بریتانیا/کره جنوبی مستثنی (ایران مستثنی نیست)، خروجی را نمی‌شود برای آموزش مدل دیگر استفاده کرد؛ text-to-3D فقط در نسخه هاست‌شده Studio است، نه کد لوکال. |
| [VAST-AI-Research/TripoSR](https://github.com/VAST-AI-Research/TripoSR) ✓ | ۷٬۵۹۱ (۶ دسامبر) | MIT | بازسازی سریع سه‌بعدی از یک عکس (LRM، ساخت Tripo AI + Stability AI). بهترین گزینه عکس→سه‌بعدی برای لپ‌تاپ تو: اجرای پیش‌فرض ~۶ گیگ VRAM؛ اپ Gradio دارد. قید: «کمتر از ۰٫۵ ثانیه» روی A100 است، روی RTX 4070 چند ثانیه طول می‌کشد. |
| [VAST-AI-Research/ShaderAgent](https://github.com/VAST-AI-Research/ShaderAgent) ⚠️ | ۱۰۳ (۶ دسامبر) | MIT (کد) / وزن‌ها غیرتجاری | ساخت متریال پروسیجرال در بلندر با ایجنت: عکس مرجع → گراف نود قابل‌ویرایش، با رندر Cycles و امتیازدهنده/منتقد VLM؛ MCP سرور هم دارد. قید: کلید API پولی مدل بینایی لازم دارد (پیش‌فرض OpenAI) و هر اجرا هزینه توکن دارد؛ وزن‌های MatScorer فقط پژوهشی/غیرتجاری‌اند؛ ورودی اصلی عکس مرجع است، نه متن (برخلاف اسلاید)؛ خیلی جوان (سپتامبر ۲۰۲۶، ۱۰۳ ستاره)؛ VRAM امتیازدهنده ۸ میلیاردی روی ۸ گیگ تأییدنشده. |
| [nerfstudio-project/nerfstudio](https://github.com/nerfstudio-project/nerfstudio) ⚠️ | ۱۲٬۳۱۰ (۶ دسامبر) | Apache-2.0 | فریم‌ورک NeRF و Gaussian splatting: از عکس/ویدیوی یک مکان، صحنه سه‌بعدی قابل‌جستجو می‌سازد، با وب‌ویور و خروجی ابر نقطه. قید: نصب رسمی لینوکس‌محور است؛ ویندوز native تأییدنشده — روی ویندوز با WSL2؛ به CUDA و tiny-cuda-nn نیاز دارد؛ ژست دوربین با COLMAP (CPU، کند) یا اپ موبایل (Polycam/KIRI)؛ صحنه‌های کوچک معمولاً روی کارت ۸ گیگی تمرین می‌شوند ولی کند.

---

## سه‌تای اول برای تو (اگر فقط سه‌تا را باز کنی)

1. **[K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)** — مستقیم‌ترین ربط به پروژه‌های بیوانفورماتیک و کشف داروت؛ ولی فقط زیرمجموعه مربوط را نصب کن.
2. **[google-research/paper-orchestra](https://github.com/google-research/paper-orchestra)** — الگوی ارجاع تاییدشده برای نوشتن مرور HFpEF.
3. **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** — فیگورهای مکانیسم دارو و شبکه MDD برای پورتفولیو.
