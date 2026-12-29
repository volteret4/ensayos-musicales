# Ensayos musicales

Mapa musical hecho a partir de podcasts y ensayos: transcribe los episodios, saca de cada uno los artistas, discos y relaciones que nombra, y lo reúne en una web navegable.

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/ensayos-musicales/)

## Instalación

Para consultarlo basta con la versión pública. El repo ocupa alrededor de 1 GB; clona solo la última versión:

```bash
git clone --depth 1 https://github.com/volteret4/ensayos-musicales.git && cd ensayos-musicales
```

```bash
pip install -r requirements.txt
```

## Uso

**Versión pública:** <https://volteret4.github.io/ensayos-musicales/>. Busca un artista o recorre el mapa.

Para procesar episodios nuevos, `./main.sh` encadena los pasos: resumen de las transcripciones con Claude (o con Gemini, con `RESUMEN=gemini ./main.sh`), incorporación a `data/` y generación de la web. Los pasos sueltos están en `scripts/`, numerados por orden.
