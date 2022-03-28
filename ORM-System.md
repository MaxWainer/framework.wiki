# Defining object

Example object

```java
import dev.framework.commons.repository.RepositoryObject;
import dev.framework.orm.api.annotation.Column;
import dev.framework.orm.api.annotation.Column.ColumnOptions;
import dev.framework.orm.api.annotation.IdentifierField;
import dev.framework.orm.api.annotation.InstanceConstructor;
import dev.framework.orm.api.annotation.ObjectVersion;
import dev.framework.orm.api.annotation.PrimaryKey;
import dev.framework.orm.api.annotation.Table;
import java.util.UUID;
import org.jetbrains.annotations.NotNull;

@Table("person")
@ObjectVersion(major = 0, minor = 0, revision = 1)
class Person implements RepositoryObject<UUID> {

  @IdentifierField
  @PrimaryKey
  @Column(value = "uuid")
  private final UUID uuid;

  @Column("name")
  private final String name;

  @Column(value = "surname", defaultValue = "Doe")
  private final String surname;

  @Column("age")
  private final int age;

  @Column(value = "job", options = @ColumnOptions(nullable = true))
  private final String job;

  @InstanceConstructor
  public Person(UUID uuid, String name, String surname, int age, String job) {
    this.uuid = uuid;
    this.name = name;
    this.surname = surname;
    this.age = age;
    this.job = job;
  }

  /** Getters/Setters */

  @Override
  public @NotNull UUID identifier() {
    return uuid;
  }
}
```

Tow examples with foreign keys

Person.java
```java
import dev.framework.commons.repository.RepositoryObject;
import dev.framework.orm.api.annotation.Column;
import dev.framework.orm.api.annotation.Column.ColumnOptions;
import dev.framework.orm.api.annotation.ForeignKey;
import dev.framework.orm.api.annotation.IdentifierField;
import dev.framework.orm.api.annotation.InstanceConstructor;
import dev.framework.orm.api.annotation.ObjectVersion;
import dev.framework.orm.api.annotation.PrimaryKey;
import dev.framework.orm.api.annotation.Table;
import dev.framework.orm.example.ExampleRun.Bill;
import java.util.Collection;
import java.util.UUID;
import org.jetbrains.annotations.NotNull;

@Table("person")
@ObjectVersion(major = 0, minor = 0, revision = 1)
class Person implements RepositoryObject<UUID> {

  @IdentifierField
  @PrimaryKey
  @Column(value = "uuid")
  private final UUID uuid;

  @Column("name")
  private final String name;

  @Column(value = "surname", defaultValue = "Doe")
  private final String surname;

  @Column("age")
  private final int age;

  @Column(value = "job", options = @ColumnOptions(nullable = true))
  private final String job;

  @Column(value = "bills", options = @ColumnOptions(nullable = true))
  @ForeignKey(
      foreignColumn = "related_person",
      foreignTable = Bill.class
  )
  private final Collection<Bill> foreignBills;

  @InstanceConstructor
  public Person(UUID uuid, String name, String surname, int age, String job,
      Collection<Bill> foreignBills) {
    this.uuid = uuid;
    this.name = name;
    this.surname = surname;
    this.age = age;
    this.job = job;
    this.foreignBills = foreignBills;
  }

  /** Getters/Setters */

  @Override
  public @NotNull UUID identifier() {
    return uuid;
  }
}
```

Bill.java
```java
import dev.framework.commons.repository.RepositoryObject;
import dev.framework.orm.api.annotation.Column;
import dev.framework.orm.api.annotation.IdentifierField;
import dev.framework.orm.api.annotation.InstanceConstructor;
import dev.framework.orm.api.annotation.ObjectVersion;
import dev.framework.orm.api.annotation.Table;
import java.util.UUID;
import org.jetbrains.annotations.NotNull;

@Table("bills")
@ObjectVersion(major = 0, minor = 0, revision = 1)
class Bill implements RepositoryObject<UUID> {

  @IdentifierField
  @Column("bill_id")
  private final UUID billId;

  @Column("related_person")
  private final UUID relatedPerson;

  @Column("before_transaction")
  private final double beforeTransaction;

  @Column("after_transaction")
  private final double afterTransaction;

  @Column(value = "transaction_date", defaultValue = "UNDEFINED")
  private final String date;

  @InstanceConstructor
  public Bill(UUID billId, UUID relatedPerson, double beforeTransaction,
      double afterTransaction, String date) {
    this.billId = billId;
    this.relatedPerson = relatedPerson;
    this.beforeTransaction = beforeTransaction;
    this.afterTransaction = afterTransaction;
    this.date = date;
  }

  /** Getters/Setters */

  @Override
  public @NotNull UUID identifier() {
    return billId;
  }
}
```


Or you can create interface and define target implementation
```java
import dev.framework.orm.api.annotation.TargetImplementation;

@TargetImplementation(SomeObjectImpl.class)
interface SomeObject {}
```

# Creating facade

```java
import dev.framework.commons.repository.RepositoryObject;
import dev.framework.orm.api.ORMFacade;
import dev.framework.orm.api.ORMProvider;
import dev.framework.orm.api.ObjectRepository;
import dev.framework.orm.api.credentials.ConnectionCredentials;

final ORMFacade facade =
        ORMProvider.instance()
            .createFacade(
                ConnectionCredentials.of(
                    "dev.framework.orm.implementation.sqlite.SQLiteORMFacade", // Path to facade
                    "jdbc:sqlite:database.db")); // JDBC Url

// repos should be registered before opening
facade.repositoryRegistry().registerRepository(Bill.class); // Class which is annotated with like upper
facade.repositoryRegistry().registerRepository(Person.class);

// open all connections
facade.open();

// get object's repo
final ObjectRepository<UUID, Person> personRepository = facade.repositoryRegistry().findRepository(Person.class);

final UUID firstUid = UUID.randomUUID();
final UUID secondUid = UUID.randomUUID();

personRepository.register(
          new Person(firstUid, "Mike", "Doe", 10, "Not working", Collections.emptyList())); // register object

personRepository.register(
          new Person(secondUid, "John", "Doe", 23, "Microsoft", Collections.emptyList()));

final Person first = personRepository.findOrThrow(firstUid); // try to find by id
final Person second = personRepository.findOrThrow(secondUid);

facade.close();
```