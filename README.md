# Hera Backend

Backend REST API para **Hera**, una plataforma de e-commerce especializada en perfumes y fragancias. Desarrollado con **Spring Boot** siguiendo una arquitectura en capas limpia y escalable.

---

## Tecnologias y Dependencias

| Tecnologia | Descripcion |
|---|---|
| **Java 17+** | Lenguaje principal |
| **Spring Boot** | Framework principal |
| **Spring Security** | Autenticacion y autorizacion |
| **Spring Data JPA** | Persistencia y acceso a datos |
| **JWT (JSON Web Tokens)** | Autenticacion stateless |
| **Hibernate** | ORM para mapeo objeto-relacional |
| **OpenAPI / Swagger UI** | Documentacion interactiva de la API |
| **Gradle** | Gestion de dependencias y build |
| **Lombok** | Reduccion de boilerplate en entidades y DTOs |
| **Spring Validation** | Validacion de datos de entrada |

---

## Arquitectura del Proyecto

El proyecto sigue una **arquitectura en capas** (Layered Architecture), con separacion clara de responsabilidades:
```
src/main/java/com/hera/backend/
│
├── config/
│   ├── AuditorConfig.java           # Auditoria (createdBy, updatedBy)
│   ├── CorsConfig.java              # Configuracion de CORS
│   ├── DataInitializer.java         # Carga inicial de datos al arrancar
│   ├── JwtConfig.java               # Configuracion del proveedor JWT
│   ├── OpenApiConfig.java           # Configuracion de Swagger / OpenAPI 3
│   ├── PasswordEncoderConfig.java   # Bean de BCryptPasswordEncoder
│   └── SecurityConfig.java         # Configuracion de Spring Security y filtros
│
├── controller/
│   ├── AuthController.java          # Registro e inicio de sesion
│   ├── CarritoController.java       # Gestion del carrito de compras
│   ├── ContactoController.java      # Formulario de contacto
│   ├── DireccionController.java     # Gestion de direcciones del usuario
│   ├── EnvioController.java         # Informacion de envios
│   ├── FavoritoController.java      # Lista de favoritos del usuario
│   ├── ProductoController.java      # Catalogo de productos
│   ├── TestController.java          # Endpoint de prueba / health check
│   ├── TokenHelper.java             # Utilidades para manejo de tokens
│   └── UsuarioController.java       # Gestion del perfil de usuario
│
├── dto/
│   ├── request/
│   │   ├── ActualizarEmailRequest.java
│   │   ├── ActualizarPasswordRequest.java
│   │   ├── ActualizarPerfilRequest.java
│   │   ├── AuthRequest.java
│   │   ├── CarritoItemRequest.java
│   │   ├── ContactoRequest.java
│   │   ├── DireccionRequest.java
│   │   ├── PedidoItemRequest.java
│   │   ├── PedidoRequest.java
│   │   └── RegistroRequest.java
│   └── response/
│       ├── AuthResponse.java
│       ├── CarrierResponseDTO.java
│       ├── CarritoItemResponseDTO.java
│       ├── CarritoResponseDTO.java
│       ├── DetallePedidoResponseDTO.java
│       ├── DireccionEnvioDTO.java
│       ├── DireccionResponseDTO.java
│       ├── PedidoResponseDTO.java
│       ├── ProductoResponseDTO.java
│       ├── ResenaResponseDTO.java
│       ├── UsuarioResponseDTO.java
│       └── VarianteResponseDTO.java
│
├── entity/
│   ├── Acorde.java                  # Acordes olfativos de un perfume
│   ├── Atributo.java                # Atributos genericos de producto
│   ├── Carrito.java                 # Carrito de compras del usuario
│   ├── CarritoItem.java             # Item individual dentro del carrito
│   ├── Categoria.java               # Categorias de producto
│   ├── CodigoPromocional.java       # Cupones y descuentos
│   ├── Configuracion.java           # Configuracion dinamica del sistema
│   ├── Contacto.java                # Mensajes de contacto recibidos
│   ├── DetallePedido.java           # Lineas de detalle de un pedido
│   ├── Direccion.java               # Direcciones de envio del usuario
│   ├── FamiliaOlfativa.java         # Familias olfativas (floral, amaderado, etc.)
│   ├── Favorito.java                # Productos favoritos del usuario
│   ├── Genero.java                  # Genero del perfume (hombre, mujer, unisex)
│   ├── ImagenProducto.java          # Imagenes asociadas a un producto
│   ├── Marca.java                   # Marcas de perfumes
│   ├── MomentoDia.java              # Momento del dia recomendado
│   ├── NivelDisponibilidad.java     # Stock y disponibilidad del producto
│   ├── NotaOlfativa.java            # Notas olfativas (salida, corazon, fondo)
│   ├── Ocasion.java                 # Ocasiones de uso (casual, formal, romantico)
│   ├── Pedido.java                  # Pedidos realizados por el usuario
│   ├── Producto.java                # Entidad principal del catalogo
│   ├── ProductoAcorde.java          # Relacion producto - acorde olfativo
│   ├── ProductoAcordeId.java        # Clave compuesta de ProductoAcorde
│   ├── ProductoAtributo.java        # Relacion producto - atributo
│   ├── ProductoAtributos.java       # Conjunto de atributos de un producto
│   ├── ProductoMomentoDia.java      # Relacion producto - momento del dia
│   ├── ProductoMomentoDiaId.java    # Clave compuesta de ProductoMomentoDia
│   ├── ProductoNota.java            # Relacion producto - nota olfativa
│   ├── ProductoNotaId.java          # Clave compuesta de ProductoNota
│   ├── ProductoOcasion.java         # Relacion producto - ocasion de uso
│   ├── ProductoOcasionId.java       # Clave compuesta de ProductoOcasion
│   ├── ProductoRendimiento.java     # Rendimiento y duracion del perfume
│   ├── ProductoTemporada.java       # Relacion producto - temporada
│   ├── ProductoTemporadaId.java     # Clave compuesta de ProductoTemporada
│   ├── ResenaProducto.java          # Resenas y calificaciones de productos
│   ├── Sesion.java                  # Sesiones activas del usuario
│   ├── Suscriptor.java              # Suscriptores al newsletter
│   ├── Temporada.java               # Temporadas recomendadas
│   ├── Usuario.java                 # Usuario registrado en la plataforma
│   └── VarianteProducto.java        # Variantes del producto (tamanos, presentaciones)
│
├── exception/
│   ├── BusinessException.java       # Excepcion de reglas de negocio
│   ├── ErrorResponse.java           # Estructura estandar de respuesta de error
│   ├── GlobalExceptionHandler.java  # Handler global con @ControllerAdvice
│   └── ResourceNotFoundException.java # Recurso no encontrado (404)
│
├── mapper/
│   ├── DireccionMapper.java
│   ├── ProductoMapper.java
│   └── UsuarioMapper.java
│
├── repository/
│   ├── AcordeRepository.java
│   ├── AtributoRepository.java
│   ├── CarritoItemRepository.java
│   ├── CarritoRepository.java
│   ├── CategoriaRepository.java
│   ├── CodigoPromocionalRepository.java
│   ├── ConfiguracionRepository.java
│   ├── ContactoRepository.java
│   ├── DetallePedidoRepository.java
│   ├── DireccionRepository.java
│   ├── FamiliaOlfativaRepository.java
│   ├── FavoritoRepository.java
│   ├── GeneroRepository.java
│   ├── ImagenProductoRepository.java
│   ├── MarcaRepository.java
│   ├── MomentoDiaRepository.java
│   ├── NivelDisponibilidadRepository.java
│   ├── NotaOlfativaRepository.java
│   ├── OcasionRepository.java
│   ├── PedidoRepository.java
│   ├── ProductoAcordeRepository.java
│   ├── ProductoAtributoRepository.java
│   ├── ProductoMomentoDiaRepository.java
│   ├── ProductoNotaRepository.java
│   ├── ProductoOcasionRepository.java
│   ├── ProductoRendimientoRepository.java
│   ├── ProductoRepository.java
│   ├── ProductoTemporadaRepository.java
│   ├── ResenaProductoRepository.java
│   ├── SesionRepository.java
│   ├── SuscriptorRepository.java
│   ├── TemporadaRepository.java
│   ├── UsuarioRepository.java
│   └── VarianteProductoRepository.java
│
├── security/
│   ├── CustomUserDetailsService.java  # Implementacion de UserDetailsService
│   ├── JwtAuthenticationFilter.java   # Filtro que valida el token en cada peticion
│   └── JwtService.java               # Generacion y validacion de tokens JWT
│
├── service/
│   ├── AuthService.java                 # Logica de autenticacion y registro
│   ├── CarritoService.java              # Logica del carrito de compras
│   ├── ContactoService.java             # Logica del formulario de contacto
│   ├── DireccionService.java            # Logica de direcciones de envio
│   ├── EnvioService.java                # Logica de opciones de envio
│   ├── FavoritoService.java             # Logica de lista de favoritos
│   ├── ProductoService.java             # Logica del catalogo de productos
│   └── UsuarioService.java              # Logica de gestion de usuarios
│
└── HeraBackendApplication.java        # Clase principal - punto de entrada

```
---

## Seguridad

La API utiliza **JWT (JSON Web Tokens)** para la autenticacion stateless:

1. El cliente envia sus credenciales a `POST /api/auth/login`
2. El servidor valida y retorna un **access token** JWT
3. El cliente incluye el token en el header `Authorization: Bearer <token>` en cada peticion
4. El `JwtAuthenticationFilter` intercepta y valida el token antes de llegar al controlador

Las rutas publicas (registro, login, catalogo) estan configuradas en `SecurityConfig`. El resto de endpoints requiere autenticacion.

---

## Modulos Funcionales

| Modulo | Descripcion |
|---|---|
| **Autenticacion** | Registro, login y manejo de tokens |
| **Usuarios** | Gestion de perfil, actualizacion de email y contrasena |
| **Productos** | Catalogo con filtros por marca, categoria, genero, ocasion, familia olfativa, etc. |
| **Carrito** | Agregar, modificar y eliminar items del carrito |
| **Pedidos** | Creacion y consulta de pedidos |
| **Direcciones** | Gestion de direcciones de envio del usuario |
| **Favoritos** | Lista de deseos del usuario |
| **Envios** | Consulta de opciones y costos de envio |
| **Contacto** | Recepcion de mensajes del formulario de contacto |
| **Resenas** | Resenas y calificaciones de productos |

---

## Documentacion de la API

Con la aplicacion corriendo, la documentacion interactiva de Swagger esta disponible en:
```
http://localhost:8080/swagger-ui.html
```
---

## Como ejecutar el proyecto

### Prerrequisitos

- Java 17 o superior
- Gradle 8+
- Base de datos configurada en `application.properties`

### Pasos

```bash
git clone https://github.com/tu-usuario/hera-backend.git
cd hera-backend
./gradlew bootRun
```

La API estara disponible en `http://localhost:8080`

---

## Variables de configuracion

```properties
# Base de datos
spring.datasource.url=jdbc:mysql://localhost:3306/hera_db
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contrasena

# JWT
jwt.secret=tu_clave_secreta
jwt.expiration=86400000

# JPA
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
```

---

## Equipo

Proyecto **Hera** — Backend desarrollado con Spring Boot.

Java Generation LATAM - 2026® 
