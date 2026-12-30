# Mi segundo cerebro

Aquí guardo lo que quiero recordar. Gemini lee estas notas para responderme con mi propia información.

## Carpetas

| Carpeta | Qué va ahí |
|---|---|
| `00-bandeja` | Notas rápidas sin ordenar |
| `10-proyectos` | Cosas con un final: un trabajo, un viaje, un examen |
| `20-areas` | Temas permanentes: salud, dinero, estudios, familia |
| `30-recursos` | Información útil: apuntes, ideas, enlaces, recetas |
| `40-archivo` | Lo terminado o que ya no uso |
| `plantillas` | Modelos para copiar |

Archivos importantes: `SOBRE-MI.md` (quién soy), `INDICE.md` (lista de notas) e `INSTRUCCIONES-GEMINI.md` (cómo debe trabajar Gemini).

## Instalación (una sola vez)

1. Crea una cuenta en [github.com](https://github.com), o entra en la tuya.
2. Crea un repositorio en [github.com/new](https://github.com/new). Llámalo `segundo-cerebro` y elige **Private**. No marques ninguna otra opción.
3. En la página del repositorio nuevo, pulsa **uploading an existing file**.
4. Descomprime el ZIP, abre la carpeta y arrastra **todo su contenido** a la página. Pulsa **Commit changes**.
5. Abre `SOBRE-MI.md`, pulsa el lápiz, complétalo y guarda con **Commit changes**.

## Conectarlo a Gemini

1. En el PC, abre [gemini.google.com](https://gemini.google.com) e inicia sesión. La opción de importar está documentada para la web; si no aparece en la aplicación instalada, usa el navegador.
2. En el cuadro de texto, pulsa **Añadir archivo > Más subidas > Importar código**. Los nombres pueden variar un poco.
3. Pega la dirección de tu repositorio: `https://github.com/TU-USUARIO/segundo-cerebro`
4. La primera vez, vincula tu cuenta de GitHub cuando lo pida. Es necesario porque el repositorio es privado.
5. Envía este mensaje:

> Este repositorio es mi segundo cerebro. Lee INSTRUCCIONES-GEMINI.md, SOBRE-MI.md e INDICE.md y sigue esas instrucciones durante todo el chat. Cuando termines, dime en dos líneas qué sabes de mí.

Requisitos de Google: ser mayor de 18 años y tener activada la opción de mantener la actividad. Las cuentas de trabajo o de estudios pueden necesitar permiso del administrador.

## Uso diario

**Consultar:** "¿Qué tengo apuntado sobre...?", "¿Qué proyectos tengo abiertos?"

**Guardar algo nuevo:**

1. Escribe a Gemini: "Guarda esto: ...". Te dará la ruta y el texto de la nota.
2. En GitHub, pulsa **Add file > Create new file**.
3. Pega la ruta en el nombre, por ejemplo `30-recursos/receta-pan.md`, y el texto debajo.
4. Pulsa **Commit changes**.
5. Añade a `INDICE.md` la línea que te dé Gemini.

**Ordenar, una vez por semana:** "Revisa mi bandeja y dime dónde va cada nota."

## Lo que debes saber

- Gemini **solo lee**: no puede guardar ni cambiar nada en GitHub.
- Gemini **no ve los cambios nuevos** en un chat ya abierto. Si agregaste notas, abre un chat nuevo e importa otra vez.
- Se importa un repositorio por chat, con un máximo de 5.000 archivos y 100 MB.
- **Nunca guardes** contraseñas, datos bancarios, claves ni documentos de identidad, aunque el repositorio sea privado.

Más información: [ayuda oficial de Google](https://support.google.com/gemini/answer/16176929)
