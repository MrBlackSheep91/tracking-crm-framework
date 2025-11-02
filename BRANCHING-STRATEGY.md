# 🌳 Estrategia de Branching - Tracking CRM Framework

## 📋 Situación Actual

- **Repositorio**: MrBlackSheep91/tracking-crm-framework
- **Estado**: Versión organizada y funcional para web tracking
- **Necesidad**: Integrar cambios experimentales de Windsurf sin perder la versión limpia

---

## 🎯 Estructura de Branches Propuesta

```
tracking-crm-framework/
├── main (o master)                    # 🏆 Versión estable y organizada (PRODUCCIÓN)
│   └── [Estado actual - código limpio]
│
├── development                        # 🔧 Desarrollo activo (pre-producción)
│   └── [Cambios antes de ir a main]
│
├── experimental/windsurf              # 🧪 Versión de Windsurf (experimental)
│   └── [Cambios rotos/experimentales]
│
├── feature/*                          # ✨ Features específicos
│   ├── feature/new-analytics
│   ├── feature/mobile-tracking
│   └── feature/custom-events
│
└── hotfix/*                           # 🚨 Fixes urgentes
    └── hotfix/critical-bug
```

---

## 📝 Descripción de Branches

### 1. `main` (Rama Principal - PROTEGIDA)
- **Propósito**: Código de producción, siempre funcional
- **Contenido**: La versión limpia y organizada actual
- **Regla**: NUNCA hacer push directo, solo vía Pull Request
- **Deploy**: Esta rama se despliega automáticamente

### 2. `development` (Desarrollo Activo)
- **Propósito**: Integración de features antes de producción
- **Contenido**: Cambios probados pero no en producción
- **Regla**: Merge desde feature branches, PR a main

### 3. `experimental/windsurf` (Experimental)
- **Propósito**: Cambios experimentales de Windsurf
- **Contenido**: Código que puede estar roto o incompleto
- **Regla**: Playground, se puede romper sin problema
- **Merge**: Solo cherry-pick lo que funcione a development

### 4. `feature/*` (Features)
- **Propósito**: Desarrollo de funcionalidades específicas
- **Naming**: `feature/descripcion-corta`
- **Merge**: A `development` cuando esté lista

### 5. `hotfix/*` (Fixes Urgentes)
- **Propósito**: Arreglos críticos directos a producción
- **Naming**: `hotfix/descripcion-del-bug`
- **Merge**: Directo a `main` Y `development`

---

## 🔄 Flujo de Trabajo

### Escenario 1: Proteger la Versión Actual
```bash
# 1. Crear rama main con el código actual
git checkout -b main
git push -u origin main

# 2. Tag de la versión estable
git tag -a v1.0.0-stable -m "Versión estable y organizada"
git push origin v1.0.0-stable
```

### Escenario 2: Traer Cambios de Windsurf
```bash
# 1. Crear rama experimental
git checkout -b experimental/windsurf

# 2. Copiar archivos de Windsurf aquí
# (copiar manualmente o usar rsync)

# 3. Commit de los cambios experimentales
git add .
git commit -m "feat: integrar cambios experimentales de Windsurf"
git push -u origin experimental/windsurf
```

### Escenario 3: Integrar lo que Funciona
```bash
# 1. Ir a development
git checkout development

# 2. Cherry-pick commits específicos de experimental
git cherry-pick <commit-hash-que-funciona>

# O crear feature branch desde experimental
git checkout -b feature/nueva-funcionalidad experimental/windsurf
# Limpiar y arreglar
git checkout development
git merge feature/nueva-funcionalidad
```

### Escenario 4: Desarrollo Normal
```bash
# 1. Crear feature branch desde development
git checkout development
git checkout -b feature/mi-nueva-feature

# 2. Desarrollar y commit
git add .
git commit -m "feat: agregar nueva funcionalidad"

# 3. Merge a development
git checkout development
git merge feature/mi-nueva-feature

# 4. Cuando esté listo, PR a main
git push origin development
# Crear Pull Request: development -> main
```

---

## 🛡️ Reglas de Protección

### Main Branch (CRÍTICO)
- ❌ NO hacer push directo
- ✅ Solo merge vía Pull Request
- ✅ Requiere code review
- ✅ Tests deben pasar
- ✅ CI/CD debe estar verde

### Development Branch
- ⚠️ Push directo permitido (pero no recomendado)
- ✅ Preferir merge desde feature branches
- ✅ Tests deben pasar antes de merge a main

### Experimental Branch
- ✅ Total libertad
- ✅ Puede estar roto
- ✅ Código exploratorio
- ❌ NUNCA merge directo a main

---

## 📦 Comandos Útiles

### Ver todas las ramas
```bash
git branch -a
```

### Ver diferencias entre branches
```bash
git diff main..experimental/windsurf
```

### Ver archivos cambiados entre branches
```bash
git diff --name-only main..experimental/windsurf
```

### Listar commits únicos de una rama
```bash
git log main..experimental/windsurf --oneline
```

### Traer archivo específico de otra rama
```bash
git checkout experimental/windsurf -- path/to/file.ts
```

### Crear backup antes de merge arriesgado
```bash
git tag backup-$(date +%Y%m%d-%H%M%S)
```

---

## 🔀 Estrategia de Merge

### Opción A: Cherry-Pick (Selectivo)
**Usar cuando**: Solo quieres commits específicos
```bash
git checkout development
git cherry-pick abc123 def456 ghi789
```

### Opción B: Merge con Squash (Limpio)
**Usar cuando**: Quieres todo pero en un solo commit
```bash
git checkout development
git merge --squash experimental/windsurf
git commit -m "feat: integrar funcionalidades de versión experimental"
```

### Opción C: Merge Normal (Mantener Historia)
**Usar cuando**: Quieres toda la historia de commits
```bash
git checkout development
git merge experimental/windsurf
```

### Opción D: Rebase (Historia Lineal)
**Usar cuando**: Quieres historia limpia y lineal
```bash
git checkout feature/mi-feature
git rebase development
```

---

## 🚀 Plan de Implementación Inmediata

### Paso 1: Proteger el Estado Actual (5 min)
```bash
# Crear main desde la rama actual
git checkout -b main
git push -u origin main

# Tag de seguridad
git tag -a v1.0.0-web-tracking -m "Versión organizada para web tracking"
git push origin v1.0.0-web-tracking
```

### Paso 2: Crear Development (2 min)
```bash
git checkout -b development
git push -u origin development
```

### Paso 3: Crear Experimental para Windsurf (2 min)
```bash
git checkout -b experimental/windsurf
git push -u origin experimental/windsurf
```

### Paso 4: Copiar Cambios de Windsurf (manual)
```bash
# En Windsurf, copiar archivos modificados
# Luego en este repositorio:
git checkout experimental/windsurf
# Pegar archivos aquí
git add .
git commit -m "feat: integrar cambios de Windsurf"
git push
```

### Paso 5: Analizar Diferencias (10 min)
```bash
# Ver qué cambió
git diff main..experimental/windsurf > changes.diff

# Revisar archivo por archivo
git diff main..experimental/windsurf -- backend/
git diff main..experimental/windsurf -- frontend/
```

### Paso 6: Integrar Selectivamente (variable)
```bash
# Cherry-pick lo que funciona
git checkout development
git cherry-pick <commit-hash>

# O crear feature branch
git checkout -b feature/windsurf-improvements experimental/windsurf
# Arreglar y limpiar
git checkout development
git merge feature/windsurf-improvements
```

---

## 📊 Visualización de Branches

```
         main (v1.0.0-stable)
           |
           |---> development
           |       |
           |       |---> feature/analytics
           |       |---> feature/mobile
           |       |
           |<----- (merge cuando esté listo)
           |
           |
    experimental/windsurf
    (puede divergir totalmente)
           |
           |---> cherry-pick commits buenos
           |       |
           |       v
           |   development
```

---

## ⚠️ Recomendaciones

1. **NUNCA** hagas `git push --force` en `main` o `development`
2. **SIEMPRE** crea backup tags antes de merges arriesgados
3. **USA** branches descriptivos: `feature/nombre`, `bugfix/nombre`, `experimental/nombre`
4. **DOCUMENTA** en commits qué cambiaste y por qué
5. **PRUEBA** en `experimental` antes de mover a `development`
6. **REVISA** PRs antes de merge a `main`

---

## 🆘 Rescate de Emergencia

### Si rompiste algo en main:
```bash
# Volver a un tag anterior
git reset --hard v1.0.0-stable

# O revertir último commit
git revert HEAD
```

### Si perdiste commits:
```bash
# Git reflog es tu amigo
git reflog
git checkout <commit-hash>
git checkout -b rescue-branch
```

### Si quieres eliminar rama experimental:
```bash
git branch -D experimental/windsurf
git push origin --delete experimental/windsurf
```

---

## 📅 Mantenimiento

- **Semanal**: Merge de `development` a `main` (si está estable)
- **Mensual**: Revisar branches antiguas y limpiar
- **Antes de cada release**: Crear tag con versión
- **Después de cada hotfix**: Merge a `main` Y `development`

---

**Última actualización**: 2025-11-02
**Próxima revisión**: Después de integrar cambios de Windsurf
