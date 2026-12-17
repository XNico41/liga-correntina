# Estándares: dotnet/

Stack: ASP.NET Core 10, xUnit. Además de [general.md](general.md).

## Nombres

| Qué | Formato | Ejemplo |
|---|---|---|
| Clases, records, métodos | `PascalCase` | `CalculadoraTabla` |
| Archivo | un tipo público = un archivo, mismo nombre | `Equipo.cs` |
| Variables locales y parámetros | `camelCase` | `golesLocal` |
| Campos privados | `_camelCase` | `_equipos` |
| Interfaces | `IPascalCase` | `IRepositorioEquipos` |
| Constantes | `PascalCase` | `MaxEquipos` |
| Métodos async | sufijo `Async` | `ObtenerEquiposAsync` |
| Tests (clase) | `<Tema>Tests` | `EquiposTests` |
| Tests (método) | `Frase_con_guiones_bajos` con ID | `CA1_devuelve_los_8_equipos` |
| Rutas | plural, minúscula | `/equipos` |

## Arquitectura

```
src/Liga.Api/
  Program.cs        arranque y registro de endpoints
  Modelos/          records de dominio (Equipo, Partido)
  Endpoints/        un archivo por recurso: `EquiposEndpoints.cs`
tests/Liga.Api.Tests/
```

- Minimal API. Cada recurso expone `MapEquipos(this WebApplication app)`.
- `Program.cs` solo arma y registra; no tiene lógica.
- Modelos como `record` inmutables.
- Nullable activo: `int?` para goles de partidos sin jugar, nunca `-1`.
- Sin dependencias NuGet nuevas.

## Límites propios

- Endpoint (lambda o método): máximo 15 líneas.
- Clase: máximo 120 líneas.

## Tests

- xUnit + `WebApplicationFactory<Program>`.
- E2E marcado `[Trait("Category", "E2E")]`.
- Comandos: `dotnet test --filter "Category!=E2E"` y `dotnet test --filter "Category=E2E"`.

## Excepciones y alcance para esta tarea

- Para esta tarea, los endpoints `POST /partidos` y `GET /equipos/{id}/partidos` deben implementarse directamente en `src/Liga.Api/Program.cs`.
- Esta indicación prevalece sobre la arquitectura general que propone separar los endpoints en archivos dentro de `Endpoints/` y sobre la regla que limita `Program.cs` al arranque y registro.
- Los datos de los partidos se almacenan en memoria, sin base de datos ni persistencia.
- No agregar paquetes NuGet ni dependencias nuevas.
- Limitar los cambios a los dos endpoints solicitados y sus pruebas correspondientes. No agregar funcionalidades ajenas a esta tarea.