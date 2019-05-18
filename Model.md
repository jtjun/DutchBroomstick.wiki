# E-R Diagram

[[/images/model/erd_1.png|Entity-Relation Diagram]]
[ERDCloud에서 보기](https://www.erdcloud.com/d/Gj4s8JDgumLabZQZ5)

Entity 사이의 관계를 표현하는 데 까마귀발(Crow-feet) 표기법을 사용하였다.

# Entity
각 Entity는 다음을 상징한다.

* [User](#user) : 서비스에 회원 가입한 사용자
* [Profile](#profile) : 서비스 특이적인 사용자 정보
* [Room](#room) : 결제 내역을 공유하는 **방**
* [Layer](#layer) : 결제 내역을 분리해서 관리하는 한 단위
  - 해외 여행을 위해 다른 통화 단위를 사용할 때 등
* [Payment](#payment) : 한 번의 결제 행위
* [Credit](#credit) : 한 사람에게서 한 사람으로 보내는 결제 내역
  - 하나의 Payment에 여러 개의 Credit이 발생할 수 있다.
* [Member](#member) : **방**에 소속된 구성원
  - 회원가입을 하지 않은 Member가 존재할 수 있다. (user 필드 nullable)

## User
[`django.contrib.auth.models.User`](https://docs.djangoproject.com/en/2.2/ref/contrib/auth/#django.contrib.auth.models.User) 모델을 그대로 사용한다.

## Profile
Django에서 제공하는 [User](#user) 모델의 인증 기능을 그대로 활용하면서, 추가로 더치빗자루 서비스에 특이적인 정보를 담기 위한 Entity다. [참고](https://docs.djangoproject.com/en/2.2/topics/auth/customizing/#extending-the-existing-user-model)

* **default_nickname**
* **default_account**
* **user** : User와 1대1 관계를 맺는다.

## Room
* **url** : 외부에서 접속할 때 사용할 랜덤한 URL 문자열
* **name**
* **owner**

## Layer
* **number** : 방마다 독자적으로 auto-increment 된다.
* **name**
* **currency**
* **room**

## Payment

## Credit

## Member
* **nickname** : 같은 room 안에서는 unique 해야 함.
* **account** : nullable.
* **room**
* **user** : nullable. 같은 room 안에서는 unique 해야 함.

# Fields

[Django는 각 Model(Entity)에 auto-incrementing primary key `id`를 추가한다.](https://docs.djangoproject.com/en/2.2/topics/db/models/#automatic-primary-key-fields)
