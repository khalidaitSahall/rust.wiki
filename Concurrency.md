<html>
<body>
<!--StartFragment--><h1 class="mt-6 mb-2 font-semibold text-3xl"><span style="white-space: pre-wrap;">⚡ Concurrency — التزامن في Rust</span></h1><p><br></p><blockquote class="border-muted-foreground/30 text-muted-foreground my-4 border-s-4 ps-4 italic"><b><strong class="markdown-rich-editor-text-bold" style="white-space: pre-wrap;">روابط سريعة:</strong></b><span style="white-space: pre-wrap;"> </span><a href="https://github.com/khalidaitSahall/rust/wiki/Home" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">🏠 الرئيسية</span></a><span style="white-space: pre-wrap;"> • </span><a href="https://github.com/khalidaitSahall/rust/wiki/Asasiyat-Rust" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">📖 الأساسيات</span></a><span style="white-space: pre-wrap;"> • </span><a href="https://github.com/khalidaitSahall/rust/wiki/Ownership-and-Borrowing" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">🧠 الملكية</span></a><span style="white-space: pre-wrap;"> • </span><a href="https://github.com/khalidaitSahall/rust/wiki/Structs-and-Enums" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">🏗 Structs</span></a><span style="white-space: pre-wrap;"> • </span><a href="https://github.com/khalidaitSahall/rust/wiki/Traits-and-Generics" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">🎭 Traits</span></a><span style="white-space: pre-wrap;"> • </span><a href="https://github.com/khalidaitSahall/rust/wiki/Error-Handling" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">⚠ الأخطاء</span></a><span style="white-space: pre-wrap;"> • </span><a href="https://github.com/khalidaitSahall/rust/wiki/Concurrency" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">⚡ Concurrency</span></a></blockquote><p><br></p><hr><p><br></p><p><span style="white-space: pre-wrap;">في هذه الصفحة ستتعرف على كيف تجعل برنامجك يعمل على أكثر من مهمة في نفس الوقت، بدون أخطاء التزامن الشهيرة التي تدمر البرامج في اللغات الأخرى.</span></p><p><br></p><p><span style="white-space: pre-wrap;">في Rust، المترجم يحميك من أخطاء التزامن وقت الترجمة، وليس بعد أن ينهار البرنامج.</span></p><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">1. ما هو التزامن؟ ولماذا نحتاجه؟</span></h2><p><br></p><p><span style="white-space: pre-wrap;">التزامن يعني أن برنامجك يقوم بأكثر من عمل في نفس الوقت. مثلاً خادم الويب يخدم مئات المستخدمين في نفس اللحظة، بدون أن ينتظر أحدهم الآخر.</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    // بدون تزامن: الأعمال تتم واحداً بعد الآخر
    println!("العمل الأول");
    println!("العمل الثاني");
    println!("العمل الثالث");
}</span></pre><p><br></p><blockquote class="border-muted-foreground/30 text-muted-foreground my-4 border-s-4 ps-4 italic"><b><strong class="markdown-rich-editor-text-bold" style="white-space: pre-wrap;">ملاحظة مهمة:</strong></b><span style="white-space: pre-wrap;"> لا تستعمل التزامن لكل شيء. التزامن له ثمن: التنسيق بين الأعمال، والتعقيد، وصعوبة التتبع. استعمله عندما يكون لديك أعمال بطيئة أو كثيرة، مثل الشبكة والملفات والخوادم.</span></blockquote><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">2. الخيوط (</span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Threads</span></code><span style="white-space: pre-wrap;">)</span></h2><p><br></p><p><span style="white-space: pre-wrap;">الخيط وحدة عمل مستقلة. يمكنك إنشاء خيوط كثيرة وتوزيع العمل عليها:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">use std::thread;
use std::time::Duration;

fn main() {
    let handle = thread::spawn(|| {
        for i in 1..5 {
            println!("من الخيط الجديد: {i}");
            thread::sleep(Duration::from_millis(200));
        }
    });

    for i in 1..3 {
        println!("من الخيط الرئيسي: {i}");
        thread::sleep(Duration::from_millis(100));
    }

    handle.join().unwrap();
    println!("انتهى كل شيء");
}</span></pre><p><br></p><blockquote class="border-muted-foreground/30 text-muted-foreground my-4 border-s-4 ps-4 italic"><b><strong class="markdown-rich-editor-text-bold" style="white-space: pre-wrap;">قاعدة ذهبية:</strong></b><span style="white-space: pre-wrap;"> يجب أن تنتظر انتهاء الخيوط بـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">join</span></code><span style="white-space: pre-wrap;"> قبل أن تنتهي الدالة الرئيسية، وإلا سيتوقف البرنامج قبل أن تنهي الخيوط عملها.</span></blockquote><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">3. </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">move</span></code><span style="white-space: pre-wrap;"> — نقل الملكية للخيط</span></h2><p><br></p><p><span style="white-space: pre-wrap;">الخيط الجديد قد يعيش أطول من الدالة التي أنشأته، لذلك لا يمكنه استعارة قيم قد تموت. الحل هو نقل الملكية إليه باستعمال </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">move</span></code><span style="white-space: pre-wrap;">:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">use std::thread;

fn main() {
    let v = vec![1, 2, 3];

    let handle = thread::spawn(move || {
        // v انتقلت ملكيتها إلى هنا، لذلك يمكن استعمالها بأمان
        println!("القائمة في الخيط: {v:?}");
    });

    handle.join().unwrap();
    // println!("{v:?}"); // ❌ خطأ: v لم تعد عندنا، انتقلت إلى الخيط
}</span></pre><p><br></p><p><span style="white-space: pre-wrap;">بدون </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">move</span></code><span style="white-space: pre-wrap;">، سيخبرك المترجم أن الخيط قد يعيش أطول من القيمة التي يستعيرها. هذه حماية، وليست إزعاجاً.</span></p><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">4. القنوات (</span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Channels</span></code><span style="white-space: pre-wrap;">) — التواصل بين الخيوط</span></h2><p><br></p><p><span style="white-space: pre-wrap;">القاعدة الذهبية في Rust هي: </span><b><strong class="markdown-rich-editor-text-bold" style="white-space: pre-wrap;">لا تشارك الذاكرة، أرسل رسائل</strong></b><span style="white-space: pre-wrap;">.</span></p><p><br></p><p><span style="white-space: pre-wrap;">القناة مثل أنبوب: خيط يرسل من جهة، وخيط آخر يستقبل من الجهة الأخرى:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        tx.send(String::from("مرحباً من الخيط")).unwrap();
    });

    let received = rx.recv().unwrap();
    println!("وصلت الرسالة: {received}");
}</span></pre><p><br></p><h3 class="mt-6 mb-2 font-semibold text-xl"><span style="white-space: pre-wrap;">إرسال رسائل كثيرة</span></h3><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        let messages = vec!["أولاً", "ثانياً", "ثالثاً"];
        for msg in messages {
            tx.send(msg).unwrap();
            thread::sleep(Duration::from_millis(300));
        }
    });

    for msg in rx {
        println!("وصل: {msg}");
    }
}</span></pre><p><br></p><h3 class="mt-6 mb-2 font-semibold text-xl"><span style="white-space: pre-wrap;">أكثر من مرسل</span></h3><p><br></p><p><span style="white-space: pre-wrap;">يمكنك نسخ المرسل </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">tx</span></code><span style="white-space: pre-wrap;"> لإنشاء مرسلين أو أكثر:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();
    let tx2 = tx.clone();

    thread::spawn(move || {
        tx.send("من الأول").unwrap();
    });

    thread::spawn(move || {
        tx2.send("من الثاني").unwrap();
    });

    for msg in rx {
        println!("{msg}");
    }
}</span></pre><p><br></p><blockquote class="border-muted-foreground/30 text-muted-foreground my-4 border-s-4 ps-4 italic"><b><strong class="markdown-rich-editor-text-bold" style="white-space: pre-wrap;">ملاحظة مهمة:</strong></b><span style="white-space: pre-wrap;"> القناة تُغلق تلقائياً عندما ينتهي كل المرسلين. لذلك حلقة </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">for msg in rx</span></code><span style="white-space: pre-wrap;"> ستنتهي وحدها عندما لا يبقى مرسل.</span></blockquote><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">5. القفل (</span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Mutex</span></code><span style="white-space: pre-wrap;">) — مشاركة قيمة بأمان</span></h2><p><br></p><p><span style="white-space: pre-wrap;">عندما تحتاج خيوطاً كثيرة أن تعدّل نفس القيمة، استعمل </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Mutex</span></code><span style="white-space: pre-wrap;">. القفل يسمح لخيط واحد فقط أن يعدّل في كل لحظة:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">use std::sync::Mutex;

fn main() {
    let counter = Mutex::new(0);

    {
        let mut num = counter.lock().unwrap();
        *num += 1;
        println!("العداد الآن: {num}");
    } // هنا يتحرر القفل تلقائياً

    println!("العداد النهائي: {}", *counter.lock().unwrap());
}</span></pre><p><br></p><blockquote class="border-muted-foreground/30 text-muted-foreground my-4 border-s-4 ps-4 italic"><b><strong class="markdown-rich-editor-text-bold" style="white-space: pre-wrap;">قاعدة ذهبية:</strong></b><span style="white-space: pre-wrap;"> اجعل مدة القفل قصيرة جداً. اقفل، عدّل، ثم حرر فوراً. القفل الطويل يجعل الخيوط الأخرى تنتظر بلا فائدة.</span></blockquote><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">6. </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Arc</span></code><span style="white-space: pre-wrap;"> — مرجع مشترك آمن بين الخيوط</span></h2><p><br></p><p><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Arc</span></code><span style="white-space: pre-wrap;"> مثل </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Rc</span></code><span style="white-space: pre-wrap;"> الذي رأيناه من قبل، لكنه آمن بين الخيوط. يجمع عادة مع </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Mutex</span></code><span style="white-space: pre-wrap;"> لحماية قيمة مشتركة:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];

    for _ in 0..10 {
        let counter = Arc::clone(&amp;counter);
        let handle = thread::spawn(move || {
            let mut num = counter.lock().unwrap();
            *num += 1;
        });
        handles.push(handle);
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("النتيجة: {}", *counter.lock().unwrap()); // 10
}</span></pre><p><br></p><h3 class="mt-6 mb-2 font-semibold text-xl"><span style="white-space: pre-wrap;">الفرق بين </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Rc</span></code><span style="white-space: pre-wrap;"> و </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Arc</span></code></h3><p><br></p>
النوع | أين يستعمل؟ | الثمن
-- | -- | --
Rc<T> | خيط واحد فقط | أسرع
Arc<T> | خيوط متعددة | أبطأ قليلاً، لكنه آمن

<p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    // ✅ صحيح: قفل قصير
    let counter = Arc::new(Mutex::new(0));
    let c = Arc::clone(&amp;counter);
    let h = thread::spawn(move || {
        let mut num = c.lock().unwrap();
        *num += 1;
    }); // القفل يتحرر هنا تلقائياً
    h.join().unwrap();
    println!("{}", *counter.lock().unwrap());

    // ✅ صحيح: نقل الملكية مع move
    let v = vec![1, 2, 3];
    let h2 = thread::spawn(move || {
        println!("{v:?}");
    });
    h2.join().unwrap();
}</span></pre><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">12. الخطوة التالية</span></h2><p><br></p><p><span style="white-space: pre-wrap;">بعد إتقان التزامن، انتقل إلى:</span></p><p><br></p><ul class="list-inside whitespace-normal [li_&amp;]:ps-6 list-disc"><li value="1" class="py-1 [&amp;&gt;p]:inline"><a href="https://github.com/khalidaitSahall/rust/wiki/Error-Handling" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">⚠ إدارة الأخطاء</span></a></li><li value="2" class="py-1 [&amp;&gt;p]:inline"><a href="https://github.com/khalidaitSahall/rust/wiki/Structs-and-Enums" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">🏗 Structs و Enums</span></a></li><li value="3" class="py-1 [&amp;&gt;p]:inline"><a href="https://github.com/khalidaitSahall/rust/wiki/Home#-الكتب-والمراجع" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">📚 الكتب والمراجع</span></a></li></ul><p><br></p><hr><p><br></p><p><a href="https://github.com/khalidaitSahall/rust/wiki/Home" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">⬅ العودة للرئيسية</span></a></p><p><br></p><!--EndFragment-->
</body>
</html>⚡ Concurrency — التزامن في Rust

روابط سريعة: [🏠 الرئيسية](https://github.com/khalidaitSahall/rust/wiki/Home) • [📖 الأساسيات](https://github.com/khalidaitSahall/rust/wiki/Asasiyat-Rust) • [🧠 الملكية](https://github.com/khalidaitSahall/rust/wiki/Ownership-and-Borrowing) • [🏗 Structs](https://github.com/khalidaitSahall/rust/wiki/Structs-and-Enums) • [🎭 Traits](https://github.com/khalidaitSahall/rust/wiki/Traits-and-Generics) • [⚠ الأخطاء](https://github.com/khalidaitSahall/rust/wiki/Error-Handling) • [⚡ Concurrency](https://github.com/khalidaitSahall/rust/wiki/Concurrency)



في هذه الصفحة ستتعرف على كيف تجعل برنامجك يعمل على أكثر من مهمة في نفس الوقت، بدون أخطاء التزامن الشهيرة التي تدمر البرامج في اللغات الأخرى.

في Rust، المترجم يحميك من أخطاء التزامن وقت الترجمة، وليس بعد أن ينهار البرنامج.



1. ما هو التزامن؟ ولماذا نحتاجه؟

التزامن يعني أن برنامجك يقوم بأكثر من عمل في نفس الوقت. مثلاً خادم الويب يخدم مئات المستخدمين في نفس اللحظة، بدون أن ينتظر أحدهم الآخر.

fn main() {
    // بدون تزامن: الأعمال تتم واحداً بعد الآخر
    println!("العمل الأول");
    println!("العمل الثاني");
    println!("العمل الثالث");
}

ملاحظة مهمة: لا تستعمل التزامن لكل شيء. التزامن له ثمن: التنسيق بين الأعمال، والتعقيد، وصعوبة التتبع. استعمله عندما يكون لديك أعمال بطيئة أو كثيرة، مثل الشبكة والملفات والخوادم.



2. الخيوط (Threads)

الخيط وحدة عمل مستقلة. يمكنك إنشاء خيوط كثيرة وتوزيع العمل عليها:

use std::thread;
use std::time::Duration;

fn main() {
    let handle = thread::spawn(|| {
        for i in 1..5 {
            println!("من الخيط الجديد: {i}");
            thread::sleep(Duration::from_millis(200));
        }
    });

    for i in 1..3 {
        println!("من الخيط الرئيسي: {i}");
        thread::sleep(Duration::from_millis(100));
    }

    handle.join().unwrap();
    println!("انتهى كل شيء");
}

قاعدة ذهبية: يجب أن تنتظر انتهاء الخيوط بـ join قبل أن تنتهي الدالة الرئيسية، وإلا سيتوقف البرنامج قبل أن تنهي الخيوط عملها.



3. move — نقل الملكية للخيط

الخيط الجديد قد يعيش أطول من الدالة التي أنشأته، لذلك لا يمكنه استعارة قيم قد تموت. الحل هو نقل الملكية إليه باستعمال move:

use std::thread;

fn main() {
    let v = vec![1, 2, 3];

    let handle = thread::spawn(move || {
        // v انتقلت ملكيتها إلى هنا، لذلك يمكن استعمالها بأمان
        println!("القائمة في الخيط: {v:?}");
    });

    handle.join().unwrap();
    // println!("{v:?}"); // ❌ خطأ: v لم تعد عندنا، انتقلت إلى الخيط
}

بدون move، سيخبرك المترجم أن الخيط قد يعيش أطول من القيمة التي يستعيرها. هذه حماية، وليست إزعاجاً.



4. القنوات (Channels) — التواصل بين الخيوط

القاعدة الذهبية في Rust هي: لا تشارك الذاكرة، أرسل رسائل.

القناة مثل أنبوب: خيط يرسل من جهة، وخيط آخر يستقبل من الجهة الأخرى:

use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        tx.send(String::from("مرحباً من الخيط")).unwrap();
    });

    let received = rx.recv().unwrap();
    println!("وصلت الرسالة: {received}");
}

إرسال رسائل كثيرة

use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        let messages = vec!["أولاً", "ثانياً", "ثالثاً"];
        for msg in messages {
            tx.send(msg).unwrap();
            thread::sleep(Duration::from_millis(300));
        }
    });

    for msg in rx {
        println!("وصل: {msg}");
    }
}

أكثر من مرسل

يمكنك نسخ المرسل tx لإنشاء مرسلين أو أكثر:

use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();
    let tx2 = tx.clone();

    thread::spawn(move || {
        tx.send("من الأول").unwrap();
    });

    thread::spawn(move || {
        tx2.send("من الثاني").unwrap();
    });

    for msg in rx {
        println!("{msg}");
    }
}

ملاحظة مهمة: القناة تُغلق تلقائياً عندما ينتهي كل المرسلين. لذلك حلقة for msg in rx ستنتهي وحدها عندما لا يبقى مرسل.



5. القفل (Mutex) — مشاركة قيمة بأمان

عندما تحتاج خيوطاً كثيرة أن تعدّل نفس القيمة، استعمل Mutex. القفل يسمح لخيط واحد فقط أن يعدّل في كل لحظة:

use std::sync::Mutex;

fn main() {
    let counter = Mutex::new(0);

    {
        let mut num = counter.lock().unwrap();
        *num += 1;
        println!("العداد الآن: {num}");
    } // هنا يتحرر القفل تلقائياً

    println!("العداد النهائي: {}", *counter.lock().unwrap());
}

قاعدة ذهبية: اجعل مدة القفل قصيرة جداً. اقفل، عدّل، ثم حرر فوراً. القفل الطويل يجعل الخيوط الأخرى تنتظر بلا فائدة.



6. Arc — مرجع مشترك آمن بين الخيوط

Arc مثل Rc الذي رأيناه من قبل، لكنه آمن بين الخيوط. يجمع عادة مع Mutex لحماية قيمة مشتركة:

use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];

    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            let mut num = counter.lock().unwrap();
            *num += 1;
        });
        handles.push(handle);
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("النتيجة: {}", *counter.lock().unwrap()); // 10
}

الفرق بين Rc و Arc

النوع
أين يستعمل؟
الثمن
Rc<T>
خيط واحد فقط
أسرع
Arc<T>
خيوط متعددة
أبطأ قليلاً، لكنه آمن

use std::rc::Rc;
use std::sync::Arc;

fn main() {
    // في خيط واحد: استعمل Rc
    let a = Rc::new(5);
    let b = Rc::clone(&a);
    println!("{} {}", a, b);

    // بين الخيوط: استعمل Arc
    let x = Arc::new(5);
    let y = Arc::clone(&x);
    println!("{} {}", x, y);
}

قاعدة مهمة: إذا حاولت إرسال Rc إلى خيط آخر، سيمنعك المترجم. هذا ليس خطأ، بل حماية. استعمل Arc بدلاً منه.



7. RwLock — قراءة كثيرة وتعديل واحد

عندما تكون القراءة أكثر من التعديل، RwLock أفضل من Mutex، لأنه يسمح بقراءات كثيرة في نفس الوقت:

use std::sync::RwLock;

fn main() {
    let data = RwLock::new(vec![1, 2, 3]);

    {
        let read = data.read().unwrap();
        println!("قراءة: {read:?}");
        println!("قراءة ثانية في نفس الوقت مسموحة");
    }

    {
        let mut write = data.write().unwrap();
        write.push(4);
        println!("بعد التعديل: {write:?}");
    }
}

الأداة
القراءة
التعديل
Mutex
خيط واحد
خيط واحد
RwLock
خيوط كثيرة
خيط واحد



8. Send و Sync — علامات الأمان

في Rust هناك علامتان يتحقق منهما المترجم تلقائياً:

Send: النوع يمكن إرساله إلى خيط آخر.
Sync: النوع يمكن مشاركته بين الخيوط بمرجع.

fn main() {
    // i32 يمكن إرساله
    send_value(5);

    // String يمكن إرسالها
    send_value(String::from("مرحباً"));
}

fn send_value<T: Send>(x: T) {
    println!("يمكن إرسال هذه القيمة إلى خيط آخر");
}

ملاحظة مهمة: لا تحتاج أن تكتب هاتين العلامتين بنفسك في أغلب الحالات. المترجم يستنتجهما تلقائياً. إذا لم يكن النوع آمناً، سيمنعك المترجم من إرساله، وهذا يحميك.



9. اللاإنتظار (Async / Await)

الخيوط ثقيلة نسبياً. عندما تنتظر عملية بطيئة مثل الشبكة، يمكنك استعمال اللاإنتظار: البرنامج ينتظر بدون أن يجمد كل شيء:

async fn fetch_data() -> String {
    // هنا ننتظر الشبكة بدون تجميد البرنامج
    String::from("بيانات من الشبكة")
}

async fn main_example() {
    let data = fetch_data().await;
    println!("{data}");
}

fn main() {
    println!("اللاإنتظار يحتاج محرك تشغيل مثل tokio");
}

مثال عملي: مهام كثيرة معاً

async fn task_a() {
    println!("المهمة أ");
}

async fn task_b() {
    println!("المهمة ب");
}

async fn run_both() {
    // يمكن تشغيل المهمتين معاً
    task_a().await;
    task_b().await;
}

fn main() {
    println!("في المشاريع الحقيقية نستعمل tokio::join!");
}

قاعدة مهمة: async لا تعني أن الكود يعمل في خيوط متعددة تلقائياً. بل تعني أن البرنامج يستطيع أن ينتظر عمليات بطيئة بدون أن يتجمد. في الخوادم، هذا يسمح بخدمة آلاف الطلبات بخيوط قليلة.



10. مثال عملي: خادم مصغر بعدّاد

هذا المثال يجمع كل ما تعلمناه: خيوط، قناة، قفل، ومرجع مشترك:

use std::sync::{Arc, Mutex, mpsc};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0));
    let (tx, rx) = mpsc::channel();
    let mut handles = vec![];

    for i in 0..5 {
        let counter = Arc::clone(&counter);
        let tx = tx.clone();
        let handle = thread::spawn(move || {
            let mut num = counter.lock().unwrap();
            *num += 1;
            tx.send(format!("الخيط {i} زاد العداد إلى {num}")).unwrap();
        });
        handles.push(handle);
    }

    // نغلق المرسل الأصلي حتى تنتهي القناة
    drop(tx);

    for msg in rx {
        println!("{msg}");
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("العداد النهائي: {}", *counter.lock().unwrap());
}

جرب أن تغير عدد الخيوط من 5 إلى 50، ولاحظ أن النتيجة تبقى صحيحة دائماً بفضل القفل.



11. أخطاء شائعة وكيف تصلحها

الخطأ
السبب
الحل
نسيان join
البرنامج ينتهي قبل الخيوط
انتظر كل الخيوط بـ join
نسيان move
الخيط يستعير قيمة قد تموت
أضف move وانقل الملكية
استعمال Rc بين الخيوط
Rc غير آمن بين الخيوط
استعمل Arc بدلاً منه
قفل طويل
الخيوط الأخرى تنتظر بلا فائدة
اجعل القفل قصيراً، وحرره بسرعة
تعديل مشترك بدون قفل
سباق على البيانات Data Race
استعمل Mutex أو RwLock أو قناة
deadlock — قفل متبادل
خيطان ينتظران بعضهما
رتب القفل بنفس الترتيب دائماً، ولا تقفل قفلين معاً إلا عند الضرورة

use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    // ✅ صحيح: قفل قصير
    let counter = Arc::new(Mutex::new(0));
    let c = Arc::clone(&counter);
    let h = thread::spawn(move || {
        let mut num = c.lock().unwrap();
        *num += 1;
    }); // القفل يتحرر هنا تلقائياً
    h.join().unwrap();
    println!("{}", *counter.lock().unwrap());

    // ✅ صحيح: نقل الملكية مع move
    let v = vec![1, 2, 3];
    let h2 = thread::spawn(move || {
        println!("{v:?}");
    });
    h2.join().unwrap();
}



12. الخطوة التالية

بعد إتقان التزامن، انتقل إلى:

[⚠ إدارة الأخطاء](https://github.com/khalidaitSahall/rust/wiki/Error-Handling)
[🏗 Structs و Enums](https://github.com/khalidaitSahall/rust/wiki/Structs-and-Enums)
[📚 الكتب والمراجع](https://github.com/khalidaitSahall/rust/wiki/Home#-%D8%A7%D9%84%D9%83%D8%AA%D8%A8-%D9%88%D8%A7%D9%84%D9%85%D8%B1%D8%A7%D8%AC%D8%B9)



[⬅ العودة للرئيسية](https://github.com/khalidaitSahall/rust/wiki/Home)