# 모듈 구성

```
.
├── Api-Module/
│   └── src/
│       └── main/
│           └── java/
│               └── com/
│                   └── ex/
│                       ├── global/
│                       │   ├── filter
│                       │   └── ...
│                       └── domain/
│                           ├── user/
│                           │   ├── controller/
│                           │   │   └── DomainController.java
│                           │   └── service/
│                           │       └── UserService.java
│                           └── ...
├── Domain-Module/
│   └── src/
│       └── main/
│           └── java/
│               └── com/
│                   └── ex/
│                       └── domain/
│                           └── user/
│                               ├── service
│                               ├── User.java
│                               └── UserRepository.interface
├── Common-Module # 모든 모듈에서 사용하는 공통 클래스 모음
└── Storage-Module/
    └── src/
        └── main/
            └── java/
                └── com/
                    └── ex/
                        └── domain/
                            └── user/
                                ├── jpa/
                                │   ├── entity
                                │   └── repository
                                └── UserRepositoryImpl.java

```


# 패키지

##  Api-Module (Presentation 계층 + Application 계층)

```
.
└── Api-Module/
    └── src/
        └── main/
            └── java/
                └── com/
                    └── ex/
                        ├── global/
                        │   ├── filter
                        │   └── ...
                        └── domain/
                            ├── user/
                            │   ├── controller/
                            │   │   └── DomainController
                            │   └── service/
                            │       └── UserService
                            └── ...
```


## Domain 계층


```
.
└── Domain-Module/
    └── src/
        └── main/
            └── java/
                └── com/
                    └── ex/
                        └── domain/
                            └── user/
                                ├── service/
                                │   ├── UserReader.java # User 조회
                                │   └── UserModifier.java
                                ├── User.java
                                └── UserRepository.interface
```

## Infrastructure 계층

```
.
└── Storage-Module/
    └── src/
        └── main/
            └── java/
                └── com/
                    └── ex/
                        └── domain/
                            └── user/
                                ├── jpa/
                                │   ├── entity
                                │   └── repository
                                └── UserRepositoryImpl.java

```

# 클래스 네이밍

## Controller

* Domain이름 + Controller

ex) UserController

## Application Service

* Domain이름 + (자원) + 행위 + Service

ex ) UserInfoGetService, UserNicknameUpdateService, UserDeleteService

* 행위 네이밍
    * 조회 : Get
    * 수정 : Update
    * 생성 : Create
    * 삭제 : Delete

    ...

## Domain Service

* 도메인 + 행위에 대한 역할(er)

ex ) UserReader, UserModifier, UserAppender

* 행위에 대한 역할
    * 조회 : Reader
    * 수정 : Modifier
    * 생성 : Appender
    * 삭제 : Remover

    ...

# 메소드 네이밍

## Controller

* http method + domain 이름 + (자원)

ex) getTodo, getTodoPregress, postTodo

## Application Service

* 조회 : get + Domain이름 + (자원)
* 수정 : update + Domain이름 + (자원)
* 삭제 : delete + Domain이름 + (자원)
* 생성 : create + Domain이름 + (자원)

ex ) getUserInfo()

## Domain Service

* 조회 : read + Domain이름 + (자원)
* 수정 : modify + Domain이름 + (자원)
* 삭제 : remove + Domain이름 + (자원)
* 생성 : append + Domain이름 + (자원)

ex ) readUser(), modifyUserNickname()


## mapper

### Application 계층 Mapper

* 도메인 + Mapper

### Infrastructure 계층 Mapper

* 도메인 + PersistenceMapper

