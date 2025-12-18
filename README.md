# FlordeCristal Icons

FlordeCristal Icons es una librería de iconos en formato **icon font**, creada para uso personal y proyectos web, inspirada en librerías como Font Awesome o Tabler Icons.

Está pensada para ser consumida **directamente vía CDN**, sin necesidad de descargar ni compilar archivos en cada proyecto.

---

## Instalación (CDN)

### Usando jsDelivr (recomendado)

```html
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/gh/daljo25/FlordeCristal-icons@v1.0.0/dist/css/flordecristal.css"
/>
````

---

## Uso básico

Una vez incluido el CSS, puedes usar los iconos mediante clases:

```html
<i class="fdc fdc-anillo"></i>
<i class="fdc fdc-pulseras"></i>
<i class="fdc fdc-collares"></i>
```

La clase base `fdc` aplica la fuente y los ajustes de renderizado, y la clase `fdc-*` define el icono concreto.

---

## Iconos incluidos

* anillo
* bolsa
* collares
* combos
* earcruff
* feria
* pendientes
* pulseras
* tobillera

Los nombres de clase siguen el patrón:

```text
fdc-{nombre-del-icono}
```

---

## Estructura del proyecto

```text
.
├── dist/                # Archivos listos para producción (CDN)
│   ├── css/
│   │   └── flordecristal.css
│   └── fonts/
│       ├── FlordeCristal.eot
│       ├── FlordeCristal.svg
│       ├── FlordeCristal.ttf
│       └── FlordeCristal.woff
│
├── src/                 # Archivos fuente
│   ├── selection.json   # Configuración de IcoMoon
│   └── svg/             # SVG originales de los iconos
│
├── README.md
├── LICENSE
└── package.json
```

---

## Regenerar o añadir iconos

1. Accede a [https://icomoon.io/app](https://icomoon.io/app)
2. Importa el archivo `src/selection.json`
3. Añade o modifica iconos
4. Genera nuevamente la fuente
5. Sustituye los archivos dentro de `dist/`
6. Incrementa la versión y crea un nuevo tag (`v1.1.0`, `v2.0.0`, etc.)

> Importante: no modifiques los archivos de `dist/` de versiones ya publicadas.

---

## Licencia

Este proyecto se distribuye bajo licencia **MIT**.
Consulta el archivo [LICENSE](./LICENSE) para más información.