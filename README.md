# GodStix Store — GOD Forwarder (Xbox 360 RGH / BadUpdate)

Contenedor **Games on Demand (STFS/GOD)** (`Title ID: 05AB81F0`) para lanzar **GodStix Store** directamente desde el **Dashboard Oficial (NXE/Metro)** o **Aurora**.

> **Nota:** Este repositorio distribuye únicamente el acceso directo en formato GOD (`Content\`). El ejecutable `GodStixStore.xex` debe descargarse desde la web oficial del desarrollador: **https://speedygamesdownloads.com/godstix**

---

## 1. Estructura de archivos en la consola

Copia la carpeta `Content\` de este repositorio y los archivos oficiales de la aplicación en la raíz de tu disco interno (`Hdd1:\`) o memoria USB (`Usb0:\`):

```text
Raíz (Hdd1:\ o Usb0:\)
├── Aplicaciones\
│   └── GodStixStore\
│       ├── GodStixStore.xex         (Ejecutable principal - descarga oficial)
│       └── plugin\                  (Módulos instalables desde la app)
└── Content\
    └── 0000000000000000\
        └── 05AB81F0\
            └── 00007000\
                └── GodStix          (Acceso directo GOD - Title ID 05AB81F0)
```

> **IMPORTANTE:** Las carpetas `Aplicaciones\` y `Content\` **DEBEN** estar en la misma unidad de almacenamiento (ambas en `Hdd1:\` o ambas en `Usb0:\`) para que el contenedor GOD resuelva la ruta del `.xex` automáticamente.

---

## 2. Instalación y configuración

1. **Descarga oficial:** Obtén `GodStixStore.xex` desde [speedygamesdownloads.com/godstix](https://speedygamesdownloads.com/godstix) y colócalo en `\Aplicaciones\GodStixStore\GodStixStore.xex`.
2. **Despliegue del acceso directo:** Copia la carpeta `Content\` de este repositorio en la raíz de la misma unidad (`Hdd1:\` o `Usb0:\`).
3. **Dashboard Oficial (NXE):** Aparece automáticamente en **Mis Juegos** como **GodStix Store** (`05AB81F0`) con su icono integrado y lanza directo la aplicación.
4. **Configuración en Aurora:**
   * **Escanear acceso directo:** Pulsa `Start` (*Opciones*) → **Contenido** → **Gestor de Rutas**, verifica que `Content\0000000000000000\` tenga **profundidad `2`** y pulsa **Escanear**. *(No agregues `Aplicaciones\` a las rutas de escaneo para evitar entradas duplicadas).*
   * **Carátula personalizada (opcional):** Si deseas asignar una carátula panorámica (`900x600 px`), colócala como `cover.png` dentro de `<Ruta_Aurora>\User\Import\05AB81F0\` e impórtala desde **Multimedia → Recursos Multimedia → Importar**.
5. **Uso del plugin incluido:** Si instalas el plugin desde las opciones internas de GodStix Store, la aplicación lo agregará a tu `launch.ini`; reinicia la consola para que **DashLaunch** lo cargue al iniciar el kernel.

---

## 3. Verificación de integridad (Linux)

Comprueba en una terminal Linux que tanto el paquete `.zip` del Release `v1.0` como el binario `GodStix` (`290,816` bytes) coincidan con sus sumas originales:

| Archivo | SHA-256 |
| :--- | :--- |
| `GodStix_Store_GOD_05AB81F0.zip` *(Release v1.0)* | `798afd35fd7ea82df077e69315a6677551795eef1e88b62f0c714d178206b691` |
| `Content/0000000000000000/05AB81F0/00007000/GodStix` | `5ac404c900cea69750c731491ffd90dce05e92b8941cf08252d0accf43ec5d64` |

* **Verificar el `.zip` descargado:**
  ```bash
  echo "798afd35fd7ea82df077e69315a6677551795eef1e88b62f0c714d178206b691  GodStix_Store_GOD_05AB81F0.zip" | sha256sum -c -
  ```

* **Verificar el binario extraído desde la raíz:**
  ```bash
  echo "5ac404c900cea69750c731491ffd90dce05e92b8941cf08252d0accf43ec5d64  Content/0000000000000000/05AB81F0/00007000/GodStix" | sha256sum -c -
  ```

---

## Créditos

* **Aplicación `GodStixStore.xex`:** Desarrollada por **Speedy Games Downloads** — [speedygamesdownloads.com/godstix](https://speedygamesdownloads.com/godstix)

---

Desarrollado por **MAGU-Terix** 🐧🔥
