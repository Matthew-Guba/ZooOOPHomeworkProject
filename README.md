# ZooOOPHomeworkProject

## Описание
**ZooOOPHomeworkProject** – учебный проект, демонстрирующий принципы объектно‑ориентированного программирования (OOP) на C++.  
В рамках домашнего задания реализована простая модель зоопарка, где каждый вид животного представлен отдельным классом, наследующим базовый класс `Animal`. Зоопарк (`Zoo`) умеет хранить ограниченное количество животных, выводить их информацию и заставлять их издавать характерные звуки.

## Основные возможности
- **Базовый класс `Animal`** с общими полями (имя, возраст, вес, статус живости) и чисто виртуальными методами:
  - `makeSound()` – звук животного;
  - `getInfo()` – строковое представление полной информации;
  - `getSpecies()` – название вида.
- **Наследники**:
  - `Tiger` – тигр (длина когтей);
  - `Elephant` – слон (длина бивней);
  - (в проекте уже есть заглушки для `Lion`, `Giraffe`, `Zebra` и др.).
- **Класс `Zoo`**:
  - хранит до `MAX_ANIMALS` указателей на `Animal`;
  - методы `addAnimal()`, `listAnimals()`, `makeAllSounds()`;
  - корректно освобождает память в деструкторе.
- **Пример использования** реализован в `main.cpp` (не показан полностью, но подключает все классы и демонстрирует работу зоопарка).

## Структура репозитория

```
ZooOOPHomeworkProject/
├─ .gitattributes          # настройки Git (нормализация переводов строк, драйверы слияния)
├─ .gitignore              # исключения для Visual Studio и сборочных артефактов
├─ ZooOOPHomeworkProject.sln   # решение Visual Studio
├─ MainProject/
│   ├─ MainProject.vcxproj      # проект C++ (MSBuild)
│   ├─ MainProject.vcxproj.filters
│   ├─ main.cpp                 # точка входа (пример использования)
│   ├─ animal.h / animal.cpp
│   ├─ tiger.h / Tiger.cpp
│   ├─ elephant.h / elephant.cpp
│   ├─ lion.h / lion.cpp (заготовка)
│   ├─ giraffe.h / giraffe.cpp (заготовка)
│   ├─ zebra.h / zebra.cpp (заготовка)
│   ├─ zoo.h / Zoo.cpp
│   └─ ... (другие файлы ресурсов)
```

## Требования
- **ОС:** Windows 10/11 (поддерживается также в WSL с установленным MSBuild).
- **IDE / компилятор:** Microsoft Visual Studio 2017 – 2022 (C++ Desktop Development) или любой набор инструментов MSVC, совместимый с `v143` toolset.
- **C++ стандарт:** C++14/17 (используются только стандартные библиотеки).

## Сборка проекта

### Через Visual Studio
1. Откройте `ZooOOPHomeworkProject.sln`.
2. Выберите конфигурацию **Debug** или **Release** и платформу **x64** / **Win32**.
3. Нажмите **Build → Build Solution** (или `Ctrl+Shift+B`).

### Через командную строку
```bat
rem Откройте "Developer Command Prompt for VS"
cd path\to\ZooOOPHomeworkProject
msbuild ZooOOPHomeworkProject.sln /p:Configuration=Debug /p:Platform=x64
```

Скомпилированный исполняемый файл будет находиться в  
`MainProject\Debug\` (или `Release\` в зависимости от выбранной конфигурации).

## Запуск
После успешной сборки выполните:

```bat
cd MainProject\Debug
ZooOOPHomeworkProject.exe
```

Программа выведет список добавленных животных и их звуки, например:

```
=== Zoo Animals (2) ===
Tiger Tony (Age: 5, Weight: 220kg, Claws: 12cm)
Elephant Ella (Age: 10, Weight: 5400kg, Tusks: 150cm)

=== Animal Sounds ===
Tony says: Growl!
Ella says: Trumpet!
```

## Как добавить нового животного
1. **Создайте заголовочный файл** `<NewAnimal>.h`:
   ```cpp
   #pragma once
   #include "animal.h"

   class NewAnimal : public Animal {
       // специфические поля
   public:
       NewAnimal(const std::string& name, int age, double weight, /*доп. параметры*/);
       std::string makeSound() const override;
       std::string getInfo() const override;
       std::string getSpecies() const override;
       // геттеры для новых полей
   };
   ```
2. **Создайте реализацию** `<NewAnimal>.cpp`, реализовав все виртуальные методы.
3. **Добавьте файлы в проект**:
   - В Visual Studio → правой кнопкой по проекту → **Add → Existing Item…**.
   - Убедитесь, что файлы находятся в соответствующей группе (Source Files / Header Files) в `MainProject.vcxproj.filters`.
4. **Используйте в `main.cpp`**:
   ```cpp
   zoo.addAnimal(new NewAnimal("Name", 3, 45.0, /*доп. параметры*/));
   ```

## Тестирование
В репозитории пока нет автоматических тестов. Для ручного тестирования:
- Запустите программу и проверьте корректность вывода `listAnimals()` и `makeAllSounds()`.
- Добавьте несколько экземпляров разных животных и убедитесь, что деструктор `Zoo` корректно освобождает память (проверяется через отладчик или инструменты профилирования).

## Вклад в проект
1. Сделайте fork репозитория.
2. Создайте ветку для своей задачи: `git checkout -b feature/your-feature`.
3. Внесите изменения, соблюдая стиль кода (отступы 4 пробела, `#pragma once` в заголовках).
4. Протестируйте сборку на обеих платформах (Win32 и x64).
5. Откройте Pull Request с описанием изменений.

## Лицензия
Проект распространяется под лицензией **MIT**. См. файл `LICENSE` в корне репозитория.

---  

*Если у вас возникли вопросы или предложения, откройте Issue в репозитории.*