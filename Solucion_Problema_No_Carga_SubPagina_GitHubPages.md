> [Fuente](https://github.com/ErickKS/vite-react-router)

El problema es que en la pagina web en deploy en gitHubPages al recargar la página en `https://unizar-30226-2024-07.github.io/Frontend_Web/registro` da error 4040. 

Es decir al recargar una subpagina de la la web, da error.

La pagina principal sería `https://unizar-30226-2024-07.github.io/Frontend_Web`

#### Solución:

1. Crear un archivo 404.html en la carpeta public

´´´ html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>React Router</title>
    <script type="text/javascript">
      var pathSegmentsToKeep = 1;

      var l = window.location;
      l.replace(
        l.protocol +
          "//" +
          l.hostname +
          (l.port ? ":" + l.port : "") +
          l.pathname
            .split("/")
            .slice(0, 1 + pathSegmentsToKeep)
            .join("/") +
          "/?/" +
          l.pathname.slice(1).split("/").slice(pathSegmentsToKeep).join("/").replace(/&/g, "~and~") +
          (l.search ? "&" + l.search.slice(1).replace(/&/g, "~and~") : "") +
          l.hash
      );
    </script>
  </head>
  <body></body>
</html>
´´´

2. Añadir este script debajo de la etiqueta head del index.html

´´´ html
<script type="text/javascript">
  (function (l) {
    if (l.search[1] === "/") {
      var decoded = l.search
        .slice(1)
        .split("&")
        .map(function (s) {
          return s.replace(/~and~/g, "&");
        })
        .join("?");
      window.history.replaceState(null, null, l.pathname.slice(0, -1) + decoded + l.hash);
    }
  })(window.location);
</script>
´´´