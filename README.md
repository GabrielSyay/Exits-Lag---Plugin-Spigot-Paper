# ExitsLag

<div align="center">

![ExitsLag Logo](https://i.imgur.com/yourlogo.png)

**The Ultimate Minecraft Server Performance & Optimization Plugin**

[![Minecraft](https://img.shields.io/badge/Minecraft-1.17--1.21-brightgreen.svg)](https://www.spigotmc.org/)
[![Java](https://img.shields.io/badge/Java-16+-orange.svg)](https://www.oracle.com/java/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Discord](https://img.shields.io/discord/your-server-id?color=7289da&label=Discord&logo=discord&logoColor=white)](https://discord.gg/yourserver)

[Features](#features) • [Installation](#installation) • [Documentation](#documentation) • [Support](#support)

</div>

---

## 📋 Overview

ExitsLag is a comprehensive Minecraft server optimization solution that combines performance monitoring, lag prevention, and intelligent resource management. Designed for server owners who want smooth gameplay without compromising features.

### ✨ Key Features

- **🚀 Performance Optimization** - Smart entity/item management, chunk optimization, and real-time monitoring
- **💀 Death Chest System** - Automatic death chests with particle trails, boss bars, and GUI management
- **🎨 TAB List Customization** - Custom headers/footers with platform detection (PC/Console/Mobile via Geyser)
- **🌍 World Protection** - World border management with violation tracking
- **📊 Database Support** - SQLite or MySQL with async operations and automatic backups
- **🌐 Multi-Language** - Full support for EN, PT-BR, ES, IT, RU, ZH-CN
- **🔌 PlaceholderAPI** - Integration with custom placeholders

---

## 🎯 Features

### Performance Optimization
- **Auto Profiles**: Pre-configured profiles for 4GB, 8GB, 16GB, 32GB, and 64GB servers
- **Entity Management**: Automatic entity limiting and cleanup based on server load
- **Item Optimization**: Intelligent item stacking and cleanup
- **Chunk Manager**: Efficient chunk loading without memory leaks
- **Real-Time Monitoring**: Track TPS, memory, entities, and more

### Death Chest System
- **Automatic Death Chests**: Items safely stored when players die
- **Particle Trail Guide**: Beautiful particle effects leading to chests
- **Boss Bar Tracker**: Real-time distance and timer display
- **Multiple Chest Support**: Players can have multiple active death chests
- **GUI Management**: Easy-to-use interface for chest management
- **Configurable Duration**: Set custom expiration times

### TAB List Customization
- **Custom Headers/Footers**: Fully customizable TAB list display
- **Platform Detection**: Shows if players are on PC, Console, or Mobile (Geyser support)
- **Dynamic Placeholders**: TPS, player count, and custom placeholders
- **Version Compatibility**: Works across Minecraft 1.17-1.21 using reflection

### World Protection
- **Per-World Borders**: Set different borders for each world
- **Violation Tracking**: Log and track border violations
- **Auto-Teleport**: Return players to spawn on violation

---

## 📦 Installation

### Requirements
- **Minecraft**: 1.17.x - 1.21.x
- **Server**: Spigot, Paper, or Purpur
- **Java**: 16 or higher
- **RAM**: Minimum 2GB (recommended 4GB+)

### Optional Dependencies
- **PlaceholderAPI**: For using plugin placeholders
- **Geyser-Spigot**: For Bedrock player detection

### Steps
1. Download `ExitsLag-1.0.0.jar` from [Releases](https://github.com/yourusername/exitslag/releases)
2. Stop your server
3. Place the JAR in your `/plugins` folder
4. Start your server
5. Configure files in `/plugins/ExitsLag/`
6. Run `/exitslag reload`
7. Done! ✅

---

## 🔧 Configuration

### Main Configuration (`config.yml`)

```yaml
# Language setting (en_US, pt_BR, es_ES, it_IT, ru_RU, zh_CN)
language: en_US

# Optimization profile (4GB, 8GB, 16GB, 32GB, 64GB, CUSTOM)
active-profile: 8GB

# Database settings
database:
  type: SQLITE  # SQLITE or MYSQL
  auto-save-interval: 5

# Performance monitoring
monitoring:
  enabled: true
  tps-alert-threshold: 17.0
  update-interval: 5

# TAB list customization
tablist:
  enabled: true
  show-platform: true
  update-interval: 20
  header:
    - "&b&l⭐ Welcome to Our Server ⭐"
    - "&7Online: &e{online}&7/&e{max}"
  footer:
    - "&7TPS: {tps_colored}"
```

### Death Chest Configuration (`configs/deathchest.yml`)

```yaml
death-chest:
  enabled: true
  duration: 300  # seconds
  
  hologram:
    enabled: true
    lines:
      - "&c☠ Death Chest"
      - "&7{player}"
  
  particle-trail:
    enabled: true
    particle: REDSTONE
    color: "#FF0000"
    
  boss-bar:
    enabled: true
    color: RED
    style: SOLID
```

For more configuration examples, see the [Wiki](https://github.com/yourusername/exitslag/wiki).

---

## 💻 Commands & Permissions

### Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/exitslag` | Main command menu | `exitslag.use` |
| `/exitslag reload` | Reload configuration | `exitslag.reload` |
| `/exitslag stats` | View performance stats | `exitslag.stats` |
| `/exitslag cleanup` | Manual cleanup | `exitslag.cleanup` |
| `/exitslag gui` | Open admin GUI | `exitslag.gui` |
| `/exitslag deathchest` | Death chest menu | `exitslag.deathchest` |

### Permissions

```
exitslag.*                    # All permissions
exitslag.admin                # Admin features
exitslag.reload               # Reload plugin
exitslag.stats                # View statistics
exitslag.cleanup              # Manual cleanup
exitslag.gui                  # Admin GUI
exitslag.deathchest           # Use death chests
exitslag.bypass               # Bypass restrictions
```

---

## 🔖 PlaceholderAPI

### Available Placeholders

```
%exitslag_tps%              # Current TPS
%exitslag_tps_colored%      # TPS with color
%exitslag_entities%         # Total entity count
%exitslag_chunks%           # Loaded chunk count
%exitslag_memory_used%      # Used memory (MB)
%exitslag_memory_max%       # Max memory (MB)
%exitslag_memory_percent%   # Memory usage percent
%exitslag_player_platform%  # Player platform (PC/Console/Mobile)
```

---

## 🔌 Developer API

### Maven Dependency

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.yourusername</groupId>
    <artifactId>ExitsLag</artifactId>
    <version>1.0.0</version>
    <scope>provided</scope>
</dependency>
```

### Basic Usage

```java
// Get plugin instance
ExitsLag plugin = (ExitsLag) Bukkit.getPluginManager().getPlugin("ExitsLag");

// Access managers
DeathChestManager dcManager = plugin.getDeathChestManager();
PerformanceMonitor monitor = plugin.getPerformanceMonitor();

// Get TPS
double tps = monitor.getCurrentTPS();

// Create death chest
DeathChest chest = dcManager.createDeathChest(player, location, items);
```

For full API documentation, see the [Wiki](https://github.com/yourusername/exitslag/wiki/Developer-API).

---

## 🐛 Troubleshooting

### Common Issues

**Plugin not loading?**
- Check Java version (must be 16+)
- Verify Minecraft version compatibility (1.17-1.21)
- Check console for error messages

**Database connection failed?**
- SQLite: Check folder permissions and disk space
- MySQL: Verify credentials and server status

**Death chests not working?**
- Check if feature is enabled in config
- Verify player has permission `exitslag.deathchest`
- Test in unprotected area

For more help, see the [Troubleshooting Guide](https://github.com/yourusername/exitslag/wiki/Troubleshooting).

---

## 📚 Documentation

- [Installation Guide](https://github.com/yourusername/exitslag/wiki/Installation)
- [Configuration Guide](https://github.com/yourusername/exitslag/wiki/Configuration)
- [Commands & Permissions](https://github.com/yourusername/exitslag/wiki/Commands)
- [Developer API](https://github.com/yourusername/exitslag/wiki/Developer-API)
- [Troubleshooting](https://github.com/yourusername/exitslag/wiki/Troubleshooting)

---

## 🤝 Support

- **Discord**: [Join our server](https://discord.gg/yourserver)
- **Issues**: [Report bugs](https://github.com/yourusername/exitslag/issues)
- **Discussions**: [Ask questions](https://github.com/yourusername/exitslag/discussions)
- **Wiki**: [Full documentation](https://github.com/yourusername/exitslag/wiki)

---

## 🌟 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## ❤️ Acknowledgments

- Thanks to all contributors
- Inspired by the Minecraft server community
- Built with Paper API and HikariCP

---

<div align="center">

**Made with ❤️ for the Minecraft community**

[![Star on GitHub](https://img.shields.io/github/stars/yourusername/exitslag?style=social)](https://github.com/yourusername/exitslag)
[![Follow on GitHub](https://img.shields.io/github/followers/yourusername?style=social)](https://github.com/yourusername)

[⬆ Back to top](#exitslag)

</div>
