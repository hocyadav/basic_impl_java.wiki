
[//https://www.objectdb.com/api/java/jpa/MappedSuperclass](//https://www.objectdb.com/api/java/jpa/MappedSuperclass)
```java
@MappedSuperclass//dont create table for this class - create table only for sub class
public class BaseEntity extends Model {//no seperate table for this class - so use @mappedSuperClass

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Override
    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

}
```
https://www.youtube.com/watch?v=WeUQVhmdtas
```java 
@Entity
@Table(name = "todo")
@Access(AccessType.FIELD)//jpa will read value from fields(using reflection api) not by using getter ,
public class ToDo extends BaseEntity {//create table for this class not for parent class 

    @Column(name="title")
    private String title;

    @Column(name="message")
    private String message;

    public ToDo() { }

    public ToDo(Long id, String title, String message) {
        super.setId(id);
        this.title = title;
        this.message = message;
    }

//getter setter
}
```