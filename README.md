# Agntia Coder

Biblioteca de capacidades futura. Fase actual: instalación técnica exclusivamente. Ver [documentación](docs/README.md).

## Procedimiento local (no certificado todavía)

Node >=22.6, pnpm 11.19.0. Generar el lockfile inicial con `pnpm install --ignore-scripts` y revisarlo/commitearlo antes de empaquetar. Después:

```sh
pnpm install --frozen-lockfile --ignore-scripts
pnpm typecheck
pnpm test
pnpm pack:parent
pnpm verify:parent
pnpm install:parent /ruta/a/copia-desechable-de-agente
pnpm install:parent /ruta/a/copia-desechable-de-agente --apply
```

El último comando modifica exclusivamente la dependencia, lockfile y tarball del checkout indicado; ejecutarlo solo en copia desechable y limpia, nunca sobre el padre activo sin autorización. No realiza commits ni despliegues. Revisar diff y ejecutar regresiones del padre antes de considerar instalación efectiva. Para retirar, revertir únicamente los cambios propios y reinstalar con lockfile restaurado. La actualización a otra versión requiere revisión explícita.

No hay capabilities, SOPs, dominio, policy, frontend, runtime ni propagación. Las carpetas .gitkeep reservan taxonomía, no representan implementación. El chat y logo del padre permanecen intactos.
