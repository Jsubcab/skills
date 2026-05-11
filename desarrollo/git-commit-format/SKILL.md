---
name: git-commit-format
description: >
  Aplica el formato corporativo obligatorio para mensajes de commit en Git.
  Usa este skill siempre que el usuario mencione hacer un commit, subir código,
  push, "commitear", escribir un mensaje de commit, o pregunte cómo registrar
  cambios en el repositorio. También actívalo si el usuario pega un mensaje de
  commit para revisarlo o corregirlo. El formato es obligatorio en todos los
  proyectos del equipo.
---

# Skill: Formato de Mensajes de Commit

## Formato obligatorio

```
[PROYECTO-NÚMERO] - "Descripción del cambio"
```

### Componentes

| Parte | Descripción | Ejemplo |
|---|---|---|
| `[PROYECTO-NÚMERO]` | Nombre del proyecto en mayúsculas + número de ticket | `[EARTH-12]` |
| ` - ` | Separador fijo, con espacios a ambos lados | ` - ` |
| `"Descripción"` | Resumen breve del cambio, entre comillas dobles | `"Añade validación de email"` |

---

## Ejemplos correctos

```
[EARTH-12] - "Primer commit"
[EARTH-45] - "Corrige bug en login de usuarios"
[MOON-3] - "Añade endpoint de pagos"
[MARS-101] - "Refactoriza módulo de notificaciones"
```

## Ejemplos incorrectos

```
EARTH-12 - "Sin corchetes"               ❌ faltan corchetes
[earth-12] - "Proyecto en minúsculas"    ❌ debe ir en MAYÚSCULAS
[EARTH-12] "Sin guión separador"         ❌ falta el guión con espacios
[EARTH-12] - Sin comillas                ❌ la descripción necesita comillas
[EARTH-12]- "Sin espacios en separador"  ❌ el separador debe ser ' - '
```

---

## Cómo ayudar al usuario

### Si pide escribir un commit
Pregunta qué ticket y qué cambio ha hecho, luego genera el mensaje:
> "¿Cuál es el número de ticket y qué cambios has realizado?"

### Si pega un mensaje para revisar
Analiza si cumple el formato y devuelve la versión corregida con explicación
de qué estaba mal.

### Si no sabe el número de ticket
Indícale que debe consultarlo en su gestor de tareas (Jira, Linear, etc.)
antes de hacer el commit. No inventes números de ticket.

---

## Reglas adicionales

- La descripción debe estar en el mismo idioma que use el equipo
- Debe ser concisa: idealmente menos de 60 caracteres
- Usar el imperativo o presente: "Añade", "Corrige", "Elimina" (no "Añadido" ni "Añadiendo")
- No incluir punto final dentro de las comillas
