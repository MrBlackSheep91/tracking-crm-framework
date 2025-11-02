# 🚀 Guía Rápida: Integrar Cambios de Windsurf

## ✅ Estado Actual del Repositorio

**Branches creadas localmente:**
- ✅ `main` - Versión estable y organizada (PROTEGIDA)
- ✅ `development` - Para desarrollo activo
- ✅ `experimental/windsurf` - Para tus cambios experimentales
- 📌 Tag: `v1.0.0-stable` - Punto de restauración seguro

---

## 🎯 Pasos para Integrar tus Cambios de Windsurf

### Opción 1: Copiar Archivos Directamente (RECOMENDADO)

#### Paso 1: Ve a la rama experimental
```bash
git checkout experimental/windsurf
```

#### Paso 2: Copia tus archivos de Windsurf
```bash
# Desde tu directorio de Windsurf, copia los archivos modificados aquí
# Puedes usar:
# - Copiar/pegar manual
# - rsync: rsync -av /ruta/windsurf/ /home/user/tracking-crm-framework/ --exclude=node_modules --exclude=.git
# - cp: cp -r /ruta/windsurf/backend/* ./backend/
```

#### Paso 3: Revisa qué cambió
```bash
git status                    # Ver archivos modificados
git diff                      # Ver cambios en detalle
git diff --name-only          # Solo nombres de archivos
```

#### Paso 4: Commit de cambios experimentales
```bash
git add .
git commit -m "feat: integrar cambios experimentales de Windsurf

- Describe qué cambiaste
- Qué funciona y qué no
- Qué eliminaste y por qué"

# Push cuando quieras (necesitarás permisos de push a esta rama)
git push -u origin experimental/windsurf
```

---

### Opción 2: Usar Git Remote (Si Windsurf tiene Git)

#### Paso 1: Agregar Windsurf como remote
```bash
git remote add windsurf /ruta/al/proyecto/windsurf/.git
# O si está en GitHub: git remote add windsurf https://github.com/usuario/repo-windsurf.git
```

#### Paso 2: Traer cambios de Windsurf
```bash
git fetch windsurf
git checkout experimental/windsurf
git merge windsurf/main  # o la rama que uses en Windsurf
```

---

## 🔍 Analizar Diferencias Entre Versiones

### Ver qué cambió entre main y experimental
```bash
# Resumen de cambios
git diff --stat main..experimental/windsurf

# Cambios completos
git diff main..experimental/windsurf

# Solo archivos modificados
git diff --name-only main..experimental/windsurf

# Cambios en backend solamente
git diff main..experimental/windsurf -- backend/

# Cambios en frontend solamente
git diff main..experimental/windsurf -- frontend/
```

### Generar reporte de diferencias
```bash
# Crear archivo con todos los cambios
git diff main..experimental/windsurf > windsurf-changes.diff

# Ver archivos agregados
git diff --diff-filter=A --name-only main..experimental/windsurf

# Ver archivos eliminados
git diff --diff-filter=D --name-only main..experimental/windsurf

# Ver archivos modificados
git diff --diff-filter=M --name-only main..experimental/windsurf
```

---

## 🧪 Probar Cambios Experimentales

### Cambiar entre versiones fácilmente
```bash
# Ir a versión estable
git checkout main
npm install
docker-compose up -d

# Ir a versión experimental
git checkout experimental/windsurf
npm install
docker-compose up -d

# Ir a development
git checkout development
```

### Comparar funcionamiento
```bash
# En una terminal - versión estable
git checkout main
docker-compose up

# En otra terminal - versión experimental
git checkout experimental/windsurf
docker-compose -f docker-compose-experimental.yml up
```

---

## ✨ Integrar lo que Funciona

### Opción A: Cherry-pick commits específicos
```bash
# 1. Ver commits de experimental
git log experimental/windsurf --oneline

# 2. Ir a development
git checkout development

# 3. Traer commits que funcionan
git cherry-pick <commit-hash-1> <commit-hash-2>

# 4. Verificar que funciona
npm test
docker-compose up -d
```

### Opción B: Traer archivos específicos
```bash
# Ir a development
git checkout development

# Traer archivo específico de experimental
git checkout experimental/windsurf -- backend/template/src/services/newService.ts

# Commit del cambio
git add backend/template/src/services/newService.ts
git commit -m "feat: integrar newService desde experimental"
```

### Opción C: Merge completo (con cuidado)
```bash
# Ir a development
git checkout development

# Crear backup antes
git tag backup-before-merge-$(date +%Y%m%d-%H%M%S)

# Merge con squash (todo en un commit)
git merge --squash experimental/windsurf
git commit -m "feat: integrar cambios funcionales de Windsurf"

# O merge normal (mantener historia)
git merge experimental/windsurf --no-ff -m "feat: integrar experimental/windsurf"
```

---

## 🛡️ Protección y Respaldo

### Crear backup antes de cambios arriesgados
```bash
# Tag de respaldo
git tag backup-$(date +%Y%m%d-%H%M%S)

# Ver todos los backups
git tag -l "backup-*"

# Restaurar desde backup
git checkout backup-20251102-120000
git checkout -b recovery-branch
```

### Volver a versión estable
```bash
# Opción 1: Volver a tag estable
git checkout v1.0.0-stable

# Opción 2: Volver a main
git checkout main

# Opción 3: Resetear experimental
git checkout experimental/windsurf
git reset --hard main  # ⚠️ CUIDADO: Elimina todos los cambios
```

---

## 📊 Workflow Recomendado

```
1. [WINDSURF] Trabajas en tu versión experimental
        ↓
2. [AQUÍ] Copias cambios a experimental/windsurf
        ↓
3. [AQUÍ] Pruebas y documentas qué funciona
        ↓
4. [AQUÍ] Cherry-pick o merge lo bueno a development
        ↓
5. [AQUÍ] Pruebas en development
        ↓
6. [AQUÍ] Cuando esté estable, merge a main
        ↓
7. [AQUÍ] Tag nueva versión: v1.1.0
```

---

## 🔧 Comandos Útiles

### Comparar ramas
```bash
# Ver diferencias visuales
git diff main experimental/windsurf

# Ver solo estadísticas
git diff --stat main experimental/windsurf

# Ver commits únicos
git log main..experimental/windsurf --oneline
```

### Limpiar workspace
```bash
# Descartar cambios no commiteados
git checkout .

# Eliminar archivos no trackeados
git clean -fd

# Volver a estado exacto de una rama
git reset --hard main
```

### Stash para guardar cambios temporales
```bash
# Guardar cambios sin commit
git stash save "cambios en progreso"

# Ver stash guardados
git stash list

# Recuperar cambios
git stash pop

# Aplicar stash sin eliminarlo
git stash apply
```

---

## 🆘 Solución de Problemas

### Si mezclaste ramas por error
```bash
# Ver historial de cambios de HEAD
git reflog

# Volver a un punto anterior
git reset --hard HEAD@{5}
```

### Si quieres empezar de cero la rama experimental
```bash
# Eliminar rama experimental
git branch -D experimental/windsurf

# Recrear desde main
git checkout main
git checkout -b experimental/windsurf
```

### Si perdiste commits
```bash
# Git reflog muestra TODOS los commits (incluso "perdidos")
git reflog

# Recuperar commit perdido
git checkout <commit-hash>
git checkout -b recovery-branch
```

---

## 📝 Documentar Cambios

Crea un archivo para documentar qué cambiaste:

```bash
# En experimental/windsurf
cat > CHANGES-WINDSURF.md << 'EOF'
# Cambios de Windsurf

## ❌ Lo que eliminamos
- [ ] N8N integration (ya no se usa)
- [ ] Old tracking system
- [ ] ...

## ✅ Lo que agregamos
- [ ] Nueva funcionalidad X
- [ ] Mejora en Y
- [ ] ...

## 🔧 Lo que modificamos
- [ ] Backend para uso no-web
- [ ] Frontend adaptado para...
- [ ] ...

## 💔 Lo que está roto
- [ ] Tests de backend
- [ ] Build de frontend
- [ ] Docker compose
- [ ] ...

## 🎯 Siguiente pasos
1. Arreglar...
2. Integrar...
3. ...
EOF

git add CHANGES-WINDSURF.md
git commit -m "docs: documentar cambios de Windsurf"
```

---

## 🚦 Checklist de Integración

Antes de merge a `development`:

- [ ] Código compila sin errores
- [ ] Tests pasan (o están comentados con TODO)
- [ ] Docker compose funciona
- [ ] No hay secretos en el código
- [ ] Documentación actualizada
- [ ] CHANGES-WINDSURF.md completo
- [ ] Backup creado

---

## 💡 Tips Finales

1. **Usa branches descriptivos**: `experimental/windsurf-mobile`, `experimental/windsurf-analytics`
2. **Commitea frecuentemente**: Mejor 10 commits pequeños que 1 gigante
3. **Documenta por qué**: El futuro tú te lo agradecerá
4. **Prueba en experimental primero**: No rompas `main` nunca
5. **Usa tags para backups**: Antes de merges arriesgados
6. **Cherry-pick > merge**: Trae solo lo que funciona

---

**Creado**: 2025-11-02
**Para**: Integración de cambios de Windsurf
**Ver también**: BRANCHING-STRATEGY.md
