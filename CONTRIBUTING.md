# Cómo contribuir

Gracias por su interés en los repositorios de Enrolamiento. Esta guía rige en todos los repositorios de
la organización que no tengan una propia.

## Qué va adónde

| Para… | Vaya a… |
|---|---|
| Dudas de integración: cómo usar una operación, un webhook o el widget | las [Discussions](https://github.com/orgs/enrolamiento/discussions) de la organización |
| Un error de un SDK | los issues del repositorio de ese SDK |
| Un ejemplo que no funciona | las Discussions: el repositorio de ejemplos no recibe issues |
| Algo de su cuenta: credenciales, cobros, una certificación o una empresa en particular | **soporte@enrolamiento.cl** |
| Una vulnerabilidad | la [política de seguridad](https://github.com/enrolamiento/.github/blob/main/SECURITY.md); nunca un issue público |

## Nunca publique credenciales ni datos de contribuyentes

Los issues, las discusiones y los pull requests son públicos. No incluya:

- su usuario, su APIKey, el secreto de sus webhooks ni un `client_secret` del widget;
- certificados digitales ni sus contraseñas;
- RUT, razones sociales, folios, XML ni PDF de contribuyentes reales.

Si necesita un RUT de ejemplo, use `11111111-1`. Si publicó una credencial por error, cámbiela de
inmediato en el portal de clientes: **Mi cuenta › API** para la APIKey y **Mi cuenta › Webhooks** para el
secreto de los webhooks.

## Pull requests

Los pull requests externos son bienvenidos. Antes de abrir uno:

- para un cambio grande, abra primero un issue o una discusión y acuerde el enfoque;
- corra las pruebas del repositorio y agregue las que cubran su cambio;
- si cambia un SDK, anote el cambio en su `CHANGELOG.md`.

El código generado desde el contrato OpenAPI de la API no se edita a mano: lleva un encabezado que lo
indica (en el SDK de Node, `src/generated/`). Si una operación está mal descrita, abra un issue: el cambio
va en el contrato y el código se vuelve a generar.

## Código de conducta

Quien participa en esta organización acepta el [Código de Conducta](https://github.com/enrolamiento/.github/blob/main/CODE_OF_CONDUCT.md).
