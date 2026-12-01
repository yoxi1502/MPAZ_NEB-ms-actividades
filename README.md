# MPAZ_NEB-ms-actividades

Catálogo de actividades de Lectura y Matemática (1.° a 4.° básico), organizadas por curso, contenido y dificultad.

Microservicio en **Spring Boot + JPA + H2**, puerto **8081**.

## Endpoints

| Método | Endpoint | Uso |
|---|---|---|
| GET | `/api/actividades?modulo=&curso=&estado=` | Listar el catálogo con filtros |
| GET | `/api/actividades/{id}` | Ver una actividad |
| POST | `/api/actividades` | Crear actividad (201) |
| PUT | `/api/actividades/{id}` | Editar actividad |
| PATCH | `/api/actividades/{id}/estado` | Activar / desactivar |
| DELETE | `/api/actividades/{id}` | Eliminar (204) |

## Cómo ejecutarlo

Requisito: Android Studio (trae el JDK en `jbr`). No hay que instalar Java ni bases de datos aparte.

```powershell
git clone https://github.com/yoxi1502/MPAZ_NEB-ms-actividades.git
cd MPAZ_NEB-ms-actividades
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
.\gradlew.bat bootRun
```

Está listo cuando aparece `Started MsActividadesApplication`. Base de datos: **H2 en archivo** (`data/`), así los datos no se pierden al apagarlo. Consola: `http://localhost:8081/h2-console` (JDBC URL `jdbc:h2:file:./data/actividades`, usuario `sa`, sin contraseña).

## Pruebas

```powershell
.\gradlew.bat test
```

17 pruebas con JUnit 5, Mockito y MockMvc: servicio, controlador e integración (H2 en memoria).

## Estructura

```
src/main/java/com/mpazneb/actividades/
├── controller/   recibe la petición y responde
├── service/      reglas de negocio
├── repository/   acceso a la base de datos (JPA)
├── model/        entidades y enums
├── dto/          lo que viaja en el JSON
├── mapper/       entidad <-> DTO
└── exception/    errores con su código HTTP
```

Parte del proyecto **MPAZ NEB** (DSY1105, Duoc UC · Equipo 2). App Android: [yoxi1502/MPAZ_NEB](https://github.com/yoxi1502/MPAZ_NEB). Solo usa datos ficticios.
