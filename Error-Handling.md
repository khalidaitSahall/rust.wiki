# ⚠ إدارة الأخطاء (Error Handling)

في هذه الصفحة ستتعرف على كيف تتعامل Rust مع الأخطاء بدون `Exceptions`، وكيف تبني برامج لا تنهار، بل تخبر المستخدم بما حدث بوضوح.

في Rust، الخطأ ليس مفاجأة خفية، بل هو قيمة عادية يجب أن تتعامل معها.

---

## 1. نوعان من الأخطاء

في Rust هناك نوعان مختلفان تماماً من الأخطاء، ولكل واحد طريقة علاج مختلفة:

* **أخطاء قابلة للاسترداد (`Recoverable`):** مثل ملف غير موجود، أو اتصال فشل. البرنامج يستطيع أن يستمر ويخبر المستخدم.
* **أخطاء غير قابلة للاسترداد (`Unrecoverable`):** مثل خطأ في منطق البرنامج نفسه. هنا البرنامج يجب أن يتوقف، لأن الاستمرار سيكون أخطر.

```rust
fn main() {
    // خطأ قابل للاسترداد: الملف قد لا يوجد، وسنتعامل معه
    let result = std::fs::read_to_string("hello.txt");
    println!("{result:?}");

    // خطأ غير قابل للاسترداد: لا يجب أن يحدث أبداً
    // panic!("هذا خطأ في البرنامج نفسه!");
}
```

> **قاعدة ذهبية:** لا تستعمل الانهيار لمعالجة أخطاء المستخدم، ولا تتجاهل الأخطاء القابلة للاسترداد. لكل نوع أداته.

---

## 2. `panic!` — الانهيار

`panic!` يوقف البرنامج فوراً ويطبع رسالة خطأ. يستعمل فقط للأخطاء التي لا يجب أن تحدث أبداً:

```rust
fn main() {
    let v = vec![1, 2, 3];
    // println!("{}", v[10]); // ❌ سيسبب panic: الفهرس خارج النطاق

    let age = 25;
    if age > 150 {
        panic!("العمر غير منطقي: {age}");
    }
    println!("العمر صحيح: {age}");
}
```

### متى تستعمل `panic!` ومتى لا تستعمله؟

| الحالة | ماذا تفعل؟ |
|--------|------------|
| خطأ في منطق البرنامج نفسه | ✅ `panic!` |
| ملف غير موجود | ❌ لا تستعمل `panic!`، استعمل `Result` |
| إدخال خاطئ من المستخدم | ❌ لا تستعمل `panic!`، استعمل `Result` أو رسالة واضحة |
| اختبار فشل | ✅ `panic!` عن طريق `assert!` |

```rust
fn main() {
    // ✅ في الاختبار، panic مقبول
    assert_eq!(2 + 2, 4);

    // ❌ في الكود الإنتاجي، لا تعتمد على panic لمعالجة إدخال المستخدم
    // let input = "abc";
    // let n: i32 = input.parse().unwrap(); // سينهار إذا كان الإدخال خاطئاً
}
```

---

## 3. `Result` — نجاح أو فشل

`Result` هو الطريقة الأساسية لمعالجة الأخطاء في Rust. يحمل إما نجاحاً أو فشلاً:

```rust
fn main() {
    let result: Result<i32, String> = Ok(10);
    println!("{result:?}");

    let result2: Result<i32, String> = Err(String::from("حدث خطأ"));
    println!("{result2:?}");
}

enum MyResult<T, E> {
    Ok(T),
    Err(E),
}
```

> **ملاحظة مهمة:** `Result` ليس سحراً، بل هو مجرد `Enum` عام رأيناه في صفحة Structs و Enums. قوته تأتي من أن المترجم يجبرك على التعامل مع الحالتين معاً.

---

## 4. التعامل مع `Result` بـ `match`

أوضح طريقة للتعامل مع `Result` هي `match`، لأنها تجبرك على كتابة الحالتين:

```rust
use std::fs::File;

fn main() {
    let f = match File::open("hello.txt") {
        Ok(file) => file,
        Err(error) => {
            println!("لم نستطع فتح الملف: {error:?}");
            return;
        }
    };
    println!("فتحنا الملف بنجاح: {f:?}");
}
```

### مثال عملي: قسمة آمنة

```rust
fn main() {
    match divide(10.0, 2.0) {
        Ok(value) => println!("النتيجة: {value}"),
        Err(msg) => println!("خطأ: {msg}"),
    }

    match divide(10.0, 0.0) {
        Ok(value) => println!("النتيجة: {value}"),
        Err(msg) => println!("خطأ: {msg}"),
    }
}

fn divide(a: f64, b: f64) -> Result<f64, String> {
    if b == 0.0 {
        Err(String::from("لا يمكن القسمة على صفر"))
    } else {
        Ok(a / b)
    }
}
```

---

## 5. `Option` — قيمة قد توجد أو لا توجد

`Option` يمثل غياب القيمة، وهو أفضل من `null` لأنه يجبرك على الفحص:

```rust
fn main() {
    let v = vec![1, 2, 3];
    let first = v.get(0);
    println!("{first:?}"); // Some(1)

    let missing = v.get(10);
    println!("{missing:?}"); // None

    if let Some(value) = first {
        println!("القيمة موجودة: {value}");
    }
}

fn find_user(id: u32) -> Option<String> {
    if id == 1 {
        Some(String::from("khalid"))
    } else {
        None
    }
}
```

### الفرق بين `Option` و `Result`

| الحالة | استعمل |
|--------|--------|
| القيمة قد تكون غائبة، وهذا طبيعي | `Option` |
| العملية قد تفشل، وتحتاج سبب الفشل | `Result` |
| مثال: البحث في قائمة | `Option` |
| مثال: فتح ملف | `Result` |

```rust
fn main() {
    // البحث: الغياب طبيعي، لذلك Option
    let user = find_user(99);
    match user {
        Some(name) => println!("وجدنا: {name}"),
        None => println!("غير موجود، وهذا عادي"),
    }

    // فتح ملف: الفشل يحتاج سبباً، لذلك Result
    let file = std::fs::read_to_string("a.txt");
    match file {
        Ok(content) => println!("{content}"),
        Err(e) => println!("فشل الفتح: {e}"),
    }
}

fn find_user(id: u32) -> Option<String> {
    if id == 1 {
        Some(String::from("khalid"))
    } else {
        None
    }
}
```

---

## 6. علامة الاستفهام `?` — نشر الخطأ

علامة `?` تختصر الكود بشكل كبير. معناها: **إذا نجحت العملية، أكمل، وإذا فشلت، أرسل الخطأ إلى المتصل**:

```rust
use std::fs::File;
use std::io::{self, Read};

fn main() {
    match read_username() {
        Ok(name) => println!("اسم المستخدم: {name}"),
        Err(e) => println!("خطأ: {e}"),
    }
}

fn read_username() -> Result<String, io::Error> {
    let mut f = File::open("username.txt")?;
    let mut s = String::new();
    f.read_to_string(&mut s)?;
    Ok(s)
}
```

بدون `?`، كان الكود سيكون أطول بكثير:

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_long() -> Result<String, io::Error> {
    let mut f = match File::open("username.txt") {
        Ok(file) => file,
        Err(e) => return Err(e),
    };
    let mut s = String::new();
    match f.read_to_string(&mut s) {
        Ok(_) => Ok(s),
        Err(e) => Err(e),
    }
}
```

> **قاعدة مهمة:** `?` تعمل فقط في الدوال التي تعيد `Result` أو `Option`. لا تستعملها في `main` العادية بدون أن تغير نوع إرجاعها.

### `?` مع `main`

يمكنك جعل `main` نفسها تعيد `Result` حتى تستعمل `?` فيها:

```rust
use std::fs::File;

fn main() -> Result<(), std::io::Error> {
    let _f = File::open("hello.txt")?;
    println!("فتحنا الملف بنجاح");
    Ok(())
}
```

---

## 7. `unwrap` و `expect` — متى تستعملهما؟

`unwrap` يأخذ القيمة إذا نجحت، وينهار إذا فشلت. `expect` نفس الشيء لكن مع رسالة أوضح:

```rust
use std::fs::File;

fn main() {
    // unwrap: سينهار إذا فشل، بدون رسالة واضحة
    let _f1 = File::open("hello.txt").unwrap();

    // expect: سينهار إذا فشل، لكن مع رسالة توضح السبب
    let _f2 = File::open("hello.txt").expect("فشل فتح hello.txt، تأكد أنه موجود");
}
```

| الأداة | متى تستعملها؟ |
|--------|--------------|
| `unwrap` | في الأمثلة السريعة والاختبارات فقط |
| `expect` | في الأمثلة، مع رسالة توضح السبب |
| `match` أو `?` | في الكود الإنتاجي الحقيقي |
| `unwrap_or` | عندما تريد قيمة افتراضية عند الفشل |

```rust
fn main() {
    let x: Option<i32> = None;
    println!("{}", x.unwrap_or(0)); // 0 بدل الانهيار

    let y: Option<i32> = Some(5);
    println!("{}", y.unwrap_or(0)); // 5

    // unwrap_or_else: قيمة افتراضية بحساب
    let z: Option<i32> = None;
    println!("{}", z.unwrap_or_else(|| 10 + 5)); // 15
}
```

> **قاعدة ذهبية:** لا تترك `unwrap` في الكود الإنتاجي. المستخدم لا يريد أن يرى برنامجك ينهار، بل يريد رسالة واضحة.

---

## 8. تحويل الأخطاء (`map_err` و `?` مع أنواع مختلفة)

عندما تستعمل مكتبات مختلفة، ستكون أنواع الأخطاء مختلفة. يمكنك تحويلها باستعمال `map_err`:

```rust
fn main() {
    match parse_number("abc") {
        Ok(n) => println!("الرقم: {n}"),
        Err(e) => println!("خطأ: {e}"),
    }
}

fn parse_number(s: &str) -> Result<i32, String> {
    s.parse::<i32>()
        .map_err(|_| String::from("المدخل ليس رقماً صحيحاً"))
}
```

---

## 9. أخطاء مخصصة (`Custom Errors`)

في المشاريع الكبيرة، ستحتاج نوع خطأ خاص بمشروعك، يجمع كل أخطاء المشروع في مكان واحد:

```rust
use std::fmt;

fn main() {
    match divide(10.0, 0.0) {
        Ok(v) => println!("{v}"),
        Err(e) => println!("خطأ من نوعنا: {e}"),
    }
}

#[derive(Debug)]
enum AppError {
    DivideByZero,
    InvalidInput(String),
}

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            AppError::DivideByZero => write!(f, "لا يمكن القسمة على صفر"),
            AppError::InvalidInput(msg) => write!(f, "إدخال خاطئ: {msg}"),
        }
    }
}

fn divide(a: f64, b: f64) -> Result<f64, AppError> {
    if b == 0.0 {
        Err(AppError::DivideByZero)
    } else {
        Ok(a / b)
    }
}
```

> **ملاحظة مهمة:** لا تبدأ بتعريف أخطاء مخصصة في المشاريع الصغيرة. ابدأ بـ `Result<T, String>` أو `Result<T, io::Error>`، وعندما يكبر المشروع، أنشئ نوع خطأ خاصاً به.

---

## 10. مثال عملي: قراءة ملف كامل

هذا المثال يجمع كل ما تعلمناه: `Result` و `?` و `match` ورسائل واضحة:

```rust
use std::fs;
use std::io;

fn main() {
    match load_config("config.txt") {
        Ok(config) => println!("الإعدادات:\n{config}"),
        Err(e) => println!("لم نستطع تحميل الإعدادات: {e}"),
    }

    // مثال ثان: ملف غير موجود
    match load_config("no_file.txt") {
        Ok(config) => println!("{config}"),
        Err(e) => println!("الملف غير موجود أو غير قابل للقراءة: {e}"),
    }
}

fn load_config(path: &str) -> Result<String, io::Error> {
    let content = fs::read_to_string(path)?;
    if content.trim().is_empty() {
        println!("تحذير: الملف فارغ");
    }
    Ok(content)
}
```

جرب هذا المثال مع ملف موجود، وملف غير موجود، وملف فارغ. لاحظ كيف يتصرف البرنامج في كل حالة بدون أن ينهار.

---

## 11. أخطاء شائعة وكيف تصلحها

| الخطأ | السبب | الحل |
|-------|-------|-----|
| `called unwrap on Err` | استعملت `unwrap` على عملية فشلت | استعمل `match` أو `?` أو `expect` مع رسالة |
| `?` في دالة لا تعيد `Result` | `?` تحتاج دالة تعيد `Result` | غيّر نوع إرجاع الدالة إلى `Result` |
| `mismatched types` في الخطأ | أنواع الأخطاء مختلفة | استعمل `map_err` للتحويل |
| تجاهل `Result` بدون معالجة | لم تتعامل مع `Result` | المترجم سيحذرك، لا تتجاهل التحذير |
| `panic` في كل مكان | الإفراط في `unwrap` | راجع كل `unwrap` واسأل: ماذا لو فشل؟ |

```rust
fn main() {
    // ❌ خطأ شائع: unwrap في كود إنتاجي
    // let n: i32 = "abc".parse().unwrap();

    // ✅ صحيح: تعامل مع الفشل
    match "abc".parse::<i32>() {
        Ok(n) => println!("الرقم: {n}"),
        Err(_) => println!("المدخل ليس رقماً، أدخل رقماً صحيحاً"),
    }

    // ✅ صحيح: قيمة افتراضية
    let n: i32 = "abc".parse().unwrap_or(0);
    println!("الرقم (أو صفر): {n}");
}
```

---

## 12. الخطوة التالية

بعد إتقان إدارة الأخطاء، انتقل إلى:

* [🎭 Traits و Generics](Traits-and-Generics)
* [⚡ Concurrency](Concurrency)
* [📚 الكتب والمراجع](Home#-الكتب-والمراجع)

---

[⬅ العودة للرئيسية](Home)
