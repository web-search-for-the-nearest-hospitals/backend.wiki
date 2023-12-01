# Идеальное API

### Организация
* GET /api/organizations/ - все
* GET /api/organizations/<org_id> - все
* GET /api/organizations/nearest/?lat=<lat>&long=<long> - все
* POST /api/organizations/ - представитель больнички, админ
* PATCH /api/organizations/<org_id> - представитель больнички, админ
* DELETE /api/organizations/<org_id> - админ

**У одной организации есть много специальностей**  
**У одной специальности есть много организаций**  

***

### Специальность врача
Данные берем [отсюда](https://base.garant.ru/70480868/7dede6ac8f25be619ed07c17ed1c62c9/)
* GET /api/specialties/ - все
* GET /api/specialties/<specialty_id> - все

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


