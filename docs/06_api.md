# API REST de IT HelpDesk

Todas las rutas están bajo `/api/tickets` y el servidor escucha en `http://localhost:8080`.

## Endpoints

| Método | Ruta              | Acción                             | Éxito |
| ------ | ----------------- | ---------------------------------- | ----- |
| GET    | /api/tickets      | Lista todas las incidencias        | 200   |
| POST   | /api/tickets      | Crea una incidencia                | 201   |
| PATCH  | /api/tickets/{id} | Cambia el estado de una incidencia | 200   |
| DELETE | /api/tickets/{id} | Elimina una incidencia             | 200   |
