# Buscador Autosur Objetivos

Aplicación Windows independiente basada en Buscador Autosur v1.2.8 (commit `10643a08b71e14f9640ec83b4708e4d7af41fefb`). Conserva Vehículos, Clientes y Turnero Renault y agrega Objetivos de Repuestos. No contiene el conversor Nissan.

## Instalación

En Windows, ejecutar `Buscador_VIN_Instalable/Instalar Buscador VIN.cmd`. Requiere Windows PowerShell 5.1 y .NET Framework 4.7.2 o superior. No requiere Python ni Excel. En la primera instalación copia las bases de la instalación original si están disponibles. Esas bases no se publican en GitHub.

La aplicación nueva se instala en `%LOCALAPPDATA%/Buscador Autosur Objetivos/app`, con acceso directo propio. Historial, objetivos y calendario se guardan fuera de la carpeta reemplazable, en `datos/objetivos.xml`, con respaldo de la versión anterior. La desinstalación conserva los datos. La aplicación original no se elimina ni se cambia.

## Reglas de ventas

- Octubre = 27 de septiembre al 26 de octubre, inclusive; mismo criterio para todos los meses.
- Cada carga es el reporte **acumulado completo desde el 27 hasta su fecha de corte**. Reemplaza el período, conserva objetivos y demás períodos, y preserva todas las líneas legítimas. Repetir una carga no suma ventas.
- Fechas fuera del período seleccionado se ignoran por defecto. Una opción explícita permite importarlas en sus propios períodos; cada período importado reemplaza su acumulado y debe estar completo dentro del archivo.
- Fecha D, tipo H/I, letra J, comprobante K, sector Q, venta CA, utilidad a costo de reposición CG. Se excluyen fila final y separadores sin fecha ni comprobante.
- CA y CG mantienen sus signos. Margen = suma CG / suma CA. Los porcentajes de las líneas no se promedian.
- Interno, Garantía y Cortesía se incluyen por defecto como en la planilla. Parámetros permite excluir cada categoría en venta, utilidad, tickets y avance, para todos los períodos de esta aplicación.
- El desglose Interno/Garantía/Cortesía ya pertenece al sector Q. No vuelve a sumarse al total. La clasificación usa H, sin deducir que un comprobante interno sea garantía.
- Tickets = documentos distintos por concesionario + sucursal + tipo + letra + número. Notas de crédito y débito ajustan importes y ticket promedio en su fecha de emisión sin modificar el número de tickets. Comprobantes internos y garantías cuentan cuando están incluidos, incluso si su importe es cero.
- Ticket promedio = venta neta del sector / tickets. Si no hay tickets o venta para un cociente, se muestra sin dato.
- Objetivo en pesos por período, distribución Taller en % y Mostrador como complemento a 100 %, margen único editable.
- Avance no se limita a 100 %; se muestra importe faltante o superado, por sector y total.

## Pantalla de Objetivos · versión 1.3.6

La pestaña Objetivos usa la cabecera Autosur en gris oscuro y amarillo, con cuatro tarjetas para venta, utilidad, margen y avance. Las tarjetas respetan la selección de fechas y sector; el avance y la proyección usan el corte acumulado guardado. Las barras comparan el acumulado de Total, Taller y Mostrador con sus objetivos, incluso por encima del 100 %. La marca vertical indica el objetivo y el color representa la venta.

**Cargar reporte** importa el acumulado. **Editar objetivos** permite cambiar el objetivo en pesos, la distribución y el margen, además de incluir o excluir categorías. **Más filtros** muestra Desde, Hasta, Reporte hasta, Guardar corte y Calendario nacional. **Ver desglose de Interno, Garantía y Cortesía** abre la tabla con venta, utilidad y comprobantes por categoría. En ventanas pequeñas se puede desplazar la pantalla.

La interfaz se valida con datos sintéticos, incluyendo objetivos superados en ambas bocas y total. Las capturas de la release son de demostración. El botón Buscar actualizaciones sigue disponible en la cabecera.

## Filtros, calendario y comparación

Indicadores, tickets, desglose y facturación diaria respetan fechas y sector. Las barras de objetivos siempre muestran el período acumulado completo en las tres bocas, y se identifican como tales. La proyección respeta el sector seleccionado.

Guardar `Reporte hasta` con la fecha hasta la que se descargó el acumulado, aunque ese día no haya ventas. No se infiere que la fecha de la última venta sea necesariamente el corte.

Calendario nacional: se incluye 2026 y se consultan automáticamente años faltantes en ArgentinaDatos. Se puede revisar o corregir contra https://www.argentina.gob.ar/feriados y guardar fechas nacionales por año. El calendario 2026 fue consultado el 14/10/2026, e incluye el feriado nacional extraordinario del 09/11/2026. Se excluyen sábados, domingos y las fechas registradas. No se excluyen automáticamente días no laborables opcionales ni feriados provinciales. Si falta el calendario de algún año necesario se conserva la venta real, pero no se inventa una proyección.

Proyección = venta acumulada / días laborables transcurridos × días laborables del período. Necesario diario = faltante / días laborables restantes. Comparación parcial: igual cantidad de días laborables disponibles en ambos períodos. El período anterior se etiqueta incompleto si no tiene corte al día 26. La cifra previa no se presenta como cierre completo en ese caso.

## Turnero Renault · lectura, vista previa e impresión

Desde la versión 1.3.6 el lector detecta las columnas Turno, Asesor, Cliente, Vehículo, Servicios y Acción por sus encabezados. Las filas se delimitan por los horarios, se reconocen continuaciones entre páginas y los límites se recalculan si cambia la escala del PDF. Se conservan nombres completos, teléfonos, modelo, patente, VIN, precios y notas; el CUIT de una empresa no se toma como teléfono. Nissan y horarios vacíos se excluyen. El código de motor sigue procediendo de la base local de vehículos.

La vista previa se abre en una ventana independiente: **Cerrar vista previa**, la cruz de la ventana o **Esc** permiten volver a la aplicación. Incluye Anterior, Siguiente, zoom y desplazamiento. La aplicación principal permanece habilitada. Las pruebas incluyen apertura, navegación, cierre, reapertura y paginación con avance garantizado.

### Navegación e impresión

El turnero usa una grilla con barras nativas horizontal y vertical. Se puede recorrer con rueda del mouse, flechas y Re Pág / Av Pág. Fecha y hora permanecen fijas al desplazarse hacia las columnas de Chasis, Motor o Servicio. Los controles superiores y la grilla ocupan filas separadas, también al reducir la ventana.

**Alto de turno (mm)** permite ajustar la altura mínima de cada turno impreso entre 28 y 60 mm. El valor inicial es 32 mm, frente a unos 21 mm anteriores. Si el servicio necesita más espacio, la fila crece para alojar su texto. El mismo ajuste se aplica a Vista previa, Imprimir turnero y Exportar PDF. Se mantiene A4 vertical y la fecha del primer turno en el título; los turnos continúan automáticamente en las páginas siguientes.

## Publicación

Destino previsto: `juancarlosamarante94-alt/Buscador-Autosur-Objetivos`. El código está en ese repositorio independiente; nunca en `Buscador-Autosur`. Las actualizaciones consultan solo este repositorio público. No requieren cuenta, token ni configuración de acceso.

El workflow de Windows comprueba que ni el repositorio ni su historial tengan archivos DAT, valida los paquetes de las releases y revisa de nuevo el ZIP generado. Compila y ejecuta las pruebas antes de publicar. Publica la release al actualizar main después de pasar las pruebas. No incluye datos de ventas, clientes ni vehículos.

## Actualizar desde la aplicación

El botón **Buscar actualizaciones** consulta la última release del repositorio propio, compara versiones, descarga el paquete, verifica su integridad si GitHub publica el digest, valida que corresponda a la app, cierra la instancia y ejecuta el instalador. Se conservan los datos y objetivos. Cada aplicación usa su propio repositorio, paquete y carpeta de datos.

Desde la versión 1.3.3 solo aparece **Buscar actualizaciones**. La app consulta y descarga de forma anónima; no solicita ni envía credenciales de GitHub. El acceso antiguo guardado se retira cuando es posible y nunca se vuelve a leer. Las bases DAT existentes se conservan en la instalación local y no se incluyen en las actualizaciones públicas.

El workflow de Windows valida cálculos, interfaz, centrado de símbolos y descarga pública sin credenciales; audita el historial del repositorio y todos los paquetes publicados para impedir DAT;  publica la release de la versión indicada en Actualizaciones.cs después de completar las pruebas. Las actualizaciones no modifican datos de otra app.


### Recuperación del lector en 1.3.7

El lector por horarios puede omitir filas cuando el texto de la hora cae fuera del borde izquierdo detectado del encabezado. Se agrega un lector compatible basado en los anclajes Renault/Nissan que usaba la versión anterior, con límites más amplios para cliente y servicios. Se elige el resultado con más turnos, sin concatenar ni duplicar ambas lecturas. Se conserva el lector por horarios para continuaciones largas entre páginas cuando detecta todos los turnos. La compatibilidad utiliza la distribución de columnas de la agenda original; otros diseños pueden requerir ajustes.

La prueba de regresión desplaza las horas hacia la izquierda, verifica que el lector 1.3.6 devuelve cero y que el lector compatible recupera los siete turnos sintéticos con nombres, teléfonos, patentes, chasis e importes. El PDF privado del usuario no se publica ni se ejecuta en Actions. La comprobación final sobre ese archivo sigue pendiente.


## Objetivo general por sucursal

La pestaña **Objetivo general** carga reportes de toda la marca y permite seleccionar varias sucursales con tildes. Los nombres se detectan desde el código de concesionario, código de sucursal y taller del reporte; se pueden editar en **Objetivos por sucursal**. Cada sucursal tiene un objetivo mensual en pesos y el cierre usa un margen objetivo único. Los objetivos se guardan por sucursal y mes.

Para usarla: elegir el cierre (mes/año), cargar el reporte de la marca, completar los objetivos y tildar las sucursales a comparar. **Generar panel de avances** permite copiar una imagen o guardarla en PNG, con el total solo de las sucursales seleccionadas. Los importes se muestran sin IVA y el margen total se calcula con utilidad total dividida por venta total, utilizando el núcleo existente. Si faltan objetivos seleccionados, el avance total queda pendiente.

Las cargas generales y sus objetivos se guardan en `datos/general`, separados de la pestaña Objetivos existente. La inclusión de Interno, Garantía y Cortesía se toma de los parámetros existentes. Se respetan los cierres del 27 al 26. Por defecto se ignoran filas de otros cierres; se pueden importar explícitamente para conservar historial. Cada carga reemplaza el cierre importado, sin sumar duplicados. El reporte debe incluir todas las sucursales que se quieran conservar para ese cierre.

Las pruebas de Windows comprueban filtros múltiples, tickets únicos, NC, margen ponderado, objetivos persistentes, sobreperformance, objetivos incompletos, aislamiento del historial original y exportación PNG con cinco sucursales e importes grandes. Las imágenes de demostración tienen datos ficticios. No se publica ningún reporte comercial.



## Servicios de Taller (1.4.0)

La nueva pestaña reúne los ingresos facturados por OR, los servicios de promoción y los no promocionales. Los turnos agendados se muestran separados: un turno sin OR no se considera automáticamente una asistencia o una venta.

1. Elegir el cierre (del 27 del mes anterior al 26 del mes seleccionado).
2. Cargar Service y Parts acumulados desde el día 27. Cada archivo reemplaza ese cierre para las sucursales presentes, conservando las otras sucursales y los demás meses. Las fechas fuera del cierre se ignoran salvo elección explícita.
3. Cargar los PDF diarios de agenda, individualmente o dentro de un ZIP. Se conserva una versión por sucursal y fecha; repetir una carga no duplica turnos.
4. Ajustar las tildes de sucursales, operarios y cargos. Se guardan localmente.

Una promoción se reconoce por SDMP o descripción de promoción en Service, o por una agenda de promoción vinculada a una OR con MAN001. Se cruza por VIN/patente, sucursal y fecha de OR; la fecha de factura puede ser posterior. Los vínculos dudosos se revisan en Agenda y conciliación. Cada OR cuenta una vez.

La base de la promo comprende filtro de aire, filtro de aceite, aceite de motor y arandela. El catálogo clasifica las referencias en familias. Solo un repuesto fuera de esa base activa el adicional; la mano de obra sola no lo activa. La promo y sus repuestos adicionales se atribuyen al mecánico del mantenimiento principal.

Para los demás ingresos se configuran **Planes de servicio** con las familias o referencias incluidas y, opcionalmente, criterios de trabajo, texto de servicio, modelo y rango de kilometraje. El kilometraje es el informado por el reporte: no se infiere el número de mantenimiento anual. Si falta un plan o coinciden varios, los adicionales quedan pendientes. Se puede asignar un plan manualmente a varias OR.

Los rankings separan horas, ingresos por OR, promos, no promo, adicionales de promos, adicionales de no promo y venta de repuestos adicionales. La facturación total de Taller suma los repuestos de Parts y la mano de obra de Service, evitando repetir los repuestos que también aparecen en Service. Las notas conservan el signo exportado. Las reversiones exactas e inequívocas se vinculan; los ajustes sin OR verificable quedan visibles para conciliación.

Los datos de Service completan Clientes y Vehículos sin modificar los DAT ni borrar motor, color, serie, correo u otros campos que el reporte no informa. La nueva sección guarda sus datos en `datos/servicios-promo`, separada de los objetivos existentes. La instalación puede comenzar sin DAT y cargar las bases desde Service.

Ningún reporte comercial, agenda de clientes ni DAT se incorpora al repositorio, las pruebas públicas o la descarga. La imagen publicada usa exclusivamente datos ficticios.
