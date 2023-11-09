Welcome to the proyectAccount wiki!
Wiki del Proyecto "Operaciones Bancarias"

# Resumen del Proyecto
El proyecto "Operaciones Bancarias" es una aplicación simple que permite realizar operaciones bancarias básicas, como crear cuentas bancarias, realizar depósitos, retiros y consultar saldos. Está diseñado para demostrar conceptos básicos de programación web y aplicaciones de Spring Boot.

## Configuración del Entorno de Desarrollo
Para configurar el entorno de desarrollo y ejecutar este proyecto, sigue estos pasos:

1. Asegúrate de tener instalado Java Development Kit (JDK) en tu sistema.
2. Utiliza una IDE de tu elección, como IntelliJ IDEA o Eclipse, para importar el proyecto como un proyecto de Spring Boot.
3. Configura un servidor Tomcat o similar para ejecutar la aplicación web.
4. Asegúrate de tener las dependencias necesarias en tu archivo `pom.xml`, como Spring Boot y Thymeleaf para la interfaz web.
5. Ajusta la configuración de la base de datos si es necesario. Por defecto, el proyecto utiliza una lista en memoria para almacenar las cuentas.

Estructura del Proyecto
El proyecto sigue una estructura de paquetes típica de una aplicación Spring Boot:

- `com.count.Count.Model`: Contiene la clase `Account`, que representa una cuenta bancaria.
- `com.count.Count.Controller`: Contiene controladores para gestionar las páginas web y las operaciones de cuentas bancarias.
- `com.count.Count.Service`: Contiene el servicio `AccountService` para gestionar las cuentas.
- `com.count.Count.RestController`: Define endpoints REST para gestionar cuentas bancarias.

# Dependencias
Las principales dependencias del proyecto se gestionan a través de Maven y se encuentran en el archivo `pom.xml`. Asegúrate de que las dependencias necesarias, como Spring Boot, estén correctamente configuradas.

 Configuración
El proyecto no requiere configuraciones adicionales. La configuración por defecto se adapta para ejecutar la aplicación en un entorno de desarrollo local.

Guía de Uso
- Puedes acceder a la página de creación de cuentas en `http://localhost:8080/account/create`. Ingresa el propietario y el saldo inicial para crear una nueva cuenta.
- Puedes realizar un depósito visitando `http://localhost:8080/account/deposit` y proporcionando el número de cuenta y la cantidad del depósito.
- Los retiros se pueden hacer en `http://localhost:8080/account/withdraw`, especificando el número de cuenta y la cantidad a retirar.
- Consulta el saldo de una cuenta en `http://localhost:8080/account/balance`, ingresando el número de cuenta.

Arquitectura
El proyecto sigue una arquitectura MVC (Modelo-Vista-Controlador) básica, donde `Account` actúa como el modelo, los controladores gestionan las solicitudes web y `AccountService` se encarga de la lógica del negocio.

Pruebas
El proyecto actualmente no incluye pruebas automatizadas, pero se pueden agregar fácilmente pruebas unitarias y de integración para garantizar la calidad del código.

# Contribución
Si deseas contribuir al proyecto, asegúrate de seguir las prácticas de desarrollo adecuadas. Puedes colaborar agregando nuevas características, corrigiendo errores o mejorando la documentación. Asegúrate de crear ramas separadas y enviar solicitudes de extracción (pull requests) para que las contribuciones puedan ser revisadas y fusionadas.

Problemas y Soluciones Frecuentes
- **Problema**: No puedo crear una cuenta.  
  **Solución**: Asegúrate de proporcionar un propietario y un saldo inicial al crear una cuenta.

- **Problema**: Las operaciones de depósito y retiro no funcionan.  
  **Solución**: Verifica que estás proporcionando el número de cuenta correcto y una cantidad válida.

## Recursos Adicionales
- [Documentación de Spring Boot](https://spring.io/projects/spring-boot)
- [Guía de Thymeleaf para Spring](https://www.thymeleaf.org/doc/tutorials/3.0/thymeleafspring.html)

# Equipo
- [BetoGarzon, Rubén Zancas, Reyber Rivas] (BetoGarzon@email.com, Ruben32011@hotmail.es, Reyberrivas726@gmail.com): Desarrolladores principales y propietarios del proyecto.


Link:http://localhost:63342/Account/templates/createAccount.html?_ijt=640vpsmtbm1dn9hrq5bigh1v79&_ij_reload=RELOAD_ON_SAVE

![imatge](https://github.com/BetoGarzon/proyectAccount/assets/148949120/8f461f70-e72f-4bf3-af14-3b8a75f43218)


# API rest

## postman

[docs account](https://documenter.getpostman.com/view/31059300/2s9YXiZMdo)