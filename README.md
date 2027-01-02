<picture><source media="(max-width: 600px)" srcset="arte/conoce-tu-negocio-portada-cel.webp"><img src="arte/conoce-tu-negocio-portada.webp" width="100%" alt="Conoce tu negocio, skill gratis de OPR Solutions: una ficha para que la IA no empiece de cero. La ficha de Tienda Brisa trae qué vende, precios, horario y lo que falta averiguar."></picture>

<p align="center">
  <a href="#instálala-en-claude"><img src="arte/boton-descargar.webp" height="52" alt="Instalar en Claude"></a>
  <a href="#úsala-en-chatgpt"><img src="arte/boton-copiar.webp" height="52" alt="Usar en ChatGPT"></a>
</p>

<p align="center">Gratis. No necesitas cuenta de GitHub ni saber programar.</p>
<p align="center"><sub>Proyecto independiente de OPR Solutions. No está afiliado a Anthropic ni a OpenAI, ni respaldado por ellos.</sub></p>

**Te hace unas diez preguntas, una por una, y te deja una página con todo tu negocio para que la IA ya no te conteste cosas generales.**

Si le preguntas a la IA cuánto cobrar, te contesta sin saber qué vendes, quién te compra ni dónde estás. Escribirle todo eso da flojera, y contestar preguntas es fácil. Así que ella pregunta y tú contestas como se lo platicarías a alguien nuevo en tu equipo.

<picture><source media="(max-width: 600px)" srcset="arte/conoce-tu-negocio-que-hace-cel.webp"><img src="arte/conoce-tu-negocio-que-hace.webp" width="100%" alt="Sin la ficha, la IA da un consejo que le serviría a cualquiera. Con la ficha sabe qué vendes, dónde estás y por qué regresan tus clientes."></picture>

## Instálala en Claude

<picture><source media="(max-width: 600px)" srcset="arte/conoce-tu-negocio-instala-cel.webp"><img src="arte/conoce-tu-negocio-instala.webp" width="100%" alt="Tres pasos: descarga el ZIP, prende Code execution and file creation y súbela en Plugins, Add, Upload plugin."></picture>

1. [Descarga el ZIP](https://github.com/Comunidad-OPR/conoce-tu-negocio/releases/latest/download/conoce-tu-negocio.zip) y no lo descomprimas.
2. Entra a [claude.ai](https://claude.ai) desde tu computadora. En **Settings > Capabilities**, prende **Code execution and file creation** (en algunas cuentas se llama **Create and edit files**).
3. Abre **Plugins > Add > Upload plugin** y sube el ZIP. Si tu menú dice **Customize**, entra a **Skills**, toca **+**, **Create skill** y **Upload a skill**.

Luego abre un chat y escribe:

```
Usa la skill conoce-tu-negocio. Tengo una estética canina en Apodaca.
```

"No sé" también es buena respuesta, porque ahí aparece lo que tienes que averiguar. No hace falta que des datos de tus clientes, cuentas ni cuánto ganas.

## Úsala en ChatGPT

Ahí no se instala. [Descarga el ZIP](https://github.com/Comunidad-OPR/conoce-tu-negocio/releases/latest/download/conoce-tu-negocio.zip), súbelo a un chat nuevo y escribe:

```
Abre este ZIP, lee SKILL.md y sigue sus instrucciones. Tengo una estética canina en Apodaca.
```

La probamos así en el plan Go el 26 de diciembre de 2026. Ahí te deja la ficha escrita en el chat: pídele que te la dé en un archivo para guardarla.

## Qué te entrega

Un archivo, `mi-negocio.md`, de una página: qué vendes y en cuánto, quién te compra y por qué, cómo te compran, qué te preguntan siempre, qué no haces, qué decides solo tú y qué falta averiguar. Luego lo prueba contigo con una pregunta de verdad y te dice dónde guardarlo.

Así insiste cuando la respuesta sale de fórmula. En una prueba con una estética inventada, a "¿qué te dicen los que regresan?" contestaron "pues buen servicio". Preguntó por alguien en particular y salió lo bueno: "que conmigo su perro no regresa asustado".

**Sirve también fuera de Claude:** la ficha es un texto normal que puedes subir a un proyecto de ChatGPT o a un Gem de Gemini. Y otras skills de OPR, como [contesta-clientes](https://github.com/Comunidad-OPR/contesta-clientes), la usan.

## Cómo pregunta

<picture><source media="(max-width: 600px)" srcset="arte/conoce-tu-negocio-decide-cel.webp"><img src="arte/conoce-tu-negocio-decide.webp" width="100%" alt="Si contestas pues buen servicio, pide un caso de verdad. Si no sabes, lo anota como pendiente."></picture>

Pregunta una cosa a la vez, sigue lo que le cuentas y pide un caso cuando algo suena a frase hecha. En la ficha solo va lo que tú dijiste, con tus palabras. Lo que falta se queda como pendiente, no se rellena.

## Más formas de pedírsela

<details>
<summary><b>Ya tienes menú o página</b></summary>

```
Usa conoce-tu-negocio. Aquí está mi menú, pregúntame nada más lo que falte.
```
</details>

<details>
<summary><b>Tienes cinco minutos</b></summary>

```
Usa conoce-tu-negocio, pero con las cinco preguntas más importantes.
```
</details>

<details>
<summary><b>Actualizarla</b></summary>

```
Usa conoce-tu-negocio. Esta es mi ficha de hace tres meses, cambiaron los precios.
```
</details>

## Qué no hace

- **No investiga a tu competencia** ni te da un plan. Junta lo que tú ya sabes.
- **No se actualiza sola.** Cuando cambien tus precios, súbela y pídele la nueva versión.
- **No guarda datos de tus clientes.** Si se te va uno, lo deja fuera y te avisa.

No la hemos probado en una cuenta gratis de Claude. Usa lo que Claude dice que viene en ese plan.

## Sigue con estas

- [Contesta clientes](https://github.com/Comunidad-OPR/contesta-clientes), que usa tu ficha para contestar con tu información.
- [Suena a ti](https://github.com/Comunidad-OPR/suena-a-ti), para que también aprenda cómo escribes.
- [El plugin Clientes](https://github.com/Comunidad-OPR/clientes), con 5 skills y 2 agentes en una sola descarga.

¿Quieres que GitHub te avise cuando la mejoremos? Con tu cuenta, arriba a la derecha toca **Watch > Custom > Releases**. Y si te sirvió, déjale una **estrella**.

---

<p align="center">Hecho por <a href="https://oprsolutions.mx">OPR Solutions</a> para su comunidad · <a href="https://instagram.com/soyoswaldoopr">@soyoswaldoopr</a><br>Tecnología clara para crecer.</p>
