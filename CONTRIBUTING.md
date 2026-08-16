# Contributing

## Propósito

Rina Palenkova Archive busca preservar y organizar información
documental de manera verificable, transparente y respetuosa.

Cualquier contribución debe respetar la metodología definida en:

`ARCHIVE-METHODOLOGY.md`

---

## Principio fundamental

No se aceptará una afirmación únicamente porque parezca plausible.

Toda afirmación importante debe proporcionar, cuando sea posible:

- fuente
- URL
- fecha
- contexto
- evidencia
- estado de verificación

---

## Antes de añadir información

Comprueba:

1. ¿La información tiene una fuente identificable?
2. ¿La fuente es original o procede de otra fuente?
3. ¿La fuente realmente respalda la afirmación?
4. ¿Existe información contradictoria?
5. ¿Estamos confundiendo una observación con una interpretación?
6. ¿El dato contiene información privada innecesaria?

---

## Evidencias

Las nuevas evidencias deben recibir un identificador único.

Formato:

`RP-0001`

`RP-0002`

`RP-0003`

Los identificadores existentes nunca deben reutilizarse.

---

## Fuentes

Siempre que sea posible, se debe priorizar la fuente primaria.

Si solamente existe una fuente secundaria:

1. registrar la fuente secundaria;
2. indicar que es secundaria;
3. intentar localizar la fuente original;
4. actualizar el registro si aparece posteriormente.

---

## Cambios en información existente

No se debe sobrescribir silenciosamente información que haya sido
marcada anteriormente como cierta.

Si aparece nueva evidencia:

1. conservar el registro anterior;
2. documentar la nueva evidencia;
3. actualizar el estado;
4. explicar el motivo del cambio.

---

## Correcciones

Los errores deben corregirse de forma transparente.

No se deben eliminar registros únicamente porque posteriormente
resulten incorrectos.

---

## Contenido privado

No se deben añadir:

- contraseñas
- credenciales
- información financiera
- direcciones privadas actuales
- datos privados de terceros
- información obtenida mediante acceso no autorizado

La existencia de un dato en Internet no significa automáticamente que
deba incorporarse al archivo.

---

## Material protegido por derechos de autor

Cuando sea suficiente, se debe enlazar a la fuente original en lugar
de redistribuir material protegido.

Las capturas y archivos multimedia deben utilizarse únicamente cuando
tengan una función documental legítima.

---

## Ramas de Git

El trabajo estable se mantiene en:

`main`

El desarrollo activo se realiza en:

`develop`

Las tareas específicas se realizan mediante ramas:

`feature/nombre-de-la-tarea`

Las correcciones urgentes pueden utilizar:

`hotfix/nombre-del-problema`

---

## Commits

Los mensajes de commit deben explicar claramente qué cambió.

Ejemplos:

`docs: add VK profile evidence`

`research: verify timeline entry`

`web: add biography page`

`fix: correct source URL`

`chore: update archive index`

---

## Revisión

Antes de incorporar cambios a `main`, se debe comprobar:

- fuentes
- enlaces
- estado de verificación
- ortografía
- estructura
- consistencia de identificadores
- ausencia de información privada innecesaria

---

## Filosofía

El archivo debe priorizar la precisión sobre la cantidad.

Es preferible registrar:

> "No se puede determinar con la evidencia disponible."

que convertir una especulación en un hecho.