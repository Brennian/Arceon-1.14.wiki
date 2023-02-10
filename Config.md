**[🡄 back](https://github.com/Brennian/Arceon-1.14/wiki)**

# Config

As of update 0.4.0, Arceon now offers a config located at: `/plugins/Arceon/config.yml`

If your config is missing any values, you may reference the [default config](#default-configurations) for your version.

# Settings

### bStats Metrics

Can the plugin collect anonymous usage metrics? \
Arceon metrics page: https://bstats.org/plugin/bukkit/Arceon/6481

Note: the server must be restarted if you change this value. \
Find global bStats settings in: `/plugins/bStats/config.yml`

```yaml
bstats-metrics: true
```

### Selection Outline Particle

The particle type used to outline selections (such as the Loft tool). \
Available particles can be found at: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html

```yaml
selection-outline-particle: FLAME
```

### Masks

Mask toggles. \
All masks are enabled by default.

### Patterns

Pattern toggles. \
All patterns are enabled by default.

# Default Configurations

- [**Latest** default config](https://github.com/Brennian/Arceon-1.14/blob/master/config.yml)
- [`v0.4.0` default config](
https://github.com/Brennian/Arceon-1.14/blob/7e696b93b8096c289c19d957d928190fe7645942/config.yml)