# Relatos de Papel - Servidor Eureka (Service Discovery)

Este componente es el corazón del descubrimiento de servicios en la arquitectura de microservicios de **Relatos de Papel**. Actúa como un registro central donde todos los demás microservicios (como Catálogo y Órdenes) se registran al arrancar y pueden descubrirse entre sí.

## ✨ Características Principales

- **Registro de Servicios**: Permite que los microservicios se registren dinámicamente en la red.
- **Descubrimiento de Servicios**: Permite que los microservicios (especialmente el API Gateway) encuentren las ubicaciones de red de otros servicios sin necesidad de URLs hardcodeadas.
- **Panel de Control (Dashboard)**: Ofrece una interfaz de usuario web para visualizar todos los servicios registrados y su estado de salud actual.
- **Alta Disponibilidad**: Diseñado para ser resiliente. Los clientes Eureka cachean la información del registro, por lo que pueden seguir funcionando temporalmente incluso si el servidor Eureka se cae.

## 🛠️ Tecnologías Utilizadas

- **Lenguaje**: Java 17
- **Framework**: Spring Boot 3
- **Service Discovery**: Spring Cloud Netflix Eureka Server
- **Gestión de Dependencias**: Maven

## 🚀 Cómo Empezar

Sigue estos pasos para ejecutar el servidor Eureka.

### Prerrequisitos

- JDK 17 o superior.
- Maven 3.8 o superior.

### Configuración

1.  **Clona el repositorio**:
    ```bash
    git clone <url-del-repositorio-eureka>
    cd relatosdepapel-eureka-server
    ```

2.  **Configura las propiedades de la aplicación**:
    El archivo `src/main/resources/application.properties` (o `application.yml`) debe tener una configuración similar a esta:

    ```properties
    # Puerto estándar para Eureka
    server.port=8761

    # Propiedades clave para un servidor Eureka standalone
    # No se registra a sí mismo en el registro
    eureka.client.register-with-eureka=false
    # No intenta obtener una copia del registro de otro par
    eureka.client.fetch-registry=false
    
    eureka.instance.hostname=localhost
    ```

### Ejecución

Puedes ejecutar la aplicación utilizando el siguiente comando de Maven:

```bash
mvn spring-boot:run
```

### Acceso al Panel de Control

Una vez que la aplicación esté en ejecución, puedes acceder al panel de control de Eureka en tu navegador para ver los servicios registrados:

**URL**: `http://localhost:8761`

## 👥 Colaboradores

- **Sebastian Felipe Alvarado Prieto**
- **Ardys Díaz Hurtado**
- **Luis Ferdinand Lugoz Rivas**

