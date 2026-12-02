# YAESTÁ · Proyecto académico

## Actualizar la versión anterior

Para instalar la base desde cero, ejecuta YAESTA.sql en SQL Server Management Studio.

## 1. Crear la base

Abre YAESTA.sql en SQL Server Management Studio y ejecuta el archivo completo con F5 en tu instancia predeterminada. Crea yaesta_catalogo con las tablas, servicios, productos, horarios y cuentas de prueba. La base yaesta del proyecto anterior se mantiene aparte. Las sedes rotuladas «de demostración» tienen fotos referenciales. Las cuentas, reservas, servicios, productos, precios y horarios son de demostración.

## 2. Iniciar la API en Windows

Desde la carpeta que contiene API y WEB, abre PowerShell. Necesitas JDK 21 y que SQL Server acepte conexiones TCP al puerto 1433. Usa una cuenta de SQL Server con permisos de lectura y escritura sobre yaesta_catalogo.

~~~powershell
cd API
$env:YAESTA_DB_USUARIO = Read-Host "Usuario de SQL Server"
$credencialSQL = Get-Credential -UserName $env:YAESTA_DB_USUARIO -Message "Ingresa la contraseña de SQL Server"
$env:YAESTA_DB_CLAVE = $credencialSQL.GetNetworkCredential().Password
$bytesJwt = New-Object byte[] 32
$rngJwt = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rngJwt.GetBytes($bytesJwt)
$rngJwt.Dispose()
$env:YAESTA_JWT_SECRETO = [Convert]::ToBase64String($bytesJwt)
.\mvnw.cmd spring-boot:run
~~~

Si usas otro puerto, cambia spring.datasource.url en API/src/main/resources/application.properties. Mantén abierta esta terminal. Las credenciales del CSV sirven para la web.

### Verificar el correo de cuentas nuevas

Configura un remitente SMTP en la **misma terminal de la API**, antes de ejecutar Maven. Las cuentas de prueba del CSV permiten entrar directamente. Para el registro de clientes y propietarios se exige un código enviado al correo, válido 10 minutos. Reemplaza los valores por los de tu proveedor.

~~~powershell
$env:YAESTA_CORREO_HABILITADO = "true"
$env:YAESTA_SMTP_HOST = "smtp.gmail.com"
$env:YAESTA_SMTP_PUERTO = "587"
$env:YAESTA_SMTP_USUARIO = Read-Host "Cuenta remitente"
$env:YAESTA_CORREO_REMITENTE = $env:YAESTA_SMTP_USUARIO
$env:YAESTA_SMTP_CLAVE = (Get-Credential -UserName $env:YAESTA_SMTP_USUARIO -Message "Credencial SMTP del remitente").GetNetworkCredential().Password
~~~

Usa la credencial SMTP que emita tu proveedor. Con el envío desactivado, la aplicación informa del requisito al solicitar el código.

## 3. Iniciar Angular

Abre otra terminal PowerShell desde la carpeta que contiene API y WEB. Usa Node.js 22.12 o superior compatible con Angular 21.

~~~powershell
cd WEB
npm ci
npm start
~~~

Abre http://localhost:4200. La web envía las solicitudes a la API en el puerto 8080. La primera instalación necesita conexión para descargar dependencias.

## 4. Recorrido de prueba

1. En Explorar se ven seis locales por página en escritorio. Cada categoría muestra hasta tres por página. Usa el mapa para consultar locales según los filtros. El botón de ubicación pide permiso al navegador y ordena por distancia en línea recta.
2. Para entrar como dueño, abre Accesos.csv y elige una fila. Desde **Registra tu negocio → Ir al portal de negocios**, escribe el correo y la contraseña del propietario para abrir su tablero. En Mis negocios puedes agregar un negocio, editar un local o crear una sede vinculada. En Servicios, productos y agenda puedes gestionar tu catálogo, cambiar las horas de apertura y cierre, activar promociones y consultar las citas próximas.
Para dar de alta un negocio nuevo, abre **Registra tu negocio**, completa los datos de la sede principal y las sucursales que correspondan. Luego registra al propietario y confirma su correo. Al ingresar verás el tablero. Las sedes nuevas usan una foto referencial de su categoría hasta que el propietario la cambie.

3. Para probar como cliente, crea una cuenta desde **Ingresar**. En esa misma pantalla, selecciona **Inicia sesión**, marca el corazón de un local y usa Favoritos para volver a encontrarlo.
4. Dentro del local elige un servicio, una fecha y una hora. Confirma la cita y consúltala en Turnos → Mis citas programadas. Desde ahí puedes cancelarla antes de que comience. La cola inmediata sigue disponible por separado.
5. Abre Promociones para ver los descuentos vigentes. Durante la campaña las citas tienen 10 % de descuento. Si activas la prueba de Cliente Plus, tus favoritos pasan al 15 %. El servidor calcula y conserva el precio al confirmar. La prueba dura 30 días y no realiza cobros. Los avisos se consultan dentro de la web.
6. Para comprobar el bloqueo, abre dos navegadores con cuentas de cliente diferentes. Elige en ambos la misma hora del mismo local antes de confirmar. Después de la primera confirmación, la segunda debe indicar que la hora ya no está disponible.

## Criterio de agenda

Cada local tiene una agenda diaria compartida por sus servicios y admite una cita programada a la vez. Las opciones empiezan cada 15 minutos y se calculan con la duración real del servicio. Una cita de 45 minutos a las 10:00 ocupa hasta las 10:45. El cliente tampoco puede reservar dos citas que se crucen en locales distintos. La agenda ofrece los próximos 90 días en hora de Perú. El dueño puede cambiar el horario si conserva las citas ya confirmadas.

## Archivos para la exposición

- API/src/main/java/pe/upn/yaesta/service/AgendaService.java contiene la validación del horario, los descuentos y la transacción que bloquea al cliente y al local antes de insertar la cita.
- API/src/main/java/pe/upn/yaesta/controller/AgendaController.java recibe las solicitudes de Angular.
- WEB/src/app/shared/agenda-local.ts muestra la disponibilidad y confirma la cita.
- WEB/src/app/app.ts filtra y pagina el catálogo cargado en Angular. La API conserva PageRequest para la paginación de servicios del proyecto original.

## Tablero y vista previa

Al iniciar sesión como dueño se abre el tablero. Cambia de sede para consultar sus próximas citas y sus cifras de atención. En **Ver como cliente**, selecciona un servicio, una fecha y una hora. El botón de confirmación de ejemplo muestra la elección sin reservar. En **Mis locales** puedes agregar o editar sedes.

## Procedencia de las fotografías del catálogo anterior

Las imágenes conservadas de otras ciudades se usan como fotografías referenciales de los ejemplos académicos. Las direcciones del catálogo activo se consultan en la ficha de cada sede.


- Clini Pets · Jardines del Golf — https://clinipetstrujillo.com/contacto
- Clini Pets · California — https://clinipetstrujillo.com/contacto
- Melo Barber Studio Miraflores — https://www.fresha.com/a/melo-barber-studio-miraflores-miraflores-calle-esperanza-133-zdsn3zb0
- Montreal Spa & Barbería — https://www.fresha.com/a/montreal-spa-barberia-miraflores-calle-san-martin-377-ynukdiw1
- Coloretto Salon y Spa — https://www.fresha.com/a/coloretto-salon-y-spa-trujillo-isabel-de-bobadilla-330-qcrbh45f
- Perfect Nails Salón — https://www.fresha.com/a/perfect-nails-salon-lima-calle-2-de-mayo-740-fy8ikhbh
- El Rincón de Vallejo · Puerto Rico 312 — https://www.rincondevallejo.pe/
- El Rincón de Vallejo · Jr. Gamarra 795 — https://www.rincondevallejo.pe/
- El Rincón de Vallejo · Av. España 736 — https://www.rincondevallejo.pe/
- Pastelería San Antonio · El Polo — https://pasteleriasanantonio.com/programados/?page_id=440
- Pastelería San Antonio · Magdalena — https://pasteleriasanantonio.com/programados/?page_id=440
- Pastelería San Antonio · Abtao — https://pasteleriasanantonio.com/programados/?page_id=440
- Pressto · San Miguel — https://presstoperu.com/nuestras-tiendas/
- Pressto · San Isidro — https://presstoperu.com/nuestras-tiendas/
- Pressto · Chiclayo — https://presstoperu.com/nuestras-tiendas/
- Tatoo · San Isidro — https://tatoo.ws/pe/tiendas
- Tatoo · Santiago de Surco — https://tatoo.ws/pe/tiendas
- Atelier Firenze · La Mar — foto de la inauguración del atelier en Sastrería Martinez: https://gestion.pe/blog/dona-cata/2025/09/martinez-x-firenze-el-pacto-del-detalle.html — dirección: https://www.sastreriamartinez.com/

## Tablero por sede
Los ejemplos históricos usan clientes ficticios y fechas anteriores al día de instalación. Cada reserva, compra y reseña pertenece a una sola sede. El registro de una compra conserva su precio en ese momento.

La membresía de negocio cuesta S/ 9.90 al mes.
