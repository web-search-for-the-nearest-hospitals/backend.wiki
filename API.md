## Методы API

### Организация
* GET /api/organizations/ - все, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki/API#Организации-GET)
* GET /api/organizations/<org_UUID> - все, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki/API#Организация-GET)
* POST /api/organizations/ - представитель больнички, админ, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki/API#Организация-POST)
* PATCH /api/organizations/<org_UUID> - представитель больнички, админ
* DELETE /api/organizations/<org_UUID> - админ
* GET /api/organizations/my_orgs - Получение списка больниц для представителя больницы

Фильтры организаций:
* ?specialties=наименование - наименование специальности
* ?districts=id районов через запятую либо один район - районы
* ?lat=широта&long=долгота - координаты

***

### Специальность врача
Данные берем [отсюда](https://base.garant.ru/70480868/7dede6ac8f25be619ed07c17ed1c62c9/)
* GET /api/specialties/ - все, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki/API#Специальности-GET)
* GET /api/specialties/<specialty_code> - все, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki/API#Специальность-GET)

***

### Город

* GET /api/towns/ - все, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki/API#Города-GET)
* GET /api/towns/<town_id>/ - все, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki/API#Город-GET)

### Регистрация и авторизация:

* POST /api/register/ - Регистрация нового пользователя.
* POST /api/login/ - Вход в систему.
* POST /api/logout/ - Выход из системы.

### Поользователь:

* GET /api/users/profile - Получение информации о текущем пользователе.
* PUT /api/users/profile - Обновление информации о пользователе.
* GET /api/users/ - Получение списка пользователей (только для администратора).
* DELETE /api/users/{user_id}/ - Удаление пользователя (только для администратора).


## Примеры API

#### Организации-GET
GET /api/organizations/?lat=lat&long=long
```
{
    "count": 9,
    "next": null,
    "previous": null,
    "results": [
        {
            "relative_addr": "/api/organizations/2d4fab8a-b856-4cba-b1d1-dbe41783f652/",
            "full_name": "АКЦИОНЕРНОЕ ОБЩЕСТВО \"НАВЕРХ\"",
            "short_name": "\"НАВЕРХ\"",
            "inn": "300649357604",
            "factual_address": "Аллея Косыгина 990",
            "date_added": "2023-12-07T13:56:23.633575+03:00",
            "longitude": 36.25595,
            "latitude": 54.50194,
            "site": "https://enclosure.so/",
            "email": "[trio1917@example.org](mailto:trio1917@example.org)",
            "is_gov": false,
            "is_full_time": false,
            "about": "Например, определение функции, которое использует сопоставление с образцом, для выбора одного из вариантов вычисления или извлечения элемента данных из составной структуры, напоминает уравнение. Свой синтаксис и некоторые концепции Erlang унаследовал от языка логического программирования Пролог. Язык включает в себя средства порождения параллельных легковесных процессов и их взаимодействия через обмен асинхронными сообщениями в соответствии с моделью акторов. Haskell — стандартизированный чистый функциональный язык программирования общего назначения. Парадигма программирования — это совокупность идей и понятий, определяющих стиль написания компьютерных программ.",
            "town": {
                "id": 1,
                "name": "Калуга"
            },
            "district": {
                "id": 2,
                "name": "Московский"
            },
            "specialties": [
                {
                    "code": "31-08-01",
                    "name": "Акушерство и гинекология",
                    "skill": "Врач-акушер-гинеколог",
                    "working_hours": [
                        "10:00-18:00"
                    ],
                    "day_of_the_week": 1
                },
                {
                    "code": "31-08-12",
                    "name": "Функциональная диагностика",
                    "skill": "Врач-функциональный диагност",
                    "working_hours": [
                        "15:00-18:00"
                    ],
                    "day_of_the_week": 4
                }
            ]
        },
        {
            "relative_addr": "/api/organizations/95437c61-c0e9-4575-854c-859ac30b87fa/",
            "full_name": "ОТКРЫТОЕ АКЦИОНЕРНОЕ ОБЩЕСТВО \"ПОПЫТАТЬСЯ\"",
            "short_name": "\"ПОПЫТАТЬСЯ\"",
            "inn": "141351472348",
            "factual_address": "ул. Юности 368",
            "date_added": "2023-12-07T13:02:52.223360+03:00",
            "longitude": 36.28222,
            "latitude": 54.51237,
            "site": "https://testimony.horse/",
            "email": "[calendar2053@example.org](mailto:calendar2053@example.org)",
            "is_gov": false,
            "is_full_time": false,
            "about": "REPL — форма организации простой интерактивной среды программирования в рамках средств интерфейса командной строки. Парадигма программирования — это совокупность идей и понятий, определяющих стиль написания компьютерных программ. Например, определение функции, которое использует сопоставление с образцом, для выбора одного из вариантов вычисления или извлечения элемента данных из составной структуры, напоминает уравнение. Полнотиповое программирование может поддерживаться на уровне системы типов языка или вводиться программистом идиоматически. Является одним из самых распространённых языков программирования с поддержкой отложенных вычислений. Синтаксис ядра Python минималистичен. Синтаксис ядра Python минималистичен. Полнотиповое программирование может поддерживаться на уровне системы типов языка или вводиться программистом идиоматически.",
            "town": {
                "id": 1,
                "name": "Калуга"
            },
            "district": {
                "id": 4,
                "name": "Куровской"
            },
            "specialties": [
                {
                    "code": "31-08-22",
                    "name": "Психотерапия",
                    "skill": "Врач-психотерапевт",
                    "working_hours": [
                        "10:00-18:00",
                        "21:00-23:00"
                    ],
                    "day_of_the_week": 3
                }
            ]
        }
    ]
}
```
#### Организация-GET
GET /api/organizations/<org_UUID>
```
{
    "relative_addr": "/api/organizations/2d4fab8a-b856-4cba-b1d1-dbe41783f652/",
    "full_name": "АКЦИОНЕРНОЕ ОБЩЕСТВО \"НАВЕРХ\"",
    "short_name": "\"НАВЕРХ\"",
    "inn": "300649357604",
    "factual_address": "Аллея Косыгина 990",
    "date_added": "2023-12-07T13:56:23.633575+03:00",
    "longitude": 36.25595,
    "latitude": 54.50194,
    "site": "https://enclosure.so/",
    "email": "[trio1917@example.org](mailto:trio1917@example.org)",
    "is_gov": false,
    "is_full_time": false,
    "about": "Например, определение функции, которое использует сопоставление с образцом, для выбора одного из вариантов вычисления или извлечения элемента данных из составной структуры, напоминает уравнение. Свой синтаксис и некоторые концепции Erlang унаследовал от языка логического программирования Пролог. Язык включает в себя средства порождения параллельных легковесных процессов и их взаимодействия через обмен асинхронными сообщениями в соответствии с моделью акторов. Haskell — стандартизированный чистый функциональный язык программирования общего назначения. Парадигма программирования — это совокупность идей и понятий, определяющих стиль написания компьютерных программ.",
    "town": {
        "id": 1,
        "name": "Калуга"
    },
    "district": {
        "id": 2,
        "name": "Московский"
    },
    "specialties": [
        {
            "code": "31-08-01",
            "name": "Акушерство и гинекология",
            "skill": "Врач-акушер-гинеколог",
            "working_hours": [
                "10:00-18:00"
            ],
            "day_of_the_week": 1
        },
        {
            "code": "31-08-12",
            "name": "Функциональная диагностика",
            "skill": "Врач-функциональный диагност",
            "working_hours": [
                "15:00-18:00"
            ],
            "day_of_the_week": 4
        }
    ]
}
```

### Организация-POST
POST /api/organizations/
```
{
    "full_name": "Организация из постмана",
    "short_name": "Postman ORG inc",
    "inn": "111111111111",
    "factual_address": "ул. Приятная 11",
    "longitude" : 36.245189,
    "latitude": 54.524344,
    "site": "http://rofel.fm",
    "email": "rofel@rofel.ru",
    "is_gov": false,
    "is_full_time": true,
    "town": {
        "id": 1,
        "name": "Калуга"
    },
    "district": {
        "id": 1,
        "name": "Ленинский"
    },
    "about": "Мы - лучшая клиника планеты ОЗ",
    "specialties" : [
                {
                    "name": "Акушерство и гинекология",
                    "skill": "Врач-акушер-гинеколог",
                    "code": "31-08-01",
                    "working_hours": [
                        "15:00-18:00",
                        "21:00-23:00"
                    ],
                    "day_of_the_week": 4
                },
                {
                    "name": "Детская хирургия",
                    "skill": "Врач-детский хирург",
                    "code": "31-08-16",
                    "working_hours": [
                        "10:00-18:00",
                        "20:00-23:00"
                    ],
                    "day_of_the_week": 1
                }
            ]
}
```

#### Специальности-GET
GET /api/specialties/

```
[
    {
        "code": "31-08-01",
        "name": "Акушерство и гинекология",
        "skill": "Врач-акушер-гинеколог"
    },
    {
        "code": "31-08-02",
        "name": "Анестезиология - реаниматология",
        "skill": "Врач-анестезиолог-реаниматолог"
    },
    {
        "code": "31-08-03",
        "name": "Токсикология",
        "skill": "Врач-токсиколог"
    },
]
```
#### Специальность-GET
GET /api/specialties/31-08-01/

```
{
    "code": "31-08-01",
    "name": "Акушерство и гинекология",
    "skill": "Врач-акушер-гинеколог"
}
```

#### Города-GET
GET /api/towns/
```
[
    {
        "id": 1,
        "name": "Калуга",
        "districts": [
            {
                "id": 4,
                "name": "Куровской"
            },
            {
                "id": 1,
                "name": "Ленинский"
            },
            {
                "id": 2,
                "name": "Московский"
            },
            {
                "id": 3,
                "name": "Октябрьский"
            }
        ]
    },
    {
        "id": 2,
        "name": "Ярославль",
        "districts": [
            {
                "id": 9,
                "name": "Дзержинский"
            },
            {
                "id": 8,
                "name": "Заволжский"
            },
            {
                "id": 5,
                "name": "Красноперекопский"
            },
            {
                "id": 7,
                "name": "Ленинский"
            },
            {
                "id": 10,
                "name": "Новый Ярославль"
            },
            {
                "id": 6,
                "name": "Фрунзенский"
            }
        ]
    }
]
```

#### Город-GET
GET /api/towns/1/

```
{
    "id": 1,
    "name": "Калуга",
    "districts": [
        {
            "id": 4,
            "name": "Куровской"
        },
        {
            "id": 1,
            "name": "Ленинский"
        },
        {
            "id": 2,
            "name": "Московский"
        },
        {
            "id": 3,
            "name": "Октябрьский"
        }
    ]
}
```

### Регистрация нового пользователя:


```
{
  "first_name": "Vas",
  "last_name": "Nas",
  "email": "vans@example.com",
  "phone": "84955555555",
  "date_of_birth": "1990-01-01",
  "password": "secure_password",
  "confirm_password": "secure_password"
}
```
### Вход в систему:

```
{
  "email": "ivvanov",
  "password": "secure_password"
}
```

### Обновление информации о пользователе:

```
{
  "name": "Ivan Ivanodv",
  "email": "wer@das.ru",
  "phone": "87877888772"
}
```
