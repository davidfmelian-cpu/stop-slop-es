# stop-slop-es

Skill en castellano para eliminar los patrones típicos de escritura por IA. Adaptación del skill original [`stop-slop`](https://github.com/hardikpandya/stop-slop) de Hardik Pandya.

Úsala al redactar, editar o revisar prosa en castellano para quitar las muletillas predecibles de los LLM: aperturas de carraspeo, contrastes binarios ("no X, sino Y"), pasiva refleja, declarativas vagas, frases para tatuaje, etc.

## Instalación

Con el [Skills CLI](https://skills.sh):

```bash
npx skills add davidfmelian-cpu/stop-slop-es -g -y
```

O manualmente, copiando `SKILL.md` y la carpeta `references/` al directorio de skills de tu agente.

## Uso

Una vez instalada, invócala con `/stop-slop-es` o pide al agente que revise un texto en castellano aplicando las reglas del skill.

## Contenido

- `SKILL.md` — reglas base, comprobaciones rápidas, sistema de puntuación.
- `references/phrases.md` — frases y muletillas a evitar.
- `references/structures.md` — estructuras formulaicas a romper.
- `references/examples.md` — transformaciones antes/después.

## Licencia

MIT. Ver [LICENSE](LICENSE).
