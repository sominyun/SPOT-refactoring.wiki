
참고 : https://github.com/Kusitms-29th-Kobaco-A/Backend

```
.
└── src/
    └── main/
        └── java/
            └── com/
                └── ex/
                    ├── domain/
                    │   └── user/
                    │       ├── presentation // Api-Module/
                    │       │   └── UserController.java
                    │       ├── application // Api-Module/
                    │       │   └── UserService.java
                    │       ├── domain // Domain-Module/
                    │       │   ├── User.java
                    │       │   ├── UserRepository.interface
                    │       │   ├── UserReader.java
                    │       │   ├── UserModifier.java
                    │       │   └── UserAppender.java
                    │       └── infra // Storage-Module/
                    │           ├── UserMapper.java # User <-> UserEntity 변환 담당
                    │           ├── jpa/
                    │           │   ├── UserEntity.java
                    │           │   └── UserJpaRepository.java
                    │           └── UserRepositoryImpl.java
                    └── global/
                        ├── security
                        └── ...
```