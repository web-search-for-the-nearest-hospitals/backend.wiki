## Методы API

### Организация
* GET /api/organizations/ - все, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki/API#Организации-GET)
* GET /api/organizations/<org_id> - все, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki/API#Организация-GET)
* GET /api/organizations/nearest/?lat=<lat>&long=<long> - все, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki/API#Организации-GET)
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
GET /api/organizations/  &  GET /api/organizations/nearest/?lat=<lat>&long=<long>
```
{
    "count": 100,
    "next": "http://127.0.0.1:8000/api/organizations/?page=2",
    "previous": null,
    "results": [
        {
            "id": 47,
            "full_name": "АКЦИОНЕРНОЕ ОБЩЕСТВО \"ВОЗДУШНЫЙ\"",
            "short_name": "\"ВОЗДУШНЫЙ\"",
            "factual_address": "АЛЛЕЯ СУХАРЕВСКАЯ М. 974, МИАСС, ДАГЕСТАН, 505284",
            "longitude": 143.92331,
            "latitude": -11.649166,
            "site": "https://classifieds.uk/",
            "specialties": [
                {
                    "name": "Акушерство и гинекология",
                    "code": "31-08-01"
                },
                {
                    "name": "Детская хирургия",
                    "code": "31-08-16"
                },
                {
                    "name": "Токсикология",
                    "code": "31-08-03"
                }
            ]
        },
        {
            "id": 58,
            "full_name": "АКЦИОНЕРНОЕ ОБЩЕСТВО \"ВОТ\"",
            "short_name": "\"ВОТ\"",
            "factual_address": "УЛ. СЕМЕНОВСКИЙ ВАЛ 866, ЗЕЛЕНОГОРСК, КОСТРОМСКАЯ ОБЛАСТЬ, 086694",
            "longitude": -37.008998,
            "latitude": 68.81583,
            "site": "https://geology.lt/",
            "specialties": []
        },
    ]
}
```
#### Организация-GET
GET /api/organizations/<org_id>
```
{
    "full_name": "АКЦИОНЕРНОЕ ОБЩЕСТВО \"ВОЗДУШНЫЙ\"",
    "short_name": "\"ВОЗДУШНЫЙ\"",
    "inn": "988314056406",
    "date_added": "2023-12-03T10:27:49.653926+03:00",
    "factual_address": "АЛЛЕЯ СУХАРЕВСКАЯ М. 974, МИАСС, ДАГЕСТАН, 505284",
    "region_code": "45",
    "longitude": 143.92331,
    "latitude": -11.649166,
    "site": "https://classifieds.uk/",
    "email": null,
    "specialties": [
        {
            "code": "31-08-01",
            "name": "Акушерство и гинекология",
            "skill": "Врач-акушер-гинеколог",
            "working_hours": [
                "15:00-18:00",
                "21:00-23:00"
            ],
            "day_of_the_week": 1
        },
        {
            "code": "31-08-16",
            "name": "Детская хирургия",
            "skill": "Врач-детский хирург",
            "working_hours": [
                "12:00-15:00",
                "16:00-21:00"
            ],
            "day_of_the_week": 4
        },
        {
            "code": "31-08-03",
            "name": "Токсикология",
            "skill": "Врач-токсиколог",
            "working_hours": [
                "15:00-18:00"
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



