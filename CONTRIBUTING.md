# Contributing to ExitsLag

First off, thank you for considering contributing to ExitsLag! 🎉

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)

## 📜 Code of Conduct

This project follows a simple code of conduct:
- Be respectful and inclusive
- Provide constructive feedback
- Focus on what is best for the community

## 🤝 How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues. When creating a bug report, include:

- **Clear title** and description
- **Steps to reproduce** the problem
- **Expected behavior** vs **actual behavior**
- **Minecraft/Server version** and **Java version**
- **Plugin version** and **configuration** (if relevant)
- **Console logs** with errors

### Suggesting Features

Feature suggestions are welcome! Please:
- Check if the feature already exists or is planned
- Provide a clear use case
- Explain why it would be useful
- Consider implementation complexity

### Code Contributions

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

## 🛠️ Development Setup

### Prerequisites

- Java 16 or higher
- Maven 3.8+
- Git
- IDE (IntelliJ IDEA recommended)

### Building from Source

The compiled JAR will be in `target/ExitsLag-1.0.0.jar`

### Project Structure

```
exitslag/
├── src/main/java/com/exitslag/
│   ├── commands/        # Command executors
│   ├── config/          # Configuration management
│   ├── database/        # Database operations
│   ├── gui/             # GUI interfaces
│   ├── listeners/       # Event listeners
│   ├── managers/        # Feature managers
│   ├── models/          # Data models
│   └── utils/           # Utility classes
├── src/main/resources/
│   ├── configs/         # Configuration files
│   └── languages/       # Translation files
└── pom.xml
```

## 🔄 Pull Request Process

1. **Update documentation** if needed
2. **Test thoroughly** on multiple MC versions
3. **Follow coding standards** (see below)
4. **Write clear commit messages**
5. **Update CHANGELOG.md** if applicable

### Commit Message Format

```
type: subject

body (optional)

footer (optional)
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `test`: Adding tests
- `chore`: Maintenance tasks

Example:
```
feat: add particle color customization for death chests

Allow players to choose custom colors for particle trails
leading to their death chests via GUI.

Closes #123
```

## 📝 Coding Standards

### Java Style

- **Indentation**: 4 spaces (no tabs)
- **Line length**: Max 120 characters
- **Naming**:
  - Classes: `PascalCase`
  - Methods: `camelCase`
  - Variables: `camelCase`
  - Constants: `UPPER_SNAKE_CASE`

### Best Practices

```java
// ✅ Good
public class DeathChestManager {
    private static final int DEFAULT_DURATION = 300;
    
    public void createDeathChest(Player player, Location location) {
        // Clear implementation
    }
}

// ❌ Bad
public class deathchestmanager {
    public void CreateDeathChest(Player p, Location l) {
        // Unclear implementation
    }
}
```

### Documentation

- Add JavaDoc for public methods and classes
- Use `@param`, `@return`, `@throws` tags
- Include usage examples for complex methods

```java
/**
 * Creates a death chest at the specified location
 * 
 * @param player The player who died
 * @param location The location where the chest should be created
 * @param items The items to store in the chest
 * @return The created DeathChest object
 * @throws IllegalArgumentException if location is null
 */
public DeathChest createDeathChest(Player player, Location location, List<ItemStack> items) {
    // Implementation
}
```

### Testing

- Test on multiple Minecraft versions (1.17, 1.20, 1.21)
- Test with both Spigot and Paper
- Test edge cases and error conditions
- Verify performance impact

### Performance

- Use async operations for heavy tasks
- Avoid blocking the main thread
- Cache frequently accessed data
- Clean up resources properly

## 🌐 Adding Translations

To add a new language:

1. Copy `src/main/resources/languages/en_US.yml`
2. Rename to your language code (e.g., `fr_FR.yml`)
3. Translate all messages
4. Add language to `ConfigManager.java`
5. Update documentation

## 🐛 Debugging

Enable debug mode in `config.yml`:
```yaml
debug: true
```

This will show detailed logs for troubleshooting.

## 📞 Questions?

- **Discord**: [Join our server](https://discord.gg/yourserver)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/exitslag/discussions)

## 📜 License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing to ExitsLag! 🚀
