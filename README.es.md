[**English**](README.md) | [简体中文](README.zh-CN.md) | **Español**

<div align="center">
<img src="assets/banner.svg" alt="Sebastián · sistemas de agentes · infraestructura de agentes · evaluación" width="100%">
</div>

Construyo los sistemas en torno a los modelos de lenguaje: el runtime, la memoria, el sandbox y el benchmark que decide si todo esto valió la pena. Tres programas que escribí yo solo, desde un directorio vacío hasta algo con lo que me animo a discutir. Los años de C/C++ e ingeniería inversa dejaron un hábito: leer por debajo del nivel de fuente, instrumentar todo, y no confiar en ninguna afirmación que no pueda señalar la línea que la sostiene.

## Los tres que sigo construyendo

### [Tacit](https://github.com/SebSilent/Tacit) · el agente de programación que puedes leer

Un programa Python que sirve páginas web planas. Sin build, sin base de datos, sin cuentas, sin telemetría; las peticiones van sólo al proveedor que configuras. Lo que otros harnesses esconden es justo lo que Tacit trata de primera clase: cada turno corre en su propio **subproceso matable**, el prompt fijo son **1.266 caracteres fijados por un test**, los schemas de MCP entran al prompt sólo al primer uso, y cada veredicto de sandbox, escritura de memoria y aprobación se agrega a un log que puedes leer. La tabla de benchmarks imprime su propio alcance junto a los números, Windows incluido, donde el sistema operativo no da aislamiento y el harness lo dice en vez de fingir.

<div align="center"><img src="assets/tacit-turn.svg" alt="Un turno de Tacit: prompt fijo más schemas, subproceso worker matable, estrategia de caché por proveedor, compactación y log de auditoría" width="680"></div>

[Documentación](https://sebsilent.github.io/Tacit/) · [demo guionada](https://sebsilent.github.io/Tacit/demo.html) · [código](https://github.com/SebSilent/Tacit)

### [Bonsai Harness](https://github.com/SebSilent/Bonsai-Harness) · el contexto se recompila, nunca se acumula

Un harness independiente para modelos de contexto corto, apoyado en una invariant: **una transcripción nunca se reproduce**. El conocimiento duradero vive en un almacén SQLite versionado con blobs de dirección por contenido; cada turno, el compilador de desks emite un mensaje system acotado desde ese estado más el percept actual, idéntico byte a byte para entradas idénticas, negándose a desbordar en lugar de truncar en silencio. La salida del modelo es una gramática de directivas tipadas, parseada en estricto y tolerante a la vez, algo que existe porque un hallazgo medido mostró un modelo base respondiendo bien semánticamente mientras rompía el formato de cable diez de diez veces. SAVE y PIN aterrizan sólo por una **tubería de commit resuelta por evidencia**, así que la memoria cambia como debería cambiar una clave foránea: con prueba.

<div align="center"><img src="assets/desk-cycle.svg" alt="El ciclo del desk: almacén mind, compilador determinista, un mensaje system, tubería de commit resuelta por evidencia" width="680"></div>

[Código y bench](https://github.com/SebSilent/Bonsai-Harness)

### [Droso](https://github.com/SebSilent/Droso) · un agente cuyas decisiones corren sobre un conectoma de mosca

Una simulación de tasa de disparo sobre un subgrafo medido del conectoma real de Drosophila (**12.867 neuronas, 173.294 sinapsis**, contadas por tests), con lenguaje, memoria y síntesis de programas como órganos encima, aprendiendo por plasticidad dopaminérgica de tres factores y no por gradiente. Esto es investigación, y se comporta como tal: **19 de 24 preguntas held-out resueltas sólo con órganos**, ocho scripts de guardia en 1,00 en caliente y en frío, y después la parte honesta: diez generaciones de mutación que nunca superaron al genoma control, un arreglo que funcionaba retirado porque rompía una invariant de guardia, y cuatro arreglos refutados que quedan en el código, inertes, con su refutación escrita al lado.

<div align="center"><img src="assets/droso-cycle.svg" alt="El ciclo de decisión y aprendizaje de Droso sobre el sustrato de conectoma" width="680"></div>

[Notas del proyecto](https://sebsilent.github.io/Droso/) · [código](https://github.com/SebSilent/Droso) · los archivos de evidencia están en `docs/evidence/`

## Las reglas de trabajo

- **Un número tiene que sobrevivir a que lo abras.** El artefacto que lo produjo se publica al lado, o el número no se publica.
- **Las guardias son guardias.** Cuando un arreglo rompe una invariant, gana la invariant, y las dos cosas se publican.
- **Nada se mueve sin una persona.** La memoria es sólo propuesta, el aprendizaje espera aprobación, y negarse a responder a veces es la respuesta correcta.
- **Aburrido donde importa, deliberado donde se ve.** Un proceso por turno porque los hilos no se pueden matar; un formato de archivo congelado detrás de un hash porque la deriva debería fallar fuerte.

## Ahora

Endureciendo el protocolo de desk de Bonsai para modelos más chicos que el contrato, y diseñando el experimento que Droso viene pidiendo: una forma de representar la ausencia, para que una negación tenga un inventario detrás y no una razón. Trabajo independiente desde Santiago, Chile (UTC-3), totalmente remoto.


---

Si esto te sirve, puedes apoyarlo en Ko-fi: https://ko-fi.com/sebsilent

[![Ko-fi](https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/sebsilent)
