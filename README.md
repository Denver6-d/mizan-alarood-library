# مكتبة الدواوين — بيانات تطبيق «ميزان العروض»

نصوص دواوين الشعر العربي لشعراء تُوفّوا قبل سنة ١٩٠٠م، وشروح بعضها لشُرّاح تُوفّوا قبل ١٩٠٠م أيضاً، في صورة حزم يقرؤها تطبيق «ميزان العروض». المكتبة للقراءة: لا تحليل فيها لأوزان الدواوين.

## المصادر

- **ويكي مصدر العربية** (CC BY-SA 4.0): الصفحات التي تذكر مصدرها والكتب المصحَّحة على صورها الممسوحة. لا يُؤخذ شيء من الصفحات المنقولة من موقع adab.com.
- **OpenITI**، الإصدار 2025.1.9 (CC BY-NC-SA 4.0، لغير الأغراض التجارية): الدواوين وشروحها.

التطبيق مجاني: لا إعلانات فيه ولا يُباع فيه شيء، كما يشترط ترخيص OpenITI.

## الحزم

كل حزمة قاعدة SQLite مضغوطة بـ gzip:

- **حزمة الديوان**: القصائد والأبيات بشطريها كما كُتبت حروفاً وحركات، مع فهرس بحث FTS5 على النص المشكول وعلى نسخة بلا حركات، ومع مصدر كل قصيدة (الصفحة أو الملف، والمراجعة أو الإصدار).
- **حزمة الشرح**: شرح كل بيت مربوطاً برقم البيت في حزمة الديوان.

الحزم منشورة في إصدارات هذا المستودع. يذكر [PACKS.md](PACKS.md) كل حزمة بترخيصها وحجمها وبصمة sha256 للتحقق من التنزيل، و`packs.json` الشيء نفسه للبرامج. التراخيص في [NOTICE.txt](NOTICE.txt).

## كيف بُنيت

نُزّلت ملفات الدواوين والشروح وحدها من إصدار OpenITI، وصفحات ويكي مصدر عبر واجهة MediaWiki البرمجية. قُسّمت النصوص إلى قصائد وأبيات وأشطر، وحُذفت منها الحواشي التحريرية (أرقام الصفحات والأبيات، وعناوين البحور التي وضعها المحققون، والحواشي السفلية)، وحُذف المكرر بين المصادر مع إبقاء النسخة الأكثر تشكيلاً. في الشروح يُعدّ البيت من شعر الشاعر إذا وافق قافية القصيدة ولم يُقدَّم على أنه لغيره، وتبقى الشواهد داخل نص الشرح.

---

# The poetry library: data for the Mizan al-Arood app

Diwans of Arabic poets who died before 1900, and commentaries on some of them by commentators who died before 1900, as packs the Mizan al-Arood app reads. The library is for reading; nothing here analyses the meters of the diwans.

## Sources

- **Arabic Wikisource** (CC BY-SA 4.0): pages that name their source, and books proofread against their scans. Nothing is taken from the pages copied from adab.com.
- **OpenITI**, release 2025.1.9 (CC BY-NC-SA 4.0, non-commercial): diwans and their commentaries.

The app is free: no advertising and nothing for sale, as OpenITI's licence requires.

## Packs

Each pack is a gzipped SQLite database:

- **A diwan pack**: the poems and their verses, each half as written, letters and marks, with an FTS5 index over the text as written and over a copy without marks, and the source of each poem (page or file, revision or version).
- **A commentary pack**: the commentary of each verse, keyed to the verse's id in the diwan pack.

The packs are published as assets of this repository's releases. [PACKS.md](PACKS.md) lists every pack with its licence, size and sha256 (to check a download); `packs.json` holds the same for programs. Licences: [NOTICE.txt](NOTICE.txt).

## How they are built

Only the files of the diwans and commentaries are downloaded from the OpenITI release, and the Wikisource pages through the MediaWiki API. The texts are parsed into poems, verses and halves; editorial matter is dropped (page and verse numbers, the editors' meter labels, footnotes); duplicates across sources are removed, the better-marked copy kept. In a commentary, a verse is taken as the poet's when it rhymes with the poem and is not introduced as someone else's; verses quoted as evidence stay in the commentary.
