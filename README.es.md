# Kit de Continuidad (INEMA)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Cuando un sistema cae o llega un ataque, el daño depende de lo que estaba listo antes. El Kit de Continuidad es un conjunto gratuito de fichas para imprimir y un verificador simple, hecho para pequeñas empresas, municipios y profesionales independientes. Ayuda a definir qué no puede parar, quién decide, cómo proteger los datos y qué hacer en las primeras 24 horas. Para empezar bastan papel, lápiz y media hora con el equipo. Es material educativo y no reemplaza la asesoría técnica ni jurídica.

## Guía de uso

Guía completa: **https://inematds.github.io/continuidade-ciber/guia/es/**

## Uso rápido

```bash
git clone https://github.com/inematds/continuidade-ciber.git
cd continuidade-ciber
cp verificador/plano-modelo.json meu-plano.json     # complete con los datos de su plan
python3 verificador/verifica.py verificador/plano-exemplo.json --hoje 2026-11-13   # vea la nota y lo que falta (ejemplo ficticio)
```

## Cuánto cuesta

Nada: la guía, las fichas y el verificador son gratuitos, sin suscripción ni cobro por uso. Solo gastas papel e impresión. Si todavía no tienes disco externo o nube para las copias de seguridad que recomienda el kit, eso va aparte: consulta el precio en el sitio oficial.

- **📦 Lo que usas:** El verificador es opcional y funciona con Python 3, que es gratis. Lee tu plan, le pone una nota de 0 a 10 y muestra lo que falta. Las fichas solo piden papel y bolígrafo.

## Qué incluye el kit

Este kit te ayuda a dejar acordado, antes de la crisis, qué no puede detenerse, quién decide, cómo proteger los datos y qué hacer durante las primeras 24 horas. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[Qué no puede detenerse](kit/es/01-o-que-nao-pode-parar.html)**: enumera hasta 5 servicios esenciales, con responsable, tiempo que soportan detenidos y qué hacer en papel.
- **[Quién decide](kit/es/02-quem-decide-papeis.html)**: define quién decide, quién comunica, quién se encarga de la parte técnica y quién reemplaza a cada persona.
- **[Contactos y proveedores](kit/es/03-contatos-fora-do-sistema.html)**: reúne, en dos fichas, teléfonos fuera del sistema y proveedores críticos, con un plan B para cada uno.
- **[Plan de las primeras 24 horas](kit/es/04-plano-primeiras-24h.html)**: muestra qué hacer en tres etapas: detener el daño, activar el modo manual y restaurar con calma.
- **[Lista de protección](kit/es/05-protecao-checklist.html)**: revisa cuatro frentes: copias de seguridad, contraseñas, actualizaciones y quién tiene acceso a cada sistema.
- **[Fichas del modo manual](kit/es/07-fichas-modo-manual.html)**: mantiene el trabajo en papel, con fichas de atención, recibo, pedido y seguimiento del día.
- **[Avisos listos](kit/es/08-aviso-clientes-cidadaos.html)**: trae cuatro modelos de mensaje para clientes y ciudadanos, desde el primer aviso hasta la vuelta a la normalidad.
- **[Verificador del plan](verificador/verifica.py)**: lee el plan que completaste en la computadora, lo califica de 0 a 10 en 15 puntos y señala lo que falta.

**Qué más incluye**

- **[Registro del incidente](kit/es/09-registro-do-incidente.html)**: guarda horarios, decisiones, datos personales involucrados, a quién se avisó y qué mejorar después.
- **[Simulacro de 30 minutos](kit/es/10-simulado-30-min.html)**: entrena al equipo con cinco escenarios de crisis y un guion minuto a minuto, sin apagar nada.
- **[Modelo y ejemplo de plan](verificador/plano-modelo.json)**: ofrece un plan en blanco para completar y un ejemplo ficticio de una clínica para probar el verificador.
- **[Fichas en inglés y español](kit/en/index.html)**: repite las 10 fichas en inglés y en español, listas para imprimir.

## Contenido

- `guia/`: la página de la guía en PT, EN y ES.
- `kit/`: 10 fichas para imprimir (HTML y Markdown); los otros idiomas están en `kit/en/` y `kit/es/`.
- `verificador/`: `verifica.py` (Python 3, solo lectura, sin red), `plano-modelo.json` y `plano-exemplo.json`. Use `--idioma es` para mensajes en español.
- `tools/`: generador de las páginas.

## Aviso

Material educativo, gratuito y abierto (INEMA.CLUB). No garantiza seguridad ni reemplaza la asesoría técnica o jurídica. Los incidentes con datos personales se rigen por la LGPD brasileña y la ANPD: confirme plazos y reglas vigentes en el sitio de la ANPD o con un profesional.
