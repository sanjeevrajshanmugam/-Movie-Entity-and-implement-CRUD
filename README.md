# Entity-Movie-and-build-a-CRUDoperations-using-Spring-Boot-HibernateConfiguration

# NAME : SANJEEV RAJ S
# REG NO : 212223220096
## AIM:
To develop a Spring Boot application that performs CRUD (Create, Read, Update, Delete) operations on a Movie entity using Spring Data JPA (Hibernate).

## ALGORITHM:
1. Create Spring Boot Project
2. Add dependencies: Spring Web, Spring Data JPA, H2 Database or MySQL, Spring Boot DevTools
3. Configure application.properties
4. Define database connection
5. Enable Hibernate auto DDL
6. Create Movie Entity Class
7. Annotate with @Entity
8. Define fields with @Id, @GeneratedValue, etc.
9. Create MovieRepository
10. Extend JpaRepository<Movie, Long> for CRUD methods
11. Create MovieController
12. Handle HTTP methods:
• POST /movies/data → Add movie
• GET /movies → Get all movies
• GET /movies/{id} → Get movie by ID
• PUT /movies/{id} → Update movie
• DELETE /movies/{id} → Delete movie


## PROGRAM CODE

### pom.xml

```
<dependencies>
 <dependency>
 <groupId>org.springframework.boot</groupId>
 <artifactId>spring-boot-starter-data-jpa</artifactId>
 </dependency>
 <dependency>
 <groupId>org.springframework.boot</groupId>
 <artifactId>spring-boot-starter-webmvc</artifactId>
 </dependency>
 <dependency>
 <groupId>org.springframework.boot</groupId>
 <artifactId>spring-boot-devtools</artifactId>
 <scope>runtime</scope>
 <optional>true</optional>
 </dependency>
 <dependency>
 <groupId>com.mysql</groupId>
 <artifactId>mysql-connector-j</artifactId>
 <scope>runtime</scope>
 </dependency>
 <dependency>
 <groupId>org.springframework.boot</groupId>
 <artifactId>spring-boot-starter-data-jpa-test</artifactId>
 <scope>test</scope>
 </dependency>
 <dependency>
 <groupId>org.springframework.boot</groupId>
 <artifactId>spring-boot-starter-webmvc-test</artifactId>
 <scope>test</scope>
 </dependency>
 </dependencies>



```
 ### application.properties

```
spring.application.name=experiment3
spring.datasource.url=jdbc:mysql://localhost:3306/movies?useSSL=false&allowPublicKeyRetrieval=true
spring.datasource.username=root
spring.datasource.password=2096
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

### Movie.java
```
package com.example.experiment3.model;
import jakarta.persistence.*;
@Entity
public class Movie {
 @Id
 @GeneratedValue(strategy = GenerationType.IDENTITY)
 private Long id;
 private String title;
 private String director;
 private String genre;
 private int releaseYear;
 public Long getId() {
 return id;
 }
 public void setId(Long id) {
 this.id = id;
 }
 public String getTitle() {
 return title;
 }
 public void setTitle(String title) {
 this.title = title;
 }
 public String getDirector() {
 return director;
 }
 public void setDirector(String director) {
 this.director = director;
 }
 public String getGenre() {
 return genre;
 }
 public void setGenre(String genre) {
 this.genre = genre;
 }
 public int getReleaseYear() {
 return releaseYear;
 }
 public void setReleaseYear(int releaseYear) {
 this.releaseYear = releaseYear;
 }
}

```
### MovieController.java

```
package com.example.experiment3.controller;
import com.example.experiment3.model.Movie;
import com.example.experiment3.repository.MovieRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
import java.util.List;
import java.util.Optional;
@RestController
@RequestMapping("/movies")
public class MovieController {
 @Autowired
 private MovieRepository movieRepository;
 @PostMapping("/data")
 public Movie addMovie(@RequestBody Movie movie) {
 return movieRepository.save(movie);
 }
 @GetMapping
 public List<Movie> getAllMovies() {
 return movieRepository.findAll();
 }
 @GetMapping("/{id}")
 public Optional<Movie> getMovie(@PathVariable Long id) {
 return movieRepository.findById(id);
 }
 @PutMapping("/{id}")
 public Movie updateMovie(@PathVariable Long id, @RequestBody Movie movieDetails) {
 Movie movie = movieRepository.findById(id).orElseThrow();
 movie.setTitle(movieDetails.getTitle());
 movie.setDirector(movieDetails.getDirector());
 movie.setGenre(movieDetails.getGenre());
 movie.setReleaseYear(movieDetails.getReleaseYear());
 return movieRepository.save(movie);
 }
 @DeleteMapping("/{id}")
 public String deleteMovie(@PathVariable Long id) {
 movieRepository.deleteById(id);
 return "Movie with ID " + id + " deleted successfully!";
 }
}

```

### MovieRepository.java
```
package com.example.experiment3.repository;
import com.example.experiment3.model.Movie;
import org.springframework.data.jpa.repository.JpaRepository;
public interface MovieRepository extends JpaRepository<Movie, Long> {
}

```
### Application.java

```
package com.example.experiment3;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
@SpringBootApplication
public class Experiment3Application {
 public static void main(String[] args) {
 SpringApplication.run(Experiment3Application.class, args);
 }
}
```

## Output:

# POST /Movie/data

<img width="791" height="381" alt="image" src="https://github.com/user-attachments/assets/38805f3c-7ed8-4d63-9d9a-b30ffc662b5f" />



# GET /movie

<img width="793" height="328" alt="image" src="https://github.com/user-attachments/assets/f07a3936-d648-4c29-88c5-fea02026995f" />


# GET /movie/:id

<img width="788" height="290" alt="image" src="https://github.com/user-attachments/assets/7625b561-27d3-450d-8d7f-6fec64f58b57" />


# PUT /movie/:id

<img width="787" height="380" alt="image" src="https://github.com/user-attachments/assets/7862286f-54a1-4ce2-8292-bb46cfa0781c" />


# DELETE /movie/:id

<img width="790" height="183" alt="image" src="https://github.com/user-attachments/assets/7a350a27-a77e-4553-a150-2be2041c76e4" />



### Result:
Thus, The program to develop a Spring Boot application that performs CRUD (Create, Read, Update, Delete) operations on a Movie entity using Spring Data JPA (Hibernate) is executed successfully. 




