### Hi 👋

```kotlin
class AboutMe {

    val name = "👤 David Tortajada"
    val username = "lomuko"
    val role = "AI-Driven Software Engineer"
    val website = "https://davidtor.es"

    val currentFocus = listOf(
        "✅ AI-driven software development",
        "✅ Building complete applications with AI",
        "✅ AI-powered development workflows",
        "✅ Product engineering & software architecture"
    )

    val tools = listOf(
        "Claude Code",
        "Cursor"
    )

    val philosophy = """
        I believe AI is transforming the way software
        is built.

        I use AI as a development partner to turn ideas
        into functional, maintainable and real-world
        software products.
    """.trimIndent()

    fun sayHello() {
        println("Hi! I'm $name 👋")
        println("\n💡 Currently focused on:")
        currentFocus.forEach { println(it) }
        println("Building software with AI 🚀")
        println("Let's create something meaningful!")
    }
}

fun main() {
    AboutMe().sayHello()
}
