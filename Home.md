# Техническое задание

Кроссплатформенное приложение для просмотра, создания и прохождения спортивных треков. Приложение предоставляет возможность создавать маршрутов в режиме реального времени и соревноваться с другими пользователями. Маршруты проходятся и строятся по чекпоинтам, время прохождения каждого из которых фиксируется.

### Окружение

* Web
* Android/IOS

### Стек технологий

* Backend: Python/C#, Flask/.NET
* Database: PostgreSQL, PostGis
* Frontend: Angular
* Mobile: React-native/Expo
* DevOps: Docker
* Other: Figma, OpenStreetMap, GeoJSON

# Регламенты кодирования

### Правила именования переменных

### Frontend

* Нотация CamelCase

#### Предикаты

В большинстве языков предикаты предваряют префиксом is:

```
isEmpty();
isValid();
isBusy();
```

#### Вхождения

Не все предикаты можно выразить через is. Например, как задать вопрос, если мы хотим узнать, есть ли в списке чисел нечетное? В таких ситуациях принято использовать слово has:

```
node.hasChildren();
```

#### Количество

Если вам нужна переменная, в которой содержится количество чего-либо, используйте комбинацию: сущность во множественном числе + `count`:

```
symbolsCount
peopleCount
```

Пример:

```
// Нормализация данных
normalizeDomainName('hexlet.io');

// Извлечение части данных
getName(user);
getDomainFromEmail('support@hexlet.io');

// Получение массива с ошибками
const errors = validate(user);
if (errors.length > 0) {
  // ...
}

// Подсчеты
calculateDiff(first, second)

// Допуск
canSwim(user)
canViewProfile(user)
```

### Backend

___

### CSS селекторы

* Методология БЭМ

Пример:

```
<div class="block-name">
  <div class="block-name__elem"></div>
     ...
</div>
```

### Правила кодирования

### Правила ветвления

* Оформление: [feature/fix/release]/<номер таски>:<название фичи (макс. кол-во слов 5)>

* Пример: feature/220:adding-text-detection

# Участники

* Гарасев Никита - @garasevn
* Куликов Дмитрий - @dmitry_kulikov17
* Павлов Никита - @Epsilonbolee1
* Сучков Александр - @shlyapos
* Чалый Андрей - @psapsa