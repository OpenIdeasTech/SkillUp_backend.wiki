# 🚀 Tecnologias

| Categoria                       | Tecnologia  | Versão |
|---------------------------------|-------------|--------|
| **Linguagem**                   | Java        | 21     |
| **Framework**                   | Spring Boot | 3.4.4  |
| **Banco de Dados**              | PostgreSQL  | 17     |
| **Gerenciador de dependências** | Maven       | 3.9.9  |

<br>

## 📦 Dependências

### Core
| Dependência | Descrição |
|-------------|-----------|
| `spring-boot-starter-web` | Cria APIs RESTful e aplicações web |
| `spring-boot-starter-data-jpa` | Integração simplificada com JPA + Hibernate para persistência em bancos relacionais |
| `postgresql` | Driver JDBC para conexão com bancos PostgreSQL |

### Segurança
| Dependência | Descrição |
|-------------|-----------|
| `spring-boot-starter-security` | Fornece recursos de autenticação e autorização |

### Produtividade
| Dependência | Descrição |
|-------------|-----------|
| `lombok` | Simplifica a escrita de códigos repetitivos usando anotações |

### Testes
| Dependência | Descrição |
|-------------|-----------|
| `spring-boot-starter-test` | Conjunto de ferramentas para testes |
| `spring-security-test` | Ferramentas para testar endpoints protegidos |

### Documentação
| Dependência | Descrição |
|-------------|-----------|
| `springdoc-openapi-starter-webmvc-ui` | Ferramenta para documentar e testar APIs REST |

<br>

# 📂 Estrutura do Projeto

```
src/
└── main/
    └── java/com/openideastech/
        └── config/
        └── controller/
        └── dto/
        └── model/
        └── repository/
        └── service/
        └── OpenIdeasTechApplication.java
    └── resources/
        └── application-dev.properties
        └── application.properties
└── test/java/com/openideastech/
        └── OpenIdeasTechApplicationTests.java
└── env.example
└── pom.xml
```

<br>

# 🏗 Arquitetura em camadas

É a arquitetura mais comum e simples, dividindo a aplicação em camadas bem definidas:

- **Controller**: Lida com as requisições HTTP e respostas
- **Service**: Contém a lógica de negócio
- **Repository**: Gerencia o acesso ao banco de dados
- **Model**: Representa as entidades do domínio