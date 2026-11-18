<html>
<body>
<!--StartFragment--><h1><span>MatchPoint</span></h1><h2><span>1. Descripción del proyecto</span></h2><p><strong><span>MatchPoint</span></strong><span> es una plataforma web de pronósticos deportivos que permite a los usuarios participar en torneos y eventos deportivos mediante créditos virtuales internos.</span></p><p><span>El sistema busca ofrecer una experiencia organizada en la que los participantes puedan consultar eventos, registrar sus pronósticos y administrar sus créditos, mientras que los administradores gestionan los torneos y los eventos disponibles.</span></p><p><span>Los créditos utilizados dentro de la plataforma son únicamente virtuales y no representan dinero real.</span></p><h2><span>2. Objetivo general</span></h2><p><span>Desarrollar una plataforma web que permita gestionar torneos deportivos, consultar eventos y registrar pronósticos mediante un sistema de créditos virtuales, facilitando la participación de los usuarios y la administración de la información.</span></p><h2><span>3. Alcance del proyecto</span></h2><p><span>MatchPoint contempla las siguientes funcionalidades:</span></p><ul><li><p><span>Registro de usuarios.</span></p></li><li><p><span>Inicio y cierre de sesión.</span></p></li><li><p><span>Administración de roles.</span></p></li><li><p><span>Asignación de créditos iniciales.</span></p></li><li><p><span>Creación y consulta de torneos.</span></p></li><li><p><span>Creación y consulta de eventos deportivos.</span></p></li><li><p><span>Registro de pronósticos.</span></p></li><li><p><span>Validación del saldo disponible.</span></p></li><li><p><span>Descuento de créditos al registrar pronósticos.</span></p></li><li><p><span>Consulta de saldo y movimientos.</span></p></li><li><p><span>Cierre automático de los periodos de participación.</span></p></li></ul><h2><span>4. Roles del sistema</span></h2>
Rol | Responsabilidad
-- | --
Participante | Consulta eventos, participa en torneos y registra pronósticos.
Administrador | Gestiona torneos, eventos y funciones administrativas.
Auditor | Realiza seguimiento y revisión de la información del sistema.

<h2><span>5. Organización del desarrollo</span></h2><p><span>El trabajo se organizó en módulos funcionales:</span></p><ul><li><p><strong><span>Integrante 1 – Cuentas y créditos:</span></strong><span> registro, acceso, roles, asignación de créditos y consulta de movimientos.</span></p></li><li><p><strong><span>Integrante 2 – Torneos y eventos:</span></strong><span> creación de torneos, creación de eventos y consulta de información deportiva.</span></p></li><li><p><strong><span>Integrante 3 – Pronósticos:</span></strong><span> registro de pronósticos, validación del saldo y control del descuento de créditos.</span></p></li><li><p><strong><span>Integración del equipo:</span></strong><span> navegación, menú según el rol y datos de demostración.</span></p></li></ul><h2><span>6. Tecnologías utilizadas</span></h2><p><span>De acuerdo con la implementación del proyecto:</span></p><ul><li><p><span>HTML: estructura de las páginas.</span></p></li><li><p><span>CSS: diseño y presentación visual.</span></p></li><li><p><span>JavaScript: lógica e interactividad.</span></p></li><li><p><span>LocalStorage: almacenamiento local de información en el navegador.</span></p></li></ul><h2><span>7. Reglas generales</span></h2><ul><li><p><span>Los usuarios deben iniciar sesión para acceder a las funciones correspondientes a su rol.</span></p></li><li><p><span>Los participantes deben contar con créditos suficientes para registrar un pronóstico.</span></p></li><li><p><span>El descuento de créditos debe realizarse una sola vez por cada pronóstico registrado.</span></p></li><li><p><span>Los créditos son virtuales y no tienen valor monetario.</span></p></li><li><p><span>Los créditos no se pueden comprar ni canjear por dinero real.</span></p></li><li><p><span>Los eventos deben respetar sus periodos de participación.</span></p></li></ul><h2><span>8. Documentación del proyecto</span></h2><p><span>En esta Wiki se documentan los principales elementos del desarrollo:</span></p><ul><li><p><strong><span>Historias de usuario:</span></strong><span> funcionalidades y necesidades de los usuarios.</span></p></li><li><p><strong><span>Arquitectura:</span></strong><span> estructura general y organización técnica del sistema.</span></p></li><li><p><strong><span>Reglas de negocio:</span></strong><span> condiciones y restricciones de funcionamiento.</span></p></li><li><p><strong><span>Pruebas:</span></strong><span> verificaciones realizadas sobre las funcionalidades.</span></p></li></ul><h2><span>9. Propósito de la Wiki</span></h2><p><span>Este espacio tiene como finalidad centralizar la documentación de MatchPoint, registrar el trabajo desarrollado por los integrantes del equipo y facilitar la comprensión de las funcionalidades, reglas y componentes del sistema.</span></p><div><hr></div><p><strong><span>Proyecto:</span></strong><span> MatchPoint</span><br><strong><span>Repositorio:</span></strong><span> </span><a href="https://github.com/trident808/matchpoint"><span>trident808/matchpoint</span></a><br><strong><span>Documentación:</span></strong><span> Wiki oficial del proyecto.</span></p><!--EndFragment-->
</body>
</html># MatchPoint

## 1. Descripción del proyecto

**MatchPoint** es una plataforma web de pronósticos deportivos que permite a los usuarios participar en torneos y eventos deportivos mediante créditos virtuales internos.

El sistema busca ofrecer una experiencia organizada en la que los participantes puedan consultar eventos, registrar sus pronósticos y administrar sus créditos, mientras que los administradores gestionan los torneos y los eventos disponibles.

Los créditos utilizados dentro de la plataforma son únicamente virtuales y no representan dinero real.

## 2. Objetivo general

Desarrollar una plataforma web que permita gestionar torneos deportivos, consultar eventos y registrar pronósticos mediante un sistema de créditos virtuales, facilitando la participación de los usuarios y la administración de la información.

## 3. Alcance del proyecto

MatchPoint contempla las siguientes funcionalidades:

- Registro de usuarios.
- Inicio y cierre de sesión.
- Administración de roles.
- Asignación de créditos iniciales.
- Creación y consulta de torneos.
- Creación y consulta de eventos deportivos.
- Registro de pronósticos.
- Validación del saldo disponible.
- Descuento de créditos al registrar pronósticos.
- Consulta de saldo y movimientos.
- Cierre automático de los periodos de participación.

## 4. Roles del sistema

| Rol | Responsabilidad |
|---|---|
| Participante | Consulta eventos, participa en torneos y registra pronósticos. |
| Administrador | Gestiona torneos, eventos y funciones administrativas. |
| Auditor | Realiza seguimiento y revisión de la información del sistema. |

## 5. Organización del desarrollo

El trabajo se organizó en módulos funcionales:

- **Integrante 1 – Cuentas y créditos:** registro, acceso, roles, asignación de créditos y consulta de movimientos.
- **Integrante 2 – Torneos y eventos:** creación de torneos, creación de eventos y consulta de información deportiva.
- **Integrante 3 – Pronósticos:** registro de pronósticos, validación del saldo y control del descuento de créditos.
- **Integración del equipo:** navegación, menú según el rol y datos de demostración.

## 6. Tecnologías utilizadas

De acuerdo con la implementación del proyecto:

- HTML: estructura de las páginas.
- CSS: diseño y presentación visual.
- JavaScript: lógica e interactividad.
- LocalStorage: almacenamiento local de información en el navegador.

## 7. Reglas generales

- Los usuarios deben iniciar sesión para acceder a las funciones correspondientes a su rol.
- Los participantes deben contar con créditos suficientes para registrar un pronóstico.
- El descuento de créditos debe realizarse una sola vez por cada pronóstico registrado.
- Los créditos son virtuales y no tienen valor monetario.
- Los créditos no se pueden comprar ni canjear por dinero real.
- Los eventos deben respetar sus periodos de participación.

## 8. Documentación del proyecto

En esta Wiki se documentan los principales elementos del desarrollo:

- **Historias de usuario:** funcionalidades y necesidades de los usuarios.
- **Arquitectura:** estructura general y organización técnica del sistema.
- **Reglas de negocio:** condiciones y restricciones de funcionamiento.
- **Pruebas:** verificaciones realizadas sobre las funcionalidades.

## 9. Propósito de la Wiki

Este espacio tiene como finalidad centralizar la documentación de MatchPoint, registrar el trabajo desarrollado por los integrantes del equipo y facilitar la comprensión de las funcionalidades, reglas y componentes del sistema.

---

**Proyecto:** MatchPoint  
**Repositorio:** [[trident808/matchpoint](https://github.com/trident808/matchpoint)](https://github.com/trident808/matchpoint)  
**Documentación:** Wiki oficial del proyecto.