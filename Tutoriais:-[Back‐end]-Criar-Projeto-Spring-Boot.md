## Vídeo

Clique na imagem para ser redirecionado para o vídeo completo do Tutorial no YouTube.

[![Assista ao vídeo](https://img.youtube.com/vi/FRNNK92U3iA/hqdefault.jpg)](https://www.youtube.com/watch?v=FRNNK92U3iA)

### Requisitos

Antes de começar, certifique-se de ter os seguintes softwares instalados:

* **Java JDK 17** ou superior (recomendado)
* **Maven** (opcional, se estiver usando uma IDE como IntelliJ ou Eclipse, pode ser integrado)
* **IDE** (IntelliJ IDEA, Eclipse, VS Code, etc.)

---

### 1. Criar o projeto com Spring Initializr

Acesse o site oficial do Spring Initializr:

[https://start.spring.io/](https://start.spring.io)

**Configurações recomendadas:**

* **Project**: Maven
* **Language**: Java
* **Spring Boot**: versão estável mais recente
* **Project Metadata**:

  * Group: `com.exemplo`
  * Artifact: `meu-projeto`
  * Name: `meu-projeto`
  * Package name: `com.exemplo.meuprojeto`
  * Packaging: Jar
  * Java: 17 ou superior

**Dependências sugeridas:**

* Spring Web
* Spring Boot DevTools
* Spring Data JPA
* H2 Database (para testes)
* Lombok (opcional, para reduzir boilerplate)

Clique em **Generate** para baixar o projeto `.zip`. Extraia o conteúdo para uma pasta de sua escolha.

---

### 2. Importar o projeto na IDE

* **IntelliJ IDEA**:
  File > Open > Selecione a pasta do projeto
  (O IntelliJ detecta automaticamente o projeto Maven)

* **Eclipse**:
  File > Import > Existing Maven Projects

* **VS Code**:
  Abra a pasta com o VS Code e instale a extensão do Spring Boot se necessário

---

### 3. Estrutura do projeto

Após a importação, a estrutura do projeto será parecida com:

```
meu-projeto/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/exemplo/meuprojeto/
│   │   │       └── MeuProjetoApplication.java
│   │   └── resources/
│   │       ├── application.properties
│   │       └── static/
│   │       └── templates/
│   └── test/
├── pom.xml
```

---

### 4. Executar o projeto

Você pode executar o projeto de várias formas:

**Via terminal (na raiz do projeto):**

```bash
./mvnw spring-boot:run
```

**Via IDE:**

Execute a classe `MeuProjetoApplication.java`, que contém o método `main`.

---

### 5. Criar uma API REST simples

Exemplo de controlador REST:

**`HelloController.java`**

```java
package com.exemplo.meuprojeto;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/hello")
    public String hello() {
        return "Olá, mundo!";
    }
}
```

Execute o projeto e acesse:

```
http://localhost:8080/hello
```

Você verá:

```
Olá, mundo!
```

---

### 6. Configuração do banco de dados (opcional)

Exemplo de configuração para usar H2:

**`application.properties`**

```properties
spring.datasource.url=jdbc:h2:mem:meubanco
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.h2.console.enabled=true
```

Acesse o console do H2 em:

```
http://localhost:8080/h2-console
```

Claro. A seguir está um **exemplo completo de persistência com Spring Boot** usando:

* **Maven (M2)** como gerenciador de dependências
* **Spring Data JPA**
* **Banco H2 em memória** (fácil para testes)

O exemplo inclui:

1. Entidade `Pessoa`
2. Repositório JPA
3. Controller REST para persistir e consultar dados

---

### 7. Dependências no `pom.xml`

Assegure-se de que seu `pom.xml` tenha pelo menos:

```xml
<dependencies>
    <!-- Spring Web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Spring Data JPA -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- H2 Database -->
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- Lombok (opcional) -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

---

### 8. Configuração em `application.properties`

No arquivo `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:h2:mem:teste
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=update
spring.h2.console.enabled=true
```

---

### 9. Entidade: `Pessoa`

**`Pessoa.java`**

```java
package com.exemplo.meuprojeto.model;

import jakarta.persistence.*;

@Entity
public class Pessoa {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nome;

    private String email;

    public Pessoa() {
    }

    public Pessoa(String nome, String email) {
        this.nome = nome;
        this.email = email;
    }

    public Long getId() {
        return id;
    }

    public String getNome() {
        return nome;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }
}
```

---

### 10. Repositório JPA

**`PessoaRepository.java`**

```java
package com.exemplo.meuprojeto.repository;

import com.exemplo.meuprojeto.model.Pessoa;
import org.springframework.data.jpa.repository.JpaRepository;

public interface PessoaRepository extends JpaRepository<Pessoa, Long> {
}
```

---

### 11. Controller REST

**`PessoaController.java`**

```java
package com.exemplo.meuprojeto.controller;

import com.exemplo.meuprojeto.model.Pessoa;
import com.exemplo.meuprojeto.repository.PessoaRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/pessoas")
public class PessoaController {

    @Autowired
    private PessoaRepository pessoaRepository;

    @GetMapping
    public List<Pessoa> listar() {
        return pessoaRepository.findAll();
    }

    @PostMapping
    public Pessoa salvar(@RequestBody Pessoa pessoa) {
        return pessoaRepository.save(pessoa);
    }
}
```

---

### 12. Testando

Execute a aplicação (`MeuProjetoApplication.java`), e use o Postman, Insomnia ou curl para testar.

#### Criar pessoa

```http
POST http://localhost:8080/pessoas
Content-Type: application/json

{
  "nome": "João da Silva",
  "email": "joao@email.com"
}
```

#### Listar pessoas

```http
GET http://localhost:8080/pessoas
```

---