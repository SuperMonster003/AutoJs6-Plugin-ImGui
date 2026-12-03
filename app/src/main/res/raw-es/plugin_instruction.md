El plugin ImGui lleva la interfaz de modo inmediato Dear ImGui a los scripts de AutoJs6: mediante el objeto global `imgui`, los scripts dibujan controles en una ventana flotante, en la pantalla actual de AutoJs6 o en una capa a pantalla completa. Es adecuado para interfaces ligeras como paneles de depuración, ajuste de parámetros y visualización de estado.

### Primeros pasos

1. Compruebe que este plugin está activado en el Centro de plugins de AutoJs6.
2. Ejecute `imgui.runExample("widget-overview")` en un script para abrir un ejemplo integrado; la primera vez que se abra una ventana flotante, conceda a AutoJs6 el permiso de ventana flotante cuando se solicite.
3. Escriba sus propias ventanas con `imgui.createWindow` siguiendo los ejemplos de abajo.

### Funciones principales

- **Tres tipos de ventana**: una ventana flotante (`launchFloaty`), dibujo a pantalla completa en la pantalla actual de AutoJs6 (`launch`) y una capa privilegiada iniciada mediante Shizuku o Root (`launchPrivileged`).
- **Controles**: más de 60 controles como botones, deslizadores, campos de entrada y tablas, además de menús, ventanas emergentes e información sobre herramientas; ayudas como `withWindow` y `withTable` emparejan las llamadas de inicio y fin.
- **Componentes listos**: una ventana de registro (`logWindow`), avisos (`toast`), diálogos que devuelven una Promise (`alert`, `confirm`, etc.), un panel de velocidad de fotogramas y una tabla de datos.
- **Apariencia**: temas integrados (`Themes`) y ajustes de apariencia (`Appearance`); se pueden cargar fuentes TTF u OTF, e incluye glifos comunes de chino simplificado e iconos Material.
- **Imágenes y dibujo**: `createTexture` muestra una imagen o captura de pantalla como textura, y las listas de dibujo ofrecen líneas, formas, texto e imágenes.
- **Control de la sesión**: durante la ejecución se puede cambiar el paso de toques, la transparencia y la protección contra capturas, contraer a una mini burbuja flotante, guardar la disposición o capturar la ventana como imagen.
- **Ejemplos integrados**: 10 ejemplos ejecutables; enumérelos con `imgui.listExamples()` y lea su código con `imgui.getExampleSource(name)`.

### Uso en scripts

El siguiente script abre una ventana flotante con un interruptor, un deslizador y un botón. El callback de renderizado se ejecuta una vez por fotograma, los controles se dibujan de nuevo en cada fotograma y los valores que se deben conservar se crean con `imgui.ref`:

```js
let enabled = imgui.ref(true);
let volume = imgui.ref(0.5);

imgui.createWindow(function (ui, session) {
    ui.withWindow("Panel", null, ui.WindowFlags.NoCollapse, function () {
        ui.text("Dear ImGui " + ui.version());
        ui.toggle("Enabled", enabled);
        ui.sliderFloat("Volume", volume, 0, 1, "%.2f");
        if (ui.button("Close")) {
            session.close();
        }
    });
}, { width: 320, height: 220, theme: imgui.Themes.ModernDark });
```

Enumere los ejemplos integrados y abra uno de ellos (se cierra a los 3 segundos):

```js
console.log(imgui.listExamples().join(", "));
imgui.runExample("widget-overview", { autoCloseMs: 3000 });
```

- Los tamaños y posiciones de las opciones de `createWindow` están en dp, y las coordenadas y tamaños dentro de un fotograma en px; convierta con `ui.dp()` y `ui.px()`.
- AutoJs6 ejecuta una sola sesión a la vez y una sesión nueva cierra la anterior; una sesión puede enviar varias ventanas raíz.
- `imgui` solo funciona en scripts Rhino. Los scripts Node.js y Bun pueden iniciar con `engines.execScript` un script Rhino que abra la ventana y comunicarse con él mediante `events.broadcast`.

### Requisitos

- Android 7.0 o posterior, AutoJs6 6.8.0 o posterior, y un dispositivo compatible con OpenGL ES 3.0.
- Las ventanas flotantes necesitan el permiso de ventana flotante de AutoJs6; la capa privilegiada necesita Shizuku o Root configurado en AutoJs6 y no requiere el permiso de ventana flotante.

### Preguntas frecuentes

**Motivos por los que algunos caracteres se muestran como `?`**

La fuente integrada solo cubre el chino simplificado común, los kana y la puntuación CJK, por lo que los caracteres exclusivos del chino tradicional, los caracteres poco frecuentes y el coreano se muestran como `?`. Pase `systemCjkFont: true` en las opciones de `createWindow` para que el sistema dibuje los caracteres que faltan, o cargue una fuente TTF u OTF con `fontPath`.

**Motivos por los que una ventana existente se cierra al abrir otra**

AutoJs6 ejecuta una sola sesión de ImGui a la vez, y una sesión nueva cierra la anterior, incluidas las de otros scripts. Para varios paneles, envíe varias ventanas raíz con `withWindow` en el callback de renderizado de una misma sesión.

Consulte [Documentación de AutoJs6 > ImGui](https://supermonster003.github.io/AutoJs6-Documentation/#/imgui) para la API completa, y la [página del proyecto](https://github.com/SuperMonster003/AutoJs6-Plugin-ImGui) para más información.
