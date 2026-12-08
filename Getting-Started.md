# 🚀 البداية — كيف تثبّت Rust على Windows و Linux و Mac

في هذه الصفحة ستتعلم كيف تثبّت Rust على جهازك في أقل من 5 دقائق، وكيف تتأكد أن التثبيت نجح، وكيف تنشئ أول مشروع لك وتشغّله.

لا تثبّت Rust من متجر أو من ملف عشوائي. الطريقة الرسمية الوحيدة هي `rustup`، وهي تدير لك كل شيء: المترجم، مدير الحزم، والتحديثات.

> **روابط سريعة:** [🏠 الرئيسية](https://github.com/khalidaitSahall/rust/wiki/Home) • [🚀 البداية](https://github.com/khalidaitSahall/rust/wiki/Getting-Started) • [📖 الأساسيات](https://github.com/khalidaitSahall/rust/wiki/Asasiyat-Rust) • [🧠 الملكية](https://github.com/khalidaitSahall/rust/wiki/Ownership-and-Borrowing) • [🏗 Structs](https://github.com/khalidaitSahall/rust/wiki/Structs-and-Enums) • [🎭 Traits](https://github.com/khalidaitSahall/rust/wiki/Traits-and-Generics) • [⚠ الأخطاء](https://github.com/khalidaitSahall/rust/wiki/Error-Handling) • [⚡ Concurrency](https://github.com/khalidaitSahall/rust/wiki/Concurrency) • [❓ FAQ](https://github.com/khalidaitSahall/rust/wiki/FAQ)

---

## 1. ما هو `rustup`؟

`rustup` هو الأداة الرسمية لتثبيت Rust وتحديثها. هي التي تثبّت لك:

* `rustc` — المترجم الذي يحوّل كودك إلى برنامج.
* `cargo` — مدير المشاريع والحزم.
* `rustfmt` — منسّق الكود.
* `clippy` — مدقق الأخطاء والنصائح.

```bash
# بعد التثبيت، هذه الأوامر يجب أن تعمل
rustc --version
cargo --version
rustup --version
```

> **قاعدة ذهبية:** إذا ثبّت Rust بدون `rustup`، ستتعب في التحديث والحذف لاحقاً. دائماً ثبّت بـ `rustup`.

---

## 2. التثبيت على Windows

على Windows، هناك طريقتان، اختر واحدة فقط:

**الطريقة الأولى — الأفضل:** حمّل `rustup-init.exe` من الموقع الرسمي `https://rustup.rs`، وشغّله، واضغط Enter للاختيار الافتراضي.

**الطريقة الثانية:** باستعمال `winget` في PowerShell.

```powershell
# في PowerShell — تثبيت Rust باستعمال winget
winget install Rustlang.Rustup

# بعد التثبيت، أغلق PowerShell وافتحه من جديد
# حتى يتم تحميل المسارات الجديدة
rustc --version
cargo --version
```

### ماذا تحتاج قبل التثبيت على Windows؟

على Windows، Rust يحتاج أدوات بناء C++. إذا لم تكن عندك، سيخبرك `rustup` بذلك أثناء التثبيت.

```powershell
# إذا طلب منك Visual Studio Build Tools
# حمّلها من: https://visualstudio.microsoft.com/visual-cpp-build-tools/
# واختر: Desktop development with C++
# ثم أعد تشغيل التثبيت

# للتأكد أن كل شيء يعمل
cargo --version
```

> **ملاحظة مهمة:** بعد التثبيت على Windows، يجب أن تغلق نافذة Terminal وتفتحها من جديد. إذا لم تفعل، سيقول لك أن `cargo` غير موجود، مع أنه مثبّت فعلاً.

---

## 3. التثبيت على Linux

على Linux، التثبيت بسطر واحد في Terminal. افتح Terminal والصق الأمر الرسمي من `https://rustup.rs`.

```bash
# في Terminal — التثبيت الرسمي على Linux
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# بعد التثبيت، حمّل المسار في نفس الجلسة
source "$HOME/.cargo/env"

# التأكد من التثبيت
rustc --version
cargo --version
```

### إذا لم يكن `curl` مثبّتاً

```bash
# على Ubuntu / Debian
sudo apt update
sudo apt install curl build-essential

# على Fedora
sudo dnf install curl gcc

# ثم أعد أمر التثبيت
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

> **قاعدة ذهبية:** لا تثبّت Rust بـ `sudo apt install rustc` أو `sudo apt install cargo`، لأن نسخة المتجر تكون قديمة جداً. دائماً استعمل `rustup`.

---

## 4. التثبيت على Mac

على Mac، نفس أمر Linux يعمل، لأن Mac نظام Unix مثل Linux.

```bash
# في Terminal على Mac — نفس الأمر الرسمي
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# حمّل المسار
source "$HOME/.cargo/env"

# التأكد
rustc --version
cargo --version
```

### التثبيت بـ Homebrew — بديل

إذا كنت تستعمل Homebrew، يمكنك التثبيت به، لكن `rustup` يبقى أفضل للتحديث.

```bash
# بديل باستعمال Homebrew
brew install rustup

# ثم ثبّت Rust عن طريق rustup
rustup-init

# التأكد
rustc --version
cargo --version
```

> **ملاحظة مهمة:** على Mac الجديد (M1 / M2 / M3)، لا تقلق. `rustup` يكتشف المعمارية تلقائياً ويثبّت النسخة الصحيحة.

---

## 5. التأكد أن التثبيت نجح

بعد التثبيت، نفّذ هذه الأوامر الثلاثة. إذا أعطتك أرقام إصدارات، فالتثبيت نجح.

```bash
rustc --version
# مثال: rustc 1.85.0

cargo --version
# مثال: cargo 1.85.0

rustup --version
# مثال: rustup 1.28.0
```

### إذا ظهر `command not found`

هذا يعني أن المسار لم يتم تحميله. الحل يختلف حسب نظامك.

```bash
# على Linux و Mac — حمّل المسار يدوياً
source "$HOME/.cargo/env"

# ثم جرّب من جديد
cargo --version

# إذا أردت أن يبقى دائماً، أضفه لملف البداية
echo 'source "$HOME/.cargo/env"' >> ~/.bashrc
# أو على zsh (Mac الجديد)
echo 'source "$HOME/.cargo/env"' >> ~/.zshrc
```

```powershell
# على Windows — أغلق PowerShell وافتحه من جديد
# ثم جرّب
cargo --version
```

---

## 6. تحديث Rust وحذفها

Rust تتحدث كثيراً. تحديثها سهل جداً بـ `rustup`.

```bash
# تحديث Rust لآخر إصدار — يعمل على Windows و Linux و Mac
rustup update

# معرفة النسخ المثبتة
rustup show

# حذف Rust كاملاً إذا أردت
rustup self uninstall
```

> **قاعدة مهمة:** حدّث Rust مرة كل شهر على الأقل. التحديثات تجلب تحسينات في السرعة ورسائل أخطاء أوضح، وغالباً لا تكسر كودك القديم.

---

## 7. المحرر المناسب — VS Code

أفضل محرر للمبتدئين هو VS Code مع إضافة Rust الرسمية. الإضافة تعطيك إكمالاً تلقائياً، وتنبيهات أخطاء، وتنسيقاً تلقائياً.

```bash
# ثبّت VS Code من: https://code.visualstudio.com/
# ثم داخل VS Code، ثبّت الإضافات التالية:

# 1. rust-analyzer — الأهم، لا تشتغل بدونها
# 2. CodeLLDB — للتصحيح Debugging (اختياري)
# 3. Even Better TOML — لملف Cargo.toml
```

### إعدادات مهمة في VS Code

```json
// في settings.json داخل VS Code
{
    "editor.formatOnSave": true,
    "rust-analyzer.check.command": "clippy"
}
```

> **ملاحظة مهمة:** لا تثبّت إضافة Rust القديمة `Rust` فقط. الإضافة الصحيحة اسمها `rust-analyzer`، وهي التي يستعملها كل المطورين الآن.

---

## 8. أول مشروع لك — Hello World

الآن بعد التثبيت، أنشئ أول مشروع بـ `cargo`. لا تكتب ملفات يدوياً، دع `cargo` ينشئها لك.

```bash
# إنشاء مشروع جديد
cargo new hello_rust

# الدخول للمشروع
cd hello_rust

# عرض الملفات
ls
# أو على Windows
dir
```

ستجد هذا الهيكل:

```text
hello_rust/
├── Cargo.toml      # معلومات المشروع والمكتبات
└── src/
    └── main.rs     # الكود الرئيسي
```

```rust
// هذا هو محتوى src/main.rs الافتراضي
fn main() {
    println!("Hello, world!");
}
```

### تشغيل المشروع

```bash
# تشغيل المشروع — يبني ويشغّل في أمر واحد
cargo run

# النتيجة:
# Hello, world!

# فحص الأخطاء بسرعة بدون بناء كامل
cargo check

# بناء المشروع بدون تشغيل
cargo build
```

> **قاعدة ذهبية:** استعمل `cargo run` للتطوير، و `cargo check` للفحص السريع أثناء الكتابة. `cargo check` أسرع بكثير من `cargo build`.

---

## 9. ملف `Cargo.toml` — ما هو؟

`Cargo.toml` هو بطاقة هوية مشروعك. فيه اسم المشروع، إصداره، والمكتبات التي يستعملها.

```toml
# مثال لملف Cargo.toml
[package]
name = "hello_rust"
version = "0.1.0"
edition = "2021"

[dependencies]
# هنا تضيف المكتبات لاحقاً
# مثال: rand = "0.8"
```

```bash
# إضافة مكتبة جديدة — مثال: مكتبة الأرقام العشوائية
cargo add rand

# أو أضفها يدوياً في Cargo.toml ثم نفّذ
cargo build
```

---

## 10. مثال عملي: مشروع كامل من الصفر

هذا المثال يجمع كل ما تعلمناه: إنشاء مشروع، كتابة كود، وتشغيله.

```bash
# 1. إنشاء المشروع
cargo new my_first_app
cd my_first_app

# 2. افتح src/main.rs في VS Code واكتب الكود في الأسفل
code src/main.rs

# 3. شغّل المشروع
cargo run
```

```rust
// الصق هذا الكود في src/main.rs
fn main() {
    println!("مرحباً، أنا أتعلم Rust!");

    let name = "khalid";
    let age = 25;

    println!("اسمي {name} وعمري {age}");

    for i in 1..4 {
        println!("محاولة {i}: ما زلت أتعلم!");
    }

    println!("تم! Rust تعمل على جهازي ✅");
}
```

```bash
# النتيجة المتوقعة:
# مرحباً، أنا أتعلم Rust!
# اسمي khalid وعمري 25
# محاولة 1: ما زلت أتعلم!
# محاولة 2: ما زلت أتعلم!
# محاولة 3: ما زلت أتعلم!
# تم! Rust تعمل على جهازي ✅
```

---

## 11. أخطاء شائعة وكيف تصلحها

| الخطأ | السبب | الحل |
|-------|-------|-----|
| `cargo: command not found` | المسار لم يتم تحميله | أغلق Terminal وافتحه من جديد، أو `source "$HOME/.cargo/env"` |
| `rustup: command not found` | التثبيت لم يكتمل | أعد تشغيل أمر التثبيت من `https://rustup.rs` |
| `linker not found` على Linux | أدوات البناء غير مثبتة | `sudo apt install build-essential` |
| `linker not found` على Windows | Build Tools غير مثبتة | ثبّت Visual Studio Build Tools مع C++ |
| `permission denied` | تحاول التثبيت في مجلد محمي | لا تستعمل `sudo` مع `rustup`، ثبّته كمستخدم عادي |
| `edition 2021 is unstable` | إصدار Rust قديم جداً | نفّذ `rustup update` |
| `cargo run` بطيء أول مرة | أول بناء يحمّل المكتبات | هذا طبيعي، المرة الثانية ستكون أسرع |
| VS Code لا يعرف Rust | إضافة `rust-analyzer` غير مثبتة | ثبّت `rust-analyzer` وأعد فتح VS Code |

```bash
# ✅ فحص سريع إذا واجهت مشكلة
rustc --version
cargo --version
rustup show

# ✅ إذا كان كل شيء يعمل، المشكلة ليست في التثبيت بل في الكود
cargo check

# ✅ إذا أردت البدء من جديد نظيفاً
rustup update
cargo clean
cargo run
```

---

## 12. الخطوة التالية

بعد التثبيت والتأكد أن أول مشروع يعمل، انتقل إلى:

* [📖 الأساسيات](https://github.com/khalidaitSahall/rust/wiki/Asasiyat-Rust)
* [🧠 الملكية والاستعارة](https://github.com/khalidaitSahall/rust/wiki/Ownership-and-Borrowing)
* [🏗 Structs و Enums](https://github.com/khalidaitSahall/rust/wiki/Structs-and-Enums)
* [🎭 Traits و Generics](https://github.com/khalidaitSahall/rust/wiki/Traits-and-Generics)
* [⚠ إدارة الأخطاء](https://github.com/khalidaitSahall/rust/wiki/Error-Handling)
* [⚡ Concurrency](https://github.com/khalidaitSahall/rust/wiki/Concurrency)
* [❓ الأسئلة الشائعة](https://github.com/khalidaitSahall/rust/wiki/FAQ)

---

[⬅ العودة للرئيسية](https://github.com/khalidaitSahall/rust/wiki/Home)
