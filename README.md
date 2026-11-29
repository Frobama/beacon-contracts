# beacon-contracts

Contratos compartidos de **Beacon**: definiciones Protobuf para gRPC y para los mensajes que viajan por NATS. Es la única fuente de verdad; ningún servicio define su propia copia.

## Contenido

| Archivo | Qué define |
|---|---|
| `proto/beacon/common/v1` | Enums compartidos (severidad, estados) |
| `proto/beacon/alerts/v1` | gRPC `AlertService` |
| `proto/beacon/incidents/v1` | gRPC `IncidentService` |
| `proto/beacon/incidents/v1/postmortems.proto` | Postmortem y RPCs de Fase 4 |
| `proto/beacon/notifications/v1` | Mensajes request/reply por NATS |
| `proto/beacon/events/v1` | Eventos pub/sub por NATS |
| `docs/nats-subjects.md` | Subjects, codificación y convenciones |
| `docs/openapi/mcp.yaml` | Contrato REST del MCP (OpenAPI 3.1) |

## Cómo se consumen

Cada repo fija una versión (tag) y genera sus stubs con Buf:

```bash
make proto   # dentro de cada servicio
```

| Repo | Lenguaje | Genera |
|---|---|---|
| `beacon-backend` | TypeScript (ts-proto + NestJS) | gRPC clientes + mensajes NATS |
| `beacon-alerts` | Go | gRPC servidor + cliente de Incidentes |
| `beacon-incidents` | Java | gRPC servidor + eventos NATS |
| `beacon-notifications` | C# | Eventos y mensajes NATS |

`beacon-mcp` no consume Protobuf: implementa `docs/openapi/mcp.yaml` como un servidor
REST sin estado y no genera stubs desde este repo.

## Desarrollo

```bash
buf format -w   # formatear
buf lint        # validar estilo
buf generate --template buf.gen.verify.yaml   # probar generación
```

## Versionado

Semantic Versioning por tags. En `v1` solo se agregan campos o mensajes; nunca se renombra ni se borra nada. Cambios incompatibles requieren un paquete `v2`.

Los tags son la fuente de verdad y **un consumidor nunca apunta a un tag que no exista**: primero se publica el tag aquí, después se sube `CONTRACTS_TAG` en un PR del repo consumidor. Si el consumidor necesita un campo nuevo, el bump y el código que lo usa van en el mismo PR.

| Repo | `CONTRACTS_TAG` | Por qué |
|---|---|---|
| `beacon-incidents` | `v0.2.0` → `v0.4.0` | implementa postmortems y `UpdateSeverity` |
| `beacon-backend` | `v0.1.0` → `v0.4.0` | cliente gRPC de postmortems y cliente REST del MCP |
| `beacon-alerts` | `v0.2.0` | no usa postmortems ni el OpenAPI del MCP |
| `beacon-notifications` | `v0.1.0` | solo genera stubs; no usa los mensajes nuevos |

Al publicar `v0.4.0`, solo `beacon-incidents` y `beacon-backend` necesitan el bump.
`beacon-incidents` y `beacon-backend` pueden saltar directo a `v0.4.0`: el tag es
aditivo e incluye los cambios de `v0.2.0` y `v0.3.0`. `beacon-alerts` y
`beacon-notifications` se quedan donde están.

Para publicar una versión:

```bash
git tag v0.4.0
git push origin v0.4.0
```
