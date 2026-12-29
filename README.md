<p align="center">
  <img src="images/portada.png" alt="AG Compra: tu lista de la compra, en el orden de tu tienda" width="100%">
</p>

<p align="center">
  App de Android para hacer la compra sin dar vueltas: una lista por tienda, ordenada por sus pasillos.
</p>

<p align="center">
  <a href="https://github.com/alexgndeveloper/ag-compra-releases/releases/latest/download/ag-compra.apk"><img src="images/descargar.png" alt="Descargar APK" width="260"></a>
</p>

<p align="center">
  <a href="https://github.com/alexgndeveloper/ag-compra-releases/releases/latest"><img src="https://img.shields.io/github/v/release/alexgndeveloper/ag-compra-releases?label=versi%C3%B3n&color=2e7d32" alt="Última versión"></a>
  <img src="https://img.shields.io/badge/Android-8.0%20o%20posterior-2e7d32" alt="Android 8.0 o posterior">
  <img src="https://img.shields.io/badge/idioma-espa%C3%B1ol-2e7d32" alt="En español">
</p>

<p align="center">
  Gratis y sin anuncios. ¿No tienes Android? Úsala en el navegador: <a href="https://ag-compra.vercel.app">ag-compra.vercel.app</a>
</p>

## Cómo es

<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <strong>Por pasillos</strong><br><br>
      <img src="images/lista.png" alt="Lista de un supermercado agrupada por pasillos" width="230"><br><br>
      Los productos salen en el orden en que recorres la tienda.
    </td>
    <td align="center" valign="top" width="33%">
      <strong>Modo tienda</strong><br><br>
      <img src="images/modo-tienda.png" alt="Modo tienda en el pasillo de la frutería" width="230"><br><br>
      Un pasillo cada vez, para ir marcando lo que coges.
    </td>
    <td align="center" valign="top" width="33%">
      <strong>Por voz</strong><br><br>
      <img src="images/voz.png" alt="Revisión de los productos dictados" width="230"><br><br>
      Dicta varios productos seguidos y revísalos antes de añadirlos.
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="33%">
      <strong>Notas</strong><br><br>
      <img src="images/nota.png" alt="Nota con cosas para comprar en varias tiendas" width="230"><br><br>
      Apunta lo que necesitas y en qué tiendas comprarlo.
    </td>
    <td align="center" valign="top" width="33%">
      <strong>Productos de siempre</strong><br><br>
      <img src="images/productos.png" alt="Productos que ya se han comprado en la tienda" width="230"><br><br>
      Lo que ya has comprado vuelve a la lista con un toque.
    </td>
    <td align="center" valign="top" width="33%">
      <strong>Tema oscuro</strong><br><br>
      <img src="images/lista-oscuro.png" alt="La misma lista con el tema oscuro" width="230"><br><br>
      Claro, oscuro o el del sistema.
    </td>
  </tr>
</table>

## Y además

- **Listas compartidas.** Envía un enlace y quien se una verá la lista en tiempo real y podrá marcar lo que coge.
- **Sin conexión.** Sigue funcionando sin cobertura y se sincroniza cuando vuelve.
- **Widget.** Lo que falta por comprar, en la pantalla de inicio.
- **Papelera.** Recupera durante 30 días las listas y notas borradas.

## Instalación

1. Desde el móvil, [descarga el APK](https://github.com/alexgndeveloper/ag-compra-releases/releases/latest/download/ag-compra.apk) y ábrelo.
2. Si Android lo pide, permite que el navegador instale aplicaciones. Es normal: la app no viene de Google Play, y puede que también salga un aviso de Play Protect.
3. Abre AG Compra y crea tu cuenta con un correo y una contraseña.

**Para actualizarla**, descarga la última versión e instálala encima: no pierdes nada. La app no avisa de las versiones nuevas. Para enterarte, pulsa **Watch > Custom > Releases** en esta página.

## Privacidad y seguridad

- El único permiso que pide la app es el acceso a Internet. Al dictar, el micrófono lo usa la ventana de voz de Google.
- Tu cuenta, tus listas y tus notas se guardan en Firebase, de Google. En la app, una lista solo la veis tú y las personas con las que la compartes.
- Cuando creas una cuenta, el autor recibe un aviso con tu correo.
- Todas las versiones van firmadas con la misma clave, así que Android rechaza una actualización que no venga del autor.

<details>
<summary>Comprobar la firma del APK</summary>

<br>

Con las herramientas de Android (`build-tools`):

```bash
apksigner verify --print-certs ag-compra.apk
```

La huella SHA-256 del certificado tiene que ser esta:

```text
be967a1eef5d75dea1a65741b6639dba2fa980de092a32799d0ff6e705c69c43
```

</details>

## Sobre este repositorio

Aquí solo se publican las versiones de la app; el código no está incluido. Si algo falla o tienes una idea, [abre una incidencia](https://github.com/alexgndeveloper/ag-compra-releases/issues).

Hecha con Ionic, Angular, Capacitor y Firebase por [alexgndeveloper](https://github.com/alexgndeveloper).
