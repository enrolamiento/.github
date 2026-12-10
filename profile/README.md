# Enrolamiento

La certificación SII para emisores de DTE, en una API. Enrolamiento automatiza la certificación
obligatoria ante el Servicio de Impuestos Internos de Chile, la administración de folios (CAF) y la
portabilidad desde el portal MiPyme, para que los proveedores de software enrolen a sus empresas sin
hacer el trámite a mano.

| | |
|---|---|
| **Documentación** | [developers.enrolamiento.cl](https://developers.enrolamiento.cl): guías, referencia de cada operación y changelog |
| **Ejemplos** | [enrolamiento/examples](https://github.com/enrolamiento/examples): código listo para clonar |
| **Mini ERP** | [examples/node/mini-erp](https://github.com/enrolamiento/examples/tree/main/node/mini-erp): una integración completa, de la sesión del widget de Portabilidad al webhook firmado y la descarga del respaldo |
| **Comprobar su configuración** | `npx enrolamiento doctor`: revisa la versión de Node, que la API acepte sus credenciales, el reloj y el secreto de los webhooks, sin imprimir ninguna credencial |
| **Estado del servicio** | [status.enrolamiento.cl](https://status.enrolamiento.cl) |
| **Sitio** | [www.enrolamiento.cl](https://www.enrolamiento.cl) |

## SDKs oficiales

| Lenguaje | Repositorio | Paquete |
|---|---|---|
| Node y TypeScript | [enrolamiento/enrolamiento-node](https://github.com/enrolamiento/enrolamiento-node): errores tipados, reintentos y verificación de webhooks. Trae la línea de comandos `enrolamiento`, que prueba su receptor de webhooks en su máquina | [`enrolamiento`](https://www.npmjs.com/package/enrolamiento) en npm |
| .NET y .NET Framework | [enrolamiento/enrolamiento-dotnet](https://github.com/enrolamiento/enrolamiento-dotnet): un método `…Async` por operación, errores tipados, reintentos y verificación de webhooks. Corre en .NET 8 o más nuevo y en .NET Framework 4.6.2 o más nuevo | [`Enrolamiento`](https://www.nuget.org/packages/Enrolamiento) en NuGet |
| PHP | [enrolamiento/enrolamiento-php](https://github.com/enrolamiento/enrolamiento-php): un método por operación, errores tipados, reintentos y verificación de webhooks. Usa `ext-curl` o su cliente PSR-18, en PHP 8.1 o más nuevo | [`enrolamiento/enrolamiento`](https://packagist.org/packages/enrolamiento/enrolamiento) en Packagist |
| Python | [enrolamiento/enrolamiento-python](https://github.com/enrolamiento/enrolamiento-python): un método por operación con argumentos con nombre y tipos, errores tipados, reintentos y verificación de webhooks. Sin dependencias, en Python 3.11 o más nuevo | [`enrolamiento`](https://pypi.org/project/enrolamiento/) en PyPI |

## Empezar

1. Cree su cuenta en [www.enrolamiento.cl](https://www.enrolamiento.cl) y copie su usuario y su APIKey de
   **Mi cuenta › API**.
2. Con `ENROLAMIENTO_USUARIO` y `ENROLAMIENTO_APIKEY` en el entorno, compruebe su configuración:

   ```sh
   npx enrolamiento doctor
   ```

3. Siga el [Quickstart](https://developers.enrolamiento.cl/docs/quickstart/): de las credenciales a la primera respuesta.
4. Clone los [ejemplos](https://github.com/enrolamiento/examples) y adáptelos a su sistema.

## Soporte

- **Dudas de integración:** en las [Discussions](https://github.com/orgs/enrolamiento/discussions).
- **Un error de un SDK:** en los issues de su repositorio:
  [enrolamiento-node](https://github.com/enrolamiento/enrolamiento-node/issues/new/choose),
  [enrolamiento-dotnet](https://github.com/enrolamiento/enrolamiento-dotnet/issues/new/choose),
  [enrolamiento-php](https://github.com/enrolamiento/enrolamiento-php/issues/new/choose) o
  [enrolamiento-python](https://github.com/enrolamiento/enrolamiento-python/issues/new/choose).
- **Algo de su cuenta:** a soporte@enrolamiento.cl.
- **Una vulnerabilidad:** en privado, como dice la
  [política de seguridad](https://github.com/enrolamiento/.github/blob/main/SECURITY.md).

No pegue su APIKey, certificados ni RUT de clientes en un issue ni en una discusión: son públicos. Vea
[cómo contribuir](https://github.com/enrolamiento/.github/blob/main/CONTRIBUTING.md).
