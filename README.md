# Erick Alvarado

**Desarrollador de software junior · C# y .NET · Ciudad Juárez, México**

Desarrollo APIs REST y aplicaciones de escritorio y móviles. Trabajé más de dos años en control de materiales en Ethicon, donde daba seguimiento a inventarios y órdenes de producción. Hoy uso esa experiencia para diseñar software que ayude a quienes reciben mercancía, registran inspecciones y preparan reportes.

Soy egresado de Ingeniería en Desarrollo y Gestión de Software de la UTCJ. Busco oportunidades de **desarrollo backend .NET** en Ciudad Juárez o en modalidad remota desde México.

[LinkedIn](https://www.linkedin.com/in/erick-alvarado-5b200a1a0/) · [erick.alvarado.ing@gmail.com](mailto:erick.alvarado.ing@gmail.com)

## Experiencia en desarrollo

**ACCEL · Recepción de mercancías e inspección de transporte**

- Desarrollé un módulo en **C# y WPF** para cotejar facturas con listas de empaque, guardar borradores y revisar el recibo antes de finalizarlo. Usé Entity Framework Core y PostgreSQL para almacenar los borradores.
- Implementé el registro de llegadas con **ASP.NET Core**, permisos por rol y controles para evitar duplicados. En Android desarrollé un flujo de inspección de 21 puntos con Kotlin y Jetpack Compose.

**TotalGas · Automatización de reportes por turno**

Desarrollé una aplicación de escritorio en **Python y Tkinter** que permitía generar reportes de ventas, compras e inventarios para una estación o procesar las 36 en una sola operación. Consulté SQL Server con pyodbc, validé los datos con pandas y actualicé plantillas de Excel con xlwings sin alterar su formato. Participé en el despliegue piloto en estaciones seleccionadas.

## Proyectos públicos

### [NEXUM](https://github.com/Jerielerick/nexum) · Aplicación inmobiliaria

La aplicación permite explorar inmuebles en un mapa, publicar propiedades con fotografías y guardar favoritos. Desarrollé el cliente móvil con React Native, Expo y TypeScript, y la API REST con Node.js, Express y PostgreSQL.

Una [prueba de integración con Supertest](https://github.com/Jerielerick/nexum/blob/master/backend/test/properties.test.js) comprueba que la búsqueda de inmuebles cercanos rechace coordenadas inválidas. El [flujo de GitHub Actions](https://github.com/Jerielerick/nexum/blob/master/.github/workflows/ci.yml) ejecuta ESLint y las pruebas del backend con Jest.

### [Recopelis](https://github.com/Jerielerick/recopelis) · Aplicación web en desarrollo

Trabajo en un catálogo multimedia con React, TypeScript y Firebase. El [lector de listas M3U](https://github.com/Jerielerick/recopelis/blob/main/web/src/services/m3uService.ts) extrae y clasifica las entradas del catálogo. El reproductor usa hls.js para reproducir transmisiones HLS.
