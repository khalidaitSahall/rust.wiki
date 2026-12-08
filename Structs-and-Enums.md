<html>
<body>
<!--StartFragment--><h1 class="mt-6 mb-2 font-semibold text-3xl"><span style="white-space: pre-wrap;">🏗 Structs و Enums</span></h1><p><br></p><p><span style="white-space: pre-wrap;">في هذه الصفحة ستتعرف على كيف تبني أنواعك الخاصة في </span><b><strong class="markdown-rich-editor-text-bold" style="white-space: pre-wrap;">Rust</strong></b><span style="white-space: pre-wrap;">، بدءاً من تجميع بيانات مترابطة في </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Struct</span></code><span style="white-space: pre-wrap;"> وصولاً إلى تمثيل الحالات المختلفة بـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Enum</span></code><span style="white-space: pre-wrap;">.</span></p><p><br></p><p><span style="white-space: pre-wrap;">إذا فهمت Structs و Enums، ستستطيع تصميم أي برنامج بشكل نظيف.</span></p><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">1. ما هو الـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Struct</span></code><span style="white-space: pre-wrap;">؟</span></h2><p><br></p><p><span style="white-space: pre-wrap;">الـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Struct</span></code><span style="white-space: pre-wrap;"> يجمع بيانات مترابطة في اسم واحد. مثلاً المستخدم له اسم وبريد وعمر وحالة، بدل أن تتعامل معها كمتغيرات متفرقة:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    let user1 = User {
        username: String::from("khalid"),
        email: String::from("k@example.com"),
        age: 29,
        active: true,
    };

    println!("الاسم: {}", user1.username);
    println!("العمر: {}", user1.age);
}

struct User {
    username: String,
    email: String,
    age: u32,
    active: bool,
}</span></pre><p><br></p><blockquote class="border-muted-foreground/30 text-muted-foreground my-4 border-s-4 ps-4 italic"><b><strong class="markdown-rich-editor-text-bold" style="white-space: pre-wrap;">ملاحظة مهمة:</strong></b><span style="white-space: pre-wrap;"> اسم الـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Struct</span></code><span style="white-space: pre-wrap;"> يبدأ بحرف كبير، واسم الحقل يبدأ بحرف صغير. هذه ليست قاعدة إجبارية، لكنها عادة كل مبرمجي Rust.</span></blockquote><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">2. إنشاء Struct وتعديله</span></h2><p><br></p><p><span style="white-space: pre-wrap;">عند إنشاء </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Struct</span></code><span style="white-space: pre-wrap;">، يجب أن تعطي قيمة لكل حقل. إذا أردت تعديله لاحقاً، يجب أن يكون المتغير </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">mut</span></code><span style="white-space: pre-wrap;">:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    let mut user = User {
        username: String::from("khalid"),
        email: String::from("k@example.com"),
        age: 29,
        active: true,
    };

    user.age = 30;
    println!("العمر الجديد: {}", user.age);
}

struct User {
    username: String,
    email: String,
    age: u32,
    active: bool,
}</span></pre><p><br></p><h3 class="mt-6 mb-2 font-semibold text-xl"><span style="white-space: pre-wrap;">اختصار الحقول (</span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Field Init Shorthand</span></code><span style="white-space: pre-wrap;">)</span></h3><p><br></p><p><span style="white-space: pre-wrap;">إذا كان اسم المتغير هو نفس اسم الحقل، يمكنك كتابته مرة واحدة فقط:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    let username = String::from("khalid");
    let email = String::from("k@example.com");

    let user = build_user(username, email);
    println!("{}", user.username);
}

fn build_user(username: String, email: String) -&gt; User {
    User {
        username, // بدل username: username
        email,    // بدل email: email
        age: 29,
        active: true,
    }
}

struct User {
    username: String,
    email: String,
    age: u32,
    active: bool,
}</span></pre><p><br></p><h3 class="mt-6 mb-2 font-semibold text-xl"><span style="white-space: pre-wrap;">تحديث Struct من Struct آخر (</span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Struct Update Syntax</span></code><span style="white-space: pre-wrap;">)</span></h3><p><br></p><p><span style="white-space: pre-wrap;">يمكنك إنشاء </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Struct</span></code><span style="white-space: pre-wrap;"> جديد من قديم، مع تغيير حقل واحد فقط:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    let user1 = User {
        username: String::from("khalid"),
        email: String::from("k@example.com"),
        age: 29,
        active: true,
    };

    let user2 = User {
        username: String::from("ali"),
        ..user1 // باقي الحقول من user1
    };

    println!("{} {}", user2.username, user2.email);
}

struct User {
    username: String,
    email: String,
    age: u32,
    active: bool,
}</span></pre><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">3. الدوال المرتبطة (</span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">impl</span></code><span style="white-space: pre-wrap;"> — Methods)</span></h2><p><br></p><p><span style="white-space: pre-wrap;">الـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">impl</span></code><span style="white-space: pre-wrap;"> يربط دوالاً بالـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Struct</span></code><span style="white-space: pre-wrap;">. الدالة التي تأخذ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">&amp;self</span></code><span style="white-space: pre-wrap;"> تسمى </span><b><strong class="markdown-rich-editor-text-bold" style="white-space: pre-wrap;">Method</strong></b><span style="white-space: pre-wrap;">، وتستدعيها على القيمة نفسها:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    let rect = Rectangle {
        width: 10,
        height: 20,
    };

    println!("المساحة: {}", rect.area());
    println!("هل مربع؟ {}", rect.is_square());
}

struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&amp;self) -&gt; u32 {
        self.width * self.height
    }

    fn is_square(&amp;self) -&gt; bool {
        self.width == self.height
    }
}</span></pre><p><br></p><blockquote class="border-muted-foreground/30 text-muted-foreground my-4 border-s-4 ps-4 italic"><b><strong class="markdown-rich-editor-text-bold" style="white-space: pre-wrap;">ملاحظة مهمة:</strong></b><span style="white-space: pre-wrap;"> </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">&amp;self</span></code><span style="white-space: pre-wrap;"> تعني أن الدالة تقرأ فقط، و </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">&amp;mut self</span></code><span style="white-space: pre-wrap;"> تعني أنها تعدّل، و </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">self</span></code><span style="white-space: pre-wrap;"> تعني أنها تأخذ الملكية كاملة. اختر ما يناسبك.</span></blockquote><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">4. الدوال المرتبطة بدون </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">self</span></code><span style="white-space: pre-wrap;"> (</span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Associated Functions</span></code><span style="white-space: pre-wrap;">)</span></h2><p><br></p><p><span style="white-space: pre-wrap;">بعض الدوال لا تحتاج قيمة موجودة، بل تُنشئ قيمة جديدة. أشهر مثال هو </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">new</span></code><span style="white-space: pre-wrap;">:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    let rect = Rectangle::new(10, 20);
    println!("المساحة: {}", rect.area());
}

struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn new(width: u32, height: u32) -&gt; Self {
        Self { width, height }
    }

    fn area(&amp;self) -&gt; u32 {
        self.width * self.height
    }
}</span></pre><p><br></p><p><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Self</span></code><span style="white-space: pre-wrap;"> هنا تعني نفس نوع الـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Struct</span></code><span style="white-space: pre-wrap;">، وهي اختصار لـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Rectangle</span></code><span style="white-space: pre-wrap;">.</span></p><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">5. أنواع أخرى من Structs</span></h2><p><br></p><h3 class="mt-6 mb-2 font-semibold text-xl"><span style="white-space: pre-wrap;">Struct المزدوج (</span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Tuple Struct</span></code><span style="white-space: pre-wrap;">)</span></h3><p><br></p><p><span style="white-space: pre-wrap;">يجمع قيمتين بدون أسماء حقول، وهو مفيد عندما يكون المعنى واضحاً من الترتيب:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    let red = Color(255, 0, 0);
    println!("الأحمر: {}", red.0);

    let point = Point(10, 20);
    println!("النقطة: ({}, {})", point.0, point.1);
}

struct Color(i32, i32, i32);
struct Point(i32, i32);</span></pre><p><br></p><h3 class="mt-6 mb-2 font-semibold text-xl"><span style="white-space: pre-wrap;">Struct الفارغ (</span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Unit Struct</span></code><span style="white-space: pre-wrap;">)</span></h3><p><br></p><p><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Struct</span></code><span style="white-space: pre-wrap;"> بدون أي حقل، يستعمل عندما تريد نوعاً له سلوك فقط، بدون بيانات:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    let config = Config;
    config.print();
}

struct Config;

impl Config {
    fn print(&amp;self) {
        println!("الإعدادات الافتراضية");
    }
}</span></pre><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">6. ما هو الـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Enum</span></code><span style="white-space: pre-wrap;">؟</span></h2><p><br></p><p><span style="white-space: pre-wrap;">الـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Enum</span></code><span style="white-space: pre-wrap;"> يمثل قيمة يمكن أن تكون </span><b><strong class="markdown-rich-editor-text-bold" style="white-space: pre-wrap;">واحدة فقط</strong></b><span style="white-space: pre-wrap;"> من حالات محددة. مثلاً الاتجاه يمكن أن يكون شمالاً أو جنوباً أو شرقاً أو غرباً، ولا يمكن أن يكون الاثنين معاً:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    let dir = Direction::North;
    print_direction(dir);
}

enum Direction {
    North,
    South,
    East,
    West,
}

fn print_direction(dir: Direction) {
    match dir {
        Direction::North =&gt; println!("شمال"),
        Direction::South =&gt; println!("جنوب"),
        Direction::East =&gt; println!("شرق"),
        Direction::West =&gt; println!("غرب"),
    }
}</span></pre><p><br></p><blockquote class="border-muted-foreground/30 text-muted-foreground my-4 border-s-4 ps-4 italic"><b><strong class="markdown-rich-editor-text-bold" style="white-space: pre-wrap;">ملاحظة مهمة:</strong></b><span style="white-space: pre-wrap;"> الـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Enum</span></code><span style="white-space: pre-wrap;"> يمنع القيم غير الصالحة. المترجم يرفض أي حالة غير مذكورة، وهذا يحميك من أخطاء كثيرة.</span></blockquote><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">7. Enum مع بيانات (</span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Enum with Data</span></code><span style="white-space: pre-wrap;">)</span></h2><p><br></p><p><span style="white-space: pre-wrap;">قوة </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Enum</span></code><span style="white-space: pre-wrap;"> الحقيقية هي أن كل حالة يمكن أن تحمل بيانات مختلفة في شكلها:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    let msg1 = Message::Quit;
    let msg2 = Message::Move { x: 10, y: 20 };
    let msg3 = Message::Write(String::from("مرحباً"));
    let msg4 = Message::ChangeColor(255, 0, 0);

    handle(msg1);
    handle(msg2);
    handle(msg3);
    handle(msg4);
}

enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}

fn handle(msg: Message) {
    match msg {
        Message::Quit =&gt; println!("خروج"),
        Message::Move { x, y } =&gt; println!("تحرك إلى ({}, {})", x, y),
        Message::Write(text) =&gt; println!("رسالة: {text}"),
        Message::ChangeColor(r, g, b) =&gt; println!("لون جديد: ({}, {}, {})", r, g, b),
    }
}</span></pre><p><br></p><h3 class="mt-6 mb-2 font-semibold text-xl"><span style="white-space: pre-wrap;">Enum مع </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">impl</span></code></h3><p><br></p><p><span style="white-space: pre-wrap;">مثل الـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Struct</span></code><span style="white-space: pre-wrap;">، الـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Enum</span></code><span style="white-space: pre-wrap;"> يمكن أن يملك دوالاً مرتبطة به:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    let msg = Message::Write(String::from("مرحباً"));
    msg.call();
}

enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}

impl Message {
    fn call(&amp;self) {
        match self {
            Message::Quit =&gt; println!("خروج"),
            Message::Move { x, y } =&gt; println!("({x}, {y})"),
            Message::Write(text) =&gt; println!("{text}"),
            Message::ChangeColor(r, g, b) =&gt; println!("({r}, {g}, {b})"),
        }
    }
}</span></pre><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">8. </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Option</span></code><span style="white-space: pre-wrap;"> — قيمة قد توجد أو لا توجد</span></h2><p><br></p><p><span style="white-space: pre-wrap;">في لغات كثيرة، القيمة الفارغة </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">null</span></code><span style="white-space: pre-wrap;"> تسبب أخطاء مشهورة. في Rust لا يوجد </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">null</span></code><span style="white-space: pre-wrap;">، بل يوجد </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Option</span></code><span style="white-space: pre-wrap;">:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    let x: Option&lt;i32&gt; = Some(5);
    let y: Option&lt;i32&gt; = None;

    println!("{x:?} {y:?}");

    if let Some(value) = x {
        println!("القيمة موجودة: {value}");
    }

    let result = divide(10.0, 2.0);
    match result {
        Some(v) =&gt; println!("النتيجة: {v}"),
        None =&gt; println!("لا يمكن القسمة على صفر"),
    }
}

fn divide(a: f64, b: f64) -&gt; Option&lt;f64&gt; {
    if b == 0.0 {
        None
    } else {
        Some(a / b)
    }
}</span></pre><p><br></p><blockquote class="border-muted-foreground/30 text-muted-foreground my-4 border-s-4 ps-4 italic"><b><strong class="markdown-rich-editor-text-bold" style="white-space: pre-wrap;">قاعدة ذهبية:</strong></b><span style="white-space: pre-wrap;"> لا تستعمل قيمة فارغة أبداً. استعمل </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Option</span></code><span style="white-space: pre-wrap;">، لأنه يجبرك على التعامل مع حالة الغياب.</span></blockquote><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">9. </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Result</span></code><span style="white-space: pre-wrap;"> — نجاح أو فشل</span></h2><p><br></p><p><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Result</span></code><span style="white-space: pre-wrap;"> مثل </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Option</span></code><span style="white-space: pre-wrap;">، لكنه يحمل سبب الفشل عندما يفشل:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    match divide(10.0, 0.0) {
        Ok(value) =&gt; println!("النتيجة: {value}"),
        Err(msg) =&gt; println!("خطأ: {msg}"),
    }
}

fn divide(a: f64, b: f64) -&gt; Result&lt;f64, String&gt; {
    if b == 0.0 {
        Err(String::from("لا يمكن القسمة على صفر"))
    } else {
        Ok(a / b)
    }
}</span></pre><p><br></p><p><span style="white-space: pre-wrap;">سنتعمق في </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Result</span></code><span style="white-space: pre-wrap;"> في صفحة إدارة الأخطاء، لكن تذكر الآن أنه نوع عادي، وليس استثناءً خفياً.</span></p><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">10. </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">match</span></code><span style="white-space: pre-wrap;"> مع Structs و Enums</span></h2><p><br></p><p><span style="white-space: pre-wrap;">الـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">match</span></code><span style="white-space: pre-wrap;"> مع الـ </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Enum</span></code><span style="white-space: pre-wrap;"> يجبرك على تغطية كل الحالات. إذا أضفت حالة جديدة، سيخبرك المترجم بكل الأماكن التي يجب تحديثها:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    let status = Status::Done;
    print_status(status);

    let status2 = Status::New;
    print_status(status2);
}

enum Status {
    New,
    InProgress,
    Done,
}

fn print_status(s: Status) {
    match s {
        Status::New =&gt; println!("جديد"),
        Status::InProgress =&gt; println!("قيد التنفيذ"),
        Status::Done =&gt; println!("مكتمل"),
    }
}</span></pre><p><br></p><h3 class="mt-6 mb-2 font-semibold text-xl"><span style="white-space: pre-wrap;">مثال عملي: طلب في متجر</span></h3><p><br></p><p><span style="white-space: pre-wrap;">هذا المثال يجمع </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Struct</span></code><span style="white-space: pre-wrap;"> و </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Enum</span></code><span style="white-space: pre-wrap;"> و </span><code spellcheck="false" style="white-space: pre-wrap;"><span class="markdown-rich-editor-inline-code">Option</span></code><span style="white-space: pre-wrap;"> معاً في نموذج واقعي:</span></p><p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    let order = Order {
        id: 1,
        status: Status::New,
        note: Some(String::from("توصيل سريع")),
    };

    println!("الطلب {} حالته: {:?}", order.id, order.status);
    if let Some(note) = order.note {
        println!("ملاحظة: {note}");
    }
}

#[derive(Debug)]
enum Status {
    New,
    InProgress,
    Done,
}

struct Order {
    id: u32,
    status: Status,
    note: Option&lt;String&gt;,
}</span></pre><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">11. أخطاء شائعة وكيف تصلحها</span></h2><p><br></p>
الخطأ | السبب | الحل
-- | -- | --
missing field | نسيت حقلاً عند إنشاء Struct | أعطِ قيمة لكل حقل، أو استعمل ..other
cannot move out | حاولت نقل حقل من Struct مستعار | استعمل clone أو مرر &
non-exhaustive patterns | نسيت حالة في match | غطِّ كل الحالات أو أضف _ =>
expected struct, found tuple | خلطت بين Struct عادي و Tuple Struct | انتبه للفرق: {} للأول، () للثاني
cannot borrow as mutable | تحاول التعديل على Struct غير mut | اجعل المتغير let mut

<p><br></p><pre class="markdown-rich-editor-code" spellcheck="false" data-language="rust"><span style="white-space: pre-wrap;">fn main() {
    // ✅ صحيح: كل الحقول موجودة
    let user = User {
        name: String::from("khalid"),
        age: 29,
    };
    println!("{} {}", user.name, user.age);

    // ✅ صحيح: تغطية كل الحالات
    let s = Status::New;
    match s {
        Status::New =&gt; println!("جديد"),
        Status::Done =&gt; println!("مكتمل"),
        _ =&gt; println!("أخرى"),
    }
}

struct User {
    name: String,
    age: u32,
}

enum Status {
    New,
    Done,
    Other,
}</span></pre><p><br></p><hr><p><br></p><h2 class="mt-6 mb-2 font-semibold text-2xl"><span style="white-space: pre-wrap;">12. الخطوة التالية</span></h2><p><br></p><p><span style="white-space: pre-wrap;">بعد إتقان Structs و Enums، انتقل إلى:</span></p><p><br></p><ul class="list-inside whitespace-normal [li_&amp;]:ps-6 list-disc"><li value="1" class="py-1 [&amp;&gt;p]:inline"><a href="https://Ownership-and-Borrowing" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">🧠 الملكية والاستعارة (Ownership &amp; Borrowing)</span></a></li><li value="2" class="py-1 [&amp;&gt;p]:inline"><a href="https://Traits-and-Generics" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">🎭 Traits و Generics</span></a></li><li value="3" class="py-1 [&amp;&gt;p]:inline"><a href="https://Home#-الكتب-والمراجع" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">📚 الكتب والمراجع</span></a></li></ul><p><br></p><hr><p><br></p><p><a href="https://Home" class="markdown-rich-editor-link"><span style="white-space: pre-wrap;">⬅ العودة للرئيسية</span></a></p><p><br></p><!--EndFragment-->
</body>
</html>🏗 Structs و Enums

في هذه الصفحة ستتعرف على كيف تبني أنواعك الخاصة في Rust، بدءاً من تجميع بيانات مترابطة في Struct وصولاً إلى تمثيل الحالات المختلفة بـ Enum.

إذا فهمت Structs و Enums، ستستطيع تصميم أي برنامج بشكل نظيف.



1. ما هو الـ Struct؟

الـ Struct يجمع بيانات مترابطة في اسم واحد. مثلاً المستخدم له اسم وبريد وعمر وحالة، بدل أن تتعامل معها كمتغيرات متفرقة:

fn main() {
    let user1 = User {
        username: String::from("khalid"),
        email: String::from("k@example.com"),
        age: 29,
        active: true,
    };

    println!("الاسم: {}", user1.username);
    println!("العمر: {}", user1.age);
}

struct User {
    username: String,
    email: String,
    age: u32,
    active: bool,
}

ملاحظة مهمة: اسم الـ Struct يبدأ بحرف كبير، واسم الحقل يبدأ بحرف صغير. هذه ليست قاعدة إجبارية، لكنها عادة كل مبرمجي Rust.



2. إنشاء Struct وتعديله

عند إنشاء Struct، يجب أن تعطي قيمة لكل حقل. إذا أردت تعديله لاحقاً، يجب أن يكون المتغير mut:

fn main() {
    let mut user = User {
        username: String::from("khalid"),
        email: String::from("k@example.com"),
        age: 29,
        active: true,
    };

    user.age = 30;
    println!("العمر الجديد: {}", user.age);
}

struct User {
    username: String,
    email: String,
    age: u32,
    active: bool,
}

اختصار الحقول (Field Init Shorthand)

إذا كان اسم المتغير هو نفس اسم الحقل، يمكنك كتابته مرة واحدة فقط:

fn main() {
    let username = String::from("khalid");
    let email = String::from("k@example.com");

    let user = build_user(username, email);
    println!("{}", user.username);
}

fn build_user(username: String, email: String) -> User {
    User {
        username, // بدل username: username
        email,    // بدل email: email
        age: 29,
        active: true,
    }
}

struct User {
    username: String,
    email: String,
    age: u32,
    active: bool,
}

تحديث Struct من Struct آخر (Struct Update Syntax)

يمكنك إنشاء Struct جديد من قديم، مع تغيير حقل واحد فقط:

fn main() {
    let user1 = User {
        username: String::from("khalid"),
        email: String::from("k@example.com"),
        age: 29,
        active: true,
    };

    let user2 = User {
        username: String::from("ali"),
        ..user1 // باقي الحقول من user1
    };

    println!("{} {}", user2.username, user2.email);
}

struct User {
    username: String,
    email: String,
    age: u32,
    active: bool,
}



3. الدوال المرتبطة (impl — Methods)

الـ impl يربط دوالاً بالـ Struct. الدالة التي تأخذ &self تسمى Method، وتستدعيها على القيمة نفسها:

fn main() {
    let rect = Rectangle {
        width: 10,
        height: 20,
    };

    println!("المساحة: {}", rect.area());
    println!("هل مربع؟ {}", rect.is_square());
}

struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }

    fn is_square(&self) -> bool {
        self.width == self.height
    }
}

ملاحظة مهمة: &self تعني أن الدالة تقرأ فقط، و &mut self تعني أنها تعدّل، و self تعني أنها تأخذ الملكية كاملة. اختر ما يناسبك.



4. الدوال المرتبطة بدون self (Associated Functions)

بعض الدوال لا تحتاج قيمة موجودة، بل تُنشئ قيمة جديدة. أشهر مثال هو new:

fn main() {
    let rect = Rectangle::new(10, 20);
    println!("المساحة: {}", rect.area());
}

struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn new(width: u32, height: u32) -> Self {
        Self { width, height }
    }

    fn area(&self) -> u32 {
        self.width * self.height
    }
}

Self هنا تعني نفس نوع الـ Struct، وهي اختصار لـ Rectangle.



5. أنواع أخرى من Structs

Struct المزدوج (Tuple Struct)

يجمع قيمتين بدون أسماء حقول، وهو مفيد عندما يكون المعنى واضحاً من الترتيب:

fn main() {
    let red = Color(255, 0, 0);
    println!("الأحمر: {}", red.0);

    let point = Point(10, 20);
    println!("النقطة: ({}, {})", point.0, point.1);
}

struct Color(i32, i32, i32);
struct Point(i32, i32);

Struct الفارغ (Unit Struct)

Struct بدون أي حقل، يستعمل عندما تريد نوعاً له سلوك فقط، بدون بيانات:

fn main() {
    let config = Config;
    config.print();
}

struct Config;

impl Config {
    fn print(&self) {
        println!("الإعدادات الافتراضية");
    }
}



6. ما هو الـ Enum؟

الـ Enum يمثل قيمة يمكن أن تكون واحدة فقط من حالات محددة. مثلاً الاتجاه يمكن أن يكون شمالاً أو جنوباً أو شرقاً أو غرباً، ولا يمكن أن يكون الاثنين معاً:

fn main() {
    let dir = Direction::North;
    print_direction(dir);
}

enum Direction {
    North,
    South,
    East,
    West,
}

fn print_direction(dir: Direction) {
    match dir {
        Direction::North => println!("شمال"),
        Direction::South => println!("جنوب"),
        Direction::East => println!("شرق"),
        Direction::West => println!("غرب"),
    }
}

ملاحظة مهمة: الـ Enum يمنع القيم غير الصالحة. المترجم يرفض أي حالة غير مذكورة، وهذا يحميك من أخطاء كثيرة.



7. Enum مع بيانات (Enum with Data)

قوة Enum الحقيقية هي أن كل حالة يمكن أن تحمل بيانات مختلفة في شكلها:

fn main() {
    let msg1 = Message::Quit;
    let msg2 = Message::Move { x: 10, y: 20 };
    let msg3 = Message::Write(String::from("مرحباً"));
    let msg4 = Message::ChangeColor(255, 0, 0);

    handle(msg1);
    handle(msg2);
    handle(msg3);
    handle(msg4);
}

enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}

fn handle(msg: Message) {
    match msg {
        Message::Quit => println!("خروج"),
        Message::Move { x, y } => println!("تحرك إلى ({}, {})", x, y),
        Message::Write(text) => println!("رسالة: {text}"),
        Message::ChangeColor(r, g, b) => println!("لون جديد: ({}, {}, {})", r, g, b),
    }
}

Enum مع impl

مثل الـ Struct، الـ Enum يمكن أن يملك دوالاً مرتبطة به:

fn main() {
    let msg = Message::Write(String::from("مرحباً"));
    msg.call();
}

enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}

impl Message {
    fn call(&self) {
        match self {
            Message::Quit => println!("خروج"),
            Message::Move { x, y } => println!("({x}, {y})"),
            Message::Write(text) => println!("{text}"),
            Message::ChangeColor(r, g, b) => println!("({r}, {g}, {b})"),
        }
    }
}



8. Option — قيمة قد توجد أو لا توجد

في لغات كثيرة، القيمة الفارغة null تسبب أخطاء مشهورة. في Rust لا يوجد null، بل يوجد Option:

fn main() {
    let x: Option<i32> = Some(5);
    let y: Option<i32> = None;

    println!("{x:?} {y:?}");

    if let Some(value) = x {
        println!("القيمة موجودة: {value}");
    }

    let result = divide(10.0, 2.0);
    match result {
        Some(v) => println!("النتيجة: {v}"),
        None => println!("لا يمكن القسمة على صفر"),
    }
}

fn divide(a: f64, b: f64) -> Option<f64> {
    if b == 0.0 {
        None
    } else {
        Some(a / b)
    }
}

قاعدة ذهبية: لا تستعمل قيمة فارغة أبداً. استعمل Option، لأنه يجبرك على التعامل مع حالة الغياب.



9. Result — نجاح أو فشل

Result مثل Option، لكنه يحمل سبب الفشل عندما يفشل:

fn main() {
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

سنتعمق في Result في صفحة إدارة الأخطاء، لكن تذكر الآن أنه نوع عادي، وليس استثناءً خفياً.



10. match مع Structs و Enums

الـ match مع الـ Enum يجبرك على تغطية كل الحالات. إذا أضفت حالة جديدة، سيخبرك المترجم بكل الأماكن التي يجب تحديثها:

fn main() {
    let status = Status::Done;
    print_status(status);

    let status2 = Status::New;
    print_status(status2);
}

enum Status {
    New,
    InProgress,
    Done,
}

fn print_status(s: Status) {
    match s {
        Status::New => println!("جديد"),
        Status::InProgress => println!("قيد التنفيذ"),
        Status::Done => println!("مكتمل"),
    }
}

مثال عملي: طلب في متجر

هذا المثال يجمع Struct و Enum و Option معاً في نموذج واقعي:

fn main() {
    let order = Order {
        id: 1,
        status: Status::New,
        note: Some(String::from("توصيل سريع")),
    };

    println!("الطلب {} حالته: {:?}", order.id, order.status);
    if let Some(note) = order.note {
        println!("ملاحظة: {note}");
    }
}

#[derive(Debug)]
enum Status {
    New,
    InProgress,
    Done,
}

struct Order {
    id: u32,
    status: Status,
    note: Option<String>,
}



11. أخطاء شائعة وكيف تصلحها

الخطأ
السبب
الحل
missing field
نسيت حقلاً عند إنشاء Struct
أعطِ قيمة لكل حقل، أو استعمل ..other
cannot move out
حاولت نقل حقل من Struct مستعار
استعمل clone أو مرر &
non-exhaustive patterns
نسيت حالة في match
غطِّ كل الحالات أو أضف _ =>
expected struct, found tuple
خلطت بين Struct عادي و Tuple Struct
انتبه للفرق: {} للأول، () للثاني
cannot borrow as mutable
تحاول التعديل على Struct غير mut
اجعل المتغير let mut

fn main() {
    // ✅ صحيح: كل الحقول موجودة
    let user = User {
        name: String::from("khalid"),
        age: 29,
    };
    println!("{} {}", user.name, user.age);

    // ✅ صحيح: تغطية كل الحالات
    let s = Status::New;
    match s {
        Status::New => println!("جديد"),
        Status::Done => println!("مكتمل"),
        _ => println!("أخرى"),
    }
}

struct User {
    name: String,
    age: u32,
}

enum Status {
    New,
    Done,
    Other,
}



12. الخطوة التالية

بعد إتقان Structs و Enums، انتقل إلى:

[🧠 الملكية والاستعارة (Ownership & Borrowing)](https://ownership-and-borrowing/)
[🎭 Traits و Generics](https://traits-and-generics/)
[📚 الكتب والمراجع](https://home/#-%D8%A7%D9%84%D9%83%D8%AA%D8%A8-%D9%88%D8%A7%D9%84%D9%85%D8%B1%D8%A7%D8%AC%D8%B9)



[⬅ العودة للرئيسية](https://home/)