# Android-Interview-Prep-Guide

Excellent. Since you’re preparing for a Lead Android Engineer interview, I’ll explain each topic at the depth expected in senior platform interviews, including follow-up questions interviewers commonly ask.

⸻

Kotlin Interview Guide - Part 1

Kotlin Fundamentals

⸻

1. What is the difference between val and var?

This is almost always the first Kotlin interview question.

Answer

Kotlin has two ways to declare variables.

val name = "Aneesh"
var age = 30

val

Read-only reference.

Once assigned, it cannot point to another object.

val x = 10
x = 20   // Compilation Error

Think of it as Java’s final.

⸻

var

Mutable reference.

var x = 10
x = 20

Allowed.

⸻

Common misunderstanding

Many people think val makes the object immutable.

It doesn’t.

Example

val list = mutableListOf(1,2)
list.add(3)

Works.

Why?

Because

Reference

is immutable.

Object isn’t.

You cannot do

list = mutableListOf()

⸻

Interview Follow-up

Q: Is val immutable?

Good answer:

No.

val only makes the reference immutable.
The underlying object can still be mutable.

⸻

When to use?

Use val by default.

Only use var when reassignment is necessary.

Google recommends this.

⸻

Follow-up

Why should we prefer val?

Expected answer

* Easier reasoning
* Thread safer
* Less accidental mutation
* Better functional programming
* Compiler optimizations

⸻

2. What is const?

Definition

Compile-time constant.

const val PI = 3.14

⸻

Normal val

val x = getValue()

Value decided at runtime.

⸻

const

Known during compilation.

Compiler replaces it directly.

Example

const val APP_NAME = "Agoda"

Compiler generates

println("Agoda")

instead of

println(APP_NAME)

⸻

Restrictions

Must be

* top-level

or

* inside object

or

* companion object

Only

String
Int
Long
Double
Boolean

Cannot

const val list = mutableListOf()

Compilation error.

⸻

Why?

Compiler must know value before runtime.

Objects aren’t compile-time constants.

⸻

Use cases

API URLs

const val BASE_URL

Intent keys

Database names

Preference keys

⸻

Follow-up

Difference

const val
val

const	val
Compile time	Runtime
Primitive/String only	Any object
Static field generated	Getter generated

⸻

3. lateinit

One of the favorite questions.

⸻

Problem

Suppose

class User {
    var repository: Repository
}

Compiler says

Property must be initialized.

⸻

Initialize?

Maybe impossible.

Dependency Injection will initialize later.

⸻

Solution

lateinit var repository: Repository

⸻

Meaning

“I promise I’ll initialize before using.”

⸻

Example

lateinit var binding: ActivityMainBinding

Later

binding = ActivityMainBinding.inflate(layoutInflater)

⸻

Rules

Only

var
Non-null
Reference type

Cannot

lateinit val

Cannot

lateinit Int

Primitive not allowed.

⸻

Why?

Primitive always has default value.

No need for lateinit.

⸻

Check initialization

if (::binding.isInitialized) {
}

⸻

Agoda Follow-up

Why not nullable?

Instead of

var repo: Repo? = null

Use

lateinit var repo

Advantages

* Cleaner
* No null checks
* Expresses required dependency

⸻

4. lazy

Lazy initialization.

Object created only when first used.

Example

val database by lazy {
    createDatabase()
}

Nothing happens.

Later

database.insert()

Now object created.

⸻

Internally

First access
↓
Initialize
↓
Store object
↓
Future accesses
↓
Return stored object

⸻

Thread Safety

Default

LazyThreadSafetyMode.SYNCHRONIZED

Can use

PUBLICATION

or

NONE

⸻

Android Example

Heavy repository

private val repository by lazy {
    Repository()
}

Avoids unnecessary initialization.

⸻

Interview Question

Difference

lateinit vs lazy

lateinit	lazy
var	val
Manual initialization	Automatic
Mutable	Immutable
Not thread-safe by itself	Thread-safe by default
Dependency Injection	Expensive object creation

⸻

Follow-up

Why is lazy val?

Because initialization happens only once.

Changing reference later would break lazy guarantees.

⸻

5. init block

Runs immediately after primary constructor.

Example

class User(name: String) {
    init {
        println(name)
    }
}

Runs

Before object returned.

⸻

Multiple init blocks

Allowed.

init {
}
init {
}

Executed in order.

⸻

Use cases

Validation

require(age > 0)

Logging

Dependency setup

⸻

Follow-up

Constructor vs init

Constructor

Receives parameters.

init

Contains initialization logic.

⸻

6. Data Class

Designed for storing data.

Example

data class User(
    val id: Int,
    val name: String
)

Compiler automatically generates

* equals()
* hashCode()
* copy()
* toString()
* componentN()

⸻

Without data class

Need

equals
hashCode
toString
copy

Manually.

⸻

Example

val u1 = User(1,"A")
val u2 = u1.copy(name="B")

Output

User(1,"B")

⸻

Agoda Follow-up

Why use immutable data classes?

* Easier state management
* Safer concurrency
* Better Compose compatibility
* Cleaner MVVM architecture

⸻

7. Companion Object

Kotlin has no static keyword.

Instead

class User {
    companion object {
        fun create() {
        }
    }
}

Call

User.create()

Looks static.

Actually

Singleton object.

⸻

Can implement interfaces.

companion object : Comparator<User>

⸻

Why not static?

Everything in Kotlin is object-oriented.

Even “static” behavior is implemented using objects.

⸻

Agoda Follow-up

Difference

object

vs

companion object

object	companion
Singleton class	Singleton tied to enclosing class
Independent	Accessed as ClassName.member

⸻

8. Object Declaration (Singleton)

object Database {
    fun connect() {}
}

Only one instance exists.

Thread-safe.

Initialized lazily.

⸻

Advantages over Java Singleton

No double-checked locking.

No synchronized block.

No boilerplate.

⸻

9. Visibility Modifiers

Kotlin has four.

public
private
protected
internal

⸻

public

Visible everywhere.

Default.

⸻

private

Visible only inside declaring scope.

⸻

protected

Visible

Subclass only.

Not package.

Unlike Java.

⸻

internal

Visible inside same module.

Module means

* Android app
* Library
* Gradle module

Excellent for hiding APIs from other modules.

⸻

Follow-up

Difference

internal vs public

internal hides implementation from consumers outside the module while still allowing access throughout the module. This is useful in modular Android projects to expose only the intended public API.

⸻

10. open keyword

Everything in Kotlin is final.

Example

class Animal

Cannot inherit.

Need

open class Animal

Now

class Dog : Animal()

works.

⸻

Why final by default?

Performance.

Security.

Avoid accidental inheritance.

Encourages composition over inheritance.

⸻

Interview Question

Difference

open

vs

public

open	                 public
Controls inheritance Controls visibility

A class can be:

public class A

Visible everywhere

but

cannot be inherited.

⸻

Part 1 Summary

You should now be comfortable explaining:

* ✅ val vs var
* ✅ const
* ✅ lateinit
* ✅ lazy
* ✅ init
* ✅ data class
* ✅ companion object
* ✅ object (Singleton)
* ✅ Visibility modifiers
* ✅ open vs public

These are foundational questions that are frequently asked early in Android platform interviews.

Next: Part 2 – Advanced Kotlin, where we’ll cover:

* Extension functions
* Higher-order functions
* Lambdas
* Inline functions
* noinline
* crossinline
* reified
* Scope functions (let, run, with, apply, also)
* Infix functions
* Labels
* Delegates
* @JvmStatic, @JvmField, and @JvmOverloads

These topics are especially common in senior Android interviews because they assess your understanding of Kotlin’s language features and performance implications.




Excellent. This is where Lead Android Engineer interviews become more challenging. Companies like Agoda often ask follow-up questions such as “How does the compiler implement this?”, “What’s the runtime cost?”, and “When would you avoid using this feature?”

⸻

Kotlin Interview Guide – Part 2

Advanced Kotlin

⸻

1. Extension Functions

What are Extension Functions?

Extension functions allow you to add new functionality to an existing class without modifying or inheriting from it.

Syntax

fun ClassName.functionName() {
    // implementation
}

Example

fun String.isEmail(): Boolean {
    return contains("@")
}

Usage

val email = "abc@gmail.com"
println(email.isEmail())

Output

true

⸻

Why do we need Extension Functions?

Without them:

class StringUtils {
    fun isEmail(str: String): Boolean {
        return str.contains("@")
    }
}

Usage

StringUtils().isEmail(email)

With extensions

email.isEmail()

Much cleaner.

⸻

Android Examples

Extension on View

fun View.visible() {
    visibility = View.VISIBLE
}
fun View.gone() {
    visibility = View.GONE
}

Usage

button.visible()

⸻

Extension on Context

fun Context.toast(message: String) {
    Toast.makeText(this, message, Toast.LENGTH_SHORT).show()
}

Usage

context.toast("Success")

⸻

How do Extension Functions work internally?

This is a favorite senior interview question.

They are not real member functions.

Compiler converts

fun String.isEmail() {}

to something similar to Java

public static boolean isEmail(String receiver)

The receiver becomes the first parameter.

No modification happens to the original class.

⸻

Can Extension Functions access private members?

No.

Example

class User {
    private val age = 20
}

Extension

fun User.printAge() {
    println(age)
}

Compilation error.

Because extension functions are resolved statically.

⸻

Extension Function vs Inheritance

Extension Function	Inheritance
Doesn’t modify class	Creates subclass
No object hierarchy	New class
Static dispatch	Dynamic dispatch

⸻

Interview Question

Can we override Extension Functions?

No.

Extensions are resolved statically.

Example

open class Animal
class Dog : Animal()

Extensions

fun Animal.sound() = "Animal"
fun Dog.sound() = "Dog"

Now

val animal: Animal = Dog()
println(animal.sound())

Output

Animal

Not

Dog

Because resolution happens at compile time.

⸻

Follow-up

Q: When should you avoid Extension Functions?

Answer:

* When accessing private state is required
* When polymorphism is needed
* When behavior belongs inside the original class
* Avoid creating hundreds of unrelated extensions that hurt discoverability

⸻

2. Higher-Order Functions

Definition

A Higher-Order Function is a function that:

* takes another function as a parameter, or
* returns another function.

⸻

Example

fun calculate(
    a: Int,
    b: Int,
    operation: (Int, Int) -> Int
): Int {
    return operation(a, b)
}

Usage

val result = calculate(10, 20) { x, y ->
    x + y
}

Output

30

⸻

Why are Higher-Order Functions important?

Many Kotlin APIs are built on them.

Examples

map()
filter()
forEach()
apply()
let()
run()
fold()

All receive functions.

⸻

Android Example

button.setOnClickListener {
}

The lambda passed is a Higher-Order Function.

⸻

Agoda Follow-up

Why are Higher-Order Functions expensive?

Because every lambda usually creates a function object.

Solution

inline

We’ll cover this shortly.

⸻

3. Function Returning Another Function

Interview question.

Example

fun multiplier(
    factor: Int
): (Int) -> Int {
    return { number ->
        number * factor
    }
}

Usage

val double = multiplier(2)
println(double(5))

Output

10

⸻

Real-world example

Validation

fun minLength(length: Int): (String) -> Boolean {
    return {
        it.length >= length
    }
}

Usage

val validator = minLength(6)
validator("Android")

⸻

4. Lambdas

A Lambda is an anonymous function.

Instead of

fun add(a: Int, b: Int): Int {
    return a + b
}

We write

{ a: Int, b: Int ->
    a + b
}

⸻

Syntax

{ parameters -> body }

⸻

Example

val square = { x: Int ->
    x * x
}

Usage

println(square(5))

Output

25

⸻

Implicit “it”

Instead of

list.map { number ->
    number * 2
}

Write

list.map {
    it * 2
}

⸻

Capturing Variables

var count = 0
list.forEach {
    count++
}

Lambda captures outside variables.

⸻

Follow-up

Do lambdas allocate memory?

Yes.

Normally every lambda creates a function object.

Example

list.forEach {
}

Compiler creates an object implementing Function1.

This allocation is why inline exists.

⸻

5. Inline Functions

This is one of the most important Kotlin interview topics.

⸻

Problem

Normal Higher-Order Function

fun execute(action: () -> Unit) {
    action()
}

Usage

execute {
    println("Hello")
}

Compiler generates

Lambda object
↓
Function call
↓
invoke()

Extra allocation.

⸻

Solution

inline fun execute(
    action: () -> Unit
) {
    action()
}

Compiler copies the function body directly into the call site.

Instead of

execute {
}

Compiler generates approximately

println("Hello")

No object creation.

No invoke call.

⸻

Benefits

* Faster
* Less GC pressure
* Better performance
* Eliminates lambda allocations

⸻

Where is inline used?

Almost every collection operator.

list.forEach {}
list.map {}
list.filter {}
apply {}
also {}
run {}
let {}

⸻

When NOT to use inline?

Do not inline

* Huge functions
* Recursive functions
* Large code blocks

Inlining duplicates code.

Can increase APK size.

⸻

Follow-up

Why are collection operators inline?

Because they are called millions of times.

Avoiding allocations improves performance.

⸻

6. noinline

Normally

inline fun execute(
    block: () -> Unit
)

Compiler inlines block.

Suppose one lambda should NOT be inlined.

inline fun example(
    first: () -> Unit,
    noinline second: () -> Unit
)

Only

first

is inlined.

Second remains an object.

⸻

Why?

Sometimes we need to store lambda.

callbacks.add(second)

Impossible if fully inlined.

⸻

Interview Question

Why can’t inline lambdas be stored?

Because after inlining there is no lambda object left.

⸻

7. crossinline

Suppose

inline fun execute(
    action: () -> Unit
) {
    action()
}

Usage

execute {
    return
}

Allowed.

This is called a non-local return—the return exits the caller, not just the lambda.

Sometimes this is unsafe.

Example

inline fun example(
    crossinline action: () -> Unit
) {
    Runnable {
        action()
    }
}

Now

return

inside lambda is forbidden.

⸻

Why?

The lambda executes later inside another object (Runnable). Allowing a non-local return would be invalid because the original calling function may have already returned.

⸻

Difference

Keyword	Meaning
inline	Inline lambda
noinline	Don’t inline lambda
crossinline	Inline lambda but disallow non-local returns

⸻

Follow-up

Q: Why does crossinline exist?

Answer:

It prevents non-local returns from lambdas that are invoked in a different execution context, making the generated code safe and predictable.

⸻

Part 2 Summary

You have now covered:

* ✅ Extension Functions
* ✅ Higher-Order Functions
* ✅ Functions Returning Functions
* ✅ Lambdas
* ✅ Inline Functions
* ✅ noinline
* ✅ crossinline

These topics are heavily tested because they demonstrate understanding of Kotlin’s language design and runtime behavior.

⸻

Next (Part 2B)

We’ll continue with the remaining advanced Kotlin topics:

* Reified generics
* Scope Functions (let, run, with, apply, also)
* apply vs with
* Labels
* Infix functions
* Delegates (lazy, observable, vetoable, custom delegates)
* @JvmStatic
* @JvmField
* @JvmOverloads

These are among the most frequently asked Kotlin topics in senior Android interviews, especially when discussing interoperability, DSLs, and clean API design.