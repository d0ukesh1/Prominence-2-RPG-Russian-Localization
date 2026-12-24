<p align="center">
  <img src="https://github.com/nvb-uy/cdn/blob/main/desc/prominence/rpg/new_prominence_banner.webp?raw=true" width="512" alt="logo" />
</p>

# Prominence 2 RPG (Russian Localization)
## ℹ️ Информация

Русификация модпака **Prominence 2 RPG: Hasturian Era**.

Оригинал модпака можно найти по [ссылке](https://www.curseforge.com/minecraft/modpacks/prominence-2-rpg).

## 🌐 О локализации

Перевод корректно работает на лаунчерах [**CurseForge**](https://www.curseforge.com/download/app), [**Prism Launcher**](https://prismlauncher.org/download/windows/) и [**Modrinth**](https://modrinth.com/app).

Благодаря новому подходу (мод + внешние файлы перевода) локализация **совместима с любой версией сборки**: обновления модпака больше не ломают перевод.

### ⚠️ Почему нет официальной локализации?

Мы пытались договориться с автором модпака о добавлении русского перевода в оригинальную сборку, но получили отказ: спонсоры проекта не работают на территории России. Поэтому перевод распространяется отдельно.

### 🔧 Установка (клиент)

1. [**Скачать последний релиз**](https://github.com/d0ukesh1/Prominence-2-RPG-Russian-Localization/releases/latest) перевода.
2. Скопировать с заменой файлы в корневую директорию модпака. (Например, **C:\Users\USERNAME\curseforge\minecraft\Instances\Prominence II RPG Hasturian Era**)
3. Запустить игру и наслаждаться!

### 🖥️ Установка (сервер)

Установка **такая же, как на клиенте**:

1. [**Скачать последний релиз**](https://github.com/d0ukesh1/Prominence-2-RPG-Russian-Localization/releases/latest) перевода.
2. Скопировать с заменой файлы в корневую директорию сервера. (Например, **C:\Minecraft Servers\Prominence II RPG Hasturian Era**)
3. Запустить сервер.

### 🔄 Обновление текущего перевода

1. Восстановить оригинальные файлы сборки.
2. [**Скачать последний релиз**](https://github.com/d0ukesh1/Prominence-2-RPG-Russian-Localization/releases/latest) перевода.
3. Скопировать с заменой файлы в корневую диреторию модпака/сервера.
4. Запустить игру/сервер.

### 🛠️ Требуемый мод: Prominence Localization

Для работы перевода на клиенте (или сервере) необходим мод **Prominence Localization** (идёт в комплекте с релизом, лежит в папке `mods/`).

**Что он делает:**
- Принудительно устанавливает русский язык в игре
- При запуске сканирует файлы конфигурации FancyMenu, FTB Quests и других модов
- Применяет замены по словарю из файлов перевода
- Работает до загрузки других модов — поэтому к моменту отрисовки интерфейса текст уже переведён

**Настройка:**
- Конфигурация лежит в `config/prominence_localization/config.json`
- Файлы перевода — в `config/prominence_localization/lang/ru_ru/` (по одному JSON на каждый модуль)
- В `config.json` можно указать целевой язык и список директорий для сканирования

### 👤 Авторство

Над переводом работали Synessful, d0ukesh1.

Огромное спасибо братьям из Китая за прекрасный [мод](https://www.curseforge.com/minecraft/mc-mods/vault-patcher), который позволил не нарушить лицензию модпака и перевести захардкоженные строки.

Перевод можно использовать в личных целях. Буду рад, если укажете ссылку на этот репозиторий.

### ✅ Актуальность

В игре практически не осталось английского текста, была проведена большая работа. 

Непереведенный текст можно упоминать в [issues](https://github.com/d0ukesh1/Prominence-2-RPG-Russian-Localization/issues).