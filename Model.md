# E-R Diagram

[[/images/model/erd_0.png|Entity-Relation Diagram]]
[ERDCloud에서 보기](https://www.erdcloud.com/d/Gj4s8JDgumLabZQZ5)

Entity 사이의 관계를 표현하는 데 까마귀발(Crow-feet) 표기법을 사용하였다.

# Entity
각 Entity는 다음을 상징한다.

* [User](#user) : 서비스에 회원 가입한 사용자
* [Room](#room) : 결제 내역을 공유하는 **방**
* [Layer](#layer) : 결제 내역을 분리해서 관리하는 한 단위
  - 해외 여행을 위해 다른 통화 단위를 사용할 때 등
* [Payment](#payment) : 한 번의 결제 행위
* [Credit](#credit) : 한 사람에게서 한 사람으로 보내는 결제 내역
  - 하나의 Payment에 여러 개의 Credit이 발생할 수 있다.
* [Member](#member) : **방**에 소속된 구성원
  - 회원가입을 하지 않은 Member가 존재할 수 있다. (user 필드 nullable)

## User

## Room

## Layer

## Payment

## Credit

## Member

# Fields

모든 Entity에는 pk 필드가 있는데 이는 Django의 Model에는 pk 필드(autoincrement int)가 자동으로
생성됨을 반영한 것이다. 일부 Entity에는 id 필드가 있는데 이는 Django Model의 pk와는 별도로
필요하여 정의하였다.

* User.id는 로그인할 때 입력하는 ID 문자열을 상징한다.
* Room.id는 외부에서 접속 가능한 공유 링크를 생성할 때 사용한다.
* Layer.id는 레이어 번호를 상징한다. (Layer.room이 다를 경우 Layer.id는 중복될 수 있음)