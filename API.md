## Методы API

### Организация
* GET /api/organizations/ - все, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki#Организации-GET)
* GET /api/organizations/<org_id> - все, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki#Организация-GET)
* GET /api/organizations/nearest/?lat=<lat>&long=<long> - все, пример [тут](https://github.com/web-search-for-the-nearest-hospitals/backend/wiki#Организации-GET)
* POST /api/organizations/ - представитель больнички, админ
* PATCH /api/organizations/<org_id> - представитель больнички, админ
* DELETE /api/organizations/<org_id> - админ

**У одной организации есть много специальностей**  
**У одной специальности есть много организаций**  

***

### Специальность врача
Данные берем [отсюда](https://base.garant.ru/70480868/7dede6ac8f25be619ed07c17ed1c62c9/)
* GET /api/specialties/ - все
* GET /api/specialties/<specialty_code> - все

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
            "full_name": "АКЦИОНЕРНОЕ ОБЩЕСТВО \"АЭРОПОРТ\"",
            "short_name": "\"АЭРОПОРТ\"",
            "inn": "915600935905",
            "factual_address": "АЛЛЕЯ ПИСЦОВАЯ 253, КРАСНОСЛОБОДСК, КАЛМЫКИЯ, 794459",
            "longitude": -138.413189,
            "latitude": -41.01439,
            "site": "https://destiny.ca/",
            "email": null,
            "specialties" : [
                               {
                                  "name": "Токсикология",
                                  "code": "31-08-03",
                               },
                               {
                                  "name": "Диетология",
                                  "code": "31-08-34",
                               },
                            ]
        },
    ]
}
```
#### Организация-GET
GET /api/organizations/<org_id>
```
{   
    "id": 133,
    "full_name": "АКЦИОНЕРНОЕ ОБЩЕСТВО \"НАВЕРНОЕ\"",
    "short_name": "\"НАВЕРНОЕ\"",
    "inn": "815314705048",
    "factual_address": "АЛЛЕЯ БАННАЯ 1262, ЖИЗДРА, АЛТАЙ, 290698",
    "region_code": "75",
    "longitude": 120.510051,
    "latitude": -87.282073,
    "site": "https://layer.coop/",
    "email": null,
    "specialties": [
                       {
                            "code" : "31-08-31",
                            "name": "Гериатрия",
                            "skill" : "Врач-гериатр",
                            "work_at" : "<здесь надо подумать как хранить время>"
                       },
                       {
                            "code" : "31-08-33",
                            "name": :Диабетология",
                            "skill" : "Врач-диабетолог",
                            "work_at" : "<здесь надо подумать как хранить время>"
                       },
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



