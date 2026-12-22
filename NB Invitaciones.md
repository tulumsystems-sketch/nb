---

kanban-plugin: board

---

## Bloque 5 — Evolución de Plantillas Estructurales

- [ ] **Diferenciar estructuras reales entre plantillas/demos**
	  - Evitar que se sientan como la misma estructura cambiada de color: variar composición, ritmo y disposición de bloques.
- [ ] **Nueva plantilla: Editorial Fotográfica (Full-bleed)**
	  - Portada a pantalla completa con foto protagonista, tipografía superpuesta y recorrido visual tipo revista.
- [ ] **Nueva plantilla: Sobria / Corporativa & Civil**
	  - Diseño limpio y sobrio orientado a casamientos por civil, aniversarios o eventos corporativos sin ornamentos festivos.


## Ideas



## Backlog



## En progreso

- [ ] **Reporte de uso de códigos por salón**
	  - Vista o exportación rápida de códigos usados vs. disponibles por lote/salón para seguimiento y renovación con los salones.
- [ ] **Vincular lote de códigos a un salón/productora**
	  - Asociar lotes de códigos al nombre del salón al crearlos/gestionarlos en `/admin/codigos`.
- [ ] **Leyenda de cortesía por defecto en la invitación**
	  - Al canjear código de un lote con salón asignado, mostrar por defecto en el pie de la invitación la leyenda de cortesía del salón.


## Hecho / QA

- [ ] **Link de recepción para el portero**
	  - Acceso simple exclusivo de recepción para el portero/encargado de puerta.
	  - Permitir escanear QR o buscar por nombre (por si el invitado no tiene internet) y registrar cuántos ingresaron sobre su cupo.
- [ ] **Lista de invitados con cupo y link único**
	  - Cargar invitados/familias con cantidad de cupos (ej. "Familia Gómez — 4 personas") y generar link único por invitado/familia.
	  - Generar pase/QR individual asociado al cupo.
- [ ] **Open Graph dinámico para WhatsApp**
	  - Vista previa enriquecida con título, imagen y datos de la invitación al compartir el link por WhatsApp.
- [ ] **Cuenta regresiva en vivo**
	  - Contador de días, horas, minutos y segundos integrado visualmente a cada estética.
- [ ] **Reproductor visual chico de música**
	  - Widget compacto dentro de la invitación que muestre solo nombre de la canción, botón pausar/continuar y animación musical (sin botón flotante invasivo ni sobrecarga).
- [ ] **Pantalla de bienvenida configurable (sobre inicial)**
	  - Toggle en el formulario para activar o desactivar la bienvenida.
	  - Mostrar "Bienvenidos a nuestra invitación", nombre del invitado/familia y acompañantes (si aplica) + botón "Abrir invitación".
- [ ] **Pantalla de onboarding / inicio al ingresar por primera vez**
	  - Reemplazar "Mis invitaciones" vacía por una bienvenida guiada: qué es NB Invitaciones, vista previa gratis antes de pagar y accesos directos a crear o ver demos.
- [ ] **Dashboard de invitados accionable (`/mis-invitaciones/[id]/rsvps`)**
	  - Totales de confirmados, no asisten, total de personas (con acompañantes) y notas/restricciones alimentarias destacadas.
	  - Buscador rápido, filtro por estado, botón de copiar lista limpia para WhatsApp/salón y exportar CSV/Excel.
- [ ] **Reforzar reglas de contraseña**
	  - Exigir mínimo 8 caracteres, mayúscula y número/símbolo + indicador visual de fortaleza y confirmar contraseña en registro/cambio de clave.




%% kanban:settings
```
{"kanban-plugin":"board","list-collapse":[false,null,null,false]}
```
%%