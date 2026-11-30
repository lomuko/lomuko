### Hi 👋

```kotlin
class AboutMe {

    val name = "👤 David Tortajada"
    val username = "lomuko"
    val role = "Senior Backend Developer | Java, Spring Boot & AWS"
    val website = "https://davidtor.es"
    val languages = listOf("Spanish (Native)", "English (B2)")

    val techStack = mapOf(
        "Core Backend" to listOf("Java", "Spring Boot", "REST APIs", "JPA/Hibernate"),
        "Cloud & DevOps" to listOf("AWS (EC2, S3, RDS, Lambda, IAM)", "Docker", "Git", "CI/CD"),
        "Databases & Web" to listOf("SQL", "PostgreSQL", "MySQL", "HTML5/CSS3"),
        "Enterprise & Other" to listOf("Intershop", "Tridion", "Scala", "Play Framework", "Scrum")
    )

    val currentFocus = listOf(
        "✅ Building reliable backend services & APIs with Java and Spring Boot",
        "✅ Cloud deployments and scalable solutions on AWS",
        "✅ Clean, maintainable code & solid execution in Agile teams",
        "✅ Boosting daily development workflows with AI tools"
    )

    val tools = listOf(
        "Cursor",
        "Claude Code"
    )

    val philosophy = """
        Hands-on backend developer focused on writing clean,
        maintainable code that solves real business problems.

        I combine solid Java & cloud fundamentals with AI as a
        daily coding partner to deliver reliable software efficiently.
    """.trimIndent()

    fun sayHello() {
        println("Hi! I'm $name 👋")
        println("\n💡 Currently focused on:")
        currentFocus.forEach { println(it) }
        println("\n🚀 Open to Senior Backend Developer roles (Java / Spring Boot / AWS)")
        println("🌐 Check out my work at $website")
    }
}

fun main() {
    AboutMe().sayHello()
}
