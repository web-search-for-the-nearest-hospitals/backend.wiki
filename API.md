## Методы API

### Организация
* GET /api/organizations/?lat=lat&long=long - все, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki/API#Организации-GET)
* GET /api/organizations/<org_id> - все, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki/API#Организация-GET)
* POST /api/organizations/ - представитель больнички, админ
* PATCH /api/organizations/<org_id> - представитель больнички, админ
* DELETE /api/organizations/<org_id> - админ

**У одной организации есть много специальностей**  
**У одной специальности есть много организаций**  

***

### Специальность врача
Данные берем [отсюда](https://base.garant.ru/70480868/7dede6ac8f25be619ed07c17ed1c62c9/)
* GET /api/specialties/ - все, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki/API#Специальности-GET)
* GET /api/specialties/<specialty_code> - все, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki/API#Специальность-GET)

***

### Отзыв
* GET /api/reviews/ - все
* GET /api/reviews/<review_id> - все
* POST /api/reviews/ - аутентифицированный пользователь, админ (заказные отзывы =) )
* PATCH /api/reviews/<review_id> - автор отзыва, админ (цензура, заказные отзывы)
* DELETE /api/reviews/<review_id> - автор отзыва, админ

**У одной организации может быть много отзывов**  
**У одного отзыва может быть одна организация**

*** 

### Пользователь
* GET /users/me/ - аутентифицированный пользователь и выше
* GET /users/me/orders - аутентифицированный пользователь и выше
* GET /users/me/orders/<order_id> - аутентифицированный пользователь и выше

***

### Заказы

* GET /orders/ - админ, представитель больнички 
* GET /orders/<order_id> - админ, представитель больнички
* POST /orders/ - аутентифицированный пользователь
* PATCH /orders/<order_id> - админ, представитель больнички


Наверное имеет смысл сделать, чтобы пользователь не мог самостоятельно менять запись, это должен сделать админ

## Примеры API

#### Организации-GET
GET /api/organizations/?lat=lat&long=long
```
{
    "count": 25,
    "next": "http://127.0.0.1:8000/api/organizations/?page=2",
    "previous": null,
    "results": [
        {
            "full_name": "Без специальностей Организация",
            "short_name": "Postman ORG EMPTY inc",
            "inn": "111111111111",
            "factual_address": "g. Yaroslavl",
            "region_code": "95",
            "date_added": "2023-12-04T16:57:25.220801+03:00",
            "longitude": 36.245189,
            "latitude": 54.524344,
            "site": "http://rofel.fm",
            "email": "rofel@rofel.ru",
            "specialties": []
        },
        {
            "full_name": "Организация из Постмана Test",
            "short_name": "Postman ORG inc",
            "inn": "111111111111",
            "factual_address": "g. Yaroslavl",
            "region_code": "95",
            "date_added": "2023-12-04T17:08:48.652190+03:00",
            "longitude": 36.245189,
            "latitude": 54.524344,
            "site": "http://rofel.fm",
            "email": "rofel@rofel.ru",
            "specialties": [
                {
                    "code": "31-08-01",
                    "name": "Акушерство и гинекология",
                    "skill": "Врач-акушер-гинеколог",
                    "working_hours": [
                        "15:00-18:00",
                        "21:00-23:00"
                    ],
                    "day_of_the_week": 4
                },
                {
                    "code": "31-08-16",
                    "name": "Детская хирургия",
                    "skill": "Врач-детский хирург",
                    "working_hours": [
                        "10:00-18:00",
                        "20:00-23:00"
                    ],
                    "day_of_the_week": 1
                }
            ]
        },
    ]
}
```
#### Организация-GET
GET /api/organizations/<org_id>
```
{
    "full_name": "АКЦИОНЕРНОЕ ОБЩЕСТВО \"ВЕЩИЙ\"",
    "short_name": "\"ВЕЩИЙ\"",
    "inn": "194648554711",
    "factual_address": "АЛЛЕЯ ВНУКОВО АЭРОПОРТ 230, СЕРДОБСК, КАБАРДИНО-БАЛКАРИЯ, 579853",
    "region_code": "00",
    "date_added": "2023-12-04T11:19:33.574328+03:00",
    "longitude": -19.985634,
    "latitude": 37.09112,
    "site": "https://reserved.nz/",
    "email": null,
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
            "code": "32-08-12",
            "name": "Эпидемиология",
            "skill": "Врач-эпидемиолог",
            "working_hours": [
                "15:00-18:00"
            ],
            "day_of_the_week": 3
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



