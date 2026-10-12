# Simulador de Envío de Emails

Aplicación web desarrollada como ejercicio práctico del curso **JavaScript Moderno: Guía Definitiva Construye +10 Proyectos**. Permite completar un formulario de correo y practicar la validación de datos, la gestión de eventos y la actualización dinámica de la interfaz con JavaScript.

> **Importante:** este proyecto es un simulador educativo. No envía correos reales ni se conecta a un servidor de correo. Al enviar el formulario, muestra un indicador de carga durante unos segundos, registra los datos en la consola del navegador y presenta un mensaje de éxito simulado.

## Demo

[Ver el proyecto en GitHub Pages](https://cristhianychr.github.io/simulador-envio-email-js/)

## Vista previa

![Vista previa del Simulador de Envío de Emails](./img/preview.png)

## Funcionalidades

- Formulario con campos para destinatario, copia (CC), asunto y mensaje.
- Validación de los campos obligatorios: destinatario, asunto y mensaje.
- Validación del formato de las direcciones de correo mediante una expresión regular.
- Campo CC opcional.
- Desactivación del botón de envío mientras faltan datos obligatorios o hay un dato inválido.
- Mensajes de validación junto a los campos correspondientes.
- Indicador de carga durante la simulación del envío.
- Mensaje temporal de confirmación al finalizar la simulación.
- Botón para limpiar el formulario y reiniciar los datos.

## Tecnologías y recursos

- **HTML5** para la estructura del formulario.
- **CSS** para los estilos compilados incluidos en `dist/`.
- **JavaScript** para las validaciones, los eventos y la manipulación del DOM.
- **Expresiones regulares (RegExp)** para comprobar el formato del correo.
- **Git y GitHub Pages** para el control de versiones y la publicación.

## Conceptos de JavaScript practicados

- Escucha de eventos con `addEventListener`.
- Selección y manipulación de elementos del DOM.
- Uso de objetos para mantener los valores del formulario.
- Validación de entradas y uso de `trim()` y `toLowerCase()`.
- Condicionales y funciones.
- Creación, inserción y eliminación dinámica de elementos HTML.
- Uso de `classList` para modificar clases CSS.
- Temporizadores con `setTimeout`.
- Prevención del comportamiento predeterminado del formulario con `preventDefault()`.
- Validación de texto mediante expresiones regulares.

## Estructura del proyecto

```text
simulador-envio-email-js/
├── dist/
│   ├── app.css
│   └── spinner.css
├── img/
│   └── preview.png
├── js/
│   └── app.js
├── index.html
├── .gitignore
└── README.md
```

## Ejecutar localmente

No se requiere instalar dependencias para ejecutar la versión incluida en el repositorio.

1. Clona el repositorio:

   ```bash
   git clone https://github.com/cristhianychr/simulador-envio-email-js.git
   ```

2. Entra en la carpeta:

   ```bash
   cd simulador-envio-email-js
   ```

3. Abre `index.html` en tu navegador. También puedes abrir la carpeta con Visual Studio Code y utilizar una extensión como Live Server.

## Alcance del proyecto

Este ejercicio se centra en la lógica del lado del cliente. La confirmación que aparece tras pulsar **Enviar** es parte de la simulación: no implica que se haya entregado un correo. Para implementar envíos reales sería necesario integrar un servicio de correo o un backend.

## Contexto

Proyecto realizado como parte del curso **JavaScript Moderno: Guía Definitiva Construye +10 Proyectos**, con fines de aprendizaje y práctica de JavaScript.

## Autor

**Cristhian Chanamé**  
Estudiante de Ingeniería de Software.
