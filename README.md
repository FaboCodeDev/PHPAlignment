# PHPAlignment

> Formateador de código para PHP, Blade (Laravel) y JavaScript/jQuery en VS Code.

[![Version](https://img.shields.io/github/v/release/FaboCodeDev/PHPAlignment?label=version&color=blue)](https://github.com/FaboCodeDev/PHPAlignment/releases)
[![Issues](https://img.shields.io/github/issues/FaboCodeDev/PHPAlignment)](https://github.com/FaboCodeDev/PHPAlignment/issues)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**PHPAlignment** aplica un formateo consistente y automático a archivos PHP, plantillas Blade (`.blade.php`) y bloques de JavaScript/jQuery. Un solo atajo para mantener todo alineado.

---

## ✨ Características

- ✅ Formateo de **PHP** puro.
- ✅ Soporte para plantillas **Blade** de Laravel.
- ✅ Formatea **JavaScript / jQuery** embebido o en archivos `.js`.
- ✅ Atajo rápido: `Alt+Shift+F`.
- ✅ Basado en [Prettier](https://prettier.io/) + plugin PHP.

---

## 📦 Instalación

1. Abre VS Code.
2. Ve a la pestaña de Extensiones (`Ctrl+Shift+X`).
3. Busca **PHPAlignment**.
4. Haz clic en **Instalar**.

---

## 🚀 Uso

1. Abre un archivo `.php`, `.blade.php` o `.js`.
2. Presiona **`Alt+Shift+F`**.
3. El código se formatea automáticamente.

También puedes usar la paleta de comandos (`Ctrl+Shift+P`) y buscar **Formatear documento**.

---

## ⚙️ Personalización

PHPAlignment respeta las reglas definidas en un archivo `.prettierrc` en la raíz del proyecto.  
Ejemplo:

```json
{
    "tabWidth": 4,
    "useTabs": false,
    "singleQuote": true,
    "trailingComma": "es5"
}
