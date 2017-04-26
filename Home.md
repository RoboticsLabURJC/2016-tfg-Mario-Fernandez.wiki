Welcome to the 2016-tfg-Mario-Fernandez wiki!

En este esquema podemos ver como se comporta el stack MEAN, el cual hemos utilizado para desarrollar nuestra app. En este capitulo vamos a explicar como se comporta este paquete de 4 tecnologias: 
MONGODB
Mongo es una base de datos no relacional (NoSQL) de código abierto que guarda los datos en documentos tipo JSON (JavaScript Object Notation) pero en forma binaria (BSON) para hacer la integración de una manera más rápida. Se pueden ejecutar operaciones en JavaScript en su consola en lugar de consultas SQL. Además tiene una gran integración con Node.js con los driver propio y con Mongoose. Debido a su flexibilidad es muy escalable y ayuda al desarrollo ágil de proyectos web.

EXPRESS

Express es un framework por encima de Node.js que permite crear servidores web y recibir peticiones HTTP de una manera sencilla, lo que permite también crear APIs REST de forma rápida.

Express es una plataforma ligera para construir aplicaciones web usando NodeJS. Nos ayuda a organizar las aplicaciones web en el lado del servidor. En la web de ExpressJS, lo describen como “un framework de desarrollo de aplicaciones web minimalista y flexible para Node.js“.

Express esconde muchas funcionalidades internas de Node, lo que te permite sumergirte en el código de tu aplicación y conseguir tus objetivos de forma muy rápida. Es fácil de aprender y te deja cierta flexibilidad con su estructura.
Por algo es el framework más popular de Node. Algunos nombres destacados que usan Express son:
♣	MySpace
♣	LinkedIn
♣	Klout
♣	Segment.io

De entre tantas cosas que puede hacer este framework, podemos destacar:
♣	Router
♣	Manejo de peticiones
♣	Configuración de la aplicación
♣	Middleware

ANGULAR 2
Angular es un framework JS para la parte cliente o Frontend de una aplicación web, que respeta el paradigma MVC y permite crear Single-Page Applications (Aplicaciones web que no necesitan recargar la página), de manera más o menos sencilla. Es un proyecto mantenido por Google y que actualmente está muy en auge.

Angular permite extender el vocabulario de tu HTML con directivas y atributos para crear componentes dinámicos. Si alguna vez has hecho una página web dinámica sin Angula te habrás dado cuenta de ciertas complicaciones frecuentes, como el data binding, validación de formulario, manejador de eventos con DOM (Document Object Model) y otras muchas. Angular presenta una solución “todo-en-uno” a esos problemas.
La curva de aprendizaje para Angular es muy pequeña, lo que explica que mucha gente se este pasando a este framework. La sintaxis es simple y sus principios básicos como el data binding (vinculación de elementos de nuestro documento HTML con nuestro modelo de datos) y la inyección de dependencias son sencillas de pillar con unos cuantos ejemplos, que por supuesto haremos en estos tutoriales.
Los dos puntos fuertes de Angular son el data binding y la inyección de dependencias:
DATA BINDING
Si vienes del país de jQuery, estarás familiarizado con el uso de selectores CSS para acceder al DOM. Cada vez que quieras obtener el valor de un input, necesitas usar $(‘input’).val();. No digo que este mal, pero cuando tienes aplicaciones grandes con muchos input boxes, llega a ser un tanto tedioso controlarlo.
Con Angular se ha eliminado la manipulación del DOM y al ser modelo MVC (model-view-controller) tus datos están en un lugar. Mediante el data binding, la vista (archivos HTML) se actualizará automáticamente cada vez que el modelo cambie y viceversa.
INYECCIÓN DE DEPENDENCIAS
Una dependencia en tu código se produce cuando un objeto depende de otro. Hay diferentes grados de dependencia, pero tenerla en exceso hace que testear tu código sea complicado o que algunos procesos se ejecuten más tiempo de la cuenta.
La inyección de dependencias es un método por el cual damos a un objeto las dependencias que requiere para su funcionamiento.

NODE

Node Es un entorno de programación en JavaScript para el Backend basado en el motor V8 de JavaScript del navegador Google Chrome y orientado a eventos, no bloqueante, lo que lo hace muy rápido a la hora de crear servidores web y emplear tiempo real. Fue creado en 2009 y aunque aún es joven, las últimas versiones lo hacen más robusto además de la gran comunidad de desarrolladores que posee.

NPM Y PACKAGES
Uno de los beneficios de Node es su gestor de paquetes, npm (node package manager) y nos permite gestionar todas las dependencias y módulos de una aplicación  Al igual que Ruby tiene RubyGems y PHP tiene Composer, Node tiene npm.
Viene ya incluido con Node y permite que nos bajemos una serie de packages/paquetes para satisfacer nuestras necesidades. Los packages amplían la funcionalidad de Node y este sistema de paquetes una de las cosas que hace a Node tan potente.
La capacidad de tener una serie de códigos que puedes reutilizar en todos tus proyectos es increíble y hace que el desarrollo sea mucho más sencillo. Puedes combinar varios paquetes para crear aplicaciones complejas.
A continuación pongo los paquetes que hemos utilizado:
♣	ExpressJS – Actualmente es el package más famoso de node (y que usaremos en el resto de tutoriales como framework).
♣	Mongoose – Es el paquete que usaremos para interactuar con MongoDB.
♣	Socket.io – Para crear apps con comunicación bidireccional en tiempo real entre cliente y servidor (websocket apps).

