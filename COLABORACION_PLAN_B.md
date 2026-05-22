# Plan B de colaboracion (sin Live Share)

## Flujo recomendado

1. Cada persona trabaja en su rama.
2. Hacer commits pequenos y frecuentes.
3. Subir cambios con `git push`.
4. La otra persona trae cambios con `git pull`.

## Comandos base

```bash
git checkout -b tu-rama
git add .
git commit -m "cambio: descripcion breve"
git push -u origin tu-rama
```

## Integracion rapida

```bash
git checkout main
git pull
# revisar/mergear ramas segun necesidad
```

## Nota

Si no hay remoto configurado todavia, agregalo asi:

```bash
git remote add origin <URL_DEL_REPOSITORIO>
git push -u origin main
```
