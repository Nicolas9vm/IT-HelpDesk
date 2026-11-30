# API REST de IT HelpDesk

Todas las rutas están bajo `/api/tickets` y el servidor escucha en `http://localhost:8080`.

## Endpoints

| Método | Ruta              | Acción                             | Éxito |
| ------ | ----------------- | ---------------------------------- | ----- |
| GET    | /api/tickets      | Lista todas las incidencias        | 200   |
| POST   | /api/tickets      | Crea una incidencia                | 201   |
| PATCH  | /api/tickets/{id} | Cambia el estado de una incidencia | 200   |
| DELETE | /api/tickets/{id} | Elimina una incidencia             | 200   |

## Ejemplos

### Crear una incidencia (POST)

Los datos se envían como formulario (`application/x-www-form-urlencoded`):

```text
title=El equipo no arranca&description=Pantalla en negro al encender&priority=Alta
```

Respuesta (201):

```json
{
  "id": "3f2a9c1e-7b4d-4c1a-9e5f-2d8b6a1c0f34",
  "title": "El equipo no arranca",
  "description": "Pantalla en negro al encender",
  "priority": "Alta",
  "status": "Abierta"
}
```

Prioridades válidas: `Baja`, `Media`, `Alta`.

### Cambiar el estado (PATCH)

```text
status=En curso
```

Estados válidos: `Abierta`, `En curso`, `Resuelta`.

### Eliminar una incidencia (DELETE)

Respuesta (200):

```json
{ "ok": true }
```

## Errores

Cuando algo falla, la respuesta incluye un campo `error`:

```json
{ "error": "Datos de incidencia no válidos" }
```

| Código | Significado             | Ejemplo de causa                                                                                    |
| ------ | ----------------------- | --------------------------------------------------------------------------------------------------- |
| 400    | Datos no válidos        | Título vacío o de más de 100 caracteres, descripción de más de 1000, prioridad o estado inexistente |
| 404    | No encontrado           | Ruta inexistente o id de incidencia que no existe                                                   |
| 405    | Método no permitido     | Usar PUT sobre /api/tickets                                                                         |
| 500    | Error de almacenamiento | No se pudo escribir en data/tickets.tsv                                                             |
