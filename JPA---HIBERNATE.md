## Hibernate 

Фреймворк для реализации ORM

- Session
- SessionFactory
- Configuration
- Transaction
- .hbm
- HQL

## JPA

* Java Persistance API - набор интерфейсов и аннотаций для описания ORM-отображения.

* Аннотации

- @Entity - говорит о том, что объекты класса являются persistance-объектами. 
- @Table - указывается название таблицы.
- @Column - навешивается на поле, позволяет указать имя столбца, значение по умолчанию, и размер.
- @Id, @GeneratedVaule - показывает, что данный столбец является идентификатором.
- @ManyToOne, @OneToMany, @ManyToMany, @OneToOne. (mappedBy - показывает, что маппинг нужно сделать по тому же правилу, по которому делается маппинг из дочерней/родительской сущности - во избежания дублирования кода)
- @JoinColumn - по какому столбцу нужно выполнить маппинг.

```JAVA
class Auto {
	@ManyToOne(fetch = FetchType.LAZY)
	@JoinColumn(name = "owner_id")
	private User owner;
}

class User {
	@OneToMany(fetch = FetchType.LAZY, mappedBy = "owner")
	private Set<Auto> autos;

}

```