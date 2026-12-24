# Estudio *In Silico*: Resistencia en *Acinetobacter baumannii* (OXA-23 & AdeB)

Este proyecto es **100% abierto y gratuito**. Contiene la configuración y el flujo computacional para evaluar bioisósteros de carbapenémicos (derivados de meropenem) frente a dos mecanismos de resistencia en *Acinetobacter baumannii* (CRAB).

Si te sirve para estudiar, replicar el método o probar nuevas moléculas, **siéntete libre de usarlo**.

## 🎯 Blancos moleculares
* **OXA-23 (Carbapenemasa):** PDB `4JF4` (Cadena A) — Referencia: `MER 302` (`10.697, -5.115, 4.193`, caja `20 Å`).
* **AdeB (Bomba de eflujo RND):** PDB `7KGG` (Cadena C) — Referencia: Etidio `ET` (`183.319, 164.407, 159.698`, caja `22 Å`).

## 🛠️ Herramientas usadas
* **AutoDock Vina** (v1.2.7)
* **Open Babel**
* **Python / RDKit**
* **BIOVIA Discovery Studio**

## 🚀 Cómo usarlo
1. Clona o descarga este repositorio.
2. Usa los archivos `config.txt` de cada blanco con sus coordenadas ya definidas.
3. Convierte tus ligandos 3D a `.pdbqt` con Open Babel y corre el docking en Vina.


## 🤝 ¿Quieres colaborar conmigo?
El proyecto está en desarrollo y cualquier aporte es bienvenido:
* Si encuentras un error o quieres mejorar los parámetros, abre un **Issue**.
* Si tienes ideas de bioisósteros, scripts de automatización o análisis adicionales, haz un **Fork** y envía un **Pull Request**, o escríbeme directamente.

## 📄 Licencia
Licencia **MIT** — libre para usar, modificar y compartir con atribución.
