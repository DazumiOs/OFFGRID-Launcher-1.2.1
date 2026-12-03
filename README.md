# OFFGRID Launcher

**OFFGRID Launcher — твій Minecraft без зайвих обмежень.**

Сучасний лаунчер Minecraft для Windows із мінімалістичним темним інтерфейсом, зручним керуванням збірками та можливістю ділитися ними з друзями.

### Основні можливості

- **Локальні профілі** — грай без обов'язкового входу через Microsoft, використовуючи власний нікнейм.
- **Різні версії Minecraft** — встановлення Vanilla, Fabric, Forge та NeoForge.
- **Керування збірками** — створюй, запускай, видаляй та перемикайся між окремими ігровими екземплярами.
- **Modrinth** — переглядай каталог модів та встановлюй їх безпосередньо через лаунчер.
- **Імпорт збірок за посиланням** — ділися своїми збірками з друзями за допомогою зашифрованих посилань. Моди, доступні на Modrinth, завантажуються автоматично.
- **Ручне встановлення модів** — лаунчер повідомить, якщо певний мод не вдалося знайти в базі Modrinth.
- **Експорт та імпорт ZIP** — перенось свої збірки між пристроями.
- **Налаштування гри** — змінюй FOV, чутливість миші та мову Minecraft прямо в лаунчері.
- **Автоматичне встановлення Java** — не потрібно самостійно шукати та налаштовувати середовище Java.

### Створений для зручності

OFFGRID Launcher поєднує необхідні інструменти для комфортної гри в Minecraft в одному місці. Жодних зайвих каталогів, перевантаженого інтерфейсу чи складних налаштувань.

**Створюй власні збірки. Ділися ними з друзями. Грай по-своєму.**

*OFFGRID Launcher — Minecraft, без зайвих меж.*



## Self-contained share links (1.2.0)
OffGrid creates a self-contained `offgrid://import/#...` link. The manifest is encrypted locally with AES-256-GCM and carried in the URL; no GitHub, Cloudflare, or OffGrid server is used. The link contains build name, Minecraft version, loader, and mod file hashes with Modrinth version IDs where found. On import, Modrinth-known mods are downloaded and SHA-1 verified. Mods not found in Modrinth must be supplied manually.

The encryption key is embedded in the link, so anyone who obtains the complete link can decrypt and import it. Treat the link as a private bearer link. Large mod lists create very long URLs; messaging apps may truncate them. The link does not contain the actual mod binaries or configs/world files.


## Modrinth modpacks (1.3.0)
Browse Modrinth modpacks, filter by Minecraft version, loader, category, and popularity, then install a selected release directly. Modpack links use the `offgrid://modpack/<project_id>/<version_id>` scheme and open an install preview in OffGrid Launcher when the Windows protocol handler is registered.
