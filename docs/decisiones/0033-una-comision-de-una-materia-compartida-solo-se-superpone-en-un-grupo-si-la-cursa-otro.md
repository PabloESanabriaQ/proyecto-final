# 0033 — Una comisión de una materia compartida solo se superpone con materias de un grupo si la cursa otro grupo

**Estado:** Propuesta — 2026-12-13 (se acepta al mergear el PR)
**Modifica:** 0032 — a la elección global por grupo le suma una condición para las materias
compartidas, que acopla la elección de los grupos que comparten una materia.

## Contexto

[[0032]] fija que, en cada grupo (carrera, año, cuatrimestre), se elige una combinación cursable
por materia, de forma conjunta, y que las comisiones que no forman parte de la elección "pueden
superponerse con cualquier cosa" (`modelo-formal.md` §5.4). Para una materia compartida, cada
grupo elige por su cuenta ([[0032]], punto 2).

Al corregir la propuesta del Proyecto B con la devolución del 2026-12-03, el equipo precisó
cuándo se admite la excepción de R3 (formulación de Pablo, 2026-12-13): *si la materia compartida
se pisa en alguna de sus comisiones, esa comisión tiene que ser compatible con la estructura
curricular del año y cuatrimestre en alguna de las otras carreras con las que se comparte.* Una
comisión de una materia compartida que se superpone con las materias de una carrera existe para
la otra carrera. Con [[0032]] sola, esa comisión podría superponerse con las materias de un grupo
sin que ningún otro grupo la curse: una comisión que ningún alumno que sigue su plan puede
cursar.

Alternativas evaluadas:

- **Quedarse con [[0032]].** Es más barata: cada grupo se resuelve por separado. Se descarta
  porque admite el caso de arriba, que el equipo considera una violación de R1.
- **Exigir la condición a toda materia, compartida o no.** Prohibiría que una materia no
  compartida con varias comisiones tuviera alguna superpuesta con otra materia del grupo. Se
  descarta: el equipo confirmó que eso se admite mientras el grupo conserve una elección completa
  ([[0032]]), porque las comisiones de una materia no compartida sirven a la misma cohorte.
- **Exigirla solo cuando la comisión se superpone con combinaciones *elegidas* del grupo.** Se
  descarta porque la formulación del equipo habla de que la comisión "se pisa", sin distinguir con
  qué. La versión elegida es además más fácil de explicar a quien revisa el horario: mirando el
  horario se ve si una comisión se pisa con otra materia del año.
- **La comisión superpuesta tiene que pertenecer a la elección de otro grupo** — la elegida.

## Decisión

1. **Materia compartida** es la que pertenece a dos o más grupos ([[0006]], punto 1). Para una
   materia que pertenece a un solo grupo no cambia nada: vale [[0032]].

2. **Condición de las materias compartidas.** Sea $c$ una comisión de una materia compartida $m$
   y $g$ uno de los grupos de $m$. Si algún dictado de $c$ comparte un bloque del mismo día con
   algún dictado de alguna comisión de otra materia de $g$, entonces $c$ forma parte de la
   combinación elegida de $m$ en algún **otro** grupo $g' \ne g$ de $m$. Procedencia: la
   formulación del equipo citada en el contexto.

3. **La condición se suma a la elección global de [[0032]], no la reemplaza:** cada grupo sigue
   necesitando su elección completa sin superposiciones. R1 con R3 sigue siendo una sola
   restricción, R1–R3, y es inviolable también en el Proyecto B ([[0034]]).

4. **Fórmula** (en la notación de `modelo-formal.md` §2, §4.1 y §5.4, con
   $G_m = \{ g \in G : m \in M_g \}$ los grupos de la materia $m$):

   ```math
   o_{c,\delta,\tau} + o_{c',\delta,\tau} - 1 \le \sum_{g' \in G_{m(c)} \setminus \{g\}} \ \sum_{q \in Q_{m(c)} : c \in q} s_{g',q}
   \qquad
   \begin{aligned}
   &\forall c \in C : |G_{m(c)}| \ge 2,\ g \in G_{m(c)}, \\
   &\forall c' \in C : m(c') \in M_g \setminus \{m(c)\},\ \delta \in D,\ \tau \in T
   \end{aligned}
   ```

   Si las dos comisiones ocupan el mismo bloque, el lado izquierdo vale 1 y obliga a que $c$
   esté en la combinación elegida de su materia en algún otro grupo. Si no, vale 0 o menos y no
   restringe nada.

5. **Casos borde nombrados para la Fase 3 (HU-3.5 y HU-3.8):**
   - Comisión de una materia compartida que se pisa con una materia de una carrera y es la
     elegida en la otra: válido.
   - La misma comisión, sin ser la elegida en ningún otro grupo: viola R1–R3, y el validador lo
     reporta nombrando la comisión y el grupo.
   - Comisión de una materia compartida por dos carreras que se pisa con materias de los dos
     grupos: válido solo si está elegida en los dos (cada grupo es el "otro" del otro). Si está
     elegida en uno solo, el pisotón en ese grupo no lo cubre nadie y viola R1–R3.
   - Comisión no elegida de una materia **no** compartida que se pisa con otra materia del grupo:
     válido mientras el grupo tenga su elección completa ([[0032]]).

## Consecuencias

**A favor:** la excepción de R3 queda justificada siempre: ninguna comisión se superpone con un
año del plan si no la cursa otra carrera. Es la regla que el equipo usa al armar el horario a
mano, y la que las dos propuestas de Proyecto Final van a decir con las mismas palabras.

**En contra:** las elecciones de los grupos dejan de ser independientes. Los grupos que comparten
una materia quedan acoplados por esta condición. El modelo suma una restricción por cada comisión
compartida, grupo, comisión de otra materia del grupo y bloque, del mismo orden que §5.4. El
validador ya no puede buscar la elección grupo por grupo ([[0032]]): tiene que buscar juntas las
elecciones de todos los grupos conectados por materias compartidas.

**Riesgo abierto:** que en el edificio completo (Fase 6) las materias compartidas encadenen tantos
grupos que la búsqueda conjunta del validador no termine en un tiempo razonable. **La señal:** la
medición de la Fase 3 sobre la cota de combinaciones ([[0032]]) da un componente de grupos
acoplados que el validador no enumera en el tiempo de una corrida. Ahí se decide una búsqueda
propia del validador, no se vuelve a la elección independiente por grupo.
