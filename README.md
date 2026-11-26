# Este trabajo fue nuestro TFG de DAM.

**Pill-Express** — aplicación web en Java con Spring Boot, Thymeleaf y MySQL.

El código de la aplicación está en
`tfg_final/Arjona_Ecija_Oscar_Galván_Tejada_Pablo_FCT_2ºDAM/Arjona_Ecija_Oscar_Galván_Tejada_Pablo_AplicaciónFCT_2ºDAM/`.

## Configuración

El repositorio no contiene contraseñas ni claves. La aplicación las lee de
variables de entorno (ver `src/main/resources/application.properties.example`):

| Variable              | Obligatoria | Uso                                                                 |
|-----------------------|-------------|---------------------------------------------------------------------|
| `DB_USERNAME`         | Sí          | Usuario de MySQL                                                    |
| `DB_PASSWORD`         | Sí          | Contraseña de MySQL                                                 |
| `DB_URL`              | No          | URL JDBC. Por defecto `jdbc:mysql://localhost:3306/tfg_bd?...`      |
| `GOOGLE_MAPS_API_KEY` | Para el mapa | Clave de la Maps JavaScript API (vista `/repartidor`)              |

La base de datos se crea con el script `Arjona_Ecija_Oscar_Galván_Tejada_Pablo_MemoriaFCT_2ºDAM.sql`.

### Windows (PowerShell)

```powershell
$env:DB_USERNAME = "tu_usuario"
$env:DB_PASSWORD = "tu_contraseña"
$env:GOOGLE_MAPS_API_KEY = "tu_clave"
./mvnw spring-boot:run
```

### Linux / macOS

```bash
export DB_USERNAME=tu_usuario
export DB_PASSWORD=tu_contraseña
export GOOGLE_MAPS_API_KEY=tu_clave
./mvnw spring-boot:run
```

### Eclipse / STS

*Run Configurations → (tu aplicación Spring Boot) → Environment* y añade las
mismas variables.

### Alternativa: fichero local

Crea `src/main/resources/application-local.properties` (está en `.gitignore`)
con los valores reales, por ejemplo:

```properties
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña
google.maps.api-key=tu_clave
```

y arranca con el perfil `local`:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

También puedes guardar las variables en un fichero `.env` (ignorado por git)
si tu IDE o herramienta lo soporta. Nunca subas estos ficheros al repositorio.

## Clave de Google Maps

La clave de la Maps JavaScript API acaba siempre en el navegador, así que no
puede ser secreta. Su protección real se configura en Google Cloud:
restringirla por referente HTTP a tus dominios y solo a la Maps JavaScript API.
