# 🎭 Traits و Generics

في هذه الصفحة ستتعرف على كيف تكتب كوداً عاماً يعمل مع أنواع كثيرة بدون تكرار، وكيف تعطي أنواعك المختلفة سلوكاً مشتركاً باستعمال **Traits**.

إذا فهمت Generics و Traits، ستكتب كوداً مرناً مثل المحترفين.

---

## 1. ما هي الأنواع العامة (`Generics`)؟

النوع العام يسمح لدالة واحدة أن تعمل مع أنواع كثيرة، بدل أن تكتب نفس الدالة لكل نوع:

```rust
fn main() {
    let numbers = vec![10, 20, 5, 30];
    println!("الأكبر: {}", largest(&numbers));

    let chars = vec!['a', 'z', 'm'];
    println!("الأكبر: {}", largest(&chars));
}

// دالة واحدة تعمل مع الأعداد والحروف وأي نوع قابل للمقارنة
fn largest<T: PartialOrd>(list: &[T]) -> &T {
    let mut largest = &list[0];
    for item in list {
        if item > largest {
            largest = item;
        }
    }
    largest
}
```

> **ملاحظة مهمة:** `T` هنا مجرد اسم. يمكنك تسميته أي اسم، لكن العادة أن نستعمل `T` للنوع الواحد، و `K` و `V` للمفتاح والقيمة.

---

## 2. دالة عامة بدون حدود (`Generic Function`)

إذا لم تحتاج أي سلوك خاص من النوع، يمكنك كتابة دالة عامة بدون حدود:

```rust
fn main() {
    let x = first(&vec![1, 2, 3]);
    println!("الأول: {x}");

    let s = first(&vec!["مرحباً", "بالعالم"]);
    println!("الأول: {s}");
}

fn first<T>(v: &[T]) -> &T {
    &v[0]
}
```

هذه الدالة تعمل مع أي نوع، لأنها لا تفعل شيئاً سوى إرجاع أول عنصر.

---

## 3. Struct عام (`Generic Struct`)

الـ `Struct` أيضاً يمكن أن يكون عاماً، حتى يخزن أي نوع:

```rust
fn main() {
    let point_int = Point { x: 10, y: 20 };
    let point_float = Point { x: 1.5, y: 2.5 };
    println!("{} {} / {} {}", point_int.x, point_int.y, point_float.x, point_float.y);

    let pair = Pair { first: 1, second: "مرحباً" };
    println!("{} {}", pair.first, pair.second);
}

struct Point<T> {
    x: T,
    y: T,
}

// يمكن أن يكون لكل حقل نوع مختلف
struct Pair<T, U> {
    first: T,
    second: U,
}
```

> **قاعدة مهمة:** في `Point<T>` يجب أن يكون `x` و `y` من نفس النوع، أما في `Pair<T, U>` فيمكن أن يختلفا. اختر ما يناسب مشكلتك.

---

## 4. Enum عام (`Generic Enum`)

أشهر مثالين على `Enum` عام هما `Option` و `Result` اللذان رأيناهما من قبل:

```rust
fn main() {
    let x: Option<i32> = Some(5);
    let y: Option<String> = Some(String::from("مرحباً"));
    println!("{x:?} {y:?}");

    let r1: Result<i32, String> = Ok(10);
    let r2: Result<i32, String> = Err(String::from("خطأ"));
    println!("{r1:?} {r2:?}");
}

enum MyOption<T> {
    Some(T),
    None,
}

enum MyResult<T, E> {
    Ok(T),
    Err(E),
}
```

بهذا الفهم، `Option` و `Result` لم يعودا سحراً، بل هما مجرد `Enum` عام.

---

## 5. ما هي الصفة (`Trait`)؟

الـ `Trait` مجموعة سلوكيات تشترك فيها أنواع مختلفة. مثلاً كل شيء يمكن تلخيصه، يمكن أن يطبق صفة `Summary`:

```rust
fn main() {
    let article = Article {
        title: String::from("تعلم Rust"),
        author: String::from("خالد"),
    };
    println!("{}", article.summarize());

    let tweet = Tweet {
        username: String::from("khalid"),
        content: String::from("Rust ممتعة!"),
    };
    println!("{}", tweet.summarize());
}

trait Summary {
    fn summarize(&self) -> String;
}

struct Article {
    title: String,
    author: String,
}

impl Summary for Article {
    fn summarize(&self) -> String {
        format!("{} — بقلم {}", self.title, self.author)
    }
}

struct Tweet {
    username: String,
    content: String,
}

impl Summary for Tweet {
    fn summarize(&self) -> String {
        format!("{}: {}", self.username, self.content)
    }
}
```

> **ملاحظة مهمة:** الصفة تفصل السلوك عن البيانات. البيانات في `Struct`، والسلوك في `Trait`، والتطبيق في `impl`. هذا الفصل يجعل الكود أوضح وأسهل في التوسعة.

---

## 6. الدوال الافتراضية في الصفة (`Default Methods`)

يمكنك إعطاء الدالة سلوكاً افتراضياً في الصفة نفسها، وتجاوزه فقط عند الحاجة:

```rust
fn main() {
    let a = Article {
        title: String::from("Rust"),
        author: String::from("خالد"),
    };
    // يستعمل السلوك الافتراضي
    println!("{}", a.summarize_author());
    // يستعمل السلوك الخاص به
    println!("{}", a.summarize());
}

trait Summary {
    fn summarize_author(&self) -> String {
        String::from("مؤلف مجهول")
    }

    fn summarize(&self) -> String;
}

struct Article {
    title: String,
    author: String,
}

impl Summary for Article {
    fn summarize(&self) -> String {
        format!("{} — بقلم {}", self.title, self.author)
    }
}
```

---

## 7. الحدود (`Trait Bounds`)

الحد يفرض أن النوع العام يملك سلوكاً معيناً، حتى تستطيع استعماله داخل الدالة:

```rust
fn main() {
    notify(Article {
        title: String::from("Rust"),
        author: String::from("خالد"),
    });
}

fn notify<T: Summary>(item: T) {
    println!("إشعار جديد: {}", item.summarize());
}

trait Summary {
    fn summarize(&self) -> String;
}

struct Article {
    title: String,
    author: String,
}

impl Summary for Article {
    fn summarize(&self) -> String {
        format!("{} — بقلم {}", self.title, self.author)
    }
}
```

بدون الحد `T: Summary`، لا يستطيع المترجم أن يضمن أن `item` يملك دالة `summarize`.

### حدود متعددة

يمكنك طلب أكثر من صفة في نفس الوقت باستعمال `+`:

```rust
fn main() {
    show(5);
    show("مرحباً");
}

fn show<T: std::fmt::Display + Clone>(x: T) {
    let y = x.clone();
    println!("{x} / {y}");
}
```

### `where` — حدود أوضح

عندما تكثر الحدود، تصبح القراءة صعبة. الحل هو استعمال `where`:

```rust
fn main() {
    println!("{}", combine("مرحباً", "بالعالم"));
}

fn combine<T>(a: T, b: T) -> String
where
    T: std::fmt::Display + Clone,
{
    format!("{} {}", a, b)
}
```

> **أفضل ممارسة:** استعمل `where` عندما يكون لديك أكثر من حدين، أو عندما تكون الحدود طويلة. الكود سيبقى نظيفاً.

---

## 8. الصفة كمعامل (`impl Trait`)

عندما تريد قبول أي نوع يطبق صفة معينة، يمكنك استعمال `impl Trait` بدل النوع العام:

```rust
fn main() {
    notify(Article {
        title: String::from("Rust"),
        author: String::from("خالد"),
    });
}

fn notify(item: impl Summary) {
    println!("{}", item.summarize());
}

trait Summary {
    fn summarize(&self) -> String;
}

struct Article {
    title: String,
    author: String,
}

impl Summary for Article {
    fn summarize(&self) -> String {
        format!("{} — بقلم {}", self.title, self.author)
    }
}
```

الفرق بين `impl Trait` و `T: Summary` هو أن الأول أقصر وأوضح، والثاني أقوى عندما تحتاج أكثر من معامل من نفس النوع.

---

## 9. الصفة كقيمة راجعة (`impl Trait` كإرجاع)

الدالة يمكن أن تعيد نوعاً يطبق صفة، بدون أن تحدد النوع بالضبط:

```rust
fn main() {
    let s = make_summary();
    println!("{}", s.summarize());
}

fn make_summary() -> impl Summary {
    Article {
        title: String::from("Rust"),
        author: String::from("خالد"),
    }
}

trait Summary {
    fn summarize(&self) -> String;
}

struct Article {
    title: String,
    author: String,
}

impl Summary for Article {
    fn summarize(&self) -> String {
        format!("{} — بقلم {}", self.title, self.author)
    }
}
```

> **ملاحظة مهمة:** هذا مفيد عندما تريد إخفاء التفاصيل وإظهار السلوك فقط. المتصل يعرف أن النتيجة تملك `summarize`، ولا يهتم بنوعها الحقيقي.

---

## 10. الاشتقاق التلقائي (`derive`)

بدل أن تكتب سلوكيات شائعة يدوياً، يمكنك اشتقاقها تلقائياً:

```rust
fn main() {
    let u1 = User {
        name: String::from("خالد"),
        age: 29,
    };
    let u2 = u1.clone(); // بفضل Clone
    println!("{u1:?}"); // بفضل Debug
    println!("متساويان؟ {}", u1 == u2); // بفضل PartialEq
}

#[derive(Debug, Clone, PartialEq)]
struct User {
    name: String,
    age: u32,
}
```

### أشهر Traits المشتقة

| Trait | الوصف |
|-------|-------|
| `Debug` | الطباعة عبر `{:?}` |
| `Clone` | `.clone()` |
| `Copy` | نسخ تلقائي |
| `PartialEq` | `==` و `!=` |
| `PartialOrd` | `<` و `>` |
| `Default` | القيمة الافتراضية |

> **قاعدة ذهبية:** استعمل `derive` دائماً قبل أن تكتب السلوك يدوياً. لا تعيد اختراع العجلة.

---

## 11. `dyn Trait` — سلوك وقت التشغيل

عندما تريد قائمة فيها أنواع مختلفة تشترك في نفس الصفة، استعمل `dyn Trait`:

```rust
fn main() {
    let shapes: Vec<Box<dyn Shape>> = vec![
        Box::new(Circle { radius: 2.0 }),
        Box::new(Square { side: 3.0 }),
    ];

    for shape in shapes {
        println!("المساحة: {}", shape.area());
    }
}

trait Shape {
    fn area(&self) -> f64;
}

struct Circle {
    radius: f64,
}

impl Shape for Circle {
    fn area(&self) -> f64 {
        3.14 * self.radius * self.radius
    }
}

struct Square {
    side: f64,
}

impl Shape for Square {
    fn area(&self) -> f64 {
        self.side * self.side
    }
}
```

الفرق بين `impl Trait` و `dyn Trait` هو أن الأول يُحسم وقت الترجمة (أسرع)، والثاني يُحسم وقت التشغيل (أكثر مرونة).

---

## 12. مثال عملي: مخزن عام

هذا المثال يجمع النوع العام والصفة معاً في أداة واقعية:

```rust
fn main() {
    let mut store = Store { items: vec![1, 2, 3] };
    store.add(4);
    println!("أول عنصر: {}", store.first());

    let mut store2 = Store {
        items: vec![String::from("مرحباً")],
    };
    store2.add(String::from("بالعالم"));
    println!("أول عنصر: {}", store2.first());
}

struct Store<T> {
    items: Vec<T>,
}

impl<T> Store<T> {
    fn add(&mut self, item: T) {
        self.items.push(item);
    }

    fn first(&self) -> &T {
        &self.items[0]
    }
}

impl<T: std::fmt::Display> Store<T> {
    fn print_all(&self) {
        for item in &self.items {
            println!("{item}");
        }
    }
}
```

لاحظ كيف فصلنا `impl` إلى قسمين: قسم يعمل مع أي نوع، وقسم يعمل فقط مع الأنواع القابلة للطباعة.

---

## 13. أخطاء شائعة وكيف تصلحها

| الخطأ | السبب | الحل |
|-------|-------|-----|
| `the trait bound is not satisfied` | نسيت الحد المطلوب | أضف `T: Trait` أو `where` |
| `cannot find trait` | نسيت استيراد الصفة | أضف `use` للصفة |
| `method not found` | تحاول استعمال سلوك غير مضمون | أضف الحد الذي يضمن السلوك |
| `expected generic, found concrete` | خلطت بين نوع عام ونوع محدد | انتبه للفرق بين `T` و `i32` |
| `dyn Trait` بدون `Box` | `dyn` يحتاج حجماً معروفاً | لفّه في `Box<dyn Trait>` |

```rust
fn main() {
    // ❌ خطأ: لا يمكن الطباعة بدون حد Display
    // fn bad<T>(x: T) { println!("{x}"); }

    // ✅ صحيح: أضف الحد
    good(5);
    good("مرحباً");
}

fn good<T: std::fmt::Display>(x: T) {
    println!("{x}");
}
```

---

## 14. الخطوة التالية

بعد إتقان Traits و Generics، انتقل إلى:

* [🏗 Structs و Enums](Structs-and-Enums)
* [⚠ إدارة الأخطاء](Error-Handling)
* [📚 الكتب والمراجع](Home#-الكتب-والمراجع)

---

[⬅ العودة للرئيسية](Home)
