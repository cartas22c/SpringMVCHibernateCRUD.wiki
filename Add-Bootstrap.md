
## Añadimos al pom las dependencias para bootstrap y jquery
<dependency>
    <groupId>org.webjars</groupId>
    <artifactId>bootstrap</artifactId>
    <version>3.3.6</version>
</dependency>

<dependency>
    <groupId>org.webjars</groupId>
    <artifactId>bootstrap-datepicker</artifactId>
    <version>1.0.1</version>
</dependency>

<dependency>
    <groupId>org.webjars</groupId>
    <artifactId>jquery</artifactId>
    <version>1.9.1</version>
</dependency>

***

## Insertamos los enlaces en las paginas correspondientes: las diferentes vistas




***

### Referring to bootstrap css

`    <link href="webjars/bootstrap/3.3.6/css/bootstrap.min.css"`
        `rel="stylesheet">`

### Referring to Bootstrap js
`<script src="webjars/bootstrap/3.3.6/js/bootstrap.min.js"></script>`

### Referring to jQuery js
`<script src="webjars/jquery/1.9.1/jquery.min.js"></script>`


***

## Descargamos nuestra plantilla e insertamos los ficheros en la ruta:
wepApp -> resources


***


## En nuestro servlet añadimos la ruta donde se encuentran nuestros recursos:

`<mvc:resources mapping="/resources/**" location="/resources/" />`

`<mvc:annotation-driven />`




Fuente: [springboottutorial](http://www.springboottutorial.com/spring-boot-with-jquery-and-bootstrap-web-jars)
 