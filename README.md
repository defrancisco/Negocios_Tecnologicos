# Nexo · Negocios Tecnológicos (UADE)

Aplicación de estudio para el final regular escrito. Practicá preguntas a desarrollar de las unidades I a VII, compará tu respuesta con un modelo y marcá qué querés repasar. Todo está en [index.html](./index.html).

## Cómo practicar para el final

| Tipo de pregunta | Cómo responder | Ejemplo |
| --- | --- | --- |
| Definición | Nombrá el concepto y explicá el rasgo que permite distinguirlo de otro cercano. | **¿Qué es autoridad?** Es la facultad formal de decidir asociada a un cargo. |
| Caso | Tomá un dato del enunciado, aplicá el concepto y explicá la consecuencia para el negocio. | **¿Qué fuerza enfrenta Nortec?** Los portales que venden los mismos insumos en 24 horas ejercen rivalidad. La diferencia de plazo puede hacerle perder pedidos urgentes. |

El banco reúne 14 definiciones y 38 consignas de caso. Incluye situaciones breves y ejercicios sobre Nortec (simulacro de parcial), KPMG (TP), OfficeNet, Zara, Adidas y Samsung. El profesor entrega el caso del final durante el examen. Los ejemplos del banco sirven para ensayar cómo leer un enunciado nuevo.

- **Simulacro.** Elegí 10, 20 o 30 preguntas, unidad, tipo y orden. Si el filtro deja menos preguntas, la app te indica cuántas hay y las usa sin repetir. El cronómetro es opcional.
- **Caso integrado.** Desde la configuración del simulacro, elegí **Practicar el caso completo**. Vas a tener a la vista el enunciado ficticio de Sur Envases mientras respondés cuatro preguntas sobre competencia, rentabilidad, causa raíz y despliegue.
- **Banco de preguntas.** Combiná unidad, tipo y estado. «Mis debilidades» reúne las que marcaste «Mal (repasar)» o «Más o menos».
- **Flashcards.** Leé la consigna, respondé en voz alta y girá la tarjeta. Al autocalificarte, revisá la precisión de tu respuesta y la evidencia que usaste. El detector de conceptos solo reconoce coincidencias de texto.

## Abrir la app en tus PCs

Con un navegador moderno alcanza. En cada PC podés descargar el ZIP desde **Code → Download ZIP**, extraerlo y abrir **index.html** con doble clic. También funciona sin conexión.

Si usás Git, cloná el repositorio una vez en cada PC:

```sh
git clone https://github.com/defrancisco/Negocios_Tecnol-gicos.git
cd Negocios_Tecnol-gicos
```

Abrí el archivo de esa carpeta. Para recibir cambios que ya subiste desde la otra PC, ejecutá `git pull --ff-only` dentro de la copia clonada. Si preferís usar una misma dirección web en ambas, activá GitHub Pages desde **Settings → Pages → Deploy from a branch → main → / (root) → Save** y abrí la dirección que indique GitHub.

## Llevar el progreso de una PC a otra

GitHub distribuye el código. Las respuestas, la racha y la sesión se guardan en el navegador de cada PC. Abrir el archivo local y entrar por GitHub Pages también puede dar lugar a progresos separados.

1. En la PC donde estudiaste por última vez, tocá **Exportar progreso**.
2. Pasá el JSON a la otra PC, por ejemplo con OneDrive.
3. Abrí Nexo, tocá **Importar progreso**, elegí el JSON y confirmá. La importación reemplaza el progreso de destino. Si querés conservar ambas copias, exportá la de destino primero.

## Editar el banco

Buscá `const PREGUNTAS` al comienzo del script de [index.html](./index.html). Para agregar una consigna, copiá un objeto, asignale un `id` nuevo y elegí `"Definición"` o `"Caso"` en `tipo`. Conservá los identificadores de las preguntas existentes porque vinculan cada consigna con su progreso guardado.
