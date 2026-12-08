
# ❓ الأسئلة الشائعة (FAQ)

في هذه الصفحة ستجد أجوبة لأكثر الأسئلة التي يسألها كل من يبدأ تعلم Rust. كل سؤال معه شرح بسيط وكود يوضح الجواب.

إذا لم تجد سؤالك هنا، ارجع إلى صفحة الدرس المناسبة من الروابط في الأعلى.

> **روابط سريعة:** [🏠 الرئيسية](https://github.com/khalidaitSahall/rust/wiki/Home) • [📖 الأساسيات](https://github.com/khalidaitSahall/rust/wiki/Asasiyat-Rust) • [🧠 الملكية](https://github.com/khalidaitSahall/rust/wiki/Ownership-and-Borrowing) • [🏗 Structs](https://github.com/khalidaitSahall/rust/wiki/Structs-and-Enums) • [🎭 Traits](https://github.com/khalidaitSahall/rust/wiki/Traits-and-Generics) • [⚠ الأخطاء](https://github.com/khalidaitSahall/rust/wiki/Error-Handling) • [⚡ Concurrency](https://github.com/khalidaitSahall/rust/wiki/Concurrency) • [❓ FAQ](https://github.com/khalidaitSahall/rust/wiki/FAQ)

---

## 1. هل Rust صعبة؟

Rust ليست صعبة، لكنها مختلفة. الصعوبة ليست في الصياغة، بل في تغيير طريقة التفكير: الملكية والاستعارة وعمر القيمة.

في البداية ستشعر أن المترجم صارم، لكن مع الوقت ستفهم أنه يحميك من أخطاء كنت ستدفع ثمنها في الإنتاج.

```rust
fn main() {
    // في البداية، هذا الكود سيغضب المترجم
    // لكن المترجم يشرح لك السبب والحل
    let s = String::from("مرحباً");
    let s2 = s; // s انتقلت إلى s2
    // println!("{s}"); // ❌ خطأ: s لم تعد موجودة
    println!("{s2}"); // ✅ هذا هو الصحيح
}
```

> **قاعدة ذهبية:** لا تحارب المترجم، اقرأ رسالته. رسائل Rust من أوضح الرسائل في كل اللغات، وغالباً تقترح عليك الحل بنفسها.

---

## 2. لماذا Rust لا تسمح لي بتغيير متغير عادي؟

لأن Rust تريدك أن تقول بوضوح: هل هذه القيمة ستتغير أم لا؟ هذا يجعل الكود أكثر أماناً وأسهل في القراءة.

المتغير العادي ثابت، والمتغير المتغير يحتاج `mut`.

```rust
fn main() {
    let x = 5;
    // x = 6; // ❌ خطأ: x ليس mut

    let mut y = 5;
    y = 6; // ✅ صحيح لأن y متغير
    println!("{y}"); // 6
}
```

---

## 3. ما الفرق بين `String` و `&str`؟

هذا من أكثر الأسئلة تكراراً، والجواب بسيط:

* `String` هي قيمة تملكها، قابلة للتغيير، وتُخزن في Heap.
* `&str` هي نظرة فقط، لا تملكها، وتستعمل غالباً للقراءة.

```rust
fn main() {
    // String: تملكها ويمكنك تغييرها
    let mut s1 = String::from("مرحباً");
    s1.push_str(" يا صديقي");
    println!("{s1}");

    // &str: نظرة فقط، لا تملكها
    let s2: &str = "مرحباً";
    println!("{s2}");

    // الدالة تقبل &str، لذلك تقبل الاثنين
    print_text(&s1);
    print_text(s2);
}

fn print_text(text: &str) {
    println!("{text}");
}
```

> **قاعدة مهمة:** عندما تكتب دالة تقرأ نصاً فقط، اجعلها تقبل `&str` وليس `String`. بهذا تقبل النوعين معاً، ولا تجبر المتصل على إعطائك الملكية.

---

## 4. متى أستعمل `clone` ومتى أستعمل مرجع؟

`clone` يصنع نسخة كاملة جديدة، وهذا يكلف وقتاً وذاكرة. المرجع يشارك القيمة بدون نسخ.

```rust
fn main() {
    let s = String::from("بيانات كبيرة");

    // ❌ مكلف: نسخة كاملة بدون حاجة
    let s2 = s.clone();
    println!("{s2}");

    // ✅ أفضل: مرجع فقط، بدون نسخ
    print_len(&s);
    println!("الأصل ما زال هنا: {s}");
}

fn print_len(s: &str) {
    println!("الطول: {}", s.len());
}
```

### متى يكون `clone` صحيحاً؟

```rust
fn main() {
    let s = String::from("مرحباً");

    // ✅ clone صحيح هنا: نريد نسخة مستقلة نعدلها
    // بدون أن نغير الأصل
    let mut copy = s.clone();
    copy.push_str(" يا صديقي");
    println!("الأصل: {s}");
    println!("النسخة: {copy}");
}
```

> **قاعدة ذهبية:** لا تستعمل `clone` لإسكات المترجم. إذا أضاف المترجم خطأ ملكية، اسأل نفسك: هل أحتاج نسخة فعلاً، أم أحتاج مرجعاً فقط؟

---

## 5. ما الفرق بين `Option` و `Result`؟

* `Option` يعني: القيمة قد تكون موجودة أو غائبة، وهذا طبيعي.
* `Result` يعني: العملية قد تنجح أو تفشل، ونحتاج أن نعرف سبب الفشل.

```rust
fn main() {
    // Option: البحث قد لا يجد شيئاً، وهذا عادي
    let v = vec![1, 2, 3];
    match v.get(10) {
        Some(x) => println!("وجدنا: {x}"),
        None => println!("غير موجود، وهذا عادي"),
    }

    // Result: فتح ملف قد يفشل، ونحتاج سبب الفشل
    match std::fs::read_to_string("a.txt") {
        Ok(content) => println!("{content}"),
        Err(e) => println!("فشل الفتح: {e}"),
    }
}
```

---

## 6. لماذا لا أستعمل `unwrap` دائماً؟

`unwrap` سهل، لكنه خطير. إذا فشلت العملية، سينهار البرنامج أمام المستخدم. في الأمثلة السريعة مقبول، في الكود الحقيقي لا.

```rust
fn main() {
    // ❌ خطر: سينهار إذا كان المدخل ليس رقماً
    // let n: i32 = "abc".parse().unwrap();

    // ✅ صحيح: تعامل مع الفشل برسالة واضحة
    match "abc".parse::<i32>() {
        Ok(n) => println!("الرقم: {n}"),
        Err(_) => println!("أدخل رقماً صحيحاً"),
    }

    // ✅ صحيح: قيمة افتراضية عند الفشل
    let n: i32 = "abc".parse().unwrap_or(0);
    println!("{n}"); // 0
}
```

---

## 7. ما الفرق بين `Vec` و Array؟

* **Array:** حجمه ثابت، لا يتغير أبداً.
* **`Vec`:** حجمه يتغير، يمكنك إضافة عناصر وحذفها.

```rust
fn main() {
    // Array: ثابت، 3 عناصر فقط
    let arr: [i32; 3] = [1, 2, 3];
    println!("{arr:?}");

    // Vec: مرن، يمكنك الإضافة
    let mut v = vec![1, 2, 3];
    v.push(4);
    v.push(5);
    println!("{v:?}"); // [1, 2, 3, 4, 5]
}
```

> **قاعدة مهمة:** في أغلب المشاريع، ستستعمل `Vec` أكثر من Array. استعمل Array فقط عندما تعرف الحجم مسبقاً ولن يتغير أبداً، مثل أيام الأسبوع.

---

## 8. هل أحتاج أن أتعلم كل Rust قبل أن أبني مشروعاً؟

لا. تعلم الأساسيات، ثم ابنِ مشروعاً صغيراً، وتعلم ما تحتاجه أثناء البناء.

أفضل طريقة للتعلم هي: أساسيات، ثم مشروع، ثم أساسيات أعمق، ثم مشروع أكبر.

```rust
// مشروعك الأول لا يحتاج كل شيء
// يكفي أن تعرف هذا:
fn main() {
    // 1. متغيرات
    let name = "khalid";
    // 2. دالة
    greet(name);
    // 3. حلقة
    for i in 1..4 {
        println!("محاولة {i}");
    }
}

fn greet(name: &str) {
    println!("مرحباً {name}");
}
```

---

## 9. كيف أختار بين `struct` و `enum`؟

* `struct` عندما تريد تجميع بيانات مختلفة معاً في شيء واحد.
* `enum` عندما تريد أن تكون القيمة واحدة من عدة احتمالات.

```rust
fn main() {
    // struct: المستخدم له اسم وعمر معاً
    let user = User {
        name: String::from("khalid"),
        age: 25,
    };
    println!("{} عمره {}", user.name, user.age);

    // enum: حالة الطلب واحدة فقط من هذه الاحتمالات
    let status = Status::Done;
    match status {
        Status::Todo => println!("لم يبدأ"),
        Status::Doing => println!("قيد التنفيذ"),
        Status::Done => println!("انتهى"),
    }
}

struct User {
    name: String,
    age: u32,
}

enum Status {
    Todo,
    Doing,
    Done,
}
```

---

## 10. ما الفرق بين `&` و `&mut`؟

* `&` مرجع للقراءة فقط. يمكن أن يكون لديك مراجع كثيرة للقراءة في نفس الوقت.
* `&mut` مرجع للتعديل. يمكن أن يكون لديك مرجع واحد فقط للتعديل، ولا مرجع قراءة معه.

هذا هو القانون الذي يمنع سباق البيانات في Rust.

```rust
fn main() {
    let mut x = 10;

    // ✅ مراجع قراءة كثيرة مسموحة
    let r1 = &x;
    let r2 = &x;
    println!("{r1} {r2}");

    // ✅ مرجع تعديل واحد فقط
    let r3 = &mut x;
    *r3 += 5;
    println!("{r3}"); // 15
}
```

---

## 11. لماذا يمنعني المترجم من إرسال `Rc` إلى خيط آخر؟

لأن `Rc` ليس آمناً بين الخيوط. هو مصمم لخيط واحد فقط. بين الخيوط، استعمل `Arc`.

```rust
use std::rc::Rc;
use std::sync::Arc;

fn main() {
    // في خيط واحد: Rc يكفي
    let a = Rc::new(5);
    let b = Rc::clone(&a);
    println!("{} {}", a, b);

    // بين الخيوط: Arc هو الصحيح
    let x = Arc::new(5);
    let y = Arc::clone(&x);
    println!("{} {}", x, y);

    // إذا حاولت إرسال Rc إلى خيط، سيمنعك المترجم
    // وهذا حماية، وليس خطأ في Rust
}
```

---

## 12. كيف أبدأ مشروعاً جديداً بـ Cargo؟

Cargo هو مدير مشاريع Rust. ينشئ لك المشروع، ويدير المكتبات، ويبني ويشغل الكود.

```bash
# إنشاء مشروع جديد
cargo new my_project

# الدخول للمشروع
cd my_project

# تشغيل المشروع
cargo run

# بناء المشروع بدون تشغيل
cargo build

# فحص الأخطاء بسرعة بدون بناء كامل
cargo check
```

```rust
// بعد cargo new، ستجد هذا في src/main.rs
fn main() {
    println!("Hello, world!");
}
```

> **ملاحظة مهمة:** لا تحاول أن تكتب كل شيء بملف واحد. عندما يكبر المشروع، قسمه إلى ملفات ووحدات، واستعمل `mod` لتنظيمه.

---

## 13. أخطاء شائعة وكيف تصلحها

| الخطأ | السبب | الحل |
|-------|-------|-----|
| `cannot move out of borrowed content` | تحاول نقل قيمة وأنت مستعيرها | انسخها بـ `clone` أو استعمل مرجعاً فقط |
| `borrowed value does not live long enough` | المرجع يعيش أطول من القيمة | اجعل القيمة تعيش أطول، أو انقل الملكية |
| `use of moved value` | استعملت قيمة بعد نقل ملكيتها | استعملها قبل النقل، أو `clone`، أو مرجع |
| `cannot borrow as mutable` | تحاول تعديل قيمة غير `mut` | أضف `mut` عند تعريفها |
| `mismatched types` | نوع مختلف عما تتوقعه الدالة | تحقق من النوع: `String` أم `&str`، `i32` أم `u32` |
| `called unwrap on Err` | `unwrap` على عملية فشلت | استعمل `match` أو `?` أو `unwrap_or` |

```rust
fn main() {
    // ❌ خطأ شائع: استعمال قيمة بعد نقلها
    // let s = String::from("مرحباً");
    // let s2 = s;
    // println!("{s}");

    // ✅ صحيح: مرجع قبل النقل، أو clone
    let s = String::from("مرحباً");
    let s2 = s.clone();
    println!("الأصل: {s}");
    println!("النسخة: {s2}");

    // ✅ صحيح: تعديل يحتاج mut
    let mut x = 5;
    x += 1;
    println!("{x}"); // 6
}
```

---

## 14. الخطوة التالية

بعد قراءة الأسئلة الشائعة، انتقل إلى:

* [📖 الأساسيات](https://github.com/khalidaitSahall/rust/wiki/Asasiyat-Rust)
* [🧠 الملكية والاستعارة](https://github.com/khalidaitSahall/rust/wiki/Ownership-and-Borrowing)
* [⚠ إدارة الأخطاء](https://github.com/khalidaitSahall/rust/wiki/Error-Handling)
* [⚡ Concurrency](https://github.com/khalidaitSahall/rust/wiki/Concurrency)
* [📚 الكتب والمراجع](https://github.com/khalidaitSahall/rust/wiki/Home#-الكتب-والمراجع)

---

[⬅ العودة للرئيسية](https://github.com/khalidaitSahall/rust/wiki/Home)
