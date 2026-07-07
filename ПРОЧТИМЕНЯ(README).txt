# PvZ SaveScammer v1.1-Beta 🛡️
*By Shadowow8080*

[RU] Универсальный менеджер сохранений для Plants vs. Zombies на C#. Разработан специально для хардкорных модов (Domination EX и др.), где любая ошибка может полностью
уничтожить ваш прогресс. 

### Ключевой функционал:
- **Система 5 независимых слотов**: Вам доступно 5 отдельных ячеек для бэкапов. Вы можете сохранять разные стадии прохождения.
- **Персистентное хранение**: Все сделанные бэкапы сохраняются в памяти утилиты даже после полного закрытия программы или перезагрузки ПК. При новом запуске все ваши
сейвы будут на месте.
- **Modern UI/UX**: Стильный Dark Mode интерфейс с кастомными лаймовыми границами, шрифтом Consolas и четкой визуализацией.
- **Абсолютная безопасность**: Исправлен критический баг первой сборки, при котором пути к файлам могли затираться при обновлении ComboBox. Ваши данные защищены.

### Инструкция по использованию:
1. Скачайте и запустите `SaveScammer.exe`.
2. В появившемся окне укажите путь к вашей папке с сохранениями PvZ (обычно это `C:\ProgramData\PopCap Games\PlantsVsZombies\userdata`).
3. **Для создания бэкапа**: Выберите один из 5 доступных слотов в выпадающем списке `ComboBox` и нажмите кнопку создания точки восстановления.
4. **Для отката прогресса**: Если вы слили уровень или потеряли газонокосилки, просто выберите нужный слот и нажмите кнопку восстановления. Игра автоматически
подгрузит сейв.
---

[EN] Universal save game manager for Plants vs. Zombies built on C#. Designed specifically for hardcore mods (like Domination EX) where a single mistake can ruin your
entire progress.

### Key Features:
- **5 Independent Slots System**: You have 5 separate cells for backups, allowing you to save different stages of your playthrough.
- **Persistent Storage**: All backups are securely saved in the utility's memory and persist even after closing the program or restarting your PC. Your saves will be
waiting for you upon the next launch.
- **Modern UI/UX**: Stylish Dark Mode design featuring custom lime borders, Consolas font, and clean interface scaling.
- **Data Integrity**: Fixed a critical bug from the early build where folder paths could clear out during ComboBox updates. Your save files are completely safe.

### How to Use:
1. Download and run `SaveScammer.exe`.
2. Specify the path to your PvZ userdata folder (usually located at `C:\ProgramData\PopCap Games\PlantsVsZombies\userdata`).
3. **To Backup**: Select one of the 5 available slots from the `ComboBox` dropdown menu and click the backup button.
4. **To Restore**: If you fail a level or lose your lawn mowers, simply select your desired slot and click the restore button. The game will instantly reload your
saved state.
