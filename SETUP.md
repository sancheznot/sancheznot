# 🚀 Cómo publicar tu GitHub Profile

## Opción 1: Profile README (Recomendado)

El **Profile README** es un repositorio especial que GitHub muestra automáticamente en tu perfil cuando alguien visita `github.com/tu-usuario`.

### Pasos:

1. **Crea un nuevo repositorio en GitHub**
   - Ve a [github.com/new](https://github.com/new)
   - **Nombre del repositorio:** Debe ser **exactamente** igual a tu username de GitHub
     - Si tu usuario es `sancheznot` → nombre del repo: `sancheznot`
     - Si tu usuario es `sancheznotdev` → nombre del repo: `sancheznotdev`
   - Marca como **Público**
   - **No** inicialices con README (ya tienes uno)
   - Crea el repositorio

2. **Sube el contenido desde tu terminal:**
   ```bash
   cd /home/sancheznotdev/Desktop/github-profile
   git init
   git add README.md
   git commit -m "Initial commit: Professional GitHub profile"
   git branch -M main
   git remote add origin git@github.com:TU_USUARIO/TU_USUARIO.git
   # Ejemplo si tu usuario es sancheznot:
   # git remote add origin git@github.com:sancheznot/sancheznot.git
   git push -u origin main
   ```

3. **¡Listo!** Visita `github.com/tu-usuario` y verás tu nuevo perfil.

---

## Opción 2: Repositorio "portfolio" o "projects"

Si prefieres un repo separado (ej: `sancheznot/portfolio` o `sancheznot/my-projects`):

1. Crea el repo con el nombre que prefieras
2. Cambia la URL del remote en el comando anterior
3. El README se verá al entrar al repo (no en tu perfil principal)

---

## ✏️ Personalización

Antes de hacer push, puedes editar `README.md` para:

- **Cambiar la bio:** Línea 5 - "Full Stack Developer | Web & AI Enthusiast"
- **Añadir/quitar proyectos:** Las tablas están organizadas por categoría
- **Corregir enlaces:** Si algún repo tiene nombre diferente en GitHub
- **Email de contacto:** Busca "contact@sancheznot.com" y cámbialo si es necesario
- **Username en stats:** Si usas `sancheznotdev`, busca `username=sancheznot` en el README y reemplázalo por `username=sancheznotdev` en las 3 URLs de estadísticas

---

## 📝 Nota sobre repos privados

Los proyectos listados aquí son **enlaces** a tus repositorios. Si un repo es privado:
- El enlace seguirá visible en tu README
- Los visitantes verán "404" o "Private" al hacer clic
- **Solución:** Haz públicos los repos que quieras mostrar, o quita esos enlaces del README

Los 27 proyectos listados corresponden a repos con remote `sancheznot` encontrados en tu Desktop.
