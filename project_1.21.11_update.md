---
name: opac-bluemap-integration 1.21.11 update notes
description: Full record of what was changed to port opac-bluemap-integration from 1.21.1 to 1.21.11, including dependency versions and breaking API changes
type: project
---

# opac-bluemap-integration — 1.21.1 → 1.21.11 Update

## Reference projects
- Working 1.21.11 mod: `C:\Users\mateu\Downloads\PROGRAMACAO\Projetos\Fabric-Mods\offline-uuid-fix`
- Minecraft decompiled source: `C:\Users\mateu\Downloads\PROGRAMACAO\Projetos\Fabric-Mods\minecraft-source\1.21.11-decompiled`

---

## gradle/wrapper/gradle-wrapper.properties
- Gradle: `8.8` → `9.2.1` (Loom 1.14 requires Gradle 9.2+)

```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-9.2.1-bin.zip
validateDistributionUrl=true
```

---

## gradle.properties

| Property | Old | New |
|---|---|---|
| `minecraft_version` | `1.21.1` | `1.21.11` |
| `minecraft_version_range` | `>=1.21 <1.22` | `>=1.21.11 <1.22` |
| `loader_version` | `0.15.11` | `0.18.2` |
| `fabric_version` | `0.102.0+1.21.1` | `0.139.4+1.21.11` |

---

## build.gradle

### Plugins
- Loom: `1.7-SNAPSHOT` → `1.14-SNAPSHOT`
- Removed `io.github.juuxel.loom-quiltflower:1.8.0` (incompatible with Loom 1.14 / Gradle 9)

### `archivesBaseName` removed from `java {}` extension (Gradle 9 breaking change)
Move to top-level `base {}` block:
```gradle
base {
    archivesName = project.archives_base_name
}
```
And in the `jar` task:
```gradle
jar {
    from("LICENSE") {
        rename { "${it}_${project.base.archivesName}" }
    }
}
```

### Repositories
- Removed Fuzss maven (`https://raw.githubusercontent.com/Fuzss/modresources/main/maven/`)
  — forgeconfigapiport switched to Modrinth

### Dependencies

| Dependency | Old | New |
|---|---|---|
| Parchment | `parchment-1.21:2024.07.28` | `parchment-1.21.11:2025.12.20` |
| OpenPAC | `maven.modrinth:open-parties-and-claims:fabric-1.21-0.23.1` | `maven.modrinth:open-parties-and-claims:fabric-1.21.11-0.25.10` |
| ForgeConfigApiPort | `fuzs.forgeconfigapiport:forgeconfigapiport-fabric:8.0.0` | `maven.modrinth:forge-config-api-port:21.11.1` |
| BlueMap runtime | `maven.modrinth:bluemap:5.2-fabric-1.21` | `maven.modrinth:bluemap:5.16-fabric` |
| bluemap-api (compile) | `de.bluecolored:bluemap-api:2.7.3` | unchanged (still compatible) |
| qup:json | `org.quiltmc.qup:json:0.2.0` | unchanged |

---

## fabric.mod.json

| Field | Old | New |
|---|---|---|
| `fabricloader` | `>=0.15.11` | `>=0.18.2` |
| `minecraft` | `>=1.21` | `>=1.21.11` |
| `bluemap` | `>=5.2` | `>=5.16` |
| `openpartiesandclaims` | `>=0.23.1` | `>=0.25.10` |

---

## Java source — breaking API change

### `CommandSourceStack.hasPermission(int)` removed in 1.21.11

**Old:**
```java
.requires(s -> s.hasPermission(2))
```

**New:**
```java
.requires(Commands.hasPermission(new PermissionCheck.Require(new Permission.HasCommandLevel(PermissionLevel.GAMEMASTERS))))
```

**New imports needed:**
```java
import net.minecraft.commands.Commands;
import net.minecraft.server.permissions.Permission;
import net.minecraft.server.permissions.PermissionCheck;
import net.minecraft.server.permissions.PermissionLevel;
```

**PermissionLevel enum values:**
- `ALL` = 0
- `MODERATORS` = 1
- `GAMEMASTERS` = 2 ← equivalent to old `hasPermission(2)`
- `ADMINS` = 3
- `OWNERS` = 4

`Commands.hasPermission(PermissionCheck)` returns `PermissionProviderCheck<T>` which implements `Predicate<T>`, so it works directly with Brigadier's `.requires()`.

---

## Result
Mod loaded and markers refreshed successfully on first server start.
