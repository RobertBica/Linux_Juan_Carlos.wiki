🧠 1️⃣ EXPLICACIÓN PARA TI (SIN LENGUAJE DE MEMORIA)
👤 Usuarios y grupos — ¿qué idea hay detrás?

El profe no quiere solo usuarios sueltos, quiere que pienses como un administrador de sistemas.

Usuarios

Son las cuentas que inician sesión:

1ESO, 2ESO, 3ESO, 4ESO

1BACH, 2BACH

1DAW

alumnado

profesorado

administrador

Cada usuario representa un tipo de persona o grupo real que entra al aula.

Grupos (lo importante de verdad)

Los grupos sirven para dar permisos fácilmente.

En vez de:

“le doy permiso a 1ESO, luego a 2ESO, luego a 3ESO…”

Haces:

“le doy permiso al grupo ESO”

🔹 Grupos lógicos:

ESO → contiene 1ESO, 2ESO, 3ESO, 4ESO

BACH → contiene 1BACH y 2BACH

DAW → contiene 1DAW

(alumnado y profesorado pueden ir a parte si luego quieres usarlos)

👉 Conclusión mental clave
👉 Los permisos se asignan a grupos, no a usuarios individuales.

📁 Estructura de directorios — por qué es así

La estructura:

GESTOR/
├── ESO/
│   ├── 1ESO/
│   ├── 2ESO/
│   ├── 3ESO/
│   └── 4ESO/
├── BACH/
│   ├── 1BACH/
│   └── 2BACH/
└── DAW/
    └── 1DAW/

¿Qué consigue esto?

Separar etapas educativas

Que ESO no vea BACH

Que BACH no vea ESO

Que DAW tenga su propio espacio

Además:

En ESO/ puedo dar lectura a todo el grupo ESO

En 1ESO/ doy escritura solo a 1ESO

Todo encaja perfecto con los requisitos.

🔐 Permisos — la lógica (esto es CLAVE)
Regla mental:

Tu carpeta → puedes escribir
Otras carpetas de tu etapa → solo leer
Otras etapas → no entrar

Ejemplo con 1ESO

/GESTOR/ESO/1ESO → leer / escribir / borrar

/GESTOR/ESO/2ESO → solo leer

/GESTOR/BACH → sin acceso

/GESTOR/DAW → sin acceso

Cómo se hace técnicamente

Permisos básicos al directorio de etapa

Permisos más específicos en cada subcarpeta

Usuario administrador → acceso total

👉 Esto demuestra que entiendes permisos jerárquicos, no solo comandos.