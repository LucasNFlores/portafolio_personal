# Portafolio

Sitio estático creado con Astro, Tailwind CSS y Bun.

## Requisitos

- [Bun 1.3.9](https://bun.com/docs/installation)

## Desarrollo

Instalá las dependencias y arrancá el servidor local:

```sh
bun install
bun run dev
```

Astro estará disponible en `http://localhost:4321`.

## Compilación y vista previa

```sh
bun run build
bun run preview
```

La compilación estática se genera en `dist/`.

## Docker

La imagen de producción compila el sitio con Bun y sirve los archivos estáticos mediante Nginx:

```sh
docker build -t portafolio .
docker run --rm -p 8080:80 portafolio
```

Luego abrí `http://localhost:8080`.
