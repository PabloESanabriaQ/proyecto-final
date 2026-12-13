# 0034 — El Proyecto B atenúa solo R7 hasta un tope y R8 en una sola dirección; R1–R3 es inviolable

**Estado:** Propuesta — 2026-12-13 (se acepta al mergear el PR)
**Modifica:** 0010 — saca R1/R3 de la lista cerrada de relajables y limita la holgura de R8 a
una dirección.
**Modifica:** 0009 — de las asignaciones a un tipo no declarado, solo la dirección de uso general
a especializada es relajable en B.
**Modifica:** 0020 — en su punto 4, lo que B integra de A es R1–R3 como dura, no su
relajación.
**Modifica:** 0032 — su consecuencia "bajo B se relaja el choque entre dos combinaciones
elegidas" deja de valer.

## Contexto

[[0010]] puso en la lista cerrada de relajables a R1/R3 (choque curricular), a R7 (sobrecupo
hasta un tope) y a R8 (tipo de aula no declarado), con el argumento de que las demás son físicas o
contractuales y relajarlas produce un horario inválido, no uno de menor calidad.

La devolución de la propuesta del Proyecto B (2026-12-03) pidió dos cosas que obligan a revisar
la lista: justificar cada atenuable una por una (criterio de aceptación 1 de la propuesta) y
nombrar como principal riesgo técnico la holgura de R1/R3, que podía generar una cantidad
combinatoria de variables. Sobre R8 observó que poner una comisión de laboratorio en un aula común
puede producir un horario inutilizable, "que es exactamente el argumento que se usa para declarar
inviolables a las demás".

Al revisarla, el equipo (Pablo, 2026-12-13) fijó que **R1–R3 no es atenuable**: un alumno tiene
que poder cursar todas las materias de su año y cuatrimestre. La única forma admitida de que dos
materias del grupo se superpongan es la que ya define R3 ([[0032]], [[0033]]), y esa no es una
concesión sino parte de la regla. Un horario con un choque curricular es inválido por el mismo
argumento con que [[0010]] declara inviolables a R4, R5 y R6.

Alternativas evaluadas para R1–R3:

- **Mantenerla relajable ([[0010]]).** Deja que el Proyecto B resuelva instancias infactibles
  por conflicto curricular. Se descarta por lo de arriba: el horario que entrega no se puede
  cursar.
- **Inviolable** — la elegida.

Alternativas evaluadas para R8:

- **Relajable en cualquier dirección ([[0010]]).** Se descarta: una comisión que requiere un
  laboratorio en un aula común es una clase que no se puede dictar.
- **Matriz de compatibilidad entre tipos.** Ya la descartó [[0009]] como regla general, y obliga
  a mantener una tabla de pares de tipos.
- **R8 entera inviolable.** La lista quedaría reducida a R7, y B perdería la concesión más común
  en la práctica: dictar una clase común en un aula especializada libre. Se descarta.
- **Relajable solo en la dirección de uso general a especializada** — la elegida. [[0009]] ya
  trata esa dirección como indeseable pero posible ("en la práctica no es deseable que una teoría
  ocupe un laboratorio"); la inversa es imposible.

## Decisión

1. **La lista cerrada de restricciones atenuables del Proyecto B** queda así:
   - **R7, hasta el tope de sobrecupo.** Una holgura por comisión, en alumnos por encima de la
     capacidad del aula. Por encima del tope, R7 es dura. El tope sigue siendo una definición
     pendiente (AUL-51, [[0010]] punto 4).
   - **R8, en una sola dirección.** Si el tipo requerido por la comisión es **de uso general**,
     asignarla a un aula de un tipo que no declaró es atenuable, con una holgura por comisión. Si
     el tipo requerido es **especializado**, asignarla a un tipo que no declaró está prohibido en
     A y en B.

2. **R1–R3 es inviolable en A y en B**, con la elección global de [[0032]] y la condición de las
   materias compartidas de [[0033]]. El resto de lo que [[0010]] declara inviolable no cambia: R4,
   R5, R6, R11, la grilla y los días distintos.

3. **Si un tipo es de uso general o especializado es un dato de entrada**, un atributo de cada
   tipo del catálogo (R8, catálogo abierto). No es una constante del código. El campo se agrega al
   esquema de instancia con la issue que implementa la holgura de R8 (AUL-52), con cambio de
   versión del esquema como pide [[0027]].

4. **Se mantienen** los dos niveles, los pesos como dato de entrada y la prueba de coherencia de
   [[0010]] (puntos 3, 4 y 5).

5. **Casos borde nombrados para la Fase 7 (HU-7.1 y HU-7.3):**
   - Comisión que requiere uso general, asignada a un laboratorio que no declaró: holgura de R8
     igual a 1, confirmada por el validador.
   - Comisión que requiere laboratorio, sin aulas libres de su tipo ni de sus alternativos:
     `INFACTIBLE` también en B. No se ubica en un aula común.
   - Comisión que requiere laboratorio de un tipo, asignable solo a un laboratorio de otro tipo no
     declarado: `INFACTIBLE` también en B.
   - Instancia infactible en A solo por R1–R3: `INFACTIBLE` también en B, con el diagnóstico de A.
   - Sobrecupo necesario mayor que el tope: `INFACTIBLE` también en B (ya estaba en la Fase 7).

## Consecuencias

**A favor:** cada atenuable tiene una justificación que se puede escribir en una oración: el
horario sigue siendo cursable y dictable. Desaparece la holgura de R1/R3, que era el principal
riesgo técnico señalado por la devolución, y con ella la dependencia del Proyecto B respecto de la
formulación curricular para su parte propia: B integra R1–R3 de A como dura, sin modificarla.

**En contra:** B resuelve menos instancias infactibles. Si lo que vuelve infactible una instancia
es un conflicto curricular, B responde lo mismo que A. La lista queda en dos restricciones, y una
de ellas solo en una dirección. Hay que cargar si cada tipo de aula es de uso general.

**Riesgo abierto:** el que ya registró [[0010]], ahora más probable: que lo que vuelve infactibles
las instancias de referencia no esté en la lista. **La señal:** que el diagnóstico de
infactibilidad de A señale sistemáticamente R1–R3, o R8 en la dirección prohibida, en las
instancias de referencia. Ahí no se reabre la relajación de R1–R3: se informa como resultado, que
es una conclusión válida del Proyecto B (qué recurso falta), y si hace falta otra atenuable se
registra una decisión nueva con el argumento de por qué esa violación sigue produciendo un
horario usable.
