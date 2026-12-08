<html>
<body>
<!--StartFragment--><h1 class="mt-6 mb-2 font-semibold text-3xl"><span style="white-space: pre-wrap;">📖 أساسيات Rust</span></h1><p><br></p><p><span style="white-space: pre-wrap;">في هذه الصفحة ستتعلم أساسيات Rust من الصفر: المتغيرات، الأنواع، الدوال، الشروط، الحلقات، والقوائم. بدون هذه الأساسيات لن تفهم أي صفحة أخرى.</span></p><p><br></p><p><span style="white-space: pre-wrap;">إذا كنت جديداً تماماً على Rust، ابدأ من هنا، ولا تنتقل للصفحة التالية حتى تفهم كل مثال هنا وتجربه بنفسك.</span></p><p><br></p><blockquote class="border-muted-foreground/30 text-muted-foreground my-4 border-s-4 ps-4 italic"><b><strong class="markdown-rich-editor-text-bold" style="white-space: pre-wrap;">روابط سريعة:</strong></b><span style="white-space: pre-wrap;"> </span><a href="https://github.com/khalidaitSahall/rust/wiki/Home" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">🏠 الرئيسية</span></a><span style="white-space: pre-wrap;"> • </span><a href="https://github.com/khalidaitSahall/rust/wiki/Asasiyat-Rust" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">📖 الأساسيات</span></a><span style="white-space: pre-wrap;"> • </span><a href="https://github.com/khalidaitSahall/rust/wiki/Ownership-and-Borrowing" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">🧠 الملكية</span></a><span style="white-space: pre-wrap;"> • </span><a href="https://github.com/khalidaitSahall/rust/wiki/Structs-and-Enums" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">🏗 Structs</span></a><span style="white-space: pre-wrap;"> • </span><a href="https://github.com/khalidaitSahall/rust/wiki/Traits-and-Generics" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">🎭 Traits</span></a><span style="white-space: pre-wrap;"> • </span><a href="https://github.com/khalidaitSahall/rust/wiki/Error-Handling" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">⚠ الأخطاء</span></a><span style="white-space: pre-wrap;"> • </span><a href="https://github.com/khalidaitSahall/rust/wiki/Concurrency" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">⚡ Concurrency</span></a><span style="white-space: pre-wrap;"> • </span><a href="https://github.com/khalidaitSahall/rust/wiki/FAQ" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">❓ FAQ</span></a></blockquote><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">1. أول برنامج</span></h2><p><br></p><p><span style="white-space: pre-wrap;">كل برنامج Rust يبدأ من دالة </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">main</span></code><span style="white-space: pre-wrap;">. هي نقطة البداية التي ينفذها الكمبيوتر أولاً.</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    println!("مرحباً يا Rust!");
}</span></pre><p><br></p><p><span style="white-space: pre-wrap;">جرب أن تغير النص داخل </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">println!</span></code><span style="white-space: pre-wrap;">، ثم شغّل البرنامج مرة أخرى. ستلاحظ أن التغيير يظهر فوراً.</span></p><p><br></p><blockquote class="border-muted-foreground/30 text-muted-foreground my-4 border-s-4 ps-4 italic"><b><strong class="markdown-rich-editor-text-bold" style="white-space: pre-wrap;">ملاحظة مهمة:</strong></b><span style="white-space: pre-wrap;"> </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">println!</span></code><span style="white-space: pre-wrap;"> تنتهي بعلامة </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">!</span></code><span style="white-space: pre-wrap;"> لأنها ماكرو، وليست دالة عادية. لا تنسَ هذه العلامة، وإلا سيعطيك المترجم خطأ.</span></blockquote><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">2. المتغيرات — </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">let</span></code><span style="white-space: pre-wrap;"> و </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">mut</span></code></h2><p><br></p><p><span style="white-space: pre-wrap;">المتغير في Rust ثابت بشكل افتراضي. يعني لا يمكنك تغييره بعد تعريفه، إلا إذا قلت بوضوح أنه قابل للتغيير باستعمال </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">mut</span></code><span style="white-space: pre-wrap;">.</span></p><p><br></p><p><span style="white-space: pre-wrap;">هذا ليس تعقيداً، بل حماية: عندما تقرأ كوداً وترى متغيراً بدون </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">mut</span></code><span style="white-space: pre-wrap;">، تعرف أنه لن يتغير أبداً.</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    let x = 5;
    println!("x = {x}");
    // x = 6; // ❌ خطأ: x ليس mut

    let mut y = 5;
    y = 6; // ✅ صحيح لأن y متغير
    println!("y = {y}");
}</span></pre><p><br></p><h3 class="mt-6 mb-2 font-semibold text-xl"><span style="white-space: pre-wrap;">إعادة التعريف (Shadowing)</span></h3><p><br></p><p><span style="white-space: pre-wrap;">يمكنك تعريف نفس الاسم مرة أخرى بنوع جديد. هذا يسمى Shadowing، وهو مختلف عن التغيير بـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">mut</span></code><span style="white-space: pre-wrap;">.</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    let x = 5;
    let x = x + 1; // x جديد بقيمة 6
    println!("{x}"); // 6

    let x = "مرحباً"; // x جديد بنوع مختلف تماماً
    println!("{x}");
}</span></pre><p><br></p><blockquote class="border-muted-foreground/30 text-muted-foreground my-4 border-s-4 ps-4 italic"><b><strong class="markdown-rich-editor-text-bold" style="white-space: pre-wrap;">قاعدة ذهبية:</strong></b><span style="white-space: pre-wrap;"> استعمل </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">let</span></code><span style="white-space: pre-wrap;"> دائماً في البداية. أضف </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">mut</span></code><span style="white-space: pre-wrap;"> فقط عندما تحتاج فعلاً أن تغير القيمة. الكود الذي يغير قليلاً أسهل في الفهم وأقل أخطاء.</span></blockquote><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">3. الأنواع الأساسية</span></h2><p><br></p><p><span style="white-space: pre-wrap;">Rust لغة ذات أنواع صارمة. كل قيمة لها نوع واضح، والمترجم يتحقق منه قبل التشغيل.</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    // أعداد صحيحة
    let age: i32 = 25;
    let year: u32 = 2026;
    println!("العمر: {age}، السنة: {year}");

    // أعداد عشرية
    let price: f64 = 99.99;
    println!("السعر: {price}");

    // صحيح أو خطأ
    let is_student: bool = true;
    println!("طالب؟ {is_student}");

    // حرف واحد
    let letter: char = 'أ';
    println!("الحرف: {letter}");
}</span></pre><p><br></p><h3 class="mt-6 mb-2 font-semibold text-xl"><span style="white-space: pre-wrap;">جدول الأنواع الأكثر استعمالاً</span></h3><p><br></p>
النوع | ماذا يمثل؟ | مثال
-- | -- | --
i32 | عدد صحيح قد يكون سالباً | -5 ، 10
u32 | عدد صحيح موجب فقط | 0 ، 25
f64 | عدد عشري | 3.14 ، 99.99
bool | صحيح أو خطأ | true ، false
char | حرف واحد | 'a' ، 'أ'
String | نص كامل | "مرحباً"

<p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    // ❌ خطأ شائع: نسيان mut
    // let x = 5;
    // x = 6;

    // ✅ صحيح
    let mut x = 5;
    x = 6;
    println!("{x}");

    // ❌ خطأ شائع: ; بعد القيمة المعادة
    // fn bad() -&gt; i32 { 5; }

    // ✅ صحيح: بدون ;
    let y = good();
    println!("{y}");
}

fn good() -&gt; i32 {
    5
}</span></pre><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">12. الخطوة التالية</span></h2><p><br></p><p><span style="white-space: pre-wrap;">بعد إتقان الأساسيات، انتقل إلى:</span></p><p><br></p><ul class="list-inside whitespace-normal [li_&amp;]:ps-6 list-disc"><li value="1" class="py-1 [&amp;&gt;p]:inline"><a href="https://github.com/khalidaitSahall/rust/wiki/Ownership-and-Borrowing" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">🧠 الملكية والاستعارة</span></a></li><li value="2" class="py-1 [&amp;&gt;p]:inline"><a href="https://github.com/khalidaitSahall/rust/wiki/Structs-and-Enums" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">🏗 Structs و Enums</span></a></li><li value="3" class="py-1 [&amp;&gt;p]:inline"><a href="https://github.com/khalidaitSahall/rust/wiki/Traits-and-Generics" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">🎭 Traits و Generics</span></a></li><li value="4" class="py-1 [&amp;&gt;p]:inline"><a href="https://github.com/khalidaitSahall/rust/wiki/Error-Handling" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">⚠ إدارة الأخطاء</span></a></li><li value="5" class="py-1 [&amp;&gt;p]:inline"><a href="https://github.com/khalidaitSahall/rust/wiki/Concurrency" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">⚡ Concurrency</span></a></li><li value="6" class="py-1 [&amp;&gt;p]:inline"><a href="https://github.com/khalidaitSahall/rust/wiki/FAQ" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">❓ الأسئلة الشائعة</span></a></li></ul><p><br></p><hr><p><br></p><p><a href="https://github.com/khalidaitSahall/rust/wiki/Home" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">⬅ العودة للرئيسية</span></a></p><p><br></p><!--EndFragment-->
</body>
</html>📖 أساسيات Rust

في هذه الصفحة ستتعلم أساسيات Rust من الصفر: المتغيرات، الأنواع، الدوال، الشروط، الحلقات، والقوائم. بدون هذه الأساسيات لن تفهم أي صفحة أخرى.

إذا كنت جديداً تماماً على Rust، ابدأ من هنا، ولا تنتقل للصفحة التالية حتى تفهم كل مثال هنا وتجربه بنفسك.

روابط سريعة: [🏠 الرئيسية](https://github.com/khalidaitSahall/rust/wiki/Home) • [📖 الأساسيات](https://github.com/khalidaitSahall/rust/wiki/Asasiyat-Rust) • [🧠 الملكية](https://github.com/khalidaitSahall/rust/wiki/Ownership-and-Borrowing) • [🏗 Structs](https://github.com/khalidaitSahall/rust/wiki/Structs-and-Enums) • [🎭 Traits](https://github.com/khalidaitSahall/rust/wiki/Traits-and-Generics) • [⚠ الأخطاء](https://github.com/khalidaitSahall/rust/wiki/Error-Handling) • [⚡ Concurrency](https://github.com/khalidaitSahall/rust/wiki/Concurrency) • [❓ FAQ](https://github.com/khalidaitSahall/rust/wiki/FAQ)



1. أول برنامج

كل برنامج Rust يبدأ من دالة main. هي نقطة البداية التي ينفذها الكمبيوتر أولاً.

fn main() {
    println!("مرحباً يا Rust!");
}

جرب أن تغير النص داخل println!، ثم شغّل البرنامج مرة أخرى. ستلاحظ أن التغيير يظهر فوراً.

ملاحظة مهمة: println! تنتهي بعلامة ! لأنها ماكرو، وليست دالة عادية. لا تنسَ هذه العلامة، وإلا سيعطيك المترجم خطأ.



2. المتغيرات — let و mut

المتغير في Rust ثابت بشكل افتراضي. يعني لا يمكنك تغييره بعد تعريفه، إلا إذا قلت بوضوح أنه قابل للتغيير باستعمال mut.

هذا ليس تعقيداً، بل حماية: عندما تقرأ كوداً وترى متغيراً بدون mut، تعرف أنه لن يتغير أبداً.

fn main() {
    let x = 5;
    println!("x = {x}");
    // x = 6; // ❌ خطأ: x ليس mut

    let mut y = 5;
    y = 6; // ✅ صحيح لأن y متغير
    println!("y = {y}");
}

إعادة التعريف (Shadowing)

يمكنك تعريف نفس الاسم مرة أخرى بنوع جديد. هذا يسمى Shadowing، وهو مختلف عن التغيير بـ mut.

fn main() {
    let x = 5;
    let x = x + 1; // x جديد بقيمة 6
    println!("{x}"); // 6

    let x = "مرحباً"; // x جديد بنوع مختلف تماماً
    println!("{x}");
}

قاعدة ذهبية: استعمل let دائماً في البداية. أضف mut فقط عندما تحتاج فعلاً أن تغير القيمة. الكود الذي يغير قليلاً أسهل في الفهم وأقل أخطاء.



3. الأنواع الأساسية

Rust لغة ذات أنواع صارمة. كل قيمة لها نوع واضح، والمترجم يتحقق منه قبل التشغيل.

fn main() {
    // أعداد صحيحة
    let age: i32 = 25;
    let year: u32 = 2026;
    println!("العمر: {age}، السنة: {year}");

    // أعداد عشرية
    let price: f64 = 99.99;
    println!("السعر: {price}");

    // صحيح أو خطأ
    let is_student: bool = true;
    println!("طالب؟ {is_student}");

    // حرف واحد
    let letter: char = 'أ';
    println!("الحرف: {letter}");
}

جدول الأنواع الأكثر استعمالاً

النوع
ماذا يمثل؟
مثال
i32
عدد صحيح قد يكون سالباً
-5 ، 10
u32
عدد صحيح موجب فقط
0 ، 25
f64
عدد عشري
3.14 ، 99.99
bool
صحيح أو خطأ
true ، false
char
حرف واحد
'a' ، 'أ'
String
نص كامل
"مرحباً"

fn main() {
    // Rust يستنتج النوع تلقائياً في أغلب الحالات
    let x = 5; // يستنتج أنه i32
    let y = 3.14; // يستنتج أنه f64
    println!("{x} {y}");

    // لكن يمكنك كتابة النوع بوضوح عندما تريد
    let z: i32 = 10;
    println!("{z}");
}



4. النصوص — String و &str

في Rust هناك نوعان للنصوص، وهذا يربك المبتدئين في البداية، لكن الفرق بسيط:

String تملكها، يمكنك تغييرها.
&str نظرة فقط، لا تملكها، تستعمل للقراءة.

fn main() {
    // String: تملكها وتغيرها
    let mut s1 = String::from("مرحباً");
    s1.push_str(" يا صديقي");
    println!("{s1}");

    // &str: نظرة فقط
    let s2: &str = "مرحباً";
    println!("{s2}");
}

قاعدة مهمة: عندما تكتب دالة تقرأ نصاً فقط، اجعلها تقبل &str. بهذا تقبل النوعين معاً.

fn main() {
    let a = String::from("khalid");
    let b: &str = "khalid";
    greet(&a);
    greet(b);
}

fn greet(name: &str) {
    println!("مرحباً {name}");
}



5. الدوال (Functions)

الدالة هي قطعة كود لها اسم، تأخذ مدخلات، وتعيد نتيجة. تساعدك على عدم تكرار نفس الكود.

fn main() {
    let result = add(3, 4);
    println!("النتيجة: {result}"); // 7

    greet("khalid");
}

fn add(a: i32, b: i32) -> i32 {
    a + b // بدون ; لأنها القيمة المعادة
}

fn greet(name: &str) {
    println!("مرحباً {name}");
}

القيمة المعادة بدون return

في Rust، آخر تعبير في الدالة بدون ; هو القيمة المعادة. هذا مختلف عن لغات أخرى، لكنه يجعل الكود أقصر.

fn main() {
    let x = double(5);
    println!("{x}"); // 10
}

fn double(n: i32) -> i32 {
    n * 2 // ✅ بدون ; ، هذه هي النتيجة
}

fn double_wrong(n: i32) -> i32 {
    // n * 2; // ❌ مع ; ، تصبح جملة وليست قيمة معادة
    n * 2
}

قاعدة ذهبية: إذا نسيت القيمة المعادة، ستضع ; بالخطأ. تذكر: ; تعني "انتهت الجملة"، وبدونها تعني "هذه هي النتيجة".



6. الشروط — if و else

الشروط تسمح للبرنامج أن يختار طريقاً حسب القيمة.

fn main() {
    let age = 20;

    if age >= 18 {
        println!("بالغ");
    } else {
        println!("قاصر");
    }
}

if كتعبير يعيد قيمة

في Rust، if يمكن أن يعيد قيمة، مثل الدالة. هذا يجعل الكود أقصر وأنظف.

fn main() {
    let age = 20;
    let status = if age >= 18 { "بالغ" } else { "قاصر" };
    println!("{status}");

    let score = 85;
    let grade = if score >= 90 {
        "ممتاز"
    } else if score >= 70 {
        "جيد جداً"
    } else {
        "يحتاج تحسين"
    };
    println!("{grade}");
}



7. الحلقات — loop و while و for

الحلقة تكرر الكود أكثر من مرة. في Rust هناك ثلاث حلقات أساسية، لكل واحدة استعمالها.

fn main() {
    // loop: تكرار بلا نهاية حتى تقول break
    let mut count = 0;
    loop {
        count += 1;
        if count == 3 {
            break;
        }
    }
    println!("loop انتهى عند {count}");

    // while: تكرار ما دام الشرط صحيحاً
    let mut n = 0;
    while n < 3 {
        println!("while: {n}");
        n += 1;
    }

    // for: تكرار على مجموعة، وهي الأكثر استعمالاً
    for i in 1..4 {
        println!("for: {i}");
    }
}

for على قائمة

هذه هي الطريقة الأكثر استعمالاً في Rust، لأنها آمنة ولا تحتاج فهرساً يدوياً.

fn main() {
    let names = vec!["khalid", "omar", "sara"];

    for name in names {
        println!("مرحباً {name}");
    }

    // مع الفهرس
    let fruits = vec!["تفاح", "موز", "برتقال"];
    for (i, fruit) in fruits.iter().enumerate() {
        println!("{i}: {fruit}");
    }
}

قاعدة مهمة: استعمل for بدل while عندما تكرر على قائمة. for لا يخطئ في الفهرس، ولا ينسى زيادة العداد.



8. القوائم — Vec

Vec هي قائمة مرنة، يمكنك إضافة عناصر وحذفها. هي أكثر نوع ستستعمله لتخزين مجموعات.

fn main() {
    // إنشاء قائمة فارغة ثم إضافة
    let mut numbers = Vec::new();
    numbers.push(1);
    numbers.push(2);
    numbers.push(3);
    println!("{numbers:?}"); // [1, 2, 3]

    // إنشاء مباشرة
    let mut names = vec!["khalid", "omar"];
    names.push("sara");
    println!("{names:?}");

    // الطول والعنصر الأول
    println!("الطول: {}", names.len());
    println!("الأول: {}", names[0]);
}

الوصول الآمن بـ get

الوصول بالفهرس [0] سينهار إذا كان الفهرس غير موجود. الوصول بـ get يعيد Option، وهو آمن.

fn main() {
    let v = vec![1, 2, 3];

    // ❌ خطر: سينهار إذا لم يوجد الفهرس
    // println!("{}", v[10]);

    // ✅ آمن: يعيد Option
    match v.get(10) {
        Some(x) => println!("وجدنا: {x}"),
        None => println!("لا يوجد عنصر في هذا الفهرس"),
    }

    match v.get(0) {
        Some(x) => println!("الأول: {x}"),
        None => println!("القائمة فارغة"),
    }
}



9. match — الاختيار بين احتمالات

match يفحص القيمة ويختار الفرع المناسب. هو أقوى من if، لأنه يجبرك على تغطية كل الاحتمالات.

fn main() {
    let day = 3;

    match day {
        1 => println!("الاثنين"),
        2 => println!("الثلاثاء"),
        3 => println!("الأربعاء"),
        _ => println!("يوم آخر"),
    }
}

match مع Option

هذا هو الاستعمال الأكثر أهمية لـ match: التعامل مع قيمة قد تكون غائبة.

fn main() {
    let v = vec![1, 2, 3];
    let first = v.get(0);

    match first {
        Some(value) => println!("القيمة موجودة: {value}"),
        None => println!("القائمة فارغة"),
    }
}

قاعدة ذهبية: match يجب أن يغطي كل الاحتمالات. إذا نسيت احتمالاً، سيخبرك المترجم. هذا يحميك من نسيان حالة مهمة.



10. مثال عملي: آلة حاسبة بسيطة

هذا المثال يجمع كل ما تعلمناه: متغيرات، دوال، شروط، و match.

fn main() {
    let a = 10;
    let b = 3;

    println!("الجمع: {}", add(a, b));
    println!("الطرح: {}", subtract(a, b));
    println!("الضرب: {}", multiply(a, b));

    match divide(a, b) {
        Some(result) => println!("القسمة: {result}"),
        None => println!("لا يمكن القسمة على صفر"),
    }

    // مثال قسمة على صفر
    match divide(a, 0) {
        Some(result) => println!("القسمة: {result}"),
        None => println!("لا يمكن القسمة على صفر"),
    }
}

fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn subtract(a: i32, b: i32) -> i32 {
    a - b
}

fn multiply(a: i32, b: i32) -> i32 {
    a * b
}

fn divide(a: i32, b: i32) -> Option<i32> {
    if b == 0 {
        None
    } else {
        Some(a / b)
    }
}

جرب أن تغير قيم a و b، وأضف عملية جديدة مثل باقي القسمة. إذا فهمت هذا المثال، فأنت فهمت الأساسيات.



11. أخطاء شائعة وكيف تصلحها

الخطأ
السبب
الحل
cannot assign twice to immutable variable
تحاول تغيير متغير بدون mut
أضف mut عند التعريف
mismatched types
نوع مختلف: String بدل &str أو i32 بدل u32
تحقق من النوع المطلوب
expected value, found ;
وضعت ; بعد القيمة المعادة
احذف ; من آخر سطر في الدالة
index out of bounds
فهرس غير موجود في القائمة
استعمل get بدل [i]
non-exhaustive patterns
match لا يغطي كل الاحتمالات
أضف فرع _ للحالات المتبقية
cannot find macro println
نسيت ! بعد println
اكتب println! مع !

fn main() {
    // ❌ خطأ شائع: نسيان mut
    // let x = 5;
    // x = 6;

    // ✅ صحيح
    let mut x = 5;
    x = 6;
    println!("{x}");

    // ❌ خطأ شائع: ; بعد القيمة المعادة
    // fn bad() -> i32 { 5; }

    // ✅ صحيح: بدون ;
    let y = good();
    println!("{y}");
}

fn good() -> i32 {
    5
}



12. الخطوة التالية

بعد إتقان الأساسيات، انتقل إلى:

[🧠 الملكية والاستعارة](https://github.com/khalidaitSahall/rust/wiki/Ownership-and-Borrowing)
[🏗 Structs و Enums](https://github.com/khalidaitSahall/rust/wiki/Structs-and-Enums)
[🎭 Traits و Generics](https://github.com/khalidaitSahall/rust/wiki/Traits-and-Generics)
[⚠ إدارة الأخطاء](https://github.com/khalidaitSahall/rust/wiki/Error-Handling)
[⚡ Concurrency](https://github.com/khalidaitSahall/rust/wiki/Concurrency)
[❓ الأسئلة الشائعة](https://github.com/khalidaitSahall/rust/wiki/FAQ)



[⬅ العودة للرئيسية](https://github.com/khalidaitSahall/rust/wiki/Home)