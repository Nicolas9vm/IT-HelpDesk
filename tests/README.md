# Pruebas manuales

Con el servidor iniciado:

1. Crear una incidencia válida: aparece con estado Abierta.
2. Intentar enviar campos vacíos: se rechaza.
3. Cambiar estado: se actualiza el contador.
4. Buscar un título y filtrar por estado: se muestran las coincidencias.
5. Reiniciar Java: se conservan los datos.
6. Eliminar una incidencia: desaparece y no vuelve tras reiniciar.
7. Abrir /api/tickets en el navegador: se obtiene JSON.

## Resultados de la ejecución

Fecha: 1 de diciembre de 2026

| Nº  | Caso                                  | Resultado esperado                    | Resultado obtenido |
| --- | ------------------------------------- | ------------------------------------- | ------------------ |
| 1   | Crear una incidencia válida           | Aparece con estado Abierta            | OK                 |
| 2   | Enviar campos vacíos                  | Se rechaza                            | OK                 |
| 3   | Cambiar estado                        | Se actualiza el contador              | OK                 |
| 4   | Buscar un título y filtrar por estado | Se muestran las coincidencias         | OK                 |
| 5   | Reiniciar Java                        | Se conservan los datos                | OK                 |
| 6   | Eliminar una incidencia               | Desaparece y no vuelve tras reiniciar | OK                 |
| 7   | Abrir /api/tickets en el navegador    | Se obtiene JSON                       | OK                 |

## Pruebas de límites de validación

Se ejecutan desde PowerShell con el servidor iniciado, porque el navegador limita la longitud con `maxlength`.

| Nº  | Caso                           | Resultado esperado          | Resultado obtenido |
| --- | ------------------------------ | --------------------------- | ------------------ |
| 8   | Título de 100 caracteres       | Se crea la incidencia (201) | OK                 |
| 9   | Título de 101 caracteres       | Se rechaza con error 400    | OK                 |
| 10  | Descripción de 1001 caracteres | Se rechaza con error 400    | OK                 |

Ejemplo de comando:

```powershell
Invoke-RestMethod -Uri http://localhost:8080/api/tickets -Method Post -Body @{title=("a"*101); description="prueba"; priority="Alta"}
```

## Pruebas de rutas y métodos no válidos

| Nº  | Caso                        | Resultado esperado                    | Resultado obtenido |
| --- | --------------------------- | ------------------------------------- | ------------------ |
| 11  | Abrir /noexiste             | Error 404: "Ruta no encontrada"       | OK                 |
| 12  | Abrir /api/tickets/noexiste | Error 404: "Incidencia no encontrada" | OK                 |
| 13  | Enviar PUT a /api/tickets   | Error 405: "Método no permitido"      | OK                 |

Ejemplo de comando:

```powershell
Invoke-RestMethod -Uri http://localhost:8080/api/tickets -Method Put
```
