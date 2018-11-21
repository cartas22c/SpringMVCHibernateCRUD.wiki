Es un framework del lenguaje de programación Java que maneja datos relacionales en aplicaciones usando la Plataforma Java en sus ediciones Standard (Java SE) y Enterprise (Java EE).

El objetivo que persigue el diseño de esta API es no perder las ventajas de la orientación a objetos al interactuar con una base de datos (siguiendo el patrón de mapeo objeto-relacional), como sí pasaba con EJB2, y permitir usar objetos regulares (conocidos como POJOs).

Anotaciones
Por un lado, tenemos las anotaciones con las que haremos que nuestras clases sean persistentes. Por ejemplo, si queremos que una clase sea persistente en base de datos, le pondremos la anotación @Entity. A su atributo que haga de clave primaria le pondremos @Id y @GeneratedValue. Esta última anotación indica que la clave primaria debe ser generada automáticamente sin que nosotros nos preocupemos de ello.

Todos los atributos de la clase anotada con @Entity se guardarán a su vez en base de datos, por lo que no es necesario anotarlos uno a uno, salvo que queramos algo especial de ellos, como en el caso del campo que hace de identificador. La siguiente clase es un ejemplo de clase anotada para ser persistente


***


package com.chuidiang.ejemplos.domain;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;

@Entity
public class Employee {
	@Id
	@GeneratedValue
	private Long id;

	private String name;

	public Employee() {}}